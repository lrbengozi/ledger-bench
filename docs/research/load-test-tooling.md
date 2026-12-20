# Research: load-test tooling and metrics capture

Resolves issue #16 (child of map #1). Researched 2026-12-20 against primary sources; each claim cites its source. Points marked **[unverified]** are from general knowledge and were not confirmed in a primary source during this research.

## Question

Which load generator fits (k6, Locust, Vegeta, wrk2/oha, Postman performance runs), given open-model arrival rates, HDR latency percentiles (p50/p95/p99) and coordinated-omission correction? How should per-container CPU/mem be captured, and what makes runs repeatable on one macOS machine running docker-compose? How should batch jobs (replay/EOD, Python vs Rust/PyO3) be timed?

## Gist

Use **k6** with the `constant-arrival-rate` / `ramping-arrival-rate` executors as the main load generator: it is open-model, makes scripting Idempotency-Key retries easy, and `handleSummary()` writes JSON for the results page. Treat `dropped_iterations > 0` as an invalid run. Cross-check one scenario with **oha `--latency-correction`** or **wrk2**, which do correct for coordinated omission with HdrHistogram output. Read CPU/mem from **cgroup v2 files** (`cpu.stat`, `memory.peak`) inside the Docker Desktop VM, and use `docker stats --no-stream --format json` as a cheap sampled view. Time batch jobs in-process: wall clock (`perf_counter_ns`), CPU time (`getrusage`, which includes Rust threads), and peak RSS (`ru_maxrss` or cgroup `memory.peak`).

## 1. Coordinated omission: what to require

