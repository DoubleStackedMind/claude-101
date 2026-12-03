# CollabHub — Worker Service

> Headless background processor: indexing, thumbnails, notifications, exports, retention.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Runtime:** Python 3.14 asyncio worker (headless, no HTTP except health)
**Owns:** all async job processing + the Elasticsearch index lifecycle
**Depends on:** Redis Streams (R3), Redis Real-time (R2, write-only), Elasticsearch, MinIO,
owning services' internal APIs (no direct database access — see §5.2)

---

## 1. Purpose & Responsibilities

A headless Python worker that consumes jobs from **Redis Streams (R3)** and does the heavy,
non-interactive work. Scales horizontally via **KEDA** based on stream backlog.

**Owns:**
- Consuming all `jobs:*` streams (Conventions §7).
- The **Elasticsearch index lifecycle**: mappings, aliases, reindexing, and writes. ES is
  written only by the Worker; services read from ES directly (or via a search gateway).
- Image thumbnailing/optimisation (Pillow).
- Notification dispatch.
- Export generation (canvas → PNG/SVG/PDF).
- Triggering data retention / cleanup sweeps.

**Does NOT:** serve user requests, or read/write any service's primary database. Jobs carry
the data the handler needs; anything else is fetched from, and results written back through,
the owning service's internal API (§5.2).

---

## 2. Runtime & Dependencies
- A plain `asyncio` application (`python -m collabhub_worker`), one consumer task per stream
  in a `TaskGroup`, with a small FastAPI/Uvicorn app on the side for health only. No Celery/RQ:
  Redis Streams consumer groups are the queue (Conventions §7).
- `redis.asyncio` (R3 consumer groups, `XREADGROUP` / `XAUTOCLAIM` / `XPENDING`).
- `python-socketio` `AsyncRedisManager(write_only=True)` on R2 to push in-app notifications to
  connected clients without hosting a Socket.IO server.
- `elasticsearch` (async client, `helpers.async_bulk`) for ES.
- **Pillow** for image work, run in a `ProcessPoolExecutor` (CPU-bound; keeps the event loop
  responsive and sidesteps the GIL).
- `ObjectStore` (from `collabhub-shared`) for MinIO.
- `httpx.AsyncClient` for internal service calls, with a cached service token (Conventions §5.4).
- Exposes only `/health/live` and `/health/ready` (Conventions §10); no business HTTP.

---

## 3. Interface — Jobs Consumed

All jobs use the Conventions §7 envelope. One consumer group `worker` per stream; handlers keyed
by `type`.

| Stream | `type` | Payload | Handler action |
|--------|--------|---------|----------------|
| `jobs:index` | `message.upsert` | `{ messageId, channelId, workspaceId, authorId, body, createdAt, version }` | Index into `messages` with `version_type=external`. |
| `jobs:index` | `message.delete` | `{ messageId, version }` | Delete from `messages` (external version guards against reordering). |
| `jobs:index` | `document.index` | `{ documentId, workspaceId, name, textProjection, updatedAt }` | Index canvas text projection (if canvas search enabled). |
| `jobs:index` | `asset.index` / `asset.delete` | `{ assetId, workspaceId, fileName, contentType, ownerId, createdAt }` / `{ assetId }` | Index / remove file metadata for file search. |
| `jobs:thumbnail` | `thumbnail.generate` | `{ assetId, objectKey, variants[] }` | Fetch from MinIO, generate variants (Pillow), store back, report to Asset `POST /internal/v1/assets/{id}/variants`. |
| `jobs:notify` | `notify.dispatch` | `{ userId, kind, data }` | Deliver notification (in-app: emit `NotificationReceived` to room `user:{userId}` on the `rt:messaging` channel via R2; push/email if enabled). |
| `jobs:export` | `canvas.export` | `{ documentId, format, requestedBy }` | Fetch state from Canvas internal API, render to PNG/SVG/PDF, store in MinIO, register as an `export` asset, notify requester. |
| `jobs:retention` | `retention.sweep` | `{ scope }` | Call the owning service's `POST /internal/v1/retention/sweep` (e.g. `scope: "assets"` → Asset). |

**Producers:** Messaging (`message.*`, mention `notify.dispatch`), Asset (`asset.*`,
`thumbnail.generate`), Canvas (`canvas.export`, `document.index`), and a Kubernetes `CronJob`
that enqueues `retention.sweep` per scope on a schedule.

The Worker emits no events of its own except results delivered back through owning services
or notifications.

---

## 4. Elasticsearch Index Design

Worker owns mappings + aliases. Read-side queries (from Messaging/SPA) hit the aliases.

