# CollabHub — Asset Service

> File uploads, downloads, and metadata via presigned object-storage URLs.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Runtime:** Python 3.14 / FastAPI
**Owns:** asset metadata, presigned URL issuance, bucket layout
**Depends on:** PostgreSQL (own DB), MinIO (S3-compatible), Redis Streams (R3)

---

## 1. Purpose & Responsibilities

Handles all binary assets — images, fonts, exports, avatars, attachments. The defining design
choice: **large blobs never transit the service**. Clients upload and download **directly to
MinIO using presigned URLs**; the service only issues URLs and tracks metadata.

**Owns:** asset metadata (owner, type, size, status), presigned URL generation, bucket/key
layout, post-upload confirmation, enqueuing processing jobs.
**Produces:** thumbnail/optimisation jobs to `jobs:thumbnail` and file-search jobs
(`asset.index`) to `jobs:index` (R3), consumed by the Worker.
**Does NOT own:** actual image processing (Worker does it), referencing logic (Messaging/Canvas
store asset IDs and decide what an asset belongs to).

---

## 2. Runtime & Dependencies
- FastAPI REST only (no real-time).
- S3 client (`aioboto3`/`boto3` pointed at MinIO, or the `minio` Python SDK) **behind the
  `ObjectStore` protocol** in `collabhub-shared`, so the storage backend is an implementation
  swap, not a code change (Conventions §8).
- SQLAlchemy 2.0 (async) + asyncpg; Alembic migrations.
- `redis.asyncio` for R3.

---

## 3. Public Interface (REST `/api/v1`)

The upload is a three-step handshake so the blob goes client → MinIO directly.

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | `/assets/upload-url` | member | Reserve an asset; return presigned **PUT** URL + asset id. |
| POST | `/assets/{id}/confirm` | owner | Mark upload complete; validate object exists; enqueue processing. |
| GET | `/assets/{id}` | viewer | Metadata (type, size, status, variants). |
| GET | `/assets/{id}/download-url` | viewer | Presigned **GET** URL (time-limited). |
| GET | `/assets/{id}/thumbnail-url?size=` | viewer | Presigned GET for a generated variant. |
| DELETE | `/assets/{id}` | owner | Soft-delete metadata; schedule blob deletion via retention job. |

Internal (`/internal/v1`, service token — Conventions §5.4):

| Method | Path | Scope | Purpose |
|--------|------|-------|---------|
| POST | `/assets/{id}/variants` | `assets:write-variants` | Worker reports generated variants (idempotent upsert on `(asset_id, kind)`). |
| POST | `/assets` | `assets:register` | Worker registers an object it already wrote (e.g. a canvas export) as a `ready` asset. Idempotent on `object_key`. |
| POST | `/retention/sweep` | `assets:retention` | Worker-triggered purge of expired `pending` and soft-deleted assets. |

"viewer" = any member of the asset's workspace for now (this service does not know which
channel/document references an asset — see §9).

`POST /assets/upload-url`
```json
// request
{ "fileName": "logo.png", "contentType": "image/png", "sizeBytes": 482113, "purpose": "attachment" }
// response
{
  "assetId": "uuid",
  "uploadUrl": "https://minio/collabhub-assets/...&X-Amz-Signature=...",
  "method": "PUT",
  "headers": { "Content-Type": "image/png" },
  "expiresAt": "2026-06-03T10:20:00Z"
}
```

Flow (matches the architecture sequence): client requests URL → uploads bytes straight to
MinIO → calls `confirm` → service verifies the object, writes metadata, enqueues jobs. Until
confirmed, the asset is `status = 'pending'` and not downloadable.

---

## 4. Data Model (PostgreSQL)

```sql
CREATE TABLE assets (
    id            uuid PRIMARY KEY,
    workspace_id  uuid NOT NULL,
    owner_id      uuid NOT NULL,
    file_name     text NOT NULL,            -- original name, for display / Content-Disposition
    content_type  text NOT NULL,
    size_bytes    bigint NOT NULL,          -- declared at reservation, verified on confirm
    purpose       text NOT NULL,            -- avatar | attachment | font | export | canvas-image
    bucket        text NOT NULL,
    object_key    text NOT NULL,            -- e.g. {workspace}/{purpose}/{assetId}/{safeFileName}
    status        text NOT NULL DEFAULT 'pending',  -- pending | ready | failed | deleted
    checksum      text NULL,                -- ETag after confirm (MD5 only for single-part uploads)
    created_at    timestamptz NOT NULL DEFAULT now(),
    confirmed_at  timestamptz NULL,
    deleted_at    timestamptz NULL,
    UNIQUE (bucket, object_key)
);

-- Generated variants (thumbnails, optimised renditions) produced by the Worker.
CREATE TABLE asset_variants (
    id            uuid PRIMARY KEY,
    asset_id      uuid NOT NULL REFERENCES assets(id),
    kind          text NOT NULL,            -- thumb-128 | thumb-512 | webp | ...
    object_key    text NOT NULL,
    size_bytes    bigint NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now(),
    UNIQUE (asset_id, kind)
);
```

