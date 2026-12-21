---
status: accepted
---

# Replay is a pure function of the event log

The Rust replay engine must rebuild projections that are byte-identical to the Python engine's, and the request path is the same Python code in both backends. So the only place the two backends can disagree is replay, and we make replay trivially deterministic: **projection reducers read nothing but events**. They use no clock, no random numbers or ID generation, no time-zone or business-day calendar, and no fee schedule. Every value that needs any of those (fee, business date, daily-limit date, expected settlement date, entry and hold ids) is computed once on the command side and **stored on the event**.

## Considered Options

- **Lean events, derive on replay:** smaller events, but both engines would have to reimplement the calendar, tz database, fee rounding and ID derivation identically, and a tz-data or holiday-list update would silently change past projections.
- **Fat events (chosen):** events are a little larger and carry some redundant values, but replay is a fold over integers and strings that is easy to port and to test.

## Consequences

- Golden parity tests concentrate on replay output; request-path parity is a contract smoke check.
- Changing a derivation rule (a new holiday, a new fee schedule) never rewrites history; it only affects new events.
