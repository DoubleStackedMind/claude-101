# CollabHub — Messaging Service

> Channels, threads, messages, reactions, read receipts, and real-time delivery.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Runtime:** Python 3.14 / FastAPI + python-socketio
**Owns:** channels, membership, messages, threads, reactions, read receipts
**Depends on:** PostgreSQL (own DB), Redis Real-time (R2), Redis Cache (R1), Redis Streams (R3)

---

## 1. Purpose & Responsibilities

The chat half of CollabHub. Provides Slack-like channels and threaded messaging with
sub-second real-time delivery.

**Owns:** channels and their membership/permissions, messages, threads, reactions,
read receipts, typing indicators.
**Produces:** index jobs to `jobs:index` (R3) for Elasticsearch, and mention notifications to
`jobs:notify` (R3); both consumed by the Worker.
**Does NOT own:** search indexing (Worker owns the ES index; the read path goes to
Elasticsearch directly or via a thin search endpoint — see §3), file attachments (Asset Service
owns blobs; messages reference asset IDs).

---

## 2. Runtime & Dependencies
- FastAPI REST + a Socket.IO server (`messaging` real-time endpoint, mounted at
  `/realtime/messaging/socket.io`) with the R2 backplane (Conventions §6).
- SQLAlchemy 2.0 (async) + asyncpg; Alembic migrations.
- `redis.asyncio` for R1 (hot data) and R3 (index/notify jobs); R2 via `AsyncRedisManager`.
- `elasticsearch` (async client) only if the `/search/messages` proxy is kept (§9).

---

## 3. Public Interface

### 3.1 REST (`/api/v1`)

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/channels` | member | List channels visible to the user (cursor paginated). |
| POST | `/channels` | member | Create channel. |
| GET | `/channels/{id}` | channel member | Channel detail. |
| PATCH | `/channels/{id}` | channel admin | Rename / change topic / archive or unarchive (`archived`). |
| DELETE | `/channels/{id}` | channel admin | Soft-delete (`deleted_at`). |
| GET | `/channels/{id}/members` | channel member | List members. |
| POST | `/channels/{id}/members` | channel admin | Add member(s). |
| DELETE | `/channels/{id}/members/{userId}` | channel admin | Remove member. |
| GET | `/channels/{id}/messages` | channel member | Top-level history, cursor paginated, newest-first. |
| POST | `/channels/{id}/messages` | channel member | Send message (REST fallback; prefer real-time). |
| GET | `/messages/{id}` | channel member | Single message (+ thread root). |
| PATCH | `/messages/{id}` | author | Edit message. |
| DELETE | `/messages/{id}` | author or channel admin | Delete message (tombstone). |
| GET | `/messages/{id}/thread` | channel member | Replies in a thread (cursor paginated). |
| POST | `/messages/{id}/reactions` | channel member | Add reaction `{ "emoji": ":+1:" }`. |
| DELETE | `/messages/{id}/reactions/{emoji}` | channel member | Remove own reaction. |
| POST | `/channels/{id}/read` | channel member | Mark read up to `{ "messageId": "..." }`. |
| GET | `/search/messages?q=` | member | Thin proxy to Elasticsearch (optional), filtered to channels the caller can read. |

Internal (`/internal/v1`, service token — Conventions §5.4):

| Method | Path | Scope | Purpose |
|--------|------|-------|---------|
| POST | `/retention/sweep` | `messaging:retention` | Hard-delete tombstoned messages / deleted channels past policy (enqueues `message.delete` for ES). |
| POST | `/reindex` | `messaging:reindex` | Re-enqueue `message.upsert` for all live messages (ES reindex). |

`Message` DTO (Pydantic model in `collabhub-contracts`):
```json
{
  "id": "uuid", "channelId": "uuid", "authorId": "uuid",
  "threadRootId": "uuid|null", "body": "markdown text",
  "attachments": ["assetId", "..."],
  "reactions": [{ "emoji": ":+1:", "count": 3, "mine": true }],
  "createdAt": "...", "editedAt": "...|null", "deletedAt": "...|null"
}
```
Deleted messages are returned as tombstones (`body` empty, `deletedAt` set) so threads and
history keep their shape.

### 3.2 Real-time (Socket.IO) — path `/realtime/messaging/socket.io`

**Client → Server events**

| Event | Payload | Effect |
|-------|---------|--------|
| `JoinChannel` | `{ channelId }` | Authorize + enter room `channel:{id}`. |
| `LeaveChannel` | `{ channelId }` | Leave room. |
| `SendMessage` | `{ channelId, body, threadRootId?, attachmentIds?, clientId? }` | Persist + broadcast. Ack returns the created `Message`. |
| `EditMessage` | `{ messageId, body }` | Author-only edit + broadcast. |
| `DeleteMessage` | `{ messageId }` | Author/admin delete + broadcast. |
| `AddReaction` / `RemoveReaction` | `{ messageId, emoji }` | Broadcast reaction change. |
| `MarkRead` | `{ channelId, messageId }` | Update read receipt; broadcast to user's other sessions (room `user:{userId}`). |
| `Typing` | `{ channelId }` | Ephemeral; fan out `UserTyping` (not persisted). |

Every connection also enters a private room `user:{userId}` on connect, used for per-user
fan-out (read receipts, notifications). Errors are returned in the ack as a Problem Details
object (Conventions §4.2).

**Server → Client events**

| Event | Payload |
|-------|---------|
| `MessageReceived` | `Message` |
| `MessageEdited` | `Message` |
| `MessageDeleted` | `{ messageId, channelId }` |
| `ReactionChanged` | `{ messageId, emoji, count, userId, added }` |
| `ReadReceiptUpdated` | `{ channelId, userId, messageId }` |
| `UserTyping` | `{ channelId, userId }` |
| `NotificationReceived` | `{ kind, data }` — emitted by the Worker to room `user:{userId}` (Worker doc §3) |

Rooms and naming follow Conventions §6. Presence (online/away) is published to R2 and
mirrored to the Canvas service's presence as needed (shared R2).

---

## 4. Data Model (PostgreSQL)

```sql
CREATE TABLE channels (
    id           uuid PRIMARY KEY,
    workspace_id uuid NOT NULL,
    name         text NOT NULL,
    topic        text NULL,
    kind         text NOT NULL DEFAULT 'public',  -- public | private | dm
    created_by   uuid NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now(),
    updated_at   timestamptz NOT NULL DEFAULT now(),
    archived_at  timestamptz NULL,                -- read-only, reversible
    deleted_at   timestamptz NULL,                -- soft delete (Conventions §3)
    version      integer NOT NULL DEFAULT 0
);
-- Partial uniqueness must be a unique index (table constraints cannot have WHERE).
CREATE UNIQUE INDEX ux_channels_public_name
    ON channels (workspace_id, name) WHERE kind = 'public' AND deleted_at IS NULL;

