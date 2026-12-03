# CollabHub — Open Decisions Register

> Consolidated list of every decision left open across the design docs, with the default
> currently baked into each doc and a recommendation where one exists. Use this as a living
> register — update **Status** as decisions are made and reflect them back into the source doc.

**Status legend:** 🔴 Open · 🟡 Leaning (default in docs) · 🟢 Decided
**Scope:** *Cross-cutting* = affects more than one component; resolve these first.

---

## Decided

| ID | Decision | Outcome | Scope |
|----|----------|---------|-------|
| D0 | Backend language/runtime | 🟢 **Python** (3.14, FastAPI, Pydantic v2, SQLAlchemy 2.0 async, Alembic, uv workspace) replaces .NET 10 / ASP.NET Core. All service docs updated. See [ADR](docs/adr/261203-use-python-for-backend-services.md). | Cross-cutting |

---

## Resolve First (cross-cutting)

These span service boundaries; deciding them keeps the individual docs consistent with each
other. Details in the tables below (IDs in brackets).

- **Auth revocation model** [D1] — whether every service checks the Redis denylist per request.
  Touches Conventions + all services.
- **Multi-workspace tenancy** [D2] — single vs. multiple active workspaces; shapes the `wsp`
  JWT claim. Touches Conventions + Auth + every service's authorization.
- **Real-time library** [D25] — Socket.IO vs. raw WebSockets; replaces SignalR after the move
  to Python. Touches Conventions, Messaging, Canvas, Frontend.
- **Canvas state storage** [D9] — JSONB (per original architecture) vs. bytea + durability
  strategy. Touches Canvas + Worker (canvas search).
- **Worker result write-back** [D14] — how the Worker reports results into a service's DB
  without sharing schemas. Touches Asset + Worker (+ Canvas, Messaging for retention).
- **Canvas search in Elasticsearch** [D12] — requires Canvas to emit a text projection the
  Worker indexes. Touches Canvas + Worker.
- **Job enqueue reliability** [D26] — enqueue-after-commit vs. transactional outbox. Touches
  every job producer.

---

## Platform / Auth

| ID | Decision | Default in docs | Recommendation | Scope |
|----|----------|-----------------|----------------|-------|
| D1 | Do all services consult the Redis denylist on every request, or rely only on short token lifetime? | 🟡 Check-with-fail-open (Conv §5.2) | Confirm; fail-open is a security trade-off worth an explicit sign-off | Cross-cutting |
| D2 | Single active workspace per token, or multiple with a switch flow? | 🟡 Single (`wsp` claim) | Decide early — drives token shape and every authz check | Cross-cutting (Conv, Auth) |
| D3 | Primary-key type | 🟡 UUID v7 (stdlib `uuid.uuid7()`) | Keep unless there's a reason for bigint/ULID | Cross-cutting |
| D4 | Schema-per-service vs database-per-service in production | 🟡 Logically separate DBs | On-prem may co-locate; doesn't change app code | Cross-cutting |
| D5 | Auth acts as full OIDC OP for first-party clients, or only federates to an upstream IdP? | 🔴 Open | Standards-compliant authorize/token endpoints let the SPA use `oidc-client-ts` unchanged | Auth (+ Frontend) |
| D6 | SAML federation in v1 or deferred? | 🔴 Open | Defer unless an enterprise customer needs it day one | Auth |
| D7 | Refresh tokens stored hashed in Postgres vs. in Redis (R1) | 🟡 Postgres (hashed) | Postgres for durability | Auth |
| D25 | Real-time library | 🟡 Socket.IO (`python-socketio` + `AsyncRedisManager`; `socket.io-client`) | Keep — closest equivalent to SignalR (rooms, acks, binary, Redis backplane); needs sticky sessions for the polling fallback | Cross-cutting (Conv, Messaging, Canvas, Frontend) |
| D26 | Job enqueue reliability: enqueue-after-commit vs. transactional outbox | 🟡 Enqueue-after-commit (Conv §7.1) | Outbox for jobs whose loss is user-visible (index, notify); accept loss + reconciliation for thumbnails | Cross-cutting |

## Messaging

