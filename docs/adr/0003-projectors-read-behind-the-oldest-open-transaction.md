---
status: accepted
---

# Projectors read behind the oldest open transaction

Events go in one Postgres `events` table whose `global_position` is an identity column. Under concurrent appends, positions commit out of order. A projector that only remembers "the last position I saw" can therefore skip an event that commits late with a lower position. We stamp each event with `tx_id xid8 default pg_current_xact_id()`, and projectors read only events where `tx_id < pg_snapshot_xmin(pg_current_snapshot())`, meaning behind every transaction still open. Projections stay asynchronous, and appends stay concurrent.

## Considered Options

- **Serialise appends with a global advisory lock:** gap-free positions, but every `POST /transfers` would queue on one lock, so the request-path benchmark would measure the lock.
- **Synchronous projections in the command transaction:** read-your-writes, but projection writes (including hot internal-account balances, against ADR 0001) would land on the request path.
- **An off-the-shelf event-store library:** less code, but its storage layout is harder for the Rust replay engine to read directly.

## Consequences

- A long-running transaction holds back every projector, so command transactions must stay short.
- A projection rebuild replays up to a position computed the same way, and then swaps shadow tables in one transaction.
