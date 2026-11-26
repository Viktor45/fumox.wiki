# Two-Stage Health Checking System

<cite>
**Referenced Files in This Document**
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [meow.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs)
- [t1.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs)
- [clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/clash.rs)
- [speed.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs)
- [proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [app.toml](https://github.com/viktor45/fumox/blob/main/config/app.toml)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [meow-controller-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh)
- [probe handler](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/probe.rs)
- [probe.html](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/probe.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [System Architecture](#system-architecture)
3. [Setup and Configuration](#setup-and-configuration)
4. [Two-Stage Check Pipeline](#two-stage-check-pipeline)
5. [Probe Selection Strategy](#probe-selection-strategy)
6. [T1 Reachability Checks](#t1-reachability-checks)
7. [T2 Tunnel Verification](#t2-tunnel-verification)
8. [Quarantine Ladder and Recovery](#quarantine-ladder-and-recovery)
9. [Speed Traces and Diagnostics](#speed-traces-and-diagnostics)
10. [Failure Logging and Journaling](#failure-logging-and-journaling)
11. [Admin Panel Observability](#admin-panel-observability)
12. [Operational Examples](#operational-examples)
13. [Resource Tuning and Concurrency](#resource-tuning-and-concurrency)
14. [Troubleshooting](#troubleshooting)
15. [Conclusion](#conclusion)

## Introduction

The `fumox-probe` daemon is Fumox’s health-check engine. It runs independently from the web server, sharing one SQLite database and maintaining all proxy lifecycle state persistently. Its job is to answer a simple operational question: which proxies should be trusted for production traffic?

The answer is not decided by network reachability alone. The system uses two stages:

| Stage | Purpose | Result | Charges fail budget? |
|---|---|---|---|
| T1 | Direct TCP or TLS reachability | Proxy endpoint responds to connection and handshake | Yes |
| T2 | Real tunnel check through meow-rs | Proxy credentials, transport wrapper, gateway, and latency are exercised in a live proxy kernel | Yes |
| Unverified T2 attempt | A failed engine ping, rejected config, mid-batch failure, or unreachable REST API | Marks the cycle as unverified but does not judge the proxy | No |
| Speed/trace diagnostic | Download throughput and Cloudflare egress trace through the tunnel | Adds diagnostics; does not change proxy status | No |

A probe starts with `unknown`. A successful T1 can promote it to `alive`; a subsequent successful T2 promotes it to `ready`. Repeated failures climb the quarantine ladder until a proxy is quarantined, with increasingly spaced recovery attempts. If all recovery attempts are exhausted, the row becomes `removed`, which is terminal unless reinserted or reset.

```mermaid
flowchart TD
    Unknown["Unknown"] --> T1Pass["T1 pass<br/>TCP/TLS reachable"]
    Unknown --> SchemeSkip["Scheme cannot be checked<br/>stays Unknown"]
    T1Pass --> Alive["Alive"]
    T1Fail["T1 fails or T2 fails"] --> FailCount["Fail counter increases"]
    Alive --> T2Pass["T2 tunnel succeeds"]
    T2Pass --> Ready["Ready"]
    Ready --> T1OrT2Fail["T1 or T2 fails"]
    T1OrT2Fail --> FailedMaybeQuarantine{"Failed enough?"}
    FailedMaybeQuarantine -->|Yes| Quarantine["Quarantine"]
    FailedMaybeQuarantine -->|No| Alive
    Quarantine --> ReviveTry["Scheduled revive"]
    ReviveTry --> T2RevivePass["Recheck succeeds"]
    T2RevivePass --> ReviveNextStep{"Final step?"}
    ReviveNextStep -->|No| NextDelay["Wait longer"]
    ReviveNextStep -->|Yes| Removed["Removed"]
    nextDelay --> ReviveTry
```

**Diagram sources**
- [models.rs:1173-1280](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1173-L1280)
- [proxy row fields](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L200)

**Section sources**
- [user guide section 2](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1-L200)
- [models: `ProxyStatus`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1173-L1280)

## System Architecture

Fumox has three core processes plus one external helper:

| Component | Role | Relationship |
|---|---|---|
| `fumox-server` | Subscription ingestion, pipeline, HTTP API, admin panel | Writes sources, profiles, settings; reads proxy status |
| `sqlite_wal[(SQLite in WAL mode)]` | Single shared data store | Read by both binaries |
| `fumox-probe` | Health-check loop, quarantine scheduler, journal writer | Shares only probe-related writes behind an authorizer |
| `meow-rs` | mihomo/Clash-compatible proxy kernel used as a real tunnel test harness | Controlled exclusively via an authenticated REST API |

The probe does not install, start, or manage meow-rs. It connects to its REST API to:

- Check liveness with `GET /version`.
- Reload dynamically generated Clash YAML through `PUT /configs`.
- Measure delay per proxy through `GET /proxies/{name}/delay`.
- Observe listener ports through `GET /listeners`.
- Record memory usage through `GET /memory`.

The controller carries a bearer token that can rewrite the proxy kernel configuration, so its address is vetted strictly: loopback or private networks are allowed; public addresses are rejected at startup.

```mermaid
graph TB
    SUB["Subscription Sources"] --> SRV["fumox-server"]
    SRV --> DB[("SQLite")]
    PROBE["fumox-probe"] --> DB
    PROBE --> MEOW["meow-rs REST API"]
    SRV --> ADMIN["Admin Panel"]
    CLIENT["Proxy Client"] --> SRV
```

**Diagram sources**
- [user guide architecture overview](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1-L200)
- [meow client documentation](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L60)

**Section sources**
- [user guide section 2](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1-L200)
- [meow client module](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L60)

## Setup and Configuration

### Enabling the Probe

The probe is enabled when the `[probe]` section is configured and a dedicated process runs the `fumox-probe` binary. In the Docker Compose example, the probe container depends on both the server (for migrations) and meow-rs (for its REST API being healthy), then shares the data volume and the generated Clash config volume with the other services.

Important requirements:

- `[probe].sample_size` must be greater than zero.
- `[probe].cycle_interval_secs` must be greater than zero.
- The probe and the server must share the same SQLite path.
- For T2, `[meow].api_addr` must point to the running meow-rs controller host plus port.
- For T2, `[meow].config_path` must be an absolute path under a directory both containers mount at the same location.
- `[meow].test_url` must point to a resource reachable from inside the tunnel being tested; a plain HTTP URL would not prove a secure tunnel is working.

In Docker Compose, the defaults wire:

| Variable | Meaning |
|---|---|
| `FUMOX_MEOW__API_ADDR` | Container name `meow` with port `9090` |
| `FUMOX_MEOW__CONFIG_PATH` | Shared path `/shared/meow/meow.yaml` |
| `FUMOX_MEOW__API_TOKEN` | Bearer secret presented for every meow request |
| `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS` | Controls whether probes may dial non-public targets |

**Section sources**
- [compose probe service](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L200)
- [config schema default values](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L200)
- [user guide sections 8 and 10](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1-L200)

### Local Meow Service vs Remote Controller

A **local meow service** means the REST endpoint resolves to loopback or the compose network’s internal hostname. This is the normal path: the token travels only over the isolated network.

A **remote controller** is possible if the address resolves to a private network. DNS names are resolved before each tunnel batch, and any public result aborts resolution, preventing the bearer token from leaking to the internet. Public IP literals are rejected outright.

The meow-controller smoke script demonstrates the security requirement: the kernel refuses to start without a controller secret and rejects requests without a valid `Authorization: Bearer ...` header.

**Section sources**
- [controller scope validation](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L200)
- [controller smoke test](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L120)

## Two-Stage Check Pipeline

Each probe cycle follows a fixed four-pass order:

1. **Quarantine dues:** time-expired quarantine rows are promoted back into the queue for retry.
2. **Priority queue:** freshly inserted `unknown` proxies.
3. **T1 sampling:** TCP/TLS connectivity across unknown and alive rows.
4. **T2 tunnel verification:** a batch sent through the meow-rs REST API.

This order matters because later lanes consume output produced earlier. If a proxy was diagnosed during the priority queue or quarantine lane, it is handed off and not sampled again in the random T1 or T2 phases of the same cycle. Without this hand-off, duplicate diagnoses could increment the fail counter more than once per cycle.

```mermaid
flowchart TD
    Start["Cycle start"] --> Due["Run quarantine due rows"]
    Due --> Queued["Run priority queue for new proxies"]
    Queued --> T1Sample["Run T1 sample<br/>over unknown and alive"]
    T1Sample --> T2Batch["Run T2 batch through meow-rs"]
    T2Batch --> Rotate["Rotate probe journals"]
    Rotate --> Heartbeat["Write heartbeat and metadata"]
```

**Diagram sources**
- [cycle ordering in main probe driver](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)
- [queue depth read for coverage stats](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L200-L611)

**Section sources**
- [main module top-level documentation](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [run cycle function](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L611-L900)

## Probe Selection Strategy

### Quota Model

The probe does not use one global concurrency setting for every stage. Instead, a single configured quota, `[probe].sample_size`, is divided among independent lanes:

- Quarantine drain
- Coverage lanes (priority queue + random sample)
- Tunnel lanes (revival rows + T2 batch)

Within a group, the first lane takes up to half the group’s quota, leaving room for another lane. This prevents one lane from consuming the entire sampling target while others idle.

Every lane also checks a per-cycle wall-clock budget equal to 75% of `[probe].cycle_interval_secs`. This leaves one quarter of the period as a gap between cycles and lets the scheduler skip overlapping work. A hard outer timeout stops the entire cycle if one lane hangs.

### Priority Queue

Newly ingested proxies enter a `probe_requests` queue at source-refresh time. Its size is limited by `[ingest].refresh_check_limit`. At the beginning of each cycle, the probe drains this queue before the random sample.

The queue helps newly discovered proxies get an early verdict instead of waiting for random sampling to select them.

### Random Sample

After draining queued rows, the remaining capacity is filled by randomly selected rows in `unknown` and `alive` states. The selection avoids repeatedly picking already-covered rows within the cycle.

### T2 Recency Prioritization

The T2 batch prioritizes rows that have been absent from a successful tunnel check longest. This keeps “old” verified tunnels visible rather than letting recent successes starve stale ones forever.

Rows skipped entirely by meow-rs (for example, unsupported schemes) do not advance their recency timestamp, so they continue receiving T2 attention later.

```mermaid
flowchart TD
    Row["Proxy Row"] --> Unknown{"State is unknown<br/>or alive?"}
    Unknown -->|No| SkipRow["Not sampled in T1 phase"]
    Unknown -->|Yes| QueueCheck{"Is it in priority queue?"}
    QueueCheck -->|Yes| DrainQueue["Take from priority queue"]
    QueueCheck -->|No| RandomSample["Random selection"]
    DrainQueue --> Budget["Check cycle budget and remaining quota"]
    RandomSample --> Budget
    Budget --> Passed{"T1 passed?"}
    Passed -->|No| Failed["Fail counter, quarantine ladder"]
    Passed -->|Yes| Alive["Alive"]
```

**Diagram sources**
- [cycle budget and quotas](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L200-L350)
- [lane runner and hand-off](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L611-L900)
- [queue depth and probe selection logic](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L200)

**Section sources**
- [cycle quota model](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L200-L350)
- [probe repository queue semantics](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L200)

## T1 Reachability Checks

T1 answers the lower-layer question: can the probe establish the underlying connection expected by the proxy scheme?

### Protocol Choice

The check kind is derived from the stored protocol scheme and its parameters:

| Category | Behavior |
|---|---|
| Trojan, naive, AnyTLS | Always TLS because their credentials or framing live inside the encrypted session |
| Shadowsocks, snell | TCP only; obfuscation operates inside the tunnel, not as a separate handshake |
| Hysteria2, tuic, mieru | TCP-only candidates; tuic and mieru are excluded from probeable schemes for T2 |
| SOCKS5 | TLS if its entry explicitly requests it; otherwise TCP |
| vless/vmess | Depends on the canonical parameter predicate shared by the output encoders |

### Connection and Handshake

For TCP checks, the check is complete when a TCP connection succeeds. For TLS checks, a certificate verification-disabled handshake completes successfully. Certificate verification is intentionally disabled because many proxy endpoints use self-signed certificates; the goal is connectivity testing, not trust evaluation.

Hostnames are resolved once per cycle and restricted by an SSRF gate. Each target dials only the vetted IP addresses returned for that host, closing the DNS rebinding window between resolution and connection. All candidate IPs are tried concurrently, and the first success wins.

If the node carries an explicit SNI/server name, that name is used for the TLS handshake; otherwise the stored host is used. This is necessary when a proxy appears through a CDN or certificate issuer whose displayed name differs from the original backend host.

### Complexity Notes

- Resolution and dialing are concurrent across resolved addresses.
- TLS construction is initialized lazily once using `OnceLock`.
- Failures record every attempted address and reason, giving operators visibility into why a node died.

**Section sources**
- [T1 module documentation and check kind](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L1-L120)
- [target structure and dial plan](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L120-L240)
- [shared parameter predicates](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs#L1-L200)

## T2 Tunnel Verification

T2 answers the higher-layer question: can traffic flow through the proxy using the actual proxy kernel? Unlike T1, T2 sends configuration into a real engine, establishes a real tunnel, measures delay, and observes how the remote side responds.

### Batch Generation

For each proxy due in T2, the probe builds a synthetic Clash configuration entry with a deterministic name `fumox-{id}`. This makes it easy to map API responses back to database rows.

The generator:

- Drops insecure extra parameters such as custom TLS verifier toggles from the rendered batch.
- Refuses entries missing required credentials for schemes that need them.
- Injects only included rows into the generated list.
- Uses warnings rather than full debug logs so the proxy kernel’s log output remains readable.

Generated YAML is written to `[meow].config_path`, and the controller reloads it through `PUT /configs`.

### Delay Measurement

meow-rs exposes delay measurement through `GET /proxies/{name}/delay`. Responses are classified carefully:

- Success means the tunnel came up and latency was measured.
- `ProxyFailed` means the engine answered but reported a dead or unusably slow proxy.
- `ServiceUnavailable` means the engine itself refused, did not respond, rejected authentication, or gave malformed output. None of these is a proxy failure.

Only `ProxyFailed` charges the proxy’s fail budget.

### Engine Unavailability Handling

T2 is resilient to meow-rs outages. The client performs per-request retries before classifying an outcome as unavailable. Then, a batch-level guard tracks confirmed unavailability events:

- When a small number of blips occur, the rest of the batch continues.
- Once the unavailability threshold is reached, the remaining tasks skip the engine, are marked aborted, and are recorded as `t2_unverified`.
- At the end of the batch, one liveness ping determines whether the engine is truly down.
- If enough `ServiceUnavailable` outcomes survived retries, the backoff is engaged.

#### Backoff State

The backoff survives restarts by storing:

- `meow_retry_at`: earliest Unix second when T2 may try again.
- `meow_backoff_secs`: current backoff length.

On outage, the duration doubles up to `[meow].backoff_max_secs`. On recovery, the backoff resets to `[meow].backoff_initial_secs`.

```mermaid
stateDiagram-v2
    [*] --> Operational
    Operational --> Blip : "Few delayed checks"
    Blip --> Operational : "Engine works again"
    Operational --> Aborting : "Unavailability threshold reached"
    Blip --> Aborting : "Threshold reached"
    Aborting --> QuarantinePhase : "Rest of batch skipped"
    QuarantinePhase --> Engaged : "Batch ping confirms outage"
    Engaged --> Operational : "Engine answers and recovers"
```

**Diagram sources**
- [meow client outcomes and thresholds](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L200)
- [batch guard and decision flow](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)
- [backoff persistence and recovery](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L611-L900)

**Section sources**
- [clash batch generation](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/clash.rs#L1-L200)
- [meow client outcomes and status classification](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L200)
- [batch guard and T2 verdict collection](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)
- [context backoff management](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L611-L900)

## Quarantine Ladder and Recovery

Quarantine is progressive protection against noisy or flaky proxies. It begins after consecutive failed checks exceed `[probe].fail_limit`.

### Database Fields

| Field | Meaning |
|---|---|
| `status` | Current status including `unknown`, `alive`, `ready`, `quarantine`, `removed` |
| `fail_count` | Consecutive failed checks |
| `quarantined_at` | Time the proxy entered quarantine |
| `ladder_at` | Scheduled next recovery attempt |
| `ladder_step` | Which recovery step is pending: step zero is the first second chance |
| `last_alive_at` | Timestamp of last successful connectivity |
| `last_checked_at` | Last health check attempt |

### Ladder Behavior

The ladder is driven by scheduled recovery points, not only raw age. Each failed check either increments the counter and may schedule the next quarantine attempt or moves forward toward final removal.

A successful revival recheck does not always return immediately to `alive`. The implementation distinguishes ordinary coverage checks from quarantine revival steps, because revival rows carry a ladder step. A successful revival may demote the row closer to normal operation, while a failure escalates or removes it.

When the ladder reaches its final step, the row becomes `removed`. Removal is terminal from the probe’s perspective: it disappears from outputs. A feed can revive it automatically only if `[ingest].removed_as_unknown` is enabled; otherwise manual reset or reinsertion is required.

```mermaid
flowchart TD
    Fail["Consecutive checks exceed limit"] --> Schedule["Schedule ladder_at<br/>with min + jitter"]
    Schedule --> Wait["Wait until ladder_at"]
    Wait --> Revive{"Revive attempt"}
    Revive -->|Success| Promote{"Final ladder step?"}
    Promote -->|No| LowerStep["Move closer to normal"]
    Promote -->|Yes| MaybeRemove{"Still failing after recovery?"}
    MaybeRemove --> Remove["Removed"]
    Revive -->|Failure| Escalate["Advance ladder"]
    Escalate --> HigherDelay["Higher delay"]
    HigherDelay --> Wait
    LowerStep --> Wait
```

**Diagram sources**
- [proxy row quarantine fields](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L200)
- [status model](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1173-L1280)

**Section sources**
- [proxy row fields](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L200)
- [status definitions and transitions](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1173-L1280)
- [probe logging and lifecycle references](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)

## Speed Traces and Diagnostics

Beyond delay, the probe can optionally measure download speed and fetch a Cloudflare trace through the same pinned tunnel. These are observational: a failed attempt records diagnostics but does not alter proxy status.

### Pinned Listeners

meow-rs v0.29.0 snapshots listeners at startup, so the probe cannot add or retarget them via `PUT /configs`. Instead, the probe expects pre-started listeners with names starting with a known prefix. For each speed-capable lane:

1. Read active listeners from `GET /listeners`.
2. Filter listeners whose names match the expected prefix.
3. Sort the available ports numerically.
4. Generate a hot-reloadable rule pinning one listener port to the test proxy.
5. Run the download or trace fetch through that listener’s concrete port.

The fetch address is derived from the controller’s own host (already vetted) and the listener port, inheriting the same security assumptions.

### Speed Measurement

Speed uses a configurable payload size and a streaming ceiling. If the tunnel cannot deliver the full payload within the ceiling, the probe still returns an honest partial throughput instead of treating the whole attempt as a total failure. A connection grace period covers TCP setup and TLS overhead before the payload window ceiling applies.

The result is counted in the `probe_results` journal with kind `speed`, but does not affect lifecycle decisions.

### Trace Fetch

The trace fetch parses selected key-value fields, primarily:

- `ip`: egress IP, validated to remain a proper address literal.
- `colo`: data center code.
- `loc`: geographic region.
- `warp`: WARP state.

Unknown fields can be captured through a configured field list and stored in the row’s trace JSON. Invalid egress IP values are dropped to avoid repeatedly breaking the GeoIP backfill.

Trace failures also produce a `trace` journal entry but do not change status.

```mermaid
flowchart TD
    Ports["Read listeners"] --> Match["Match measurement listener names"]
    Match --> PortsOK{"Enough listeners?"}
    PortsOK -->|No| Degraded["Degrade to delay-only"]
    PortsOK -->|Yes| PinLane["Generate IN-PORT rule"]
    PinLane --> MeasureSpeed{"Speed measurement due?"}
    MeasureSpeed -->|Yes| StreamSpeed["Stream payload with ceiling"]
    MeasureSpeed -->|No| TraceCheck{"Trace update due?"}
    TraceCheck -->|Yes| FetchTrace["Fetch egress facts"]
    TraceCheck -->|No| Done["Keep existing trace facts"]
```

**Diagram sources**
- [clash listener detection](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/clash.rs#L200-L350)
- [speed implementation](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L1-L200)

**Section sources**
- [clash listener and port extraction](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/clash.rs#L200-L350)
- [speed and trace logic](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L1-L200)

## Failure Logging and Journaling

Every health check produces a row in `probe_results`, enabling history inspection even when the current status looks fine. The database migration file naming makes the timeline clear: the journal predates quarantine ladders, T2 recency, block-on-T2-failure behavior, updated-at indexes, fetch-log duration tracking, and speed traces.

| Journal Kind | Meaning | Affects status? |
|---|---|---|
| T1 | Direct connect or TLS outcome | Yes |
| `t2` | Tunnel verdict reached by the engine | Yes |
| `t2_unverified` | T2 engine could not render a verdict | No |
| `speed` | Download attempt through the tunnel | No |
| `trace` | Egress trace attempt | No |

### Error Safety

- Credentials are omitted from diagnostics.
- Raw probe errors are sanitized before storage where appropriate.
- Proxy-debug representations redact secrets even when printed.
- Engine bodies are bounded to prevent memory exhaustion.
- Failed retention runs record error text alongside timestamps, preserving the last successful rotation context.

### Unambiguous Fault Boundaries

The separation between `t2` and `t2_unverified` is important: an operator or automated watcher can distinguish “the proxy failed” from “the test engine failed.” A batch where every tunnel fails does not charge the fail ladder; it marks the batch as unverified because a fully failed batch is more likely a problem with the test endpoint or the injected configuration than with the proxies themselves.

**Section sources**
- [journal kinds](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L120)
- [proxy Debug redaction](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L200)
- [batch guard and unverified handling](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)

## Admin Panel Observability

The admin panel provides several views for diagnosing probe health:

### Dashboard Cards

| Card | Indicates |
|---|---|
| Total proxies | Sum across all statuses |
| Status badges | Count per `unknown`, `alive`, `ready`, `quarantine`, `removed` |
| Daemon heartbeat | Process alive, PID, version, staleness |
| meow-rs contact | Whether T2 controller is reachable and fresh |
| Memory usage | meow-rs RSS and optional percentage of OS limit |
| Quarantine queue depth | Pending recovery work |

### Backlog Banner

The backlog banner summarizes why the probe is behind. Factors include queue depth, capacity limits, heartbeat freshness, meow availability, and retained rows. It can suggest actionable adjustments such as raising concurrency or lowering cycle interval.

### Coverage Buckets

The coverage view splits proxies into groups such as:

- Never probed
- T1 only
- T2 only
- Both

This allows diagnosing whether failures come from direct connectivity or from the tunnel layer.

### SSE Streams

The admin page can subscribe to server-sent events for near-real-time updates, including backlog changes and heartbeat signals. Each stream is capped at ten minutes to prevent stalled clients from occupying admin connections indefinitely.

**Section sources**
- [probe handler view](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/probe.rs#L1-L200)
- [probe template card layout](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/probe.html#L1-L225)

## Operational Examples

### Enable the Probe

1. Ensure SQLite busy timeout is set so both processes can serialize writes.
2. Set `[probe].cycle_interval_secs` to a positive value.
3. Set `[probe].sample_size` to a positive value.
4. Set `[probe].fail_limit` to the number of consecutive failures expected before quarantine.
5. Start a `fumox-probe` process pointing at the shared database and config.
6. Verify the dashboard shows a live heartbeat.

Under Docker Compose, the probe service depends on the server’s health and the meow service’s health.

**Section sources**
- [compose probe wiring](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L200)
- [default configuration table](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L200)
- [database busy timeout requirement](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L200)

### Trigger a Manual Probe

If newly added proxies are not reaching the T1 sample quickly, rely on the priority queue first: ensure `[ingest].refresh_check_limit` is large enough that new unknown proxies are enqueued. For urgent cases:

- Refresh or reload the affected source to enqueue new rows.
- Use the admin panel’s probe page to observe queue backlog and suggested improvements.
- Inspect the per-proxy history to see whether T1 succeeded but T2 failed.
- Reset a terminal `removed` row only if the issue is resolved externally and you want it rechecked.

There is no universal “ping one proxy” endpoint documented here; diagnosis flows through ingestion queuing, admin backlog, and journal inspection.

**Section sources**
- [ingestion refresh limit](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L200)
- [admin backlog explanation](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/probe.html#L1-L120)

### Diagnose Persistent T1 Failures

Symptoms:

- Status stuck at `unknown` or `alive` with repeated T1 failures.
- Multiple attempted IP addresses recorded.
- SNI mismatch or certificate-related failure.

Likely causes:

- Wrong host or port in the subscription.
- Hostname blocked by SSRF policy.
- DNS returning unexpected addresses.
- TLS SNI expectation differing from stored host.

Use the journal’s error text. The probe records the checked address and its reason, including failures on alternate IPs.

**Section sources**
- [T1 address vetting and dial strategy](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L120-L240)

### Diagnose Persistent T2 Failures

Symptoms:

- T1 passes but status falls back from `ready` to `alive`.
- Admin shows meow-rs as stale or unreachable.
- Batch counts many `t2_unverified` rows.

Likely causes:

- Missing or wrong `FUMOX_MEOW__API_TOKEN`.
- Out-of-process conflict over the Clash YAML file.
- Engine configuration rejected by meow-rs.
- Test URL not reachable through the tunnel.
- DNS resolving the controller to a public IP.
- Listener ports missing, meaning speed traces were not triggered.

First verify the controller smoke test passes: correct rejection of unauthenticated and wrong-token requests, and acceptance of the configured secret.

Then inspect:

- Whether `/version` responds with the token.
- Whether the controller secret is configured only on the kernel.
- Whether the generated YAML is writable at the shared path.
- Whether listeners expose enough measurement ports for the intended speed load.

**Section sources**
- [controller smoke test](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L120)
- [meow auth and response classification](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L200)
- [config path validation](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L900-L1100)

### Understand False Negatives

A “false negative” means a proxy is judged unhealthy despite being usable.

Common probe-side reasons:

| Scenario | Why It Happens |
|---|---|
| Self-signed TLS | T1 disables verification, so handshake success is expected, but backend routing or credential problems still cause T2 failure |
| Slow endpoint | Timeout shorter than endpoint responsiveness can charge the fail budget |
| Flaky meow-rs endpoint | Transient delays cause `ServiceUnavailable`; multiple events arm the engine-backoff gate |
| Full batch failure | Entire batch stamped `t2_unverified` and never charges proxy failures |
| Unsupported scheme for T2 | tuic/mieru stay `unknown` because they are UDP-only without T2 support |

A false-negative scenario does not automatically mean misbehavior; often it indicates the proxy requires a stronger test than the currently configured timeouts can tolerate.

**Section sources**
- [scheme probe capability](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1173-L1280)
- [meow outcome classification](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L200)
- [batch refusal of a fully failed batch](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)

## Resource Tuning and Concurrency

### Recommended Defaults

| Setting | Guidance |
|---|---|
| `cycle_interval_secs` | Keep enough spacing between cycles that the 75% budget finishes normally |
| `sample_size` | Larger samples improve coverage but increase disk I/O and per-row journal growth |
| `concurrency` | Increase only if the CPU, network, and SQLite busy timeout allow it |
| `fail_limit` | Low values quarantine faster but can quarantine flappy nodes prematurely |
| `recheck_delays_secs` | Longer recovery intervals reduce pressure on weak endpoints |
| `database.busy_timeout_ms` | Must be nonzero when server and probe share the file |
| `meow.backoff_initial_secs` | Shorter initial backoff retries sooner; longer protects the operator from rapid recovery spam |
| `meow.backoff_max_secs` | Upper bound of exponential pause on engine outage |

### Balancing Frequency Against Resources

The probe is deliberately conservative:

- Cycle work is capped at 75% of the period.
- Overlapping cycles are rejected by the outer scheduler timeout.
- Lane quotas divide sampling across quarantine, coverage, and tunnel phases.
- Engine outages stop expensive tunnel tests and fall back to T1.
- Retention rotations keep journals from growing without bounds.
- The admin backlog banner exposes insufficient capacity.

If the backlog suggests low concurrency, increase `[probe].concurrency`. If the SQLite database reports `SQLITE_BUSY`, increase `[database].busy_timeout_ms` before increasing concurrency. If meow-rs restarts frequently, tune the backoff so probe cycles do not hammer it on recovery.

**Section sources**
- [cycle budget](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)
- [quota division](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L200-L350)
- [database busy timeout note](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L200)
- [config validation for meow backoff bounds](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L200)

## Troubleshooting

### Problem Categories

| Area | Symptom | First Check |
|---|---|---|
| Startup | Crash reading config | Print effective config and verify paths |
| Database | `SQLITE_BUSY` | Confirm nonzero `busy_timeout_ms` and shared path |
| Controller | T2 never starts | Validate address format, token, and smoke test |
| Config Path | Every cycle writes a path error | Make the path absolute and ensure the parent exists |
| Network | Many T1 failures | Inspect resolver, SSRF policy, SNI, and port |
| Tunnel | T1 passes, T2 fails | Inspect `/proxies/{name}/delay` classifications |
| Engine Down | Many `t2_unverified` | Check meow last-contact stamp and backoff state |
| History | Growing databases | Confirm retention stamps and row counters |
| Status Stuck | `unknown` for long time | Check probe heartbeat, coverage buckets, and backlog |

### Interpreting Status Transitions

| Transition | Typical Meaning |
|---|---|
| `unknown` → `alive` | Direct TCP/TLS reachable, no recent successful tunnel check |
| `alive` → `ready` | Recent T2 tunnel success |
| `ready` → `alive` | T1 or T2 failed afterward |
| `*` → `quarantine` | Consecutive failures exceeded threshold |
| `quarantine` → `alive` or nearer normal | Successful recovery ladder step |
| `quarantine` → `removed` | Final ladder step failed |
| `removed` → `unknown` | Either feed resurrection setting enabled or admin reset occurred |

### Recovering After Engine Outage

When meow-rs is down:

1. Avoid resetting the probe or restarting aggressively; the restart-safe backoff mirrors paused state into SQLite.
2. Fix the controller access problem: token, bind address, network policy, or config path.
3. Confirm `/version` responds to a properly authorized request.
4. Watch the meow-rs contact card turn alive and the dashboard indicate renewed cycles.
5. Expect backoff to recover to its initial configured length, not jump immediately from a long outage pause without recovery confirmation.

**Section sources**
- [backoff persistence](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L611-L900)
- [admin heartbeat and meow cards](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/probe.html#L1-L150)
- [controller smoke validation](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L120)

## Conclusion

Fumox’s two-stage health checker separates surface-level connectivity from end-to-end proxy usefulness. T1 is inexpensive and fast; T2 is stricter and more realistic because it exercises credentials, protocols, and latency through a real proxy kernel. The design prioritizes operational safety:

- Engine outages do not poison proxy histories.
- Batch failures are categorized clearly.
- Quarantine escalates gradually.
- Recovery is rescheduled rather than retried blindly.
- Diagnostic information stays readable and credential-safe.
- Restart-safe metadata preserves quarantine timing and engine backoffs.

Operators should start with reasonable defaults, confirm the admin panel sees a live probe and a reachable meow controller, watch coverage buckets rather than just individual statuses, and adjust concurrency, sampling, and timeouts based on backlog recommendations and database load. This produces a steady health picture that evolves reliably as subscriptions, destinations, and proxy kernels change.