# Closing the OCvoice translation stack

Ordered fixes to stop the pipeline disclosure documented in
TRANSLATION-STACK.md. Most are small app/build changes; the point is that
nothing below requires a rearchitecture — it is about moving facts out of the
public bundle and behind the session.

## 1. Stop the bundle from naming the backend

- Post-build: rewrite the literal `https://pastel-bandicoot-601.convex.cloud`
  and the hub URL to relative/aliased values, or load them from a small
  runtime config fetched after boot instead of compiling them in.
- The frontend already has `/api/version`; that is enough for the client. The
  deployment name only needs to live server-side.

## 2. Move the OCLoop key server-side

- `ock_…gfeU` (`x-ocloop-key`) is in every visitor's bundle. Proxy the mint:
  browser → `/api/ocloop/ingest/soniox-token` (which already exists and is
  origin+session gated) → hub with the key held server-side.
- Rotate the key once it is no longer shipped. It is a bundle key, but rotating
  invalidates the copies already scraped.

## 3. Authenticate the Convex data surface

- The deployment executes 34 queries + all mutations + all actions with no
  session. Put an auth check (`ctx.auth`) in the functions that return
  cross-tenant data (community speaker profiles w/ voice embeddings,
  organisations, pricing) unless they are deliberately public.
- Gate `waitlist.joinWaitlist`, `debug_event`, and the `publicWeb/enquiries`
  submit with at least a captcha/turnstile or a signed token.
- Restrict `/api/sync` and `/api/storage/<id>` so an opaque id is not the only
  control; currently a leaked logo UUID is enough to fetch a file.

## 4. Close the auth-flow gaps

- Add **PKCE** to the WorkOS authorize call (the app currently sends no
  `code_challenge` and sets no per-login state cookie).
- Bind `state` to the session (signed) rather than trusting the client-supplied
  base64 `{returnPathname}`.
- Validate the `returnTo` in `handleSignOutAction` against an allowlist; it is
  currently echoed verbatim into `X-Action-Redirect`.

## 5. Retire or fence `api-dev.ocvoice.dk`

- It is live, unreferenced and empty. Either point it at a real deploy or take
  the custom domain off; a live dev edge with the same cert is a standing
  "look here" signal.

## 6. Reduce the enumeration surface

- `/api/version` and `/version.json`: return build id but drop the git commit,
  hostname, or make them same-origin only.
- `/humans.txt`: fine, but confirm you want CVR/stack public (you may).
- Keep `/admin/*` gated (it is) — but consider serving a 404 rather than a 307
  to WorkOS so the subtree is not fully enumerable by redirect.

## 7. Headers (from the recon report)

- Add CSP with a nonce for the app, and COOP/COEP/CORP. Soniox allows `*`
  cross-origin today; scope `connect-src` to the exact `stt-rt`/`tts-rt` hosts.
- Add `includeSubDomains` (and `preload` once ready) to HSTS.

## Order of doing it

1 → 2 first (biggest disclosure: backend + billable key), then 3 (data), then
4–5, then 6–7. Rotating the OCLoop key (2) and adding auth to Convex (3) are the
two that actually change who can reach the pipeline.
