# CollabHub — Canvas Service

> Collaborative design documents: Yjs CRDT relay, presence, and snapshot persistence.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Runtime:** Python 3.14 / FastAPI + python-socketio
**Owns:** documents, document membership/permissions, snapshot persistence
**Depends on:** PostgreSQL (own DB), Redis Real-time (R2), Redis Cache (R1), Redis Streams (R3)

---

## 1. Purpose & Responsibilities

The Figma-like half of CollabHub. Hosts real-time, conflict-free collaborative editing of
design documents.

**Critical design point:** the **CRDT merge semantics live in Yjs**. This service is a
**relay + persistence layer**, not an editor: it moves Yjs binary updates between clients and
periodically snapshots document state to Postgres. It never interprets the document's
internal structure (layers, components). It does, however, hold a server-side Yjs document
per active doc (via **pycrdt**, the Python binding to the Rust `y-crdt`/Yrs implementation) so
it can answer the sync handshake with real state vectors and diffs and compact snapshots —
see §2.

**Owns:** document metadata, membership/permissions, persisted Yjs state (snapshots),
awareness/presence routing.
**Produces:** export jobs to `jobs:export`; (if canvas search is enabled) `document.index` jobs
to `jobs:index`.
**Does NOT own:** the document's semantic structure (opaque to the backend), thumbnails/exports
rendering (Worker), font/image blobs (Asset).

---

## 2. Runtime & Dependencies
- FastAPI REST (metadata + lifecycle) + a Socket.IO server mounted at
  `/realtime/canvas/socket.io` on the R2 backplane.
- SQLAlchemy 2.0 (async) + asyncpg; Yjs state stored as `bytea` (see §4).
- `redis.asyncio`: R1 (active-doc cache), R3 (export/index jobs); R2 via `AsyncRedisManager`.
- **pycrdt** for server-side Yjs: applying updates, computing state vectors and diffs
  (`SyncStep2`), and producing compacted snapshots. The sync handshake as specified in §3.2
  *requires* this — without it the server can only replay the full stored state and cannot
  compute a state vector. pycrdt calls are CPU-bound; large merges run via `asyncio.to_thread`.

---

## 3. Public Interface

