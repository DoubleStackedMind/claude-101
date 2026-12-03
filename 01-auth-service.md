# CollabHub — Auth Service

> Identity, token issuance, and authorization source of truth.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Runtime:** Python 3.14 / FastAPI
**Owns:** users, external identities, roles, workspace membership, tokens, service clients
**Depends on:** PostgreSQL (own DB), Redis Cache (R1)

---

## 1. Purpose & Responsibilities

The Auth Service is the identity provider and authorization source of truth for CollabHub.

**Owns:**
- User accounts and profiles.
- Federation with external identity providers via **OpenID Connect** (internal SSO) and
  optionally **SAML 2.0** (enterprise federation).
- Issuance, refresh, and revocation of CollabHub access/refresh tokens (JWTs).
- Issuance of service-to-service tokens (client-credentials grant, Conventions §5.4).
- The JWKS endpoint that all other services use to verify tokens.
- Workspace membership and workspace-level roles (`owner`/`admin`/`member`/`guest`).

**Does NOT own:**
- Per-resource permissions (each service owns its own — see Conventions §5.3).
- Sessions for real-time connections (services validate tokens themselves).

---

## 2. Runtime & Dependencies

- FastAPI routers on Uvicorn.
- **Authlib** (Starlette integration) as the OIDC relying party toward external IdPs;
  **python3-saml** (OneLogin) or **pysaml2** for SAML (only if SAML is in scope — §9).
- **PyJWT** (with `cryptography`) or **joserfc** for RS256 signing and JWKS generation.
- SQLAlchemy 2.0 (async) + asyncpg for PostgreSQL; Alembic migrations.
- `redis.asyncio` for the R1 denylist + userinfo cache.
- Signing keys: RSA key pair stored as a secret; supports key rotation (multiple `kid`s,
  one active for signing, several valid for verification).

---

## 3. Public Interface (REST)

Base path `/api/v1`, except the `/.well-known/*` documents which are served at the root.
Login, token and JWKS endpoints are unauthenticated; all others require Bearer.

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/.well-known/jwks.json` | none | Public verification keys (JWKS). |
| GET | `/.well-known/openid-configuration` | none | OIDC discovery (if acting as OP — §9). |
| GET | `/auth/login/{provider}` | none | Begin external OIDC/SAML login (redirect). See §5.1 for required query params. |
| GET | `/auth/callback/{provider}` | none | Provider callback; establishes identity, redirects to SPA with auth code. |
| POST | `/auth/token` | none / client secret | `authorization_code` (PKCE) for users; `client_credentials` for services. |
| POST | `/auth/refresh` | none | Rotate refresh token → new access + refresh. |
| POST | `/auth/logout` | Bearer | Revoke current token's `jti` + the presented refresh token. |
| GET | `/auth/userinfo` | Bearer | Claims for the current token. |
| GET | `/users/me` | Bearer | Current user profile. |
| PATCH | `/users/me` | Bearer | Update own profile (display name, avatar ref). |
| GET | `/users/{id}` | Bearer | Public profile of a user (name, avatar). |
| GET | `/workspaces/{id}/members` | Bearer (member) | List members + roles. |
| POST | `/workspaces/{id}/members` | Bearer (admin) | Invite/add member. |
| PATCH | `/workspaces/{id}/members/{userId}` | Bearer (admin) | Change role. |
| DELETE | `/workspaces/{id}/members/{userId}` | Bearer (admin) | Remove member. |
| POST | `/users/{id}/revoke-sessions` | Bearer (admin) | Forced sign-out (Conventions §5.2). |

### 3.1 Token endpoint payloads

Per RFC 6749 §4.1.3 / §4.4.2 the token endpoint accepts
`application/x-www-form-urlencoded` (an explicit exception to the JSON convention, so standard
OAuth/OIDC client libraries work). Responses are JSON with OAuth's `snake_case` field names.

`POST /auth/token` — user login
```
grant_type=authorization_code&code=...&code_verifier=...&redirect_uri=https://app/callback&client_id=collabhub-spa
```
```json
{ "access_token": "ey...", "refresh_token": "def...", "token_type": "Bearer", "expires_in": 900 }
```

`POST /auth/token` — service token (Basic auth with client id/secret)
```
grant_type=client_credentials&scope=assets:write-variants
```
```json
{ "access_token": "ey...", "token_type": "Bearer", "expires_in": 900 }
```

`POST /auth/refresh`
```json
// request (JSON body, or omitted when the refresh token is sent as an HttpOnly cookie — Frontend §4)
{ "refresh_token": "def..." }
// response — same shape as user /auth/token; old refresh_token is now invalid (rotation)
```

Access-token claims follow Conventions §5.1. The Auth Service is the only issuer.

---

## 4. Data Model (PostgreSQL)

```sql
CREATE EXTENSION IF NOT EXISTS citext;

CREATE TABLE users (
    id            uuid PRIMARY KEY,
    email         citext NOT NULL UNIQUE,
    display_name  text NOT NULL,
    avatar_asset  uuid NULL,                 -- references Asset service id (no FK, cross-service)
    status        text NOT NULL DEFAULT 'active',  -- active | suspended | deactivated
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now(),
    deleted_at    timestamptz NULL,
    version       integer NOT NULL DEFAULT 0
);

-- Links a user to an external IdP identity (one row per provider).
CREATE TABLE external_identities (
    id            uuid PRIMARY KEY,
    user_id       uuid NOT NULL REFERENCES users(id),
    provider      text NOT NULL,             -- 'oidc:acme' | 'saml:corp'
    subject       text NOT NULL,             -- the IdP's sub / NameID
    created_at    timestamptz NOT NULL DEFAULT now(),
    UNIQUE (provider, subject)
);

