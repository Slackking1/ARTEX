# OCvoice translation pipeline — how the stack was mapped

Read-only OSINT reconstruction of the AI speech/translation stack behind
ocvoice.dk. Written 2026-12-06 from the public frontend bundle, response
headers, DNS and unauthenticated API probes. Keep this private: it names the
exact backend, auth and vendor chain.

Everything below is recoverable by anyone who loads the public site — nothing
here required a login.

## Method (where each fact came from)

- **Page text / routes** — `ocvoice.dk` rendered in a browser; the app-router
  child list (`actions, admin, api, auth, broadcast, dashboard, dev, listen,
  onboarding, payment, radio, sign-in, sign-up, waitlist`) leaks in the RSC
  flight payload and `robots.txt`.
- **Bundle strings** — pulled every `/_next/static/chunks/*.js` referenced by
  the page (~3.3 MB) and grepped for hosts, `api.<module>.<fn>` calls and
  header names. This is the source of most of the map.
- **Headers** — `curl` response headers on app and backend hosts.
- **DNS** — Cloudflare DoH lookups (CT + CNAME).
- **API probes** — unauthenticated `POST /api/query` against the Convex
  deployment.

## The stack, layer by layer

**Frontend** — Next.js (app router, Turbopack), deployed on Netlify. All routes
are statically prerendered and served unauthenticated; only `/admin` 307s to
AuthKit. `/listen` is the live-listener page (200). Build metadata is served at
`GET /api/version`:

```
{"buildId":"5ba77077d5fdceaa7524cadeec93fde1f601c495","protocolVersion":2,
 "reloadEpoch":1,"backend":{"schema":"ocvoice.frontend-backend.v1",
 "basis":"compiled-frontend-config",
 "cloudUrl":"https://pastel-bandicoot-601.convex.cloud"}}
```

So the frontend names its own backend deployment in a public JSON endpoint.

**App backend** — Convex. The client is constructed from a literal URL in the
bundle:

```js
let v = new m("https://pastel-bandicoot-601.convex.cloud"), g = 0, y = n
```

Reachable unauthenticated: `POST https://pastel-bandicoot-601.convex.cloud/api/query`
executes functions by name (`module:function`), which are all enumerated in the
bundle as `api.<module>.<fn>` (120 of them: `billing.*`, `analytics.*`,
`customerSessionMedia.*`, `intents.speechToken`, …). `displayExchangeRates:get`
returns data with no session. A parallel dev deployment sits at
`api-dev.ocvoice.dk` (CNAME `convex.domains.` → Cloudflare/Convex edge, HTTP 404
"No matching routes found") — unreferenced by prod.

**Auth** — WorkOS AuthKit. `/sign-in` → `https://api.workos.com/user_management/authorize`
with `client_id=client_01KK40RE3V0VHQKA9VVA4JY06N&provider=authkit&redirect_uri=https://ocvoice.dk/auth/callback&response_type=code&screen_hint=sign-in&state=<base64({returnPathName})>`.
One fixed `redirect_uri`, unsigned base64 state, no PKCE `code_challenge`.

**Speech / translation vendor** — Soniox. The core is a browser WebSocket to
Soniox realtime STT:

```
wss://stt-rt.soniox.com/transcribe-websocket
```

with TTS/translation endpoints in the vendor CSP (`tts-rt.soniox.com`,
`interactions-rt.soniox.com`, and `.eu/.jp/.in` regions). Server-side calls go to
`https://api.soniox.com/v1/*` — `models`, `voices`, `organization`, `files`,
`transcriptions`. All `/v1` paths are public (401 Bearer-only, no
`WWW-Authenticate`, Soniox CSP `connect-src` allows `*` — cross-origin readable).

**Token mint** — the browser never holds the Soniox key. A Convex action
`api.intents.speechToken` mints a short-lived token through an OCLoop hub:

```js
fetch(`${hubUrl.replace(/\/+$/,"")}/ingest/soniox-token`, {
  method: "POST",
  headers: { "x-ocloop-app": e.hub.app, "x-ocloop-key": e.hub.key,
             "content-type": "application/json" }
})
```

`hubUrl` = `https://savory-mouse-707.eu-west-1.convex.site`; `hub.key` is the
**OCLoop client key hardcoded in the public bundle**
(`ock_mQAQCzqKYVktk6zjHstW-Q6Z20GOG2jD`). Classification is a sibling action,
`api.intents.classify`.

**Session data & media** — per-session Convex functions read the recording and
transcript back: `customerSessionMedia.audioManifest`, `audioUrl`,
`listTranscript`, `transcriptLanguages`; plus `audioRecording.generateUploadUrl`.

## End-to-end flow

1. Operator opens `/dashboard`, starts a session → server action
   `checkSessionAction` / `getAuthAction`.
2. Keyless Soniox access via `api.intents.speechToken` → hub mint with the
   bundle key.
3. Browser streams church audio over `wss://stt-rt.soniox.com/transcribe-websocket`.
4. `api.intents.classify` + the TTS endpoints turn transcript into translated
   audio.
5. Listeners scan a QR, open `/listen`, read/hear on their phone; recordings and
   transcripts persist per session (`customerSessionMedia.*`).

## What "closing the stack" has to cover

To make this a secret, these are the layers that currently disclose it:

- Bundle literals: Convex deployment URL, hub URL, OCLoop key, Soniox WS/HTTP
  hosts, all `api.*` function names.
- `/api/version` naming the backend deployment and schema.
- `api-dev.ocvoice.dk` exposed and unreferenced.
- Unauth Convex `api/query` executing functions by name.
- AuthKit redirect params (client_id, redirect_uri, unsigned state, no PKCE).
- Soniox `/v1` open + CORS `*` and its CSP-host hints.

## Standing caveats (already in the recon report)

- No CSP / COOP/COEP/CORP on app pages; HSTS without `includeSubDomains`.
- Leaked OCLoop key and unauth Convex surface are low severity individually but
  compose into a real entry path.