- Coordinated omission (CO), a term from Gil Tene, happens when the load generator unintentionally syncs with the system under test, skips the slow periods and so under-reports latency. A fix needs two things: (a) a schedule that keeps firing requests on time, and (b) latency measured from each request's *intended* send time ([ScyllaDB, "On Coordinated Omission"](https://www.scylladb.com/2021/04/22/on-coordinated-omission/)).
- In a closed model, a new iteration starts only when the last one finishes. Slow responses therefore lower the arrival rate. k6's docs say: "In some testing literature, this problem is known as coordinated omission" ([k6 open vs closed](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)).
- The effect is large. In wrk2's README example, p99 is **1.27 s corrected vs 6.04 ms uncorrected** ([wrk2](https://github.com/giltene/wrk2)). In ScyllaDB's YCSB example, p99 is 249 µs closed-loop vs about 665 ms corrected ([ScyllaDB](https://www.scylladb.com/2021/04/22/on-coordinated-omission/)).
- HdrHistogram offers after-the-fact correction: `recordValueWithExpectedInterval()` adds synthetic samples when a value exceeds the expected interval. Precision is set as a number of significant digits ([HdrHistogram](https://github.com/HdrHistogram/HdrHistogram)).

## 2. Tool comparison

| | Arrival model | CO handling | Percentile output | Idempotency-Key retry scripting | JSON output | Overhead / notes |
|---|---|---|---|---|---|---|
| **k6** | Open via `constant-arrival-rate` / `ramping-arrival-rate`; closed via `constant-vus` etc. ([docs](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)) | Load side: iterations "start independently of system response" ([executor](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/)). When VUs run out, iterations are **dropped**, not queued, and counted in `dropped_iterations` ([metrics ref](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/)). Latency runs from actual send, not intended send. | Configurable `summaryTrendStats` (p(50), p(95), p(99), ...) ([end-of-test](https://grafana.com/docs/k6/latest/results-output/end-of-test/)). Not HDR as far as the docs say. Trend percentiles come from stored samples **[unverified]**. | JS: build headers per request and repeat the same key on retry. Tags split metrics per scenario or endpoint. | `handleSummary(data)` → `'summary.json': JSON.stringify(data)` ([custom summary](https://grafana.com/docs/k6/latest/results-output/end-of-test/custom-summary/)); per-sample NDJSON via `--out json=x.gz` ([json output](https://grafana.com/docs/k6/latest/results-output/real-time/json/)) | Go runtime that uses all cores. About 1-5 MB per VU. Keep at least 20% of the generator idle. `discardResponseBodies` lowers overhead ([large tests](https://grafana.com/docs/k6/latest/testing-guides/running-large-tests/)) |
| **Locust** | Effectively closed: users loop tasks plus `wait_time`. "Wait time can only constrain the throughput, not launch new Users" ([locustfile](https://docs.locust.io/en/stable/writing-a-locustfile.html)) | None mentioned in docs | Rounds response times to about 2 significant digits by default. Percentiles use a 10 s window ([config](https://docs.locust.io/en/stable/configuration.html)) | Python, so this is easy | `--json` final stats to stdout; `--csv`, `--csv-full-history` ([config](https://docs.locust.io/en/stable/configuration.html)) | About 16k RPS per core with FastHttpUser and 4k with HttpUser, measured on an M1. Needs one process per core ([perf](https://docs.locust.io/en/stable/increase-performance.html)). It is Python, so it competes for CPU with the Python system under test on the same machine. |
| **Vegeta** | Open, constant `-rate`. `-rate=0 -max-workers=N` gives closed ([README](https://github.com/tsenart/vegeta)) | README: "Avoids nasty Coordinated Omission" | `report -type=hdrplot`, `hist`, text | Static targets only: per-target headers and body in the JSON targets format. No logic, so no conditional retry. You would pre-generate targets with a duplicate key. | `report -type=json` (durations in ns) | Go, low overhead |
| **wrk2** | Open, constant `-R` | Measures from the *scheduled* send time. `--u_latency` also prints uncorrected values ([wrk2](https://github.com/giltene/wrk2)) | HdrHistogram, full percentile spectrum (`--latency`) | Lua `request`/`response` hooks. Possible but awkward. | No native JSON. You format it yourself in the Lua `done()` hook. | C, lowest overhead. Unmaintained since about 2019 **[unverified]**. |
| **oha** | Open with `-q` QPS | `--latency-correction` "to avoid coordinated omission problem" (needs `-q`) ([oha](https://github.com/hatoo/oha)) | Percentiles in summary | `-H` static headers only | `--output-format json` | Rust, low overhead. Good as a CO cross-check. |
| **Postman perf** | Closed: each VU loops the collection in order. Profiles are fixed, ramp, spike and peak ([docs](https://learning.postman.com/docs/collections/performance-testing/performance-test-configuration/)) | None documented | avg, p90, p95, p99, error %, RPS | Pre-request scripts. These reduce achievable VUs. | No documented JSON export. Live CLI metrics need a paid plan. | Electron/Node runtime that warns or stops near local resource limits. Suggests starting with 10-20 VUs. |

**Takeaways**

- Only wrk2 and oha (with `--latency-correction`) correct latency against the intended schedule. Vegeta claims to avoid CO by keeping the schedule.
- k6 keeps the open-model schedule but is *queueless*: it drops iterations it cannot start. That is valid only when `dropped_iterations == 0`. Size `preAllocatedVUs`/`maxVUs` large enough (about `rate × p99 latency × 2`), and fail the run with a threshold if any iteration is dropped.
- Locust and Postman are closed-model. Their percentiles will hide the queueing behaviour we want to compare. Postman can still serve as a smoke or functional check of the shared collection, not as the benchmark.
- k6 is the only open-model option that can also script the idempotent-retry scenario: send `POST /transfers` with key K, simulate a timeout or retry, send again with K, and assert the same transfer id and fee.

## 3. CPU/mem capture per container

| Option | What it gives | Caveats |
|---|---|---|
| `docker stats --no-stream --format json` | Snapshot of `CPUPerc` and `MemUsage` per container. On cgroup v2, memory excludes `inactive_file` ([docker stats](https://docs.docker.com/reference/cli/docker/container/stats/)) | It is a sampled snapshot, and CPU % is relative to the VM's CPUs, not the Mac's. Poll every 1 s from a script to get a time series. Cheap. |
| cgroup v2 files | `cpu.stat` `usage_usec`/`user_usec`/`system_usec` (cumulative, includes descendants), `nr_throttled`; `memory.current`, **`memory.peak`** (max since creation or reset), `memory.stat` ([kernel cgroup-v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)) | Most accurate. Read the delta of `usage_usec` across the measured window to get CPU-seconds per run, and `memory.peak` to get peak memory. On macOS these exist only inside the Docker Desktop Linux VM, so read them from inside the container (`/sys/fs/cgroup/...`) or from a privileged sidecar. Check `nr_throttled` to detect when `--cpus` limits distort results. |
| cAdvisor | Daemon that exports per-container stats (REST API and web UI) ([cAdvisor](https://github.com/google/cadvisor)) | Needs privileged mounts of host `/sys` and `/var/lib/docker`. Under Docker Desktop these mounts point into the VM, so whether it works there is **[unverified]**. Adds its own CPU cost. Overkill here unless Prometheus/Grafana is already running for OTel (ticket on observability). |
| psutil in-process | Process RSS and CPU times | Per process only, and blind to Postgres. Use it for batch jobs, not containers. |

**Recommendation:** have a small `bench/collect.py` sidecar read the cgroup v2 `cpu.stat` and `memory.peak` of each service at window start and end. Log `docker stats` at 1 s intervals for a chart. Report CPU-seconds per 1k requests for each backend; this metric is fairer than CPU %.

## 4. Repeatability on one macOS machine

- **Everything runs in one Linux VM.** Docker Desktop's CPU and memory limits cap the VM, and containers share that allocation. Memory defaults to 50% of host RAM ([Desktop settings](https://docs.docker.com/desktop/settings-and-maintenance/settings/)). Fix and record these values (vCPU, RAM, VMM type: Docker VMM vs Apple Virtualization) in each result file.
- **Pinning is to VM vCPUs, not Mac cores.** `--cpuset-cpus` / compose `cpuset` limits a container to specific CPUs, and `--cpus` is a CFS quota ([resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)). Inside Docker Desktop these are the VM's vCPUs. macOS gives no way to pin vCPUs to P-cores or E-cores **[unverified; Apple does not document a pinning API for this]**. Expect P-core/E-core scheduling noise, and compensate with repeats.
- **Split the cpusets.** For example, with an 8-vCPU VM: k6 on `0-1`, the backend under test on `2-4`, Postgres on `5-7`. Use the same split for both backends. Only one backend runs at a time, and the other is stopped.
- **Run the load generator inside the compose network**, on its own cpuset. Traffic from the Mac host to a published port goes through Docker Desktop's backend proxy and into the VM ([networking](https://docs.docker.com/desktop/features/networking/)). That adds a hop and host-side CPU that would be counted against neither container.
- **Warmup.** Run a 30-60 s discarded warmup at the target rate (JIT-free Python still has connection pools, Postgres buffer cache and prepared statements to warm). Then run a measured window, such as 3-5 minutes. Use separate k6 scenarios with `startTime`, or tag the warmup and exclude it from thresholds.
- **Reset state.** Use the same seed dataset for each run (restore a template DB or `pg_dump` snapshot) and run `VACUUM ANALYZE` before measuring.
- **Repeat.** Do at least 5 runs per configuration in alternating order (A, B, A, B, ...). Report the median of each percentile and the spread. Discard a run whose k6 `dropped_iterations > 0`, whose generator CPU exceeds 80% ([k6 guidance](https://grafana.com/docs/k6/latest/testing-guides/running-large-tests/)), or that shows `nr_throttled` growth where no limit was intended.
- **Host hygiene.** Plug into AC power, close other apps, and turn off Spotlight indexing of the repo. Record macOS version, chip and Docker Desktop version. These checks are not enforceable, so record them in run metadata.
- **Find the knee, then compare.** Step the arrival rate up (ramping-arrival-rate) to find each backend's saturation point. Then compare at a fixed rate below both knees, since open-model latency above the knee is just queue growth.

## 5. Timing batch jobs (replay / EOD)

These are CPU-bound and run in-process, so load-generator metrics do not apply. Measure inside the job runner around the engine call:

- **Wall clock:** `time.perf_counter_ns()` is the highest-resolution clock and includes sleep ([Python time](https://docs.python.org/3/library/time.html)).
- **CPU time:** `time.process_time_ns()` gives user plus system time for the whole process, across all threads ([Python time](https://docs.python.org/3/library/time.html)). Prefer `resource.getrusage(RUSAGE_SELF)` `ru_utime`/`ru_stime` ([Python resource](https://docs.python.org/3/library/resource.html)) to split user from system time. Both count Rust worker threads (rayon) started from PyO3. PyO3 code should release the GIL with `py.detach(...)` around parallel work ([PyO3 parallelism](https://pyo3.rs/main/parallelism)). A **CPU/wall ratio** above 1 shows parallelism, and that ratio is a key number when explaining Rust vs Python results.
- **Peak RSS:** `ru_maxrss`. Units differ by platform: kilobytes on Linux, bytes on macOS **[unverified; the Python docs defer to getrusage(2)]**. The jobs run in Linux containers, so treat it as KB. Cross-check with the container's cgroup `memory.peak`. That figure includes page cache, so a fresh container per run gives a clean peak.
- **DB vs compute split:** time the phases separately (load events from Postgres, compute in the engine, write results). Use the OTel spans from the observability ticket so bench results can explain whether time went to DB or CPU.
- **Protocol:** fixed event-store fixture sizes (for example 10^5, 10^6 and 10^7 events), one warm run discarded, then at least 5 measured runs, reporting median and min. Run each in a fresh container with the same cpuset and `--cpus` for the Python and Rust engines. Note that Rust with rayon will use every CPU in its cpuset, so state the core count in the result.
- Emit one JSON line per run (`{job, engine, events, wall_ns, cpu_user_s, cpu_sys_s, maxrss_kb, cgroup_mem_peak, cpuset, git_sha}`) for the results page.

## 6. Results-page format

Normalize everything into one `results/<run-id>.json`:

- k6 `handleSummary` output, keeping only `http_req_duration` p50/p95/p99/max per tag, `http_reqs` rate, `http_req_failed`, `dropped_iterations` and `checks`.
- cgroup deltas per service.
- Run metadata: Docker Desktop vCPU and RAM, VMM, cpusets, git SHAs, rate, duration, and warmup.
- Optionally, oha/wrk2 corrected HDR percentiles for the cross-check scenario.

The React results page (spec c) then reads only this schema, never tool-native formats.

## Recommendation

1. **k6** is the primary tool: arrival-rate executors, a threshold `dropped_iterations: ['count==0']`, the Idempotency-Key retry scenario written in JS, and `handleSummary` → JSON. Run it in a compose `bench` profile container with its own cpuset.
2. **oha `-q R --latency-correction --output-format json`** (or wrk2) serves as a CO-corrected cross-check on one read and one write endpoint. If k6 and oha p99s disagree badly near saturation, believe the corrected one.
3. **Do not use Locust or Postman** for benchmark numbers, since both are closed-model and Locust is coarse-grained and Python-hosted. Postman can stay as a contract smoke test.
4. **For CPU/mem**, read cgroup v2 `cpu.stat` deltas and `memory.peak` per service and sample `docker stats` at 1 s for charts. Skip cAdvisor unless the OTel/Prometheus stack is already there.
5. **For repeatability**, fix and record the Docker Desktop VM size, use disjoint cpusets for the generator, the backend and Postgres, discard the warmup, reset the DB, run at least 5 alternating runs and report medians, and invalidate runs with dropped iterations or a saturated generator.
6. **For batch jobs**, record in-process `perf_counter_ns`, `getrusage` user/sys, `ru_maxrss` and cgroup `memory.peak`, plus OTel phase spans, all emitted as JSON lines.

## Unverified / open

- How k6 computes Trend percentiles internally (exact samples vs sketch). The docs do not say.
- Whether cAdvisor runs correctly under Docker Desktop on macOS.
- Whether wrk2 is still maintained.
- `ru_maxrss` units per platform (from the getrusage(2) man page, not the Python docs).
- That macOS offers no P-core/E-core pinning for the Docker VM.
