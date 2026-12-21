---
status: accepted
---

# Projectors and rebuilds run in a separate worker process

Each backend runs 4 uvicorn workers. If live projectors, the rail simulator's demo loop or rebuild jobs ran inside them, each would run four times, races between them would need coordination, and their CPU would land on the request path that the bench measures. So both backends run **one separate worker process** (`ledger-py worker`, from the same ledger-py package) beside uvicorn. It runs the live projectors, the rebuild jobs, the demo-profile auto-tick and the idempotency-key purge. The uvicorn workers serve HTTP only.

**One rebuild at a time.** `POST /admin/projections/rebuild` inserts a job row. The worker takes a Postgres advisory lock for the whole rebuild. A request made while a job is queued or running gets **409 `rebuild-in-progress`**, and that response is not stored for idempotent replay, so the same key can be retried once the rebuild has finished.

## Considered Options

- **Background tasks inside the uvicorn workers:** no extra process, but four copies need leader election, and projector CPU would share the request path's cores and process.
- **A worker per projection:** more parallelism for live projection, but more processes to pin and nothing the bench needs.

## Consequences

- Compose runs the worker as its own service on the backend's cpuset, so a rebuild's CPU and memory are measured in the worker's cgroup.
- `GET /admin/jobs/{id}` reads the job row from Postgres, so any uvicorn worker can answer it.
- The Rust engine runs inside the worker process (it is a library the worker calls), so ADR 0004 is unchanged.