| Alias | Doc shape (key fields) | Source |
|-------|------------------------|--------|
| `messages` | `messageId, channelId, workspaceId, authorId, body, createdAt` | `jobs:index` |
| `files` | `assetId, workspaceId, fileName, contentType, ownerId, createdAt` | `jobs:index` |
| `canvas` | `documentId, workspaceId, name, textProjection, updatedAt` | `jobs:index` (if enabled) |

- Use index-per-alias with date or version suffix to allow zero-downtime reindex
  (`messages-v1` ← alias `messages`).
- Analyzer: standard + edge-ngram field for autocomplete on names/file names.
- Every query MUST filter on `workspaceId` (and, for messages, on channels the caller can read).
- Reindex is a maintenance job (manual trigger or a `jobs:index` `reindex` type). Because the
  Worker has no DB access, a full reindex asks the owning service to re-enqueue its documents.

---

## 5. Internal Design

### 5.1 Consumer loop (per stream)
1. `XREADGROUP GROUP worker {consumer} COUNT n BLOCK m STREAMS jobs:x >`.
2. For each entry: parse the envelope (Pydantic), restore the trace context from `traceparent`,
   dispatch by `type`, run the handler **idempotently** (keyed on `jobId`/natural key).
3. On success `XACK`. On handler exception, do **not** ack; the entry stays pending.
4. Periodically `XAUTOCLAIM` pending entries idle longer than the visibility timeout (crashed
   or failed consumers) and retry them. Before retrying, read the entry's delivery count via
   `XPENDING`; once it reaches `maxAttempts` (5), `XADD` the entry to `jobs:x:dead` and `XACK`
   the original.

### 5.2 Write-back rule
Worker must not read or write another service's tables. Results that must update a service's
DB (e.g. asset variants, export registration, retention purges) go through that service's
internal endpoint under `/internal/v1` (Conventions §4), authenticated with a service token.
ES, MinIO and the R2 backplane are shared infrastructure the Worker is authorized to write.
(See Asset Open Decisions.)

### 5.3 Scaling (KEDA)
`ScaledObject` with the Redis Streams scaler using **`lagCount`** (entries not yet delivered
to the `worker` group; requires Redis ≥ 7) as the trigger. Do **not** scale on
`pendingEntriesCount` alone: it counts delivered-but-unacked entries, which is zero when there
are no consumers, so the deployment would never scale up from zero. Scale to zero when idle
(except a floor for latency-sensitive `jobs:notify`).

---

## 6. Configuration
Common vars (Conventions §8). Plus:

| Var | Notes |
|-----|-------|
| `ELASTICSEARCH_URL` | ES endpoint. |
| `WORKER_STREAMS` | Which streams this deployment consumes (allows specialised worker pools). |
| `WORKER_MAX_ATTEMPTS` | Default 5. |
| `WORKER_VISIBILITY_TIMEOUT_SECONDS` | Reclaim threshold. |
| `WORKER_BATCH_SIZE` | `COUNT` per read. |
| `WORKER_PROCESS_POOL_SIZE` | CPU-bound pool size (default = CPU limit). |
| `WORKER_CLIENT_ID` / `WORKER_CLIENT_SECRET` | Client-credentials for service tokens. |
| `SERVICE_URL_ASSET` / `SERVICE_URL_CANVAS` / … | Internal base URLs of owning services. |
| `NOTIFY_*` | Provider config for push/email. |

Retention policy values live with the owning services (e.g. `ASSET_PENDING_TTL_HOURS`); the
Worker only schedules and triggers sweeps.

## 7. Cross-Cutting
No inbound auth (no business HTTP); uses a **service token** for outbound internal calls.
Trace continuity: read `traceparent` from the job envelope and continue the trace
(Conventions §9). Metrics: `jobs_processed_total{type,result}`, `jobs_dead_total{stream}`,
handler duration histograms, ES bulk latency.

## 8. Non-Functional & Limits
- Every handler idempotent and safe to retry.
- No user-facing latency contract except `jobs:notify` (target < 5 s p95).
- Back-pressure handled by stream depth + KEDA, never by dropping jobs.
- Poison messages land in `*:dead` for inspection, never block the stream.

## 9. Open Decisions
- **Specialised worker pools** (separate deployments per stream for independent scaling) vs.
  one deployment consuming all streams. Recommend splitting CPU-heavy (thumbnail/export) from
  IO-heavy (index/notify).
- Notification channels in scope for v1 (in-app only vs. push + email).
- Whether canvas search (`canvas` index) ships in v1 — depends on Canvas producing a text
  projection.
- Result write-back mechanism (internal endpoint vs. event) — align with Asset doc.
- Export rendering engine for canvas (pycrdt to read the doc + `skia-python`/CairoSVG, or a
  headless browser via Playwright reusing the SPA renderer) — non-trivial; may defer.