CREATE TABLE channel_members (
    channel_id   uuid NOT NULL REFERENCES channels(id),
    user_id      uuid NOT NULL,
    role         text NOT NULL DEFAULT 'member',  -- admin | member
    last_read_id uuid NULL,                        -- read receipt pointer
    joined_at    timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (channel_id, user_id)
);

CREATE TABLE messages (
    id             uuid PRIMARY KEY,                -- UUID v7 → time-ordered
    channel_id     uuid NOT NULL REFERENCES channels(id),
    author_id      uuid NOT NULL,
    thread_root_id uuid NULL REFERENCES messages(id), -- NULL = top-level
    body           text NOT NULL,
    attachments    uuid[] NOT NULL DEFAULT '{}',     -- Asset service IDs
    created_at     timestamptz NOT NULL DEFAULT now(),
    edited_at      timestamptz NULL,
    deleted_at     timestamptz NULL,
    version        integer NOT NULL DEFAULT 0        -- optimistic concurrency + ES external version
);
-- Channel history = top-level messages only (tombstones included).
CREATE INDEX ix_messages_channel_time ON messages (channel_id, id DESC) WHERE thread_root_id IS NULL;
CREATE INDEX ix_messages_thread ON messages (thread_root_id, id) WHERE thread_root_id IS NOT NULL;

CREATE TABLE reactions (
    message_id   uuid NOT NULL REFERENCES messages(id),
    user_id      uuid NOT NULL,
    emoji        text NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (message_id, user_id, emoji)
);
```

Threading is single-level: a reply sets `thread_root_id` to the top-level message; replies to
replies still point at the root. Read state is a per-member pointer (`last_read_id`); unread
counts are derived (top-level messages with `id > last_read_id`, which works because UUID v7
sorts by creation time).

### 4.1 Redis usage
- **R1:** cache channel membership sets and recent-message windows for fast real-time
  authorization.
- **R2:** Socket.IO backplane (`AsyncRedisManager`) + presence pub/sub.
- **R3:** `jobs:index` — one job per created/edited/deleted message for ES sync;
  `jobs:notify` — one job per @mention.

---

## 5. Internal Design — Send Message
Mirrors the architecture's sequence diagram:
1. Client emits `SendMessage`.
2. Persist to `messages` (PostgreSQL) and commit.
3. Emit `MessageReceived` to room `channel:{id}` (fans out to all pods via R2); return the
   `Message` in the ack.
4. `XADD jobs:index` with type `message.upsert` and a payload carrying everything the index
   needs — `{ messageId, channelId, workspaceId, authorId, body, createdAt, version }` — so the
   Worker never reads this service's database.
5. Worker consumes and indexes into Elasticsearch using `version` as the ES external version,
   so out-of-order jobs cannot overwrite newer state (Worker doc owns the mapping).

Edits follow the same persist → broadcast → enqueue(`message.upsert`) pattern with the bumped
`version`; deletes enqueue `message.delete` with `{ messageId, version }`.

---

## 6. Configuration
Common vars (Conventions §8): owns `POSTGRES_DSN`, uses `REDIS_CACHE_URL`,
`REDIS_REALTIME_URL`, `REDIS_STREAMS_URL`. Plus `MESSAGING_MAX_BODY_CHARS` (default 8000),
`MESSAGING_MAX_ATTACHMENTS` (default 10), `ELASTICSEARCH_URL` (only if the search proxy is
enabled).

## 7. Cross-Cutting
Auth, errors, pagination, observability, health per Conventions. Metrics:
`messages_sent_total`, `messages_edited_total`, `reactions_total`, real-time connection gauge.

## 8. Non-Functional & Limits
- Real-time delivery p99 < 500 ms end-to-end.
- Max message body 8000 chars; max 10 attachments; emoji from an allow-list.
- History reads served from Postgres; full-text from Elasticsearch.

## 9. Open Decisions
- Threading depth: single-level (assumed) vs. nested.
- DM modelling: as `kind='dm'` channels (assumed) vs. separate table.
- Whether `/search/messages` lives here (thin proxy) or clients query a dedicated search gateway.
- Edit/delete windows and tombstone retention policy (coordinate with Worker retention jobs).