| ID | Decision | Default in docs | Recommendation | Scope |
|----|----------|-----------------|----------------|-------|
| D8a | Threading depth | 🟡 Single-level | Confirm against UX needs | Messaging |
| D8b | DM modelling | 🟡 `kind='dm'` channels | — | Messaging |
| D8c | `/search/messages` lives in Messaging vs. a dedicated search gateway | 🟡 Thin proxy in Messaging | Revisit if search grows | Messaging |
| D8d | Edit/delete windows and tombstone retention | 🔴 Open | Align with Worker retention (D16) | Messaging + Worker |

## Canvas

| ID | Decision | Default in docs | Recommendation | Scope |
|----|----------|-----------------|----------------|-------|
| D9 | Yjs state column type | 🟡 `bytea` (+ optional derived JSONB) — note: original architecture said JSONB | Confirm bytea; Yjs is binary | Cross-cutting (Canvas, Worker) |
| D10 | Storage strategy: snapshot-only vs. snapshot + append log | 🟡 Append log (strategy b) | Recommend snapshot + append log (durability between snapshots) | Canvas |
| D11 | Server-side Yjs (pycrdt) vs. trust a debounced client full-state push | 🟡 pycrdt | Keep pycrdt — required for the state-vector sync handshake and crash-correct snapshots | Canvas |
| D12 | Index canvas content in Elasticsearch? | 🔴 Open | Needs a Canvas → text projection (pycrdt) and `document.index` jobs | Cross-cutting (Canvas, Worker) |

## Asset

| ID | Decision | Default in docs | Recommendation | Scope |
|----|----------|-----------------|----------------|-------|
| D13 | Avatars/exports in shared bucket vs. dedicated buckets | 🔴 Open | — | Asset |
| D14 | How Worker reports results back (variants, exports, retention) | 🟡 Internal endpoints under `/internal/v1` with service tokens | Internal endpoints (no shared DB) | Cross-cutting (Asset, Worker, Canvas, Messaging) |
| D15 | Virus/malware scan before marking `ready` | 🔴 Open | Add a scan hook if uploads are user-shared | Asset |
| D15b | Azure phase: native Blob implementation vs. S3-compatible proxy (Blob has no native S3 API) | 🔴 Open | Native `azure-storage-blob` implementation behind `ObjectStore` | Asset |
| D27 | Asset read authorization: workspace-wide vs. inherited from the referencing channel/document | 🟡 Workspace-wide | Confirm; private-channel attachments are visible workspace-wide under the default | Cross-cutting (Asset, Messaging, Canvas) |

## Worker

| ID | Decision | Default in docs | Recommendation | Scope |
|----|----------|-----------------|----------------|-------|
| D16 | Retention policy values (message days, pending-asset hours, etc.) | 🔴 Open | Set concrete numbers; coordinate with D8d | Worker (+ Messaging, Asset, Canvas) |
| D17 | Specialised worker pools vs. one deployment for all streams | 🟡 Single, split suggested | Split CPU-heavy (thumbnail/export) from IO-heavy (index/notify) | Worker |
| D18 | Notification channels in v1 | 🔴 Open | In-app first; push/email later | Worker |
| D19 | Canvas export rendering engine (pycrdt + skia-python/CairoSVG vs. headless browser via Playwright) | 🔴 Open | Non-trivial; consider deferring | Worker |

## Frontend SPA

| ID | Decision | Default in docs | Recommendation | Scope |
|----|----------|-----------------|----------------|-------|
| D20 | React Native vs. PWA for mobile | 🔴 Open | Drives how much of `/lib` is platform-agnostic | Frontend |
| D21 | Canvas renderer: Konva vs. PixiJS/WebGL vs. custom | 🔴 Open | Driven by expected document complexity | Frontend |
| D22 | Refresh-token storage: HttpOnly cookie vs. in-app secure storage | 🔴 Open | HttpOnly cookie if same-site allows; avoid localStorage | Frontend (+ Auth) |
| D23 | Typed REST clients: generated from OpenAPI vs. hand-written | 🟡 Generated suggested | Generate from each service's FastAPI OpenAPI document | Frontend |
| D24 | Client state manager: Zustand vs. Redux Toolkit | 🔴 Open | — | Frontend |

---

## Notes
- "Default in docs" means the source doc already assumes this and built around it; changing it
  means editing that doc.
- Items marked 🟡 are safe to proceed on for early scaffolding; the 🔴 items mostly affect
  later-stage work (mobile path, exports, search breadth) and can be deferred without blocking
  a first build of the core services.
- IDs are stable; new decisions take the next free number (D25+ were added with the move to
  Python and the accompanying correctness review).
