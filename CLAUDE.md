# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A read-only MCP server that gives a remote AI agent (the user's Grok bot) access to Google Search Console. It uses Streamable HTTP in stateless mode with bearer-token auth, and authenticates to Google with a service account limited to the `webmasters.readonly` scope. The main job of the codebase is staying inside Google's quotas; see the Quotas section of README.md.

## Commands

```bash
npm test                                  # vitest run (all tests; no Google access needed)
npx vitest run test/service.test.ts       # one file
npx vitest run -t "load quota"            # tests whose name matches
npm run typecheck                         # tsc --noEmit (includes test/)
npm run build                             # tsc -p tsconfig.build.json -> dist/ (src only)
npm run dev                               # tsx watch; needs MCP_AUTH_TOKEN (>=32 chars), GOOGLE_APPLICATION_CREDENTIALS, DATA_DIR
docker compose up -d --build              # local container; key in ./secrets/gsc-sa.json, port bound to 127.0.0.1
```

There is no linter. TypeScript runs in strict mode with `noUncheckedIndexedAccess` and ESM (`NodeNext`), so relative imports use `.js` extensions.

## Architecture

Every Google call goes through `GscService.call()` in `src/google/service.ts`. Tools never call the Google client directly. The pipeline, outermost first:

1. **Cache** (`cache.ts`): LRU+TTL keyed by a stable hash of the method and params, with in-flight dedupe. The service spells out Google's defaults so equivalent requests share an entry. A caller that joins another caller's in-flight call retries with its own call if that call was cancelled or hit *its own* deadline.
2. **Pause check** (`checkBreaker`/`openPause`): runs at the start, again after taking a concurrency slot, and again just before sending.
3. **`withRetry`** (`limits/retry.ts`): exponential backoff with jitter, honouring Retry-After. Quota errors on the `searchAnalytics` and `urlInspection` buckets are deliberately **not** retried.
4. **`Semaphore`** (concurrency cap): hands a freed slot straight to the next waiter.
5. **`RateLimiter.acquire`** (`limits/limiter.ts`): sliding windows plus PT-midnight daily counters. The concurrency wait and the rate-limit wait share one queue deadline per attempt.
6. **`spec.run({signal})`**: the Google request. The signal combines the client's disconnect signal with the caller's deadline. Quota state is recorded **while the semaphore slot is still held**, so queued calls see a new pause before they run.

Quota model (non-obvious; read before changing anything in this area):
- **The same error for every quota.** Google returns one "quota exceeded" error for all quotas, so `classifyGoogleError` (`errors.ts`) can't reliably tell a load-quota error from a rate-limit one. The local limiter already keeps traffic under the per-minute limits. So for `searchAnalytics` and `urlInspection`, any quota error pauses that property instead of retrying.
- **Pause steps.** Pauses last 15 min, then 1 h, then until PT midnight, in `QUOTA_PAUSE_STEPS_MS` (`limits/quotas.ts`). The step goes up only when no request sent after the latest pause has succeeded. It resets on a new PT day.
- **Account-wide pause.** First-step pauses on 3 properties within 10 min also trip a 5-minute pause on Search Analytics for every property.
- **Explicit daily errors.** A daily-quota error from URL Inspection fills that property's day counter to Google's raw 2,000. One from Search Analytics pauses it until PT midnight.
- **Persisted state.** Daily counters (`quota-state.json`) and pauses with their steps (`pause-state.json`) are saved in `DATA_DIR`. `JsonFile` writes them atomically (temp file, fsync, rename). Each process saves its whole in-memory state, so only one process may use a `DATA_DIR` (hence `checks:disable` on Dokku, below). On startup, saved pauses that are malformed or out of range are dropped.
- **Where to change limits.** Google's published numbers live only in `GOOGLE_LIMITS` (`limits/quotas.ts`). `QUOTA_SAFETY_FACTOR` (default 0.8) scales them.