CREATE TABLE workspaces (
    id            uuid PRIMARY KEY,
    name          text NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE workspace_members (
    workspace_id  uuid NOT NULL REFERENCES workspaces(id),
    user_id       uuid NOT NULL REFERENCES users(id),
    role          text NOT NULL,             -- owner | admin | member | guest
    joined_at     timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (workspace_id, user_id)
);

-- Refresh tokens are persisted (rotation + revocation). Access tokens are NOT stored.
-- Refresh tokens are opaque random strings; only their hash is stored.
CREATE TABLE refresh_tokens (
    id            uuid PRIMARY KEY,
    family_id     uuid NOT NULL,             -- id of the first token in the rotation chain
    user_id       uuid NOT NULL REFERENCES users(id),
    token_hash    bytea NOT NULL UNIQUE,     -- SHA-256 of the opaque refresh token
    issued_at     timestamptz NOT NULL DEFAULT now(),
    expires_at    timestamptz NOT NULL,
    rotated_to    uuid NULL REFERENCES refresh_tokens(id),  -- set when rotated
    revoked_at    timestamptz NULL
);
CREATE INDEX ix_refresh_user ON refresh_tokens (user_id) WHERE revoked_at IS NULL;
CREATE INDEX ix_refresh_family ON refresh_tokens (family_id);

-- Confidential clients for the client-credentials grant (one per backend service).
CREATE TABLE service_clients (
    client_id     text PRIMARY KEY,          -- e.g. 'worker'
    secret_hash   text NOT NULL,             -- argon2id hash
    scopes        text[] NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now(),
    disabled_at   timestamptz NULL
);
```

### 4.1 Redis (R1) usage
- `auth:revoked:{jti}` → `"1"`, TTL = remaining access-token lifetime. Written on logout.
- `auth:revoked-before:{userId}` → epoch seconds, TTL = access-token lifetime. Written on
  forced sign-out / suspension (Conventions §5.2).
- `auth:userinfo:{userId}` → cached profile blob, short TTL, to speed up `/userinfo`.

---

## 5. Internal Design

### 5.1 Login flow (OIDC, PKCE)
1. SPA generates `code_verifier` + `state`, then navigates to
   `/auth/login/{provider}?client_id=collabhub-spa&redirect_uri=...&code_challenge=...&code_challenge_method=S256&state=...`.
   The service validates `redirect_uri` against the allow-list, stores the challenge/state
   server-side (short TTL), and 302s to the external IdP.
2. IdP redirects to `/auth/callback/{provider}`; service validates the IdP response, upserts
   `users` + `external_identities`, then redirects to the SPA `redirect_uri` with a short-lived,
   single-use auth code and the original `state`.
3. SPA calls `/auth/token` with the code + PKCE `code_verifier` + `redirect_uri` → access +
   refresh tokens. The service verifies `S256(code_verifier) == code_challenge` and that
   `redirect_uri` matches step 1.

### 5.2 Refresh rotation
On `/auth/refresh`: look up by `token_hash`, ensure not revoked/expired, mint a new pair with
the same `family_id`, set `rotated_to` and `revoked_at` on the old row (in one transaction,
`SELECT … FOR UPDATE` to prevent double-spend). Presenting a token whose `rotated_to` is set
(reuse) ⇒ revoke every row with that `family_id` and return 401 — detects token theft.

### 5.3 Token verification (for other services)
Other services do NOT call this service per request. They fetch JWKS and verify locally
(Conventions §5). This service only needs to keep JWKS current and maintain the denylist keys.

---

## 6. Configuration

Common vars per Conventions §8, plus:

| Var | Notes |
|-----|-------|
| `AUTH_SIGNING_KEY` | PEM RSA private key (secret). Active `kid`. |
| `AUTH_SIGNING_KEY_ID` | `kid` of the active key. |
| `AUTH_PREVIOUS_KEYS` | Prior public keys (JWKS JSON) still valid for verification (rotation). |
| `AUTH_ACCESS_TOKEN_MINUTES` | Default 15. |
| `AUTH_REFRESH_TOKEN_DAYS` | Default 30. |
| `OIDC_{PROVIDER}_ISSUER` / `_CLIENT_ID` / `_CLIENT_SECRET` | Per external IdP. |
| `SAML_{PROVIDER}_METADATA_URL` | Per SAML IdP. |
| `SPA_REDIRECT_URIS` | Allow-list of post-login redirect URIs (comma-separated). |

---

## 7. Cross-Cutting
Error envelope, health checks, observability, logging per Conventions §4.2, §9, §10.
Emit metrics `auth_tokens_issued_total{grant_type}`, `auth_logins_total{provider}`,
`auth_refresh_reuse_total`. Never log tokens, codes, or client secrets.

---

## 8. Non-Functional & Limits
- Token issuance p99 < 100 ms (RSA signing is CPU-bound but fast; keep it off the event loop
  only if profiling shows contention).
- JWKS cacheable (`Cache-Control`), so verification scales without hitting this service.
- Rate-limit `/auth/token`, `/auth/refresh` and `/auth/login/*` per IP + per user.

---

## 9. Open Decisions
- Acting as a full OIDC OP for first-party clients vs. only federating to an upstream IdP.
  The SPA's use of `oidc-client-ts` assumes a standards-compliant authorize/token pair and
  discovery document — if Auth stays a non-standard broker, the SPA uses a small custom client.
- Multi-workspace membership and the workspace-switch flow (affects the `wsp` claim — see
  Conventions §12.2).
- Whether SAML is in scope for v1 or deferred.
- Refresh tokens stored hashed in Postgres here; could move to R1 — confirm durability need.
