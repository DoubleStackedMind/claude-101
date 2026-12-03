# Use Python instead of .NET for the backend services

**Status:** Accepted
**Date:** 2026-12-03

## Context

CollabHub's five backend services (Auth, Messaging, Canvas, Asset, Worker) were first designed on
.NET 10 / ASP.NET Core, with SignalR for real-time features, EF Core for data access and
ImageSharp for image work. No code has been written yet, so the stack can change at the cost of
updating the design docs only.

The team is comfortable in both .NET and Python, so skills alone don't decide it. What matters is
how fast we can build and change the services. Most of the code will be written with Claude Code,
so how well that tool works in the language matters too.

## Decision

We will build all backend services in Python (3.14) on FastAPI and Uvicorn, with Pydantic v2,
SQLAlchemy 2.0 (async) with Alembic migrations, and redis-py, in a uv workspace mono-repo. The
team judges Python quicker to build in, and Claude Code has the most experience with it.

The stack-specific parts change as follows:
- SignalR → Socket.IO (`python-socketio`, with its Redis manager as the backplane).
- Server-side Yjs → pycrdt.
- ImageSharp → Pillow.
- Serilog → structlog.

The frontend stays React + TypeScript. Infrastructure (PostgreSQL, Redis, MinIO, Elasticsearch,
Kubernetes) is unchanged.

## Consequences

**Positive**
- Faster to build: less boilerplate, and FastAPI generates each service's OpenAPI document,
  which the SPA's typed clients are generated from.
- Claude Code gets more done per session in the language it handles best.
- pycrdt binds the Rust Yjs core (Yrs), so the Canvas service can run the Yjs sync handshake and
  compact snapshots on the server.

**Negative**
- CPU-bound work in Python is slower, and the GIL means one process uses one core for Python code.
  Image processing, export rendering and large Yjs merges must run in process pools or threads,
  off the event loop (Platform Conventions §10).
- Socket.IO is not a drop-in for SignalR. Its long-polling fallback needs sticky sessions at the
  ingress, and the Messaging and Canvas services run one Uvicorn worker per pod (Conventions §6).
- Weaker compile-time safety than C#. We rely on strict mypy, Pydantic validation at every
  boundary, and contract tests.
- FastAPI's default validation errors (422 with its own body) must be mapped to the platform's
  400 Problem Details envelope.

**Follow-ups**
- Confirm Socket.IO as the real-time library: open decision D25 in the register.
- Set up the uv workspace, shared libraries and CI as part of the platform foundation phase.

## Alternatives Considered

### Stay on .NET 10 / ASP.NET Core
The original design: C#, ASP.NET Core, SignalR, EF Core.
- **Pros:** SignalR is mature real-time support with a Redis backplane built in. Strong static
  typing. Good multi-core performance for CPU-bound work in one process. The team knows it.
- **Cons:** More code per feature. Yjs on the server needs a less mature .NET binding.
  Claude Code is less effective in it than in Python.
- **Why not chosen:** Build speed matters more at this stage than raw performance, and the CPU-heavy
  paths can be isolated in Python.

## References

- [00-platform-conventions.md](../../00-platform-conventions.md): stack baseline, real-time
  conventions (§6), concurrency model (§10).
- [03-canvas-service.md](../../03-canvas-service.md): server-side Yjs via pycrdt.
- [07-open-decisions-register.md](../../07-open-decisions-register.md): D0 (this decision), D25
  (real-time library).
