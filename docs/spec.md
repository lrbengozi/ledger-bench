# ledger-bench spec

Status: **draft, for review**. Once merged, it is the source for `[bench]` implementation tickets.

ledger-bench is the hub repo of Ledger Lab. It holds the **shared contracts** that both backends implement, the **golden corpus** that judges them (ADR 0005), the **load tests and comparison** that time them, and a **thin frontend** that runs against either backend. The backends are specified in their own repos: `ledger-py/docs/spec.md` (the whole app) and `ledger-py-rust/docs/spec.md` (a delta: the replay engine only).

Sources: the wayfinder map ([#1](https://github.com/lrbengozi/ledger-bench/issues/1)) and the resolution comments of its closed tickets (#2–#27), `GLOSSARY.md`, and `docs/adr/0001`–`0005`. Ticket numbers are cited as `(#n)`. Glossary terms are used as defined there. Anything the map left undecided is listed in [§13 Open questions](#13-open-questions); nothing in this spec fills such a gap silently.

## 1. Scope

In scope:

- Contracts: `contracts/openapi.yaml`, versioned event schemas, fee schedules, the holiday calendar, risk limits, the bench results schema.
- Golden tests: scenario generator, corpora, replay parity and contract smoke layers, audit checks, regeneration.
- Bench: docker-compose topology, datasets, k6 load tests, rebuild timing, statistics, results files.
- Thin frontend: a transfers page and a bench results page, plus a backend switcher.
- CI in this repo, and the reusable golden workflow the backend repos call.
- The demo seed.

Out of scope (from the map): real deploys, auth, real rails, event streaming, account closing, FX and non-USD, rails other than `ACH_STANDARD` and `CARD_PUSH`, EOD settlement and reconciliation, batch risk rescreen and inline rules other than the daily limit, ACH R10/60-day returns and reversals, frontend pages beyond the two below.

## 2. Repo layout

```
contracts/
  openapi.yaml                       HTTP contract (OpenAPI 3.1)
  events/
    envelope.schema.json             stored-event envelope
    common.schema.json               shared $defs (uuid, timestamp, entry, posting, beneficiary…)
    <Type>.v<N>.schema.json          one per event type and schema version (13 types at v1)
    upcast-fixtures/<Type>/v<N>-to-v<N+1>.json   empty until a v2 exists
  fee-schedules/
    <version>.json                   immutable published schedules (2026-12-01)
    test-vectors.json                fee function vectors
  fee-schedule.schema.json
  calendar/holidays.json             fictional ACH holidays 2026–2030
  risk/limits.json                   default daily limit
  bench-results.schema.json          one bench run file
  bench-results-index.schema.json    results/index.json
goldens/                             golden corpus (§4)
bench/                               run.py, k6 scripts, stats (§6–§8)
seed/demo.py                         demo seed (§5.3)
frontend/                            React + TS app (§9)
results/                             published bench runs (§8)
compose.yaml                         profiles demo | golden | bench (§5)
.github/workflows/                   golden.yml (reusable) + this repo's CI (§10)
docs/adr/ · GLOSSARY.md · docs/spec.md
```

The top-level names `goldens/`, `bench/`, `seed/`, `results/` and `contracts/` come from the tickets. `frontend/` and `compose.yaml` are names chosen here (OQ-B11).

## 3. Contracts

### 3.1 What they are

| File | Decided in | Notes |
|---|---|---|
| `openapi.yaml` | #9, #7, #14 | `/v1` endpoints, RFC 9457 problems, keyset pagination, `Idempotency-Key` on every state-changing `POST` except fee quotes |
| `events/*.json` | #8, #2, #3, #13, #14 | envelope + 13 v1 payload schemas; JSON Schema 2020-12 |
| `fee-schedules/2026-12-01.json` | #4 | ACH flat 25¢; card 150 bps clamped 50¢–$15; per-rail amount limits; refund flag |
| `calendar/holidays.json` | #13 | US Federal Reserve holidays 2026–2030, observed dates only |
| `risk/limits.json` | #14 | default `daily_limit` 1,000,000 cents ($10,000) |
| `bench-results.schema.json` | #25 | §8 |

### 3.2 Rules

- **Money** is integer cents everywhere; in the API it is `{amount, currency: "USD"}`. No floats in money, bps, events or golden dumps (#13). Bench statistics may be decimals (#25).
- **Events** are append-only and never rewritten. Additive optional fields don't bump `schema_version`; any other change does and ships an upcaster in **both** languages plus a fixture under `events/upcast-fixtures/` (#8, #12).
- **Fee schedules** are immutable once published; a change is a new file. The schedule in force is the one with the latest `effective_from` ≤ the injected clock (#4).
- **The calendar and fee schedules are read only on the command side.** Replay never reads them (ADR 0002).
- **A contract change** is a ledger-bench PR that also regenerates the goldens (with ledger-py, §4.5). Backends adopt it by bumping their `ledger-bench.ref` (ADR 0005).
- Both backends validate every event they emit against these schemas in their tests, and test HTTP conformance against `openapi.yaml` (#8, #24).

### 3.3 Event catalog (v1)

| Stream | Event | Moves money? |
|---|---|---|
| customer | `CustomerRegistered` | no |
| account | `AccountOpened` | no |
| account | `DepositReceived` | entry DR `SETTLEMENT:ACH:USD` / CR customer |
| account | `HoldPlaced` | no (memo hold, amount + fee) |
| account | `HoldReleased` (`cancelled`) | no |
| account | `AccountDebited` | entry DR customer / CR `CLEARING:<RAIL>:USD` / CR `FEE_REVENUE:USD`; releases the hold |
| account | `AccountCredited` (`rejection` \| `return` \| `fee_refund`) | entry crediting the customer |
| transfer | `TransferRequested` · `TransferCancelled` · `TransferSubmitted` · `TransferRejected` | no |
| transfer | `TransferSettled` | entry DR `CLEARING` / CR `SETTLEMENT` |
| transfer | `TransferReturned` | no (see OQ-S1) |

The full semantics (which command appends what, in one transaction) are in the ledger-py spec.

## 4. Golden tests

Goldens are the referee (ADR 0005): each backend proves at its pinned ledger-bench ref that its own engine reproduces them. CI never runs one backend against the other's live code.

### 4.1 Scenario generator

- A seeded generator (`random.Random(seed)`, with an explicit `generator_version`) writes a **command script**: an ordered list of API commands with their idempotency keys and the clock steps and ticks between them (#17, #13).
- **Scenario mix** (#17): deposits; ACH and card transfers; cancels; rejections (ACH `…9999`, card `…0002`); R03/R04 returns (`…0003`, `…0004`); daily-limit and insufficient-funds refusals; idempotent retries; amounts on every fee boundary (the `test-vectors.json` amounts at least); ticks across a weekend and a holiday.
- Commands run **sequentially** (#13). Concurrent duplicates are tested separately for outcome, never byte-compared.
- The generator produces the event log by running **ledger-py's command handlers in-process**, without HTTP, with the seeded `FixedClock` and `IdGenerator` (#23, #13). Where the generator's code lives is OQ-B1.

### 4.2 Layer 1: replay parity (primary, merge-blocking)

1. Load the corpus's event log into a fresh Postgres 17 database.
2. Rebuild **all** projections with the engine under test (`POST /admin/projections/rebuild` or the engine's Python entry point; OQ-B2).
3. Dump each projection table as **JCS JSON lines sorted by primary key** (#13, #17).
4. Compare with the committed dump: SHA-256 first, a line diff on mismatch.
5. Run the **audit checks** (#2, #17) on the rebuilt projections:
   - A1. The ledger sums to 0 per currency (across customer and internal accounts).
   - A2. Every finished transfer leaves its rail clearing account net 0.
   - A3. Every active hold belongs to a transfer that has not been submitted.

Which projection tables exist, and their columns and primary keys, is defined in the ledger-py spec and is currently OQ-S5.

### 4.3 Layer 2: contract smoke

The same command script runs over HTTP against a running backend in test mode (`golden` profile). Responses are JCS-canonicalised and compared, as is the event-log dump with `recorded_at` excluded (#17). The request path is shared code, so this checks wiring and the contract, not logic. What it is compared *against* under ADR 0005 is OQ-B3.

### 4.4 Corpora

| Name | Size | When | Stored in `goldens/` |
|---|---|---|---|
| `small` | ~1k transfers, ~10k events | every PR in every repo (blocking) | seed, generator version, command script, event log, full projection dumps |
| `medium` | ~100k transfers, ~1M events | nightly + manual, never blocking | seed, generator version, dump digests |
| bench 1M / 10M | the bench datasets | every bench run | replay digests; a run whose Rust and Python digests differ is invalid |

File layout: `goldens/<name>.json` holds the metadata (`seed`, `generator_version`, ledger-py tag used, per-projection SHA-256). Dump files sit next to it. The exact dump paths are OQ-B4.

### 4.5 Regeneration

- `make goldens` regenerates every corpus with **ledger-py as the reference implementation** (#17, ADR 0005).
- Goldens change only in a ledger-bench PR, where the diff is reviewed like code.
- This repo's CI check "goldens reproduce" reruns the generator at the latest ledger-py tag and requires every changed golden to come out byte for byte (#24).
- Rollout of a reducer or event change: ledger-bench PR (contracts + goldens) → ledger-py PR (bump `ledger-bench.ref`) → ledger-py-rust PR (bump its pin, match). A lagging backend stays on the old pin.

### 4.6 Mutation testing

mutmut runs **in ledger-py** on the fee function, the daily-limit check and the projection reducers, with targets of ≥90% / ≥90% / ≥80% mutants killed. It runs weekly and on manual dispatch, **never as a required check**. A score below target, or a failed scheduled run, opens or updates one `needs-triage` issue (#17, superseded in part by #24). Specified in the ledger-py spec; listed here because the targets were set in a `[bench]` ticket.

## 5. Topology and datasets

### 5.1 docker-compose profiles (#23)

One compose file, three profiles:

| Profile | Services | Clock / rail simulator |
|---|---|---|
| `demo` | postgres, **one** backend (`BACKEND=py\|rust`), frontend | settable clock; simulator auto-ticks every few seconds by real elapsed time |
| `golden` | postgres, both backends in test mode | seeded clock; ticks only by script |
| `bench` | postgres, **one backend at a time**, k6 | system clock; simulator off; tick endpoint 404 |

In `demo` and `golden`, `POST /admin/rail-simulator/tick {as_of}` advances the app clock and the simulator to `as_of`, forward only; an `as_of` in the past gets 409 (#3, #26).

### 5.2 Resources (#23)

- Docker Desktop VM fixed at **8 vCPU / 16 GB**, recorded in every results file.
- One **Postgres 17** with committed config: `shared_buffers=1GB`, `synchronous_commit=on`, a fixed `max_connections` (value: OQ-B5).

| Service | cpuset | memory | Notes |
|---|---|---|---|
| postgres | 0–1 | 4 GB | |
| backend | 2–5 | 4 GB | 4 uvicorn workers in both backends; `RAYON_NUM_THREADS=4` |
| k6 | 6–7 | 2 GB | inside the compose network |

The Python replay engine is single-threaded and the Rust one may use 4 threads. That is a real difference between the engines; results report CPU time beside wall time rather than hiding it.

### 5.3 Datasets (#26, #23)

| Dataset | Made by | Purpose |
|---|---|---|
| Golden corpus | the seeded generator | compared byte for byte (§4) |
| Bench dataset 1M / 10M | the same generator, in-process | timing projection rebuilds |
| Request-path template | OQ-B6 | 10k seeded accounts for the request-path scenario |
| Demo seed | `seed/demo.py`, by hand | showing every status in the UI |

**Bench datasets** are generated once per `(generator_version, seed, size)`, cached as `pg_dump -Fc` in the `bench-data` volume with their replay digest, and restored into template databases `bench_1m` and `bench_10m`. The event mix of the bench datasets is OQ-B7.

**Reset between alternating runs:** stop the backend → drop the run database → `CREATE DATABASE run TEMPLATE bench_<size>` → start the backend (a cold start for rebuild scenarios) → warm up.

**Demo seed** (`seed/demo.py`):

- 3 customers ("Ada Lovelace", "Grace Hopper", "Initech LLC") with 5 USD accounts, funded by opening deposits of $5,000 to $25,000.
- About 20 transfers so every status shows: Pending, Submitted, Settled, Cancelled, Rejected (ACH `…9999`, card `…0002`), Returned (ACH `…0003` R03, `…0004` R04).
- One account at $9,500 of its $10,000 daily limit, plus one transfer refused with `daily-limit-exceeded`.
- One idempotent replay, so the replay badge has something to show.
- **Public API only**, through the client generated from `openapi.yaml`, so it runs against either backend. Fixed idempotency keys `demo-<n>`. Moves transfers on with the tick endpoint.
- Needs an **empty database**: `make demo` resets the demo database first; the script refuses if any account exists unless `--force`.

## 6. Load tests and rebuild timing

### 6.1 Tooling (#16)

- **k6** with open-model executors (`constant-arrival-rate`). A k6 threshold fails the run if `dropped_iterations > 0`; such a run is invalid.
- Idempotency-Key retries are scripted in the k6 JS. Keys are unique per logical request (#7).
- `handleSummary` writes JSON that `bench/run.py` reads.
- **Coordinated-omission cross-check:** `oha --latency-correction` (or wrk2) on one read and one write endpoint. Whether its numbers go into the results file is OQ-B8.
- **CPU and memory:** cgroup v2 `cpu.stat` deltas and `memory.peak` per service. `docker stats --no-stream --format json` sampled at 1 s for charts.
- **Rebuilds** are timed in-process by the backend and read from `GET /admin/jobs/{id}` (`RebuildMetrics`: wall, user/sys CPU, peak RSS, events/s, phases read/decode/reduce/write).

### 6.2 Scenarios (#18)

**Request path** (expected: no difference)

- Mix: 70% `POST /transfers` (of which 5% idempotent retries), 20% `GET /transfers/{id}`, 10% `GET /accounts/{id}`, over 10k seeded accounts.
- Arrival rates **250, 500 and 1,000 RPS**, each 5 min after a 60 s warmup that is discarded.
- Rail simulator off; OTel off (`OTEL_SDK_DISABLED=true`).
- Transfers are spread across enough accounts that the daily limit doesn't dominate, with a small known share of limit rejections (#14). The share is OQ-B9.
- Metrics per run: p50/p95/p99 latency, achieved throughput, error rate, CPU and peak memory per service.

**Projection rebuild** (expected: Rust faster)

- A full rebuild of all projections over the 1M- and 10M-event datasets, on a freshly restarted backend.
- Metrics per run: wall time, user + sys CPU, peak RSS, events/s, phase times.
- Each run records its replay digest. Rust and Python digests must match or the run is invalid (#17).

### 6.3 Orchestration

`bench/run.py` drives compose, alternates the backend order, resets the database, runs k6, reads cgroup v2 stats, starts and polls the rebuild job, computes the statistics (§7), and writes the results file (§8). `--publish` writes the run file and updates `results/index.json`. `--traced` adds one separate traced run per backend at 250 RPS with full sampling, linked under `run.trace_files` and kept out of the statistics (#27). Bench runs happen locally on the Mac VM, not in CI (#25).

## 7. Comparison criteria and statistics (#18)

- At least **5 runs per backend per scenario**, alternating py and rust, with the database reset between runs. One number per run per metric.
- Effect: the **ratio of medians**, rust / py.
- 95% **bootstrap CI** on that ratio, 10,000 resamples, seeded.
- Verdicts:
  - **no difference**: the CI lies within the equivalence band [0.95, 1.05];
  - **faster** / **slower**: the CI lies entirely outside the band;
  - **inconclusive**: otherwise. An inconclusive scenario gets 5 more runs per backend, once, and the verdict is recomputed over all runs.
- "Faster" means a lower ratio for time-like metrics (latency, wall, CPU, memory) and a higher one for throughput and events/s. The direction per metric is OQ-B10.
- A run is **invalid** (`valid: false` plus a reason) when it dropped iterations, its replay digest mismatches, or its error rate is too high (`dropped_iterations`, `digest_mismatch`, `error_rate`). The error-rate threshold is OQ-B9. A scenario with any invalid run has **no summary**.

## 8. Results format and publishing (#25)

- One JSON file per bench run: `results/runs/<YYYY-MM-DD>-<short-id>.json`, plus `results/index.json` listing runs newest first.
- Schemas: `contracts/bench-results.schema.json` and `contracts/bench-results-index.schema.json`, both `schema_version: 1`.
- Results are **committed through a PR**, versioned with the code that produced them.
- `bench/run.py` computes the summaries; the page never recomputes statistics.
- Fixed units: latency in µs, durations in ns, memory in bytes, all integers. Throughput and ratios may be decimals.
- Top-level shape (from #25): `run`, `environment` (VM, host, Docker and Postgres versions, cpusets, memory limits), `backends` (py: repo/tag/commit; rust: also wheel version and the ledger-py tag it installs), `dataset` (generator version, seed), `scenarios[]` with `runs[]` (backend, order, validity, metrics, `phases_ns`, `replay_digest`) and `summary[]` (metric, unit, medians, ratio, CI, verdict).
- The per-run metric keys (`p50_us`, `wall_ns`, `cpu_ns{service}`, …) in the schema are drafted here; #25 fixed the units but not the names (see §14).

## 9. Thin frontend (#19)

React + TypeScript (Vite), TanStack Query, a client generated from `contracts/openapi.yaml` with `openapi-typescript`. No component library.

### 9.1 Shell

A header with the two page tabs and a **backend switcher**: a dropdown of base URLs from `VITE_BACKENDS` (format OQ-B12), and next to it the `GET /info` result (backend, version, replay engine) with a health dot from `GET /health`. Switching backends clears the query cache and refetches.

### 9.2 Transfers page

```
┌ From account [acct ▾]   Ledger $1,234.00 · Available $1,000.00 · Today $2,500 / $10,000 ┐
├───────────────────────── New transfer ─────────────────────────┤  Transfers  [status ▾]   │
│ Rail     (•) ACH  ( ) Card                                      │  ● PENDING   $50.00 ACH  │
│ Amount   [ 50.00 ]        Fee $0.25 (schedule 2026-12-01)      │    [Cancel]              │
│ ACH: routing [_________]  account [_________]  name [______]    │  ● SETTLED   $12.00 Card │
│ Card: card number [________________]  name [______]             │  ● RETURNED  $80.00 R03  │
│ [ Send ]   [ Resend same request ]   key: 7f3c…  ⟳ replayed     │  [Load more]             │
│ problem+json errors shown inline: title + detail                │                          │
├─────────────────────────────────────────────────────────────────┤                          │
│ Demo: [Advance simulator +1h] [+1 business day]                 │                          │
└─────────────────────────────────────────────────────────────────┴──────────────────────────┘
```

- **Account picker** from `GET /accounts`; the balance strip from `GET /accounts/{id}` (ledger, available, today's daily-limit usage).
- **Amount input** is parsed to integer cents from the string, never through floats.
- **Fee quote:** `POST /fee-quotes`, debounced 300 ms on rail and amount changes; shows fee and schedule version.
- **Idempotency demo:** a key is generated when the form first becomes valid and kept until a successful send or any field edit. **Resend same request** reuses it, and the UI shows the `Idempotent-Replayed: true` badge and the same transfer id. A network error retries automatically with the same key (retry policy: OQ-B13).
- **Errors:** problem+json `title` and `detail` inline.
- **Transfers list:** `GET /transfers?account_id=&status=` with keyset "Load more", polled every 2 s because reads are eventually consistent. A newly created transfer shows optimistically from the command response until the projection has it. A row expands to its status history (`GET /transfers/{id}`). **Cancel** only on Pending rows; a 409 shows inline.
- **Simulator buttons** call `POST /admin/rail-simulator/tick`, hidden unless `VITE_DEMO=1`. "+1h" ticks to the app's now + 1 h. How the frontend knows the app's current clock, and what "+1 business day" ticks to, are OQ-B14.

### 9.3 Bench results page

Static: reads `results/` files, never calls a backend. The Vite build copies `results/` into `public/results/`. The page fetches `results/index.json`, then a run file, and refuses an unknown `schema_version` with a message.

```
Run [2027-01-10 · py@v0.3.1 vs rust@v0.3.1 ▾]   VM 8 vCPU / 16 GB · 5 runs/backend · digests ✓ match
Scenario [Request path 500 RPS ▾]
 metric        py median   rust median   rust/py [95% CI]      verdict
 p50 latency   4.1 ms      4.0 ms        0.98 [0.96, 1.01]     no difference
 p99 latency   19 ms       18 ms         0.95 [0.90, 1.02]     inconclusive
 ...
 ratio chart: one dot + CI whisker per metric, shaded ±5% band around 1.0
```

- Scenarios: request path at 250/500/1,000 RPS; rebuild over 1M and 10M events. Rebuild scenarios add a stacked bar of phase time (read, decode, reduce, write) per engine.
- An invalid run (digest mismatch, dropped iterations, error rate) is greyed out with its reason, never shown as a result.

### 9.4 Backend requirement

The frontend calls backends from the browser on another origin, so both backends need CORS that also exposes `Idempotent-Replayed` and `Location`. The map did not decide this (OQ-S14 in the ledger-py spec).

## 10. CI (#24, ADR 0005)

GitHub Actions on Ubuntu runners with a Postgres 17 service container.

- **`golden.yml`** in this repo is a reusable workflow (`workflow_call`). Inputs: the engine to test and the ledger-bench ref (from the caller's `ledger-bench.ref`). It loads the `small` corpus, rebuilds with that engine, byte-compares the dumps, and runs the audit checks. The exact inputs are OQ-B15.
- **Required checks in ledger-bench:** contract lint (OpenAPI lint + JSON Schema meta-validation of everything under `contracts/`); **goldens reproduce** (§4.5); frontend typecheck and build.
- **Required in backend repos:** listed in their specs; both call `golden.yml`.
- **Not blocking:** nightly `medium` corpus in each backend repo (`schedule` + `workflow_dispatch`); weekly mutmut in ledger-py. A failed scheduled run opens or updates one `needs-triage` issue.

## 11. Observability (bench side) (#27)

- Measured runs set `OTEL_SDK_DISABLED=true`.
- An `otel-collector` container exports OTLP to JSON files in `bench-data/otel/`. No Jaeger, Prometheus or Grafana.
- Traced runs come only from `bench/run.py --traced` (§6.3). The files are read ad hoc to explain a result: request time − DB span time = Python time.
- Rebuild phase times come from `RebuildMetrics`, not spans.

## 12. Deliverables that close the effort

- The comparison is published as committed results with a verdict per metric. **Documenting the request-path result (expected: no difference) is part of the deliverable** (map).
- The map's out-of-scope items (FX, more rails, EOD in Rust, batch rescreen, R10 returns, more pages) are listed as next steps in `README.md`.

## 13. Open questions

The map says "no fog remains", but writing this spec turned up these gaps. Each needs a decision before the tickets it affects can be `ready-for-agent`. Questions about the shared app (OQ-S*) are in the ledger-py spec; the ones that touch the bench are repeated by id only.

| Id | Question | Affects |
|---|---|---|
| OQ-B1 | Where does the scenario/dataset generator live? It runs ledger-py's handlers in-process (#23), but goldens and `make goldens` live here (#17). A `bench/` module that imports ledger-py at a pinned tag, or a module inside ledger-py? | §4.1, §5.3 |
| OQ-B2 | Does golden replay go through `POST /admin/projections/rebuild` on a running backend, or call the `ReplayEngine` directly? | §4.2, golden.yml |
| OQ-B3 | Contract smoke under ADR 0005: compare a backend's responses with **committed expected responses** in the corpus (so goldens also store responses), or with the other backend live (#17's wording, which ADR 0005 rules out in CI)? #24 lists it as required only in ledger-py. | §4.3, §10 |
| OQ-B4 | Dump file layout and naming inside `goldens/`. | §4.4 |
| OQ-B5 | Postgres `max_connections` and the backend's connection pool size per worker. | §5.2 |
| OQ-B6 | How the request-path template (10k accounts) is built: same generator? starting balances? | §5.3, §6.2 |
| OQ-B7 | Event mix of the 1M/10M bench datasets (same mix as goldens, or a fixed ratio?). | §5.3 |
| OQ-B8 | Are oha/wrk2 cross-check numbers recorded in the results file, or only a pass/fail note? | §6.1, §8 |
| OQ-B9 | The error-rate threshold that invalidates a run, and whether expected 422s (the known share of limit rejections) count as errors. Also that share's size. | §6.2, §7 |
| OQ-B10 | Direction of "faster/slower" per metric (lower-is-better vs higher-is-better), and which metrics get a summary row. | §7, §8 |
| OQ-B11 | Directory names `frontend/` and `compose.yaml` (not named by the map). | §2 |
| OQ-B12 | `VITE_BACKENDS` format (for example `py=http://…,rust=http://…`). | §9.1 |
| OQ-B13 | Frontend automatic retry on network errors: count and backoff. | §9.2 |
| OQ-B14 | How the frontend learns the app's current clock for "+1h" (no endpoint exposes it), and what "+1 business day" ticks to (next business date 08:30 ET?). | §9.2, openapi |
| OQ-B15 | `golden.yml` inputs and how a backend repo passes its wheel or tag to it. | §10 |
| OQ-S1 | `TransferReturned` carries an `entry` in #8, but #3 puts customer credits on the account stream and `AccountCredited(return)` also carries an entry. Drafted with the entry **only** on `AccountCredited`; confirm. | events |
| OQ-S5 | The projection set: table names, columns and primary keys (the golden dumps and the Rust engine depend on it). | §4.2 |
| OQ-S14 | CORS on both backends, exposing `Idempotent-Replayed` and `Location`. | §9.4 |

## 14. Drafted for review (shapes the map implied but did not spell out)

These are in the contracts now so reviewers can react to something concrete. They follow the tickets' wording; none changes a decision. Reject any of them in review and they become open questions.

- **openapi.yaml:** request/response bodies (`Customer`, `Account` with `daily_limit {limit, used, limit_date}`, `Deposit`, `Transfer` with `status_history` on single reads only, `TickResult {as_of, transitions[]}`, `Job {status: queued|running|succeeded|failed, metrics}`); all paths under `/v1` including `/health` and `/info`; beneficiary validation patterns (routing 9 digits, account 4–17 digits, card 12–19 digits; no ABA or Luhn checksum); `security: []` (no auth); version `0.1.0-draft`.
- **events:** posting `account` is a customer account UUID or an internal code; internal codes use `ACH` / `CARD` (`CLEARING:ACH:USD`, `CLEARING:CARD:USD`, …) as in the tickets' examples, while the rail enum is `ACH_STANDARD` / `CARD_PUSH`; `released_hold` is the hold id (= transfer id); `TransferRequested.fee_rule` is optional (#4 says the rule applied is stored, #8's catalog omits it); `metadata` fields are nullable strings.
- **fee schedule:** `effective_from` is `2026-12-01T05:00:00.000000Z` (midnight New York). The map gave only the version id.
- **holidays:** Fed observance rule (Sunday → Monday; Saturday not observed), computed for 2026–2030.
- **bench results:** metric key names and the index file's fields.