### 3.1 REST (`/api/v1`)

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/documents` | member | List documents the user can access. |
| POST | `/documents` | member | Create document (empty Yjs doc). |
| GET | `/documents/{id}` | doc viewer | Metadata (name, owner, updatedAt, members). |
| PATCH | `/documents/{id}` | doc editor | Rename / move / change visibility. |
| DELETE | `/documents/{id}` | doc owner | Soft-delete. |
| GET | `/documents/{id}/snapshot` | doc viewer | Latest persisted Yjs state (`application/octet-stream`) for initial load over REST. |
| GET | `/documents/{id}/members` | doc viewer | Membership + roles. |
| POST | `/documents/{id}/members` | doc owner/editor | Share with a user/role. |
| DELETE | `/documents/{id}/members/{userId}` | doc owner | Unshare. |
| POST | `/documents/{id}/export` | doc viewer | Enqueue export job (PNG/SVG/PDF) → `202` with job id. |

Internal (`/internal/v1`, service token — Conventions §5.4):

| Method | Path | Scope | Purpose |
|--------|------|-------|---------|
| GET | `/documents/{id}/snapshot` | `canvas:read` | Current Yjs state for the Worker's export renderer. |
| POST | `/retention/sweep` | `canvas:retention` | Hard-delete documents soft-deleted past policy. |

### 3.2 Real-time (Socket.IO) — path `/realtime/canvas/socket.io`

The sync protocol mirrors the standard Yjs sync protocol (step 1 / step 2 / update) carried
over Socket.IO events. All Yjs payloads are `bytes` sent as Socket.IO binary attachments.

**Client → Server events**

| Event | Payload | Effect |
|-------|---------|--------|
| `JoinDocument` | `{ documentId }` | Authorize, enter rooms `doc:{id}` + `presence:{id}`. Server emits `SyncStep1` (its state vector). |
| `SyncStep1` | `{ documentId, stateVector: bytes }` | Client's state vector; server replies `SyncStep2` with the updates the client is missing. |
| `SyncStep2` | `{ documentId, update: bytes }` | Client's reply to the server's `SyncStep1`: the updates the server is missing (e.g. offline edits). Applied and relayed like `SyncUpdate`. |
| `SyncUpdate` | `{ documentId, update: bytes }` | Apply to the server doc, broadcast to others in `doc:{id}`, append to the update log. Viewers are rejected. |
| `AwarenessUpdate` | `{ documentId, awareness: bytes }` | Cursor/selection/presence; fan out to `presence:{id}`; **not persisted**. |
| `LeaveDocument` | `{ documentId }` | Leave rooms; emit awareness removal. |

**Server → Client events**

| Event | Payload | Notes |
|-------|---------|-------|
| `SyncStep1` | `bytes` (state vector) | Sent on join so the client can compute what the server is missing. |
| `SyncStep2` | `bytes` (update) | The updates the client is missing, computed from its state vector. |
| `Update` | `bytes` | A peer's `SyncUpdate`/`SyncStep2`, relayed. |
| `AwarenessUpdate` | `bytes` | A peer's awareness, relayed. |
| `PeerLeft` | `{ userId }` | For clearing remote cursors. Also emitted on disconnect. |

**Join sequence:** client `JoinDocument` → server `SyncStep1` → client sends `SyncStep1`
(its state vector) and `SyncStep2` (diff against the server's vector) → server replies
`SyncStep2` → steady state where `SyncUpdate`/`Update` flow both ways. Updates are relayed via
the R2 backplane so any pod can serve any client.

---

## 4. Data Model (PostgreSQL)

```sql
CREATE TABLE documents (
    id            uuid PRIMARY KEY,
    workspace_id  uuid NOT NULL,
    name          text NOT NULL,
    owner_id      uuid NOT NULL,
    visibility    text NOT NULL DEFAULT 'private',  -- private | workspace | link
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now(),
    deleted_at    timestamptz NULL,
    version       integer NOT NULL DEFAULT 0
);

CREATE TABLE document_members (
    document_id   uuid NOT NULL REFERENCES documents(id),
    user_id       uuid NOT NULL,
    role          text NOT NULL DEFAULT 'editor',   -- owner | editor | viewer
    PRIMARY KEY (document_id, user_id)
);

-- Persisted Yjs state. Two viable storage strategies (pick one — see Open Decisions):
--  (a) latest compacted snapshot only
--  (b) snapshot + an append log of updates since the snapshot
CREATE TABLE document_state (
    document_id   uuid PRIMARY KEY REFERENCES documents(id),
    yjs_state     bytea NOT NULL,            -- compacted Yjs document (binary)
    state_vector  bytea NOT NULL,            -- for fast SyncStep1
    snapshot_at   timestamptz NOT NULL DEFAULT now(),
    update_seq    bigint NOT NULL DEFAULT 0, -- highest document_updates.seq folded into this snapshot
    version       integer NOT NULL DEFAULT 0 -- optimistic concurrency between pods (§5.1)
);

