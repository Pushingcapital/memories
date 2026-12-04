thread_id: 01a17190-637c-7c23-be24-a602d1d77a7c
updated_at: 2026-11-04T04:49:31+00:00
rollout_path: /Users/emmanuelhaddad/.codex/sessions/2026/10/24/rollout-2026-10-24T22-37-30-01a17190-637c-7c23-be24-a602d1d77a7c.jsonl
cwd: /Users/emmanuelhaddad

# Authentication architecture review and live Cloudflare verification for Pushing Capital

Rollout context: The user asked to locate the GitHub repository behind www.pushingcap.com, explain authentication components/request flow/token handling, then verify the live Cloudflare setup read-only. No credentials were exposed and no production mutations were performed.

## Task 1: Repository authentication analysis

Outcome: success

Key steps:
- Identified `Pushingcapital/pushingcap-web-v2` as the web app and `Pushingcapital/pc-platform-logic` as the Cloudflare conductor source.
- Reviewed pinned web commit `752aea540796aa06cfde54efd91c49acf39b7d1a` and conductor commit `2ecaf49e123b11786f3a8c7a69dd03ac79d48c20`.
- Verified the live site redirects anonymous users to `/gate` and exposes `X-PC-Conductor: sovereign-edge-conductor/1.0.0` and `X-PC-Container: pushingcap-web-v2`.
- Mapped shared passcode auth (`pc-gate`), custom Google OAuth (`pc-auth-session`), PSK API keys, swarm/service credentials, BigQuery service-account tokens, middleware authorization, and conductor principal verification.

Reusable knowledge:
- `pc-auth-session` is a signed, unencrypted `v1.base64url(JSON).HMAC-SHA256` cookie; secrets are resolved in order `PC_AUTH_SESSION_SECRET`, `NEXTAUTH_SECRET`, `AUTH_SECRET`. Google sessions last 30 days and use `HttpOnly; Secure; SameSite=Lax; Path=/`.
- `pc-gate` is a timestamped HMAC-SHA256 token. Passcode login sets a seven-day cookie, while validation defaults to accepting tokens younger than 30 days; Google login sets a 30-day gate cookie.
- Google OAuth exchanges the code server-side, fetches Google userinfo, and restricts verified `@pushingcap.com` accounts plus an explicit allowlist. Google access/refresh tokens are not persisted or refreshed by this handler.
- Data APIs require a signed session or validated `psk_` bearer. PSKs are SHA-256 hashed and checked against active BigQuery records; no current issuing implementation was found in the web repo.
- The conductor delegates web-app auth to middleware. For authenticated non-web Workers it calls `/api/internal/verify-principal` through a service binding and forwards only cookies/Authorization; the verifier returns minimal principal information.

Failures and how to do differently:
- Do not describe the `[...nextauth]` route as standard NextAuth server auth; it uses a custom edge-native handler.
- OAuth state creates a nonce but the callback does not bind/compare it to browser state; `/csrf` is a compatibility response, not full CSRF protection.
- Turnstile is checked in browser JavaScript; the passcode handler does not independently validate the Turnstile token.
- Logout clears cookies but has no server-side revocation list or Google token revocation.
- Distinguish current source from older documentation and do not claim universal per-contact authorization when current handlers do not prove it.

## Task 2: Live Cloudflare authentication verification

Outcome: success

Key steps:
- Verified Cloudflare identity and account read-only; inspected routes, service bindings, Worker deployments, secret binding names, Access applications, deployed Worker content, WAF rules, and anonymous/invalid-credential requests.
- Active deployments were `sovereign-edge-conductor` version `05813938-acf6-4c15-9c7b-c510026bbd9d` at 100% and `pushingcap-web-v2` version `60803ccc-89ae-4e39-9736-0f09c94552b1` at 100%; deployment metadata did not link them to the reviewed GitHub SHAs.
- Confirmed anonymous `/` redirects to `/gate`, `/gate` is public, Google initiation redirects to Google with the canonical www callback, invalid cookies/bearers are denied, and no protected data was returned.
- Confirmed auth-related secret bindings exist by name/type only, `PSK_ENFORCE=1`, and the main domain routes through the conductor with bindings to `pushingcap-web-v2` and `pb-contacts`.
- Created verification report: `/Users/emmanuelhaddad/.codex/visualizations/2026/10/25/01a17190-637c-7c23-be24-a602d1d77a7c/live-auth-verification.md`.

Material live drift:
- Deployed conductor accepts `{ok:true}` without the newer operator-role check.
- Deployed principal resolution still maps some non-operator email sessions to identity records, unlike the reviewed GitHub source that requires a bound PSK for client scope.
- Workers.dev and preview settings are enabled in control-plane metadata; actual preview reachability was not established.
- Anonymous contacts requests can be blocked by an emergency WAF rule, so their 401 does not by itself prove application authorization.

Remaining limitation: The user chose to finish with read-only findings. Successful owner-present Google login, cookie issuance/acceptance, logout, and positive operator/client authorization were not verified.
