---
status: accepted
---

# Internal accounts are projection-only; only customer accounts are guarded

Every transfer posts to a few hot internal accounts (fee revenue, rail clearing). If those accounts had their own balance rows or event streams written on the request path, every `POST /transfers` would serialize on them, and the load test would measure lock contention instead of Python vs Rust. So, on the request path, **nothing is written per internal account**: internal postings exist only inside the entry event on the transfer or customer stream, and internal account balances are asynchronous projections only. They carry no balance check, may take any sign (a negative settlement account is a legitimate intraday overdraft), and their correctness is verified by audit checks (the ledger nets to zero per currency; finished transfers leave clearing net zero), not at write time.

The only write-time guard is on **customer accounts**. Holds are memo reservations (not postings) recorded on the customer account's own event stream, and holds and debits are appended under optimistic concurrency on that stream. So two concurrent transfers can never reserve the same money, and available balance (ledger balance minus active holds) never goes negative.

## Considered Options

- **Balance row per account, updated in the entry's transaction:** simple to read, but internal accounts become a global serialization point.
- **A stream per internal account with a version check:** the same contention, moved into the event store.
- **Ledger holds (posting into a "held" account):** extra postings and reversals for every cancel, and they touch an internal account on the request path.

## Consequences

- Internal balances read from projections are eventually consistent; anything needing an exact internal balance (golden tests, audit checks) reads after projections catch up.
- Integrity of internal accounts rests on the audit checks, which every golden test runs. (EOD settlement is out of scope; if it returns, it must run them too.)