-- Optional append log (strategy b): durable between snapshots, replayed on recovery.
-- seq comes from one global identity so concurrent pods never collide.
CREATE TABLE document_updates (
    seq           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    document_id   uuid NOT NULL REFERENCES documents(id),
    update        bytea NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ix_document_updates_doc_seq ON document_updates (document_id, seq);
```

> The architecture mentions storing canvas docs as **JSONB**. Yjs state is binary, so `bytea`
> is the natural fit; a JSONB column can hold a *derived, human-readable* representation for
> search indexing if needed. Confirm in Open Decisions.

### 4.1 Redis usage
- **R2:** Socket.IO backplane for relaying `Update`/`AwarenessUpdate`; awareness is ephemeral
  and lives only in R2/in-memory, never Postgres.
- **R1:** cache of the active document's latest state vector + recent updates to serve fast
  `SyncStep1`/`SyncStep2` without a Postgres round-trip while a doc is "hot"; also a per-doc
  set of connected users (with TTL heartbeat) so "last editor leaves" can be determined across
  pods.
- **R3:** `jobs:export` (`canvas.export`), and `jobs:index` (`document.index`) if canvas search
  is enabled.

---

## 5. Internal Design — Edit & Snapshot
Mirrors the architecture's sequence diagram:
1. Client A emits `SyncUpdate({ documentId, update })`.
2. Server checks editor permission, then (strategy b) inserts the update into
   `document_updates` and applies it to its in-memory pycrdt doc.
3. Server emits `Update` to room `doc:{id}` (excluding the sender) via R2; other clients apply it.
4. **Snapshot trigger** — whichever comes first: every N seconds (default 10) of activity, or
   every M updates (default 200), or when the last editor leaves (from the R1 connected-users
   set). The server folds updates into `document_state.yjs_state`, refreshes `state_vector`,
   sets `update_seq` to the highest folded `seq`, and deletes folded `document_updates` rows.
5. On cold start / first joiner on a pod, load `yjs_state` and replay `document_updates` with
   `seq > update_seq` (strategy b) to seed the pod's in-memory doc.

### 5.1 Multi-pod consistency
Clients of the same document may be connected to different pods, so each pod's in-memory doc
only sees its own clients' updates directly. Every pod therefore also applies updates it
receives from the backplane for documents it has open, so each pod's copy converges (Yjs
updates are commutative and idempotent). Snapshot writes are guarded by
`document_state.version` (`UPDATE … WHERE version = :expected`); a pod that loses the race
reloads and retries. Because merges are commutative, any pod's snapshot is valid — the guard
only prevents a stale pod from overwriting a newer `update_seq`.

---

## 6. Configuration
Common vars (Conventions §8). Plus `CANVAS_SNAPSHOT_INTERVAL_SECONDS` (10),
`CANVAS_SNAPSHOT_EVERY_UPDATES` (200), `CANVAS_MAX_DOC_BYTES` (e.g. 25 MB),
`CANVAS_AWARENESS_TIMEOUT_SECONDS` (30).

## 7. Cross-Cutting
Auth on the real-time connection per Conventions §6 (handshake `auth` payload). Errors, health,
observability per Conventions. Metrics: `canvas_updates_relayed_total`,
`canvas_snapshots_total`, `canvas_active_docs` gauge, `canvas_awareness_msgs_total`.

## 8. Non-Functional & Limits
- Update relay p99 < 500 ms.
- Max document size cap (`CANVAS_MAX_DOC_BYTES`) enforced on snapshot.
- Awareness is best-effort and lossy by design; updates are not.
- Durability: in strategy (b) the update is inserted into `document_updates` before it is
  relayed (a single-row insert, well inside the latency budget), so an acknowledged edit
  survives a pod crash. Snapshotting is async. In strategy (a), edits since the last snapshot
  are lost if every pod holding the doc crashes.

## 9. Open Decisions
- **Storage strategy:** (a) snapshot-only with periodic client-driven full state, vs.
  (b) snapshot + append log replayed on recovery (stronger durability). Recommend (b).
- **Server-side Yjs:** this doc assumes pycrdt (required for the state-vector handshake in
  §3.2). The alternative — trust a debounced full-state push from a designated client and have
  the server replay full state on join — removes the dependency but weakens crash-correctness
  and makes joins heavier.
- **JSONB vs bytea** for `yjs_state` (architecture says JSONB; binary suggests bytea + optional
  derived JSONB for search).
- Whether canvas content is indexed in Elasticsearch (the architecture lists "canvas content"
  under search) — requires this service to produce a text projection (with pycrdt) and enqueue
  `document.index` jobs for the Worker.
