# CollabHub — Frontend SPA

> React + TypeScript single-page app: chat, collaborative canvas, presence.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Stack:** React + TypeScript (Vite) · React Native / PWA path for mobile
**Talks to:** Auth, Messaging, Canvas, Asset services (REST + Socket.IO), MinIO (direct uploads)

> The backend moved from .NET to Python; the SPA stays TypeScript. The only client-visible
> changes are the real-time library (Socket.IO instead of SignalR) and where shared types come
> from (the services' OpenAPI documents instead of C# contracts).

---

## 1. Purpose & Responsibilities

The single client application. Combines a Slack-like chat experience and a Figma-like
collaborative canvas in one app. Communicates over **REST** for standard CRUD and **Socket.IO**
for all real-time interactions; runs the **Yjs CRDT** locally for the canvas (the backend is a
relay — Canvas doc §1).

**Owns:** all UI, client-side CRDT state, optimistic updates, presence rendering, the OIDC
login flow (PKCE), and direct-to-MinIO uploads.
**Does NOT own:** merge conflict resolution beyond what Yjs provides; any persistence
(everything authoritative lives server-side).

---

## 2. Tech & Key Libraries

| Concern | Choice | Notes |
|---------|--------|-------|
| Framework | React 19 + TypeScript | |
| Build | Vite | Fast dev, PWA plugin for the mobile path. |
| Routing | React Router | |
| Server state / data fetching | TanStack Query | Caching, mutations, optimistic updates over REST. |
| Client/UI state | Zustand (or Redux Toolkit) | Lightweight global state (current user, presence). |
| Real-time | `socket.io-client` | Two connections: messaging + canvas (Conventions §6). |
| CRDT | `yjs` + `y-protocols` + a Socket.IO provider (custom, see §5.3) | Canvas document state. |
| Canvas rendering | `react-konva` / `pixi.js` / custom WebGL | Pick per perf needs (Open Decision). |
| Auth | `oidc-client-ts` | Authorization Code + PKCE against Auth service (depends on Auth D5 — Auth doc §9). |
| Forms / validation | React Hook Form + Zod | Zod schemas generated from (or checked against) each service's OpenAPI document, whose models come from `collabhub-contracts`. |
| Styling | (team choice) Tailwind / CSS Modules | |

---

## 3. App Structure

```
/src
  /app            # bootstrap, providers, router
  /lib
    /api          # typed REST clients per service (generated from OpenAPI)
    /realtime     # Socket.IO connection managers (messaging, canvas)
    /auth         # OIDC client, token storage, refresh, auth guard
    /yjs          # Yjs doc factory + Socket.IO sync provider
  /features
    /channels     # channel list, channel view, composer
    /threads
    /canvas       # document view, toolbar, layers, cursors
    /presence     # online users, live cursors, awareness
    /assets       # upload widget, image/file rendering
  /components      # shared UI
  /types           # shared DTO types (generated from the services' OpenAPI documents)
```

---

## 4. Auth Flow (OIDC + PKCE)

1. Unauthenticated → generate PKCE verifier/challenge + `state`, redirect to Auth service
   `/auth/login/{provider}` with `client_id`, `redirect_uri`, `code_challenge`,
   `code_challenge_method=S256`, `state` (Auth doc §5.1).
2. After provider callback, the SPA receives an auth code (and `state`, which it verifies) at
   its redirect URI.
3. SPA exchanges code + PKCE verifier + `redirect_uri` at `POST /auth/token`
   (form-encoded) → access + refresh tokens.
4. **Token storage:** access token in memory; refresh token in an HttpOnly cookie if the
   deployment supports same-site cookies (Auth then reads it from the cookie on
   `/auth/refresh`), else secure storage (Open Decision — avoid localStorage for refresh tokens).
5. A fetch interceptor attaches `Authorization: Bearer`; on 401 it calls `/auth/refresh`
   once (rotation; concurrent 401s share a single in-flight refresh) and retries, else routes
   to login.
6. Socket.IO connections pass the access token via the handshake `auth` option, using the
   callback form (`auth: (cb) => cb({ token: getAccessToken() })`) so a fresh token is sent on
   every reconnect (Conventions §6).

---

## 5. Real-Time Integration

### 5.1 Connection management
Two long-lived Socket.IO connections — `path: /realtime/messaging/socket.io` and
`path: /realtime/canvas/socket.io` — created lazily. Socket.IO reconnects automatically with
exponential backoff. Rooms are not preserved across reconnects, so on `connect` the client
re-joins the channels/documents the user was in and re-syncs. A single shared "connection
state" surfaces offline/reconnecting UI.

### 5.2 Messaging
- On entering a channel: emit `JoinChannel({ channelId })`; load history via REST
  `GET /channels/{id}/messages` (cursor paginated, newest-first) and merge.
- Send via `SendMessage` (`emitWithAck`); render **optimistically** with a temp `clientId`,
  reconcile on the ack's `Message` / the `MessageReceived` event (dedupe on `clientId`).
- Subscribe to `MessageReceived/Edited/Deleted`, `ReactionChanged`, `ReadReceiptUpdated`,
  `UserTyping` and update TanStack Query caches.
- Debounce `Typing`; throttle `MarkRead`.

### 5.3 Canvas (Yjs over Socket.IO)
- One `Y.Doc` per open document. A **custom Socket.IO provider** bridges Yjs ↔ the Canvas
  real-time endpoint:
  - On `JoinDocument`, perform the sync handshake (`SyncStep1`/`SyncStep2` in both
    directions, Canvas doc §3.2) using `y-protocols/sync` helpers, feeding the server's state
    into the local `Y.Doc` and sending back any local-only (offline) updates.
  - Local Yjs `update` events (not originating from the provider) → `SyncUpdate`.
  - Incoming `Update` → `Y.applyUpdate(doc, update, provider)`.
  - Yjs **awareness** (`y-protocols/awareness`: cursor, selection, user color) →
    `AwarenessUpdate`; incoming awareness renders remote cursors; `PeerLeft` clears them.
  - Binary payloads are sent as `Uint8Array` (Socket.IO binary attachments).
- Initial load may also use REST `GET /documents/{id}/snapshot` to seed before the real-time
  handshake on slow connections.
- The renderer subscribes to the `Y.Doc` and redraws on change; all editing mutates the
  `Y.Doc`, never local-only state.

---

## 6. Assets (direct upload)
1. `POST /assets/upload-url` → presigned PUT.
2. `PUT` the file bytes **directly to MinIO** with exactly the returned `headers`
   (show progress).
3. `POST /assets/{id}/confirm`.
4. Reference the returned `assetId` in a message (`attachments`) or canvas image node.
5. Render via `GET /assets/{id}/download-url` / `thumbnail-url` (short-lived URLs; refetch on
   expiry).

---

## 7. Cross-Cutting
- **Error handling:** parse RFC 7807 Problem Details (Conventions §4.2) into typed UI errors;
  show `errors` map on forms. Socket.IO acks carry the same shape on failure.
- **Offline / reconnect:** queue outgoing chat sends while disconnected; Yjs reconciles canvas
  edits on reconnect via the two-way sync handshake.
- **Observability:** browser OTel SDK → collector; propagate `traceparent` on REST calls so
  traces stitch across SPA → service → worker.
- **Accessibility & i18n:** plan from the start (Open Decision on i18n lib).

## 8. Non-Functional & Limits
- First meaningful paint and channel-switch should feel instant (optimistic + cached).
- Canvas target 60 fps with N live cursors; throttle awareness broadcasts (~30–60 ms).
- Respect server limits (message length, attachment count/size) client-side before sending.
- PWA/offline shell for the mobile path; service worker caches the app shell, not data.

## 9. Open Decisions
- **React Native vs. PWA** for mobile — separate codebase vs. shared (the architecture lists
  both). Affects how much of `/lib` is platform-agnostic.
- **Canvas renderer:** Konva (DOM/2D, simpler) vs. PixiJS/WebGL (perf) vs. custom. Driven by
  expected document complexity.
- **Refresh-token storage:** HttpOnly cookie vs. in-app secure storage.
- **Typed clients:** generate REST clients + types from each service's OpenAPI document (which
  FastAPI produces automatically) vs. hand-write. Recommend generated (e.g. `openapi-typescript`
  + `openapi-fetch`, or `orval` for TanStack Query hooks + Zod).
- State manager choice (Zustand vs. Redux Toolkit).
