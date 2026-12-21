# ledger-bench spec

Status: **draft, for review**. Once merged, it is the source for `[bench]` implementation tickets.

ledger-bench is the hub repo of Ledger Lab. It holds:

- the **shared contracts** that both backends implement;
- the **golden corpus** that judges them (ADR 0005);
- the **load tests and comparison** that time them;
- a **thin frontend** that runs against either backend.

The backends are specified in their own repos: `ledger-py/docs/spec.md` covers the whole app, and `ledger-py-rust/docs/spec.md` is a delta covering only the replay engine.

Sources: the wayfinder map ([#1](https://github.com/lrbengozi/ledger-bench/issues/1)) and the resolution comments of its closed tickets (#2–#27), `GLOSSARY.md`, and `docs/adr/0001`–`0006`. Ticket numbers are cited as `(#n)`. Points the map left open were decided while writing this spec, by the user or on the agent's recommendation. Each one is marked _(decided in spec)_ and listed in [§13](#13-decided-in-spec).

## 1. Scope

In scope:

- **Contracts:** `contracts/openapi.yaml`, versioned event schemas, fee schedules, the holiday calendar, risk limits, the bench results schemas.
- **Golden tests:** the scenario generator, corpora, replay parity, contract conformance, audit checks and regeneration.
- **Bench:** the docker-compose topology, datasets, k6 load tests, rebuild timing, statistics and results files.
- **Thin frontend:** a transfers page and a bench results page, plus a backend switcher.
- **CI:** this repo's checks and the reusable golden workflow that the backend repos call.
- **The demo seed.**

Out of scope (from the map):

- real deploys, auth, real rails and event streaming;
- account closing, FX and non-USD, and rails other than `ACH_STANDARD` and `CARD_PUSH`;
- EOD settlement and reconciliation, the batch risk rescreen, and inline rules other than the daily limit;
- ACH R10/60-day returns and reversals;
- frontend pages beyond the two below.

## 2. Repo layout _(decided in spec)_

```
contracts/
  openapi.yaml                       HTTP contract (OpenAPI 3.1)
  events/
    envelope.schema.json             stored-event envelope
    common.schema.json               shared $defs (uuid, timestamp, entry, posting, beneficiary…)
    <Type>.v<N>.schema.json          one per event type and schema version (13 types at v1)
    upcast-fixtures/<Type>/v<N>-to-v<N+1>.json   empty until a v2 exists
    examples/samples.json            sample stored events (validated by contract lint)
  fee-schedules/
    <version>.json                   immutable published schedules (2026-12-01)
    test-vectors.json                fee function vectors
  fee-schedule.schema.json
  calendar/holidays.json             fictional ACH holidays 2026–2030
  risk/limits.json                   default daily limit
  bench-results.schema.json          one bench run file
  bench-results-index.schema.json    results/index.json
ledger_bench/                        Python package: generator, golden runner, bench runner, stats
  generator/                         seeded scenario generator (§4.1)
goldens/                             golden corpus (§4.4)
bench/                               k6 scripts, run.py entry point (§6)
seed/demo.py                         demo seed (§5.3)
frontend/                            React + TS app (§9)
results/                             published bench runs (§8)
compose.yaml                         profiles demo | golden | bench (§5)
ledger-py.tag                        the ledger-py tag the generator runs (§4.1)
.github/workflows/                   golden.yml (reusable) + this repo's CI (§10)
docs/adr/ · GLOSSARY.md · docs/spec.md
```

## 3. Contracts

### 3.1 What they are

| File | Decided in | Notes |
|---|---|---|
| `openapi.yaml` | #9, #7, #14 | `/v1` endpoints, RFC 9457 problems, keyset pagination, `Idempotency-Key` on every state-changing `POST` except fee quotes, CORS |
| `events/*.json` | #8, #2, #3, #13, #14 | envelope + 13 v1 payload schemas, JSON Schema 2020-12 |
| `fee-schedules/2026-12-01.json` | #4 | ACH flat 25¢; card 150 bps clamped to 50¢–$15; per-rail amount limits; refund flag |
| `calendar/holidays.json` | #13 | US Federal Reserve holidays 2026–2030, observed dates only. Sunday holidays move to Monday; Saturday holidays aren't observed _(decided in spec)_ |
| `risk/limits.json` | #14 | default `daily_limit` of 1,000,000 cents ($10,000) |
| `bench-results*.schema.json` | #25 | §8 |

### 3.2 Rules

- **Money** is integer cents everywhere; in the API it is `{amount, currency: "USD"}`. There are no floats in money, bps, events or golden dumps (#13). Bench statistics may be decimals (#25).
- **Events** are append-only and never rewritten. Additive optional fields don't bump `schema_version`. Any other change does, and ships an upcaster in **both** languages plus a fixture under `events/upcast-fixtures/` (#8, #12).
- **Fee schedules** are immutable once published; a change is a new file. The schedule in force is the one with the latest `effective_from` ≤ the injected clock (#4).
- **The calendar and fee schedules are read only on the command side.** Replay never reads them (ADR 0002).
- **A contract change** is a ledger-bench PR that also regenerates the goldens with ledger-py (§4.5). Backends adopt it by bumping their `ledger-bench.ref` (ADR 0005). ledger-py also vendors the runtime files, with a CI check against the pin (ledger-py spec §2).
- **Conformance:** both backends validate every event they emit against these schemas, and run Schemathesis against `openapi.yaml` (#8, #24).
- **Version:** `openapi.yaml` is `0.1.0`. Any breaking change bumps the minor version until 1.0 _(decided in spec)_.

### 3.3 Event catalog (v1)

| Stream | Event | Moves money? |
|---|---|---|
| customer | `CustomerRegistered` | no |
| account | `AccountOpened` | no |
| account | `DepositReceived` | entry DR `SETTLEMENT:ACH:USD` / CR customer |
| account | `HoldPlaced` | no (memo hold for amount + fee) |
| account | `HoldReleased` (`cancelled`) | no |
| account | `AccountDebited` | entry DR customer / CR `CLEARING:<RAIL>:USD` / CR `FEE_REVENUE:USD`; releases the hold |
| account | `AccountCredited` (`rejection` \| `return` \| `fee_refund`) | entry crediting the customer |
| transfer | `TransferRequested` · `TransferCancelled` · `TransferSubmitted` · `TransferRejected` | no |
| transfer | `TransferSettled` | entry DR `CLEARING` / CR `SETTLEMENT` |
| transfer | `TransferReturned` | no: a state change referencing `AccountCredited{return}`'s entry by `entry_id` (user) |

Further event conventions _(decided in spec)_:

- **Internal account codes** use `ACH`/`CARD` (`CLEARING:ACH:USD`, …), and the rail enum is `ACH_STANDARD`/`CARD_PUSH`.
- **Posting `account`** is a customer account UUID or an internal code.
- **`released_hold`** is the hold id, which is the transfer id.
- **Due times** are stored on events: `expected_submission_at`, `expected_settlement_at` and `expected_return_at`.
- **`TransferRejected.reason`** is `rail_rejected`.
- **Metadata:** `correlation_id` is required; `causation_id` and `idempotency_key` are nullable.
- **Card beneficiaries never carry the card number** (decided by the user). Events keep only `card_last4`, `card_fingerprint` (lower-case hex HMAC-SHA256 of the number's digits) and `card_fingerprint_key_id`, and the schema rejects a `card_number` field. Sample events live in `contracts/events/examples/samples.json` and are validated by contract lint.

Semantics are in the ledger-py spec §3, §5 and §6.

## 4. Golden tests

Goldens are the referee (ADR 0005). Each backend proves, at its pinned ledger-bench ref, that its own engine reproduces them. CI never runs one backend against the other's live code.

### 4.1 Scenario generator

- `ledger_bench.generator` is a seeded generator (`random.Random(seed)` with an explicit `generator_version`). It writes a **command script**: an ordered list of API commands with their idempotency keys, plus the clock steps and ticks between them (#17, #13).
- It produces the event log by running **ledger-py's command handlers in-process**, without HTTP, with the seeded `FixedClock` and `IdGenerator` (#23, #13).
- It lives here and depends on ledger-py at the tag in `ledger-py.tag` _(decided in spec)_. "Goldens reproduce" in CI and `make goldens` both use that tag, and bumping it is a reviewed PR.
- **Scenario mix** (#17):
  - deposits, ACH and card transfers, cancels;
  - rejections (ACH `…9999`, card `…0002`) and R03/R04 returns (`…0003`, `…0004`);
  - daily-limit and insufficient-funds refusals, and idempotent retries;
  - amounts on every fee boundary (at least the `test-vectors.json` amounts);
  - ticks across a weekend and a holiday, and requests at 15:59:59.999999 and 16:00:00.000000 ET.
- **Card numbers in goldens:** command scripts (`script.jsonl`) carry fictional test card numbers as inputs, because they replay API requests. The event logs and dumps never contain them. Fingerprints are made with the published test key `golden-v1`, so goldens reproduce anywhere.
- The golden clock starts at `2027-01-04T14:00:00.000000Z` (after the fee schedule's `effective_from`) _(decided in spec)_.
- Commands run **sequentially** (#13). Concurrent duplicates are tested in the backend repos for outcome, never byte-compared.

### 4.2 Layer 1: replay parity (primary, merge-blocking)

1. Load the corpus's `events.jsonl` into a fresh Postgres 17 database that has ledger-py's migrations applied.
2. Rebuild **all** projections with the engine under test, through `ledger-py rebuild --projections all`. This runs the same range, shadow-table and swap code as the job, with no HTTP _(decided in spec)_.
3. Dump each projection table in the golden dump format (ledger-py spec §11.1): JCS JSON lines sorted by primary key.
4. Compare with the committed dumps: SHA-256 first, then a line diff on mismatch.
5. Run the **audit checks** on the rebuilt projections:
   - A1. The ledger sums to 0 per currency, across customer and internal accounts.
   - A2. Every finished transfer leaves its rail clearing account net 0.
   - A3. Every active hold belongs to a Pending transfer.

Projection tables: `customers`, `accounts`, `internal_balances`, `holds`, `daily_usage`, `transfers`, `transfer_status_history` (ledger-py spec §11.1).

### 4.3 Layer 2: contract conformance (decided by the user)

**Schemathesis** runs `contracts/openapi.yaml` against each running backend, and checks that backend against the contract. It is not backend versus backend: **parity is the golden tests' job**. It runs in both backend repos as a required check (§10). The `golden` compose profile also runs it locally against both backends.

### 4.4 Corpora and storage _(layout decided in spec)_

| Name | Size | When | Stored |
|---|---|---|---|
| `small` | ~1k transfers, ~10k events | every PR in every repo (blocking) | everything below |
| `medium` | ~100k transfers, ~1M events | nightly + manual, never blocking | `goldens/medium.json` only; the event log is regenerated from the seed and the dump digests are compared |
| bench 1M / 10M | the bench datasets | every bench run | replay digests only; a run whose Rust and Python digests differ is invalid |

```
goldens/
  small.json                 seed, generator_version, ledger-py tag, event count, SHA-256 per projection dump, overall digest
  small/
    script.jsonl             the command script
    events.jsonl             JCS envelopes in global_position order, recorded_at excluded
    projections/<table>.jsonl
  medium.json
```

The **replay digest** of a database is the SHA-256 of the per-table SHA-256s, concatenated in table-name order _(decided in spec)_.

### 4.5 Regeneration

- `make goldens` regenerates every corpus with **ledger-py as the reference implementation** (#17, ADR 0005).
- Goldens change only in a ledger-bench PR, where the diff is reviewed like code.
- The "goldens reproduce" check reruns the generator at `ledger-py.tag` and requires every committed golden to come out byte for byte (#24).
- **Rollout** of a reducer or event change: a ledger-bench PR (contracts + goldens) → a ledger-py PR (bump `ledger-bench.ref` and resync contracts) → a ledger-py-rust PR (bump its pins and match). A lagging backend stays on the old pin.

### 4.6 Mutation testing

mutmut runs **in ledger-py** on the fee function, the daily-limit check and the projection reducers, with targets of ≥90% / ≥90% / ≥80% mutants killed. It runs weekly and on manual dispatch, and is **never a required check**. A score below target, or a failed scheduled run, opens or updates one `needs-triage` issue (#17, superseded in part by #24).

## 5. Topology and datasets

### 5.1 docker-compose profiles (#23, ADR 0006)

One `compose.yaml` with three profiles. Each backend is **two services from one image**: `api` (`ledger-py serve`) and `worker` (`ledger-py worker`).

| Profile | Services | Clock / rail simulator |
|---|---|---|
| `demo` | postgres, **one** backend (`BACKEND=py\|rust`: api + worker), frontend, otel-collector | settable clock; the worker auto-ticks every 2 s by real elapsed time |
| `golden` | postgres, both backends (api + worker each, separate databases) in test mode | seeded clock; ticks only by script |
| `bench` | postgres, **one backend at a time** (api + worker), k6 | system clock; simulator off; the tick endpoint returns 404 |

In `demo` and `golden`, `POST /admin/rail-simulator/tick {as_of}` advances the app clock and the simulator to `as_of`, forward only. An `as_of` in the past gets 409 `clock-regression` (#3, #26).

### 5.2 Resources (#23)

- The Docker Desktop VM is fixed at **8 vCPU / 16 GB**, recorded in every results file.
- One **Postgres 17** with committed config: `shared_buffers=1GB`, `synchronous_commit=on`, `max_connections=100`. The backend pools are 4 api workers × 10 plus 10 for the worker, which is 50 _(decided in spec)_.

| Service | cpuset | memory | Notes |
|---|---|---|---|
| postgres | 0–1 | 4 GB | |
| backend api + worker | 2–5 (shared) | 4 GB together | 4 uvicorn workers in both backends; `RAYON_NUM_THREADS=4` |
| k6 | 6–7 | 2 GB | inside the compose network |

The Python replay engine is single-threaded and the Rust one may use 4 threads. That is a real difference between the engines. Results report CPU time beside wall time rather than hiding it. Rebuild CPU and memory are read from the **worker's** cgroup.

### 5.3 Datasets (#26, #23)

| Dataset | Made by | Purpose |
|---|---|---|
| Golden corpus | the seeded generator | compared byte for byte (§4) |
| Bench dataset 1M / 10M | the same generator, same scenario mix, scaled _(decided in spec)_ | timing projection rebuilds |
| Request-path template | the generator in `accounts` mode _(decided in spec)_ | 10k customers with one account each, funded by a $1,000,000 deposit, with projections caught up |
| Demo seed | `seed/demo.py`, by hand | showing every status in the UI |

**Bench datasets** are generated once per `(generator_version, seed, size)` and cached as a `pg_dump -Fc` in the `bench-data` volume, with their replay digest. They are restored into the template databases `bench_1m`, `bench_10m` and `bench_accounts`.

**Reset between alternating runs:**

1. Stop the backend.
2. Drop the run database.
3. `CREATE DATABASE run TEMPLATE bench_<x>`.
4. Start the backend (a cold start for rebuild scenarios).
5. Warm up.

**Demo seed** (`seed/demo.py`):

- 3 customers ("Ada Lovelace", "Grace Hopper", "Initech LLC") with 5 USD accounts, funded by opening deposits of $5,000 to $25,000.
- About 20 transfers so every status shows: Pending, Submitted, Settled, Cancelled, Rejected (ACH `…9999`, card `…0002`) and Returned (ACH `…0003` R03, `…0004` R04).
- One account at $9,500 of its $10,000 daily limit, plus one transfer refused with `daily-limit-exceeded`.
- One idempotent replay, so the replay badge has something to show.
- **Public API only**, through the client generated from `openapi.yaml`, so it runs against either backend. Idempotency keys are fixed (`demo-<n>`), and transfers move on through the tick endpoint.
- Needs an **empty database**. `make demo` resets the demo database first, and the script refuses to run if any account exists unless given `--force`.

## 6. Load tests and rebuild timing

### 6.1 Tooling (#16)

- **k6** with open-model executors (`constant-arrival-rate`). A k6 threshold fails the run if `dropped_iterations > 0`, and such a run is invalid.
- Idempotency-Key retries are scripted in the k6 JS. Keys are unique per logical request (#7).
- `handleSummary` writes JSON that `bench/run.py` reads.
- **Coordinated-omission cross-check:** `oha --latency-correction` at the scenario's rate, for 60 s per backend, on `POST /v1/transfers` and `GET /v1/transfers/{id}`. The p50/p99 go into the results file under `cross_checks` and are informational only, with no verdict _(decided in spec)_.
- **CPU and memory:** cgroup v2 `cpu.stat` deltas and `memory.peak` per service, plus `docker stats --no-stream --format json` sampled at 1 s for charts.
- **Rebuilds** are timed in-process by the backend and read from `GET /admin/jobs/{id}` (`RebuildMetrics`).

### 6.2 Scenarios (#18)

**Request path** (expected: no difference)

- **Mix:** 70% `POST /transfers` (5% of them idempotent retries), 20% `GET /transfers/{id}`, 10% `GET /accounts/{id}`, over the 10k-account template.
- **Amounts** _(decided in spec)_: 98% uniform from $1.00 to $400.00 on a random rail, and **2% at $10,000.01**, which exceeds the daily limit alone. That 2% is the known share of `daily-limit-exceeded`. At 1,000 RPS for 5 min, an account sees about 21 transfers, so ordinary transfers never reach the limit.
- **Rates:** **250, 500 and 1,000 RPS**, each for 5 min after a 60 s warmup that is discarded.
- The rail simulator is off, and so is OTel.
- **Metrics per run:** p50/p95/p99 latency, achieved throughput, error rate, CPU and peak memory per service.

**Projection rebuild** (expected: Rust faster)

- A full rebuild of all projections over the 1M- and 10M-event datasets, on a freshly restarted backend.
- **Metrics per run:** wall time, user + sys CPU, peak RSS, events/s and phase times.
- Each run records its replay digest. Rust and Python digests must match, or the run is invalid (#17).

### 6.3 Orchestration

`bench/run.py` (code in `ledger_bench/`) does the following:

- drives compose and alternates the backend order;
- resets the database between runs;
- runs k6 and oha, and reads the cgroup v2 stats;
- starts and polls the rebuild job;
- computes the statistics (§7) and writes the results file (§8).

`--publish` writes the run file and updates `results/index.json`.

`--traced` adds one separate traced run per backend at 250 RPS with full sampling. It is linked under `run.trace_files` and kept out of the statistics (#27).

Bench runs happen locally on the Mac VM, not in CI (#25).

## 7. Comparison criteria and statistics (#18)

- At least **5 runs per backend per scenario**, alternating py and rust, with the database reset between runs. Each run gives one number per metric.
- **Effect:** the **ratio of medians**, rust / py, with a 95% **bootstrap CI** on that ratio (10,000 resamples, seeded).
- **Verdicts:**
  - **no difference** if the CI lies within the equivalence band [0.95, 1.05];
  - **faster** if the CI lies entirely outside the band on the better side, **slower** if on the worse side;
  - **inconclusive** otherwise. An inconclusive scenario gets 5 more runs per backend, once, and the verdict is recomputed over all runs.
- **Direction and summary rows** _(decided in spec)_. Lower is better for every time, CPU and memory metric; higher is better for throughput and events/s. "Faster" means "better" even for memory.

| Scenario | Summary metrics (better) |
|---|---|
| request path | `p50_us`, `p95_us`, `p99_us` (lower); `throughput_rps` (higher); backend `cpu_ns` and `memory_peak_bytes`, api + worker (lower) |
| rebuild | `wall_ns`, `cpu_user_ns + cpu_sys_ns` as `cpu_ns`, `peak_rss_bytes` (lower); `events_per_s` (higher); each phase in `phases_ns` (lower) |

- **Validity:** a run is **invalid** (`valid: false` plus a reason) when:
  - it dropped iterations (`dropped_iterations`);
  - its replay digest mismatches (`digest_mismatch`);
  - more than **0.1%** of its responses were unexpected (`error_rate`) _(decided in spec)_. Expected responses are 2xx, idempotent replays, and the 422 `daily-limit-exceeded` on the 2% oversized transfers. `error_rate` counts only the unexpected ones.
- A scenario with any invalid run has **no summary**.

## 8. Results format and publishing (#25)

- One JSON file per bench run, `results/runs/<YYYY-MM-DD>-<short-id>.json`, plus `results/index.json` listing runs newest first.
- Schemas: `contracts/bench-results.schema.json` and `contracts/bench-results-index.schema.json`, both at `schema_version: 1`.
- Results are **committed through a PR**, so they are versioned with the code that produced them.
- `bench/run.py` computes the summaries; the page never recomputes statistics.
- **Units:** latency in µs, durations in ns, memory in bytes, all integers. Throughput and ratios may be decimals.
- **Shape:**
  - `run`, `environment` (VM, host, Docker and Postgres versions, cpusets, memory limits);
  - `backends`: py with repo, tag and commit; rust also with the wheel version and the ledger-py tag it installs;
  - `dataset` (generator version, seed);
  - `scenarios[]`, each with `runs[]` (backend, order, validity, metrics, `phases_ns`, `replay_digest`), optional `cross_checks[]`, and `summary[]` (metric, unit, better, medians, ratio, CI, verdict).
- The per-run metric keys are fixed in the schema (`p50_us`, `p95_us`, `p99_us`, `throughput_rps`, `error_rate`, `dropped_iterations`, `cpu_ns{service}`, `memory_peak_bytes{service}`; `wall_ns`, `cpu_user_ns`, `cpu_sys_ns`, `peak_rss_bytes`, `events_per_s`, `events`) _(decided in spec)_.

## 9. Thin frontend (#19)

React + TypeScript (Vite), TanStack Query, and a client generated from `contracts/openapi.yaml` with `openapi-typescript`. No component library. It lives in `frontend/`, and the dev server runs on `http://localhost:5173`, the backends' default CORS origin.

### 9.1 Shell

- A header with the two page tabs and a **backend switcher**.
- The switcher is a dropdown of the backends in `VITE_BACKENDS`, formatted `name=url,name=url` (for example `py=http://localhost:8001,rust=http://localhost:8002`) _(decided in spec)_.
- Next to it: the `GET /info` result (backend, version, replay engine) and a health dot from `GET /health`.
- Switching backends clears the query cache and refetches.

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
│ Demo: [Advance +1h] [Advance +1 day]                            │                          │
└─────────────────────────────────────────────────────────────────┴──────────────────────────┘
```

- **Account picker and balance strip:** the picker comes from `GET /accounts`; the strip shows ledger, available and today's daily-limit usage from `GET /accounts/{id}`.
- **Amount input** is parsed to integer cents from the string, never through floats.
- **Fee quote:** `POST /fee-quotes`, debounced 300 ms on rail and amount changes. Shows the fee and the schedule version.
- **Idempotency demo:**
  - A key is generated when the form first becomes valid, and kept until a successful send or any field edit.
  - **Resend same request** reuses it. The UI shows the `Idempotent-Replayed: true` badge and the same transfer id.
  - A network error retries automatically with the same key, up to 3 times after 250 ms, 500 ms and 1 s. A 409 `idempotency-key-in-flight` waits for `Retry-After` _(decided in spec)_.
- **Errors:** the problem+json `title` and `detail`, inline.
- **Transfers list:**
  - `GET /transfers?account_id=&status=` with a keyset "Load more", polled every 2 s because reads are eventually consistent.
  - A newly created transfer shows optimistically from the command response until the projection has it.
  - A row expands to its status history (`GET /transfers/{id}`).
  - Card beneficiaries show as `•••• 1234` (`card_last4`).
  - **Cancel** appears only on Pending rows; a 409 shows inline.
- **Simulator buttons** are hidden unless `VITE_DEMO=1`. They read `GET /info` → `clock.now` and call `POST /admin/rail-simulator/tick` with `as_of` = now + 1 h or now + 24 h. There is no business-day logic in the frontend; you advance across weekends by clicking again _(decided in spec)_.

### 9.3 Bench results page

The page is static: it reads `results/` files and never calls a backend. The Vite build copies `results/` into `public/results/`. The page fetches `results/index.json`, then a run file, and refuses an unknown `schema_version` with a message.

```
Run [2027-01-10 · py@v0.3.1 vs rust@v0.3.1 ▾]   VM 8 vCPU / 16 GB · 5 runs/backend · digests ✓ match
Scenario [Request path 500 RPS ▾]
 metric        py median   rust median   rust/py [95% CI]      verdict
 p50 latency   4.1 ms      4.0 ms        0.98 [0.96, 1.01]     no difference
 p99 latency   19 ms       18 ms         0.95 [0.90, 1.02]     inconclusive
 ...
 ratio chart: one dot + CI whisker per metric, shaded ±5% band around 1.0
```

- **Scenarios:** the request path at 250, 500 and 1,000 RPS; rebuilds over 1M and 10M events. Rebuild scenarios add a stacked bar of phase time (read, decode, reduce, write) per engine.
- An invalid run (digest mismatch, dropped iterations, error rate) is greyed out with its reason, never shown as a result.
- `cross_checks` are shown in a collapsed "CO cross-check" table, with no verdict.

## 10. CI (#24, ADR 0005)

GitHub Actions on Ubuntu runners, with a Postgres 17 service container.

- **`golden.yml`** is a reusable workflow (`workflow_call`) _(inputs decided in spec)_:

| Input | Meaning |
|---|---|
| `engine` | `python` \| `rust` |
| `ledger-bench-ref` | the caller's `ledger-bench.ref` |
| `backend-artifact` | the name of an Actions artifact, uploaded earlier in the caller's run, that holds the wheels to `pip install` (ledger-py's, plus the Rust wheel for ledger-py-rust) |
| `corpus` | `small` (default) \| `medium` |

  It checks out ledger-bench at the ref, installs the artifact, applies the migrations, and runs §4.2 steps 1–5.
- **Required checks in ledger-bench:**
  - contract lint: Redocly OpenAPI lint; JSON Schema meta-validation of everything under `contracts/`; validation of the fee schedules, the test vectors and the sample events; and a check that no event schema or sample contains a `card_number`;
  - **goldens reproduce** (§4.5);
  - frontend typecheck and build;
  - `ledger_bench` unit tests (generator determinism, stats).
- **Required in the backend repos:** listed in their specs. Both call `golden.yml` and run Schemathesis.
- **Not blocking:** the nightly `medium` corpus in each backend repo (`schedule` + `workflow_dispatch`) and the weekly mutmut run in ledger-py. A failed scheduled run opens or updates one `needs-triage` issue.

## 11. Observability (bench side) (#27)

- Measured runs set `OTEL_SDK_DISABLED=true`.
- An `otel-collector` container receives OTLP and writes JSON files to `bench-data/otel/`. No Jaeger, Prometheus or Grafana.
- Traced runs come only from `bench/run.py --traced` (§6.3). The files are read ad hoc to explain a result: request time − DB span time = Python time.
- Rebuild phase times come from `RebuildMetrics`, not from spans.

## 12. Deliverables that close the effort

- The comparison is published as committed results with a verdict per metric. **Documenting the request-path result (expected: no difference) is part of the deliverable** (map).
- `README.md` lists the map's out-of-scope items (FX, more rails, EOD in Rust, batch rescreen, R10 returns, more pages) as next steps.

## 13. Decided in spec

The map left these open. The user decided some of them and delegated the rest to the agent's recommendation. Ids match the first draft of this PR; the `OQ-S*` ids are in the ledger-py spec §17.

| Id | Decision | By |
|---|---|---|
| OQ-B1 | Generator in `ledger_bench.generator`, running ledger-py at `ledger-py.tag` | spec |
| OQ-B2 | Golden replay through `ledger-py rebuild` (same code as the job, no HTTP) | spec |
| OQ-B3 | Contract conformance = Schemathesis per backend against `openapi.yaml`; parity = goldens | user |
| OQ-B4 | Goldens layout as in §4.4; replay digest = SHA-256 over the per-table digests | spec |
| OQ-B5 | `max_connections=100`; pool 10 per process | spec |
| OQ-B6 | Request-path template: 10k customers × 1 account, $1,000,000 each | spec |
| OQ-B7 | Bench datasets use the golden scenario mix, scaled | spec |
| OQ-B8 | oha cross-check recorded under `cross_checks`, informational | spec |
| OQ-B9 | 2% oversized transfers as the known limit-rejection share; invalid if > 0.1% of responses are unexpected | spec |
| OQ-B10 | Direction per metric and summary rows as in §7 | spec |
| OQ-B11 | `frontend/`, `compose.yaml`, `ledger_bench/` | spec |
| OQ-B12 | `VITE_BACKENDS=name=url,…` | spec |
| OQ-B13 | 3 retries after 250 ms / 500 ms / 1 s; honour `Retry-After` | spec |
| OQ-B14 | `/info.clock.now`; buttons +1 h and +24 h | spec |
| OQ-B15 | `golden.yml` inputs as in §10 | spec |
| OQ-S1 | `TransferReturned` references the return entry by `entry_id`; money moves only in `AccountCredited{return}` | user |
| OQ-S12 | A separate worker process; one rebuild at a time; second request 409 (ADR 0006) | user |
| OQ-S14 | CORS from `LEDGER_CORS_ORIGINS` (default `http://localhost:5173`) | user |
| OQ-S13 (revised) | Card numbers are never stored on events: `card_last4` + an HMAC-SHA256 fingerprint + key id; the first decision (full numbers on events) is withdrawn | user |
| §14 drafts | All accepted: request/response bodies, `/v1` for every path, beneficiary patterns (no ABA/Luhn checksum), `security: []`, the internal-code naming, nullable metadata, `effective_from` at midnight New York, the holiday observance rule, the results metric keys | spec |

**Still open:** nothing. The one-way door is the v1 event contract (see the ledger-py spec §17).