Other cross-cutting rules:
- **Site addresses.** `normalizeSiteUrl` canonicalizes user input and rejects invalid properties before any quota is spent; IDN hosts become punycode. Values that come back *from Google* go through `normalizeKnownSiteUrl`, which never throws.
- **Allowlist.** `GSC_ALLOWED_SITES` is enforced in `GscService.site()`, and `list_sites` filters by it.
- **Errors.** Errors reach the client as `GscToolError` (`code` plus actionable message plus details such as `retryAfterSeconds`/`resetAt`). Tool handlers are wrapped with `handle()` (`tools/common.ts`), which also passes the client's abort `signal` through.
- **HTTP layer.** `http.ts` creates a new `McpServer` and transport for each POST. GET and DELETE return 405. The endpoint path comes from `MCP_PATH` (default `/mcp`), and `/healthz` needs no auth. `ALLOWED_HOSTS` entries are normalized the same way the SDK parses the Host header.
- **Auth tokens.** `MCP_AUTH_TOKEN` and `MCP_AUTH_TOKENS` (`name:token` or bare, optional `:YYYY-MM-DD`) are merged by `parseAuthTokens` (`config.ts`). With `MCP_AUTH_AUTO_EXPIRE`, every token must have a date and `TokenRegistry` (`auth.ts`) rejects it from 00:00 UTC that day; the date is the only expiry. `MCP_AUTH_TOKEN_TTL_DAYS` only sets the date `issueToken` (`src/issueToken.ts` CLI, `npm run -s token -- <name>`) gives new tokens. `bearerAuth` logs each request with the client's name, never the token, and puts the client in `req.auth`; `handle()` adds a `tokenNotice` to results in a token's last 14 days.
- **OAuth sign-in.** Optional, on only when `MCP_PUBLIC_URL`, `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET` and `MCP_OAUTH_ALLOWED_EMAILS` are all set (`Config.oauth`). The SDK's `mcpAuthRouter` serves discovery, `/register`, `/authorize`, `/token` and `/revoke`; `GscOAuthProvider` (`src/oauth/provider.ts`) sends `/authorize` through Google sign-in (allowlisted, verified email) and a consent page, and creates the grant only when the code is exchanged. `OAuthStore` (`src/oauth/store.ts`) keeps clients and grants in `DATA_DIR/oauth-state.json` with **token hashes only**; clients are made public, so no client secret is stored. Access tokens last 1 h; each access token works until its own expiry (at most 10 live per grant); refresh tokens are `<family>.<secret>`, where the family is a per-grant secret stored only as a hash (`refreshFamily`), so any spent or made-up token of a grant's family, however old, is reuse; refresh tokens are single-use and reuse revokes the grant, except that the last one exchanged may be presented again by its client within 60 s (`REFRESH_REUSE_GRACE_MS`) for another pair, as often as parallel requests need; those sibling refresh tokens all work until one is exchanged, which retires the rest; the provider awaits `store.flush()` before handing out tokens and before confirming a revocation, including one for reuse (a failed write is logged, not thrown: the tokens still work until a restart); `/authorize`, the code exchange and refresh refuse a `resource` (RFC 8707) other than the MCP endpoint or a path under it with `invalid_target`, and allow it to be omitted; redirect URIs must be https, plain http only on loopback, or a custom scheme; a grant ends at 00:00 UTC on approval day + `MCP_AUTH_TOKEN_TTL_DAYS`. `/clients` (`src/oauth/clients.ts`) lists and revokes grants behind the same Google sign-in, whose state lives in a `__Host-` cookie rather than on the server. The OAuth paths sit at the domain root (`/.well-known/…`, `/register`, `/authorize`, `/token`, `/revoke`, `/oauth/…`, `/clients`), behind `ALLOWED_HOSTS`; `MCP_PATH` can't overlap them. `TRUST_PROXY` sets Express `trust proxy` so the SDK's rate limits and the callback limit see real IPs; the callback limit keys IPv6 by /56 with express-rate-limit's `ipKeyGenerator`, like the SDK's. In-memory sign-ins, consents and codes are capped (1,000; 20 sign-ins per client) by dropping the oldest, never by refusing, so a flood can't lock the owner out. Shared helpers: `randomSecret`/`sameSecret`/`sha256`/`sha256Hex` (`src/secrets.ts`), `grantLabel` (`store.ts`); `JsonFile` (`limits/limiter.ts`) can set a corrupt file aside, and then refuses to start on a file it can't read. When 100 clients are registered, the oldest without a grant is dropped, but never one registered in the last 15 min (`RECENT_CLIENT_MS`), so unlike sign-ins a registration flood (from many IPs) can refuse new registrations, including the owner's, while it lasts; existing grants keep working. Pages (`src/oauth/pages.ts`) escape every value. Never log tokens, codes, state, nonces, CSRF tokens or Google errors in full (`safeReason`). Tests use `fakeGoogle()` and `startOAuthApp()` from `test/helpers.ts`.
- **Batch time limit.** `batch_inspect_urls` stops after `BATCH_DEADLINE_MS` (90 s), because Cloudflare drops proxied requests after 100 s.

## Tests

`test/helpers.ts` provides:
- `fakeApi()`, an in-memory `GscApi`;
- `makeService()`, with safetyFactor 1, `maxQueueWaitMs` 0 and millisecond retries;
- `googleError(status, reason, message, headers)`, which mimics a gaxios error.

Time-dependent tests use `vi.useFakeTimers({ toFake: ['Date'] })` and `vi.setSystemTime`.

## Deployment

The server is live at `https://saturn.brylex-it.dev/gsc-mcp`, as Dokku app `gsc-mcp` on the Mikrus VPS `igor150`. Reach the VPS through the Mikrus MCP tools (`srv: igor150`). To redeploy, push to GitHub, then run `dokku git:sync --build gsc-mcp https://github.com/MichalBrylKaminski/gsc-mcp.git master` on the server, in the background, because the build outlasts the exec timeout. Zero-downtime deploys are disabled for the app (`dokku checks:disable gsc-mcp`, required with OAuth): an overlapping old container's saves would overwrite the new one's state. Server-side paths, mounts and config are recorded in `/root/MCP_documentation.md` on the VPS; update it after changes. The GitHub repo is public, so keys and `.env` must stay out of it.