### 4.1 MinIO layout
- Bucket `collabhub-assets` (or per-purpose buckets — §9). Object key
  `{workspaceId}/{purpose}/{assetId}/{safeFileName}`, where `safeFileName` is the user's file
  name sanitised (no `/`, `..`, control characters; length-capped). Variants under
  `{workspaceId}/{purpose}/{assetId}/variants/{kind}`.
- Presigned PUT/GET expiry short (e.g. 15 min). A presigned **PUT** signs `Content-Type`
  (and may sign an exact `Content-Length`), but cannot express a size *range*; if a range limit
  must be enforced at the storage layer, issue a presigned **POST** with a
  `content-length-range` policy instead. Either way, `confirm` re-checks size with a HEAD.
- Downloads set `Content-Disposition` via the presigned GET's `response-content-disposition`
  so the original `file_name` is used.

### 4.2 Redis usage
- **R3:** `jobs:thumbnail` — type `thumbnail.generate`,
  `{ assetId, objectKey, variants: ["thumb-128","thumb-512"] }`, enqueued on confirm for image
  types. The Worker stores variants in MinIO and reports them via
  `POST /internal/v1/assets/{id}/variants` (it never writes this service's tables).
- **R3:** `jobs:index` — type `asset.index`,
  `{ assetId, workspaceId, fileName, contentType, ownerId, createdAt }`, enqueued on confirm
  (and `asset.delete` on delete) for file search.

---

## 5. Internal Design — Upload & Process
1. `POST /assets/upload-url`: validate purpose/content type/size against the allow-list,
   insert `assets` row (`pending`), generate presigned PUT, return.
2. Client `PUT`s bytes directly to MinIO.
3. `POST /assets/{id}/confirm`: HEAD the object to confirm existence and that size/content type
   match the reservation (mismatch → `failed`, object deleted, 409), set `status='ready'`,
   `confirmed_at`, `checksum`.
4. `XADD jobs:thumbnail` (images only) and `XADD jobs:index`.
5. Worker consumes, generates variants (Pillow), stores them in MinIO, calls the internal
   variants endpoint.

Orphan cleanup: `pending` assets older than a TTL (no confirm) are purged by the retention
sweep (Worker-triggered, executed here via `/internal/v1/retention/sweep`), which deletes both
the row and any stray object.

---

## 6. Configuration
Common vars (Conventions §8). Plus:

| Var | Notes |
|-----|-------|
| `OBJECT_STORE_ENDPOINT` | MinIO endpoint (or the S3-compatible proxy in front of Azure Blob — §9). |
| `OBJECT_STORE_ACCESS_KEY` / `OBJECT_STORE_SECRET_KEY` | Secret. |
| `OBJECT_STORE_BUCKET` | Default bucket. |
| `OBJECT_STORE_PRESIGN_TTL_SECONDS` | Default 900. |
| `ASSET_MAX_UPLOAD_BYTES` | e.g. 50 MB (per purpose overrides). |
| `ASSET_ALLOWED_CONTENT_TYPES` | Allow-list per purpose (JSON map). |
| `ASSET_PENDING_TTL_HOURS` | Age after which unconfirmed uploads are purged. |

## 7. Cross-Cutting
Auth, errors, health, observability per Conventions. Metrics: `assets_uploaded_total`,
`asset_bytes_total`, `presign_issued_total{kind}`.

## 8. Non-Functional & Limits
- Service never streams blob bodies (memory-flat regardless of file size).
- Max upload size per purpose; content-type allow-list; virus-scan hook optional (Open Decision).
- Download URLs are short-lived and per-request; no public buckets.

## 9. Open Decisions
- **Worker → variants callback:** internal endpoint `POST /internal/v1/assets/{id}/variants`
  (assumed in this doc) vs. an event the Asset service consumes. Writing directly to this
  service's DB is ruled out (Conventions §2).
- **Asset read authorization:** workspace-wide (assumed) vs. inheriting the permissions of the
  channel/document that references the asset (needs a reference registry or a check call to
  Messaging/Canvas).
- Whether avatars/exports use the same bucket or dedicated buckets.
- Virus/malware scanning of uploads before marking `ready`.
- **Azure phase:** Azure Blob has no native S3 API. Options: an Azure Blob implementation of
  `ObjectStore` (`azure-storage-blob`, SAS URLs instead of S3 presigned URLs) vs. an
  S3-compatible proxy in front of Blob. Recommend the native implementation behind the protocol.
