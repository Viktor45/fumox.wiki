# Health States and Verification

<cite>
**Referenced Files in This Document**
- [crates/fumox-core/src/repo/probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/repo/proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [crates/fumox-probe/src/t1.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs)
- [crates/fumox-probe/src/meow.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs)
- [crates/fumox-probe/src/speed.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
Fumox implements a two-stage health verification system that separates lightweight reachability testing from end-to-end tunnel validation. The daemon (`fumox-probe`) cycles through four phases: recheck quarantined proxies, drain a priority queue of newly discovered proxies, sample `unknown`/`alive` proxies with T1 checks, and exercise real protocol tunnels through meow-rs for T2 checks.

The state machine is centered on five statuses:
- **Unknown**: not checked yet or explicitly reset.
- **Alive**: TCP/TLS reachable, but lacking a fresh successful T2 tunnel check.
- **Ready**: latest successful T2 tunnel check confirmed an end-to-end tunnel.
- **Quarantine**: failed repeatedly and is waiting on a recovery ladder.
- **Removed**: terminal state after recovery-ladder exhaustion or explicit admin removal.

T1 performs direct network probing; T2 exercises the same proxy protocol over an HTTP/HTTPS/SOCKS-like transport managed by meow-rs. Both stages produce durable records in `probe_results`, preserving timestamps, latency metrics, probe kind, and error details.

## Project Structure
The health system spans two crates:
- `fumox-core`: domain models, configuration-backed heuristics, SQLite repository contracts, and persistence mapping.
- `fumox-probe`: executable cycle scheduler, T1 implementation, and meow-rs integration.

```mermaid
graph TB
    Admin["Admin Server"]
    DB[("SQLite Database")]
    Probe["Probe Daemon<br/>Cycle Scheduler"]
    T1["T1 Layer<br/>TCP/TLS Dial"]
    Meow["Meow-rs REST API"]
    Tunnel["Real Protocol Tunnel<br/>vless/vmess/etc."]
    Speed["Speed Trace<br/>Optional Measurement"]

    Admin --> DB
    Probe --> DB
    Probe --> T1
    Probe --> Meow
    Meow --> Tunnel
    Meow --> Speed
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-core/src/models.rs:80-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L140)
- [crates/fumox-probe/src/t1.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L1-L35)
- [crates/fumox-probe/src/meow.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L40)
- [crates/fumox-probe/src/speed.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L1-L25)

**Section sources**
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-core/src/models.rs:80-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L140)

## Core Components
| Component | Responsibility |
|---|---|
| `ProxyStatus` | Five-step lifecycle enum shared by server and probe. |
| `ProbeResultEntry` | Single attempt record in `probe_results`, including kind, result, timestamp, duration, and error. |
| T1 layer | Decides whether a check should be plain TCP or TLS based on protocol scheme and parameters; dials vetted addresses concurrently. |
| Meow client | Talks to the external controller’s REST endpoints for liveness, config reload, listener discovery, delay tests, memory snapshots, and speed/trace measurements. |
| Probe cycle | Coordinates quarantine dues, priority queue draining, T1 sampling, T2 batch execution, backoff management, speed/trace work, and retention rotation. |
| Backlog model | Pure diagnostic model used by the admin interface to estimate drain time and suggest tuning. |

**Section sources**
- [crates/fumox-core/src/models.rs:80-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L140)
- [crates/fumox-core/src/repo/probe.rs:280-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L280-L320)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-probe/src/t1.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L1-L35)
- [crates/fumox-probe/src/meow.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L40)

## Architecture Overview

### Health State Machine

```mermaid
stateDiagram-v2
    [*] --> Unknown : "ingested"
    Unknown --> Alive : "T1 succeeds"
    Alive --> Ready : "latest T2 check succeeds"
    Alive --> Quarantine : "consecutive T1 failures >= limit"
    Ready --> Alive : "latest T2 check fails"
    Quarantine --> Unknown : "second chance or ladder revival succeeds"
    Quarantine --> Removed : "recheck ladder exhausted or bulk admin action"
    Unknown --> Removed : "admin removal"
    Alive --> Removed : "admin removal"
    Ready --> Removed : "admin removal"
```

Key rules visible in the code:
- A T1 success targets `alive`, not `ready`; only a successful T2 promotion sets `ready`.
- A failed T2 demotes `ready` to `alive`.
- Consecutive T1 failures trigger quarantine once the fail limit is reached.
- Quarantine entries are rescheduled using a second chance followed by a recheck ladder.
- Terminal removal happens via ladder exhaustion or explicit administrative transitions.

**Diagram sources**
- [crates/fumox-core/src/models.rs:80-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L140)
- [crates/fumox-probe/src/main.rs:1305-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1305-L1405)
- [crates/fumox-probe/src/main.rs:3024-3130](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L3024-L3130)
- [crates/fumox-core/src/repo/proxies.rs:3357-3500](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3357-L3500)

**Section sources**
- [crates/fumox-core/src/models.rs:80-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L140)
- [crates/fumox-probe/src/main.rs:1305-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1305-L1405)

## Detailed Component Analysis

### T1 Probing: Direct TCP/TLS Reachability

#### Design Intent
T1 is a fast reachability gate. It validates that the target host/port responds and, when required by the protocol, completes a TLS handshake. Certificate validation is intentionally disabled because most proxy endpoints use self-signed or synthetic certificates; the intent is transport connectivity, not certificate trust.

#### Check Kind Selection
The probe chooses TCP or TLS according to protocol semantics:
- TLS-only protocols such as Trojan, Naive, and AnyTls use TLS.
- Plain TCP applies to Shadowsocks, Snell, Hysteria2, TUIC, Mieru, and conditional SOCKS5.
- vless/vmesh follow a shared parameter predicate controlling whether the wire form carries credentials inside TLS.

#### Concurrent Address Resolution
A vetted list of resolved addresses is dialed in parallel. The first address to connect wins; other outstanding dial futures are cancelled. This reduces tail-latency at the cost of temporarily opening multiple sockets, with the overall operation clamped by per-check timeouts.

#### Timeouts and Failure Reason Reporting
- Each check applies a separate TCP connection timeout and TLS handshake timeout.
- On success, elapsed wall-clock time is stored as `latency_ms`.
- On failure, a human-readable reason is sanitized before being recorded in `probe_results.error`.

#### State Transitions After a T1 Result
A successful T1 sets the proxy to `alive`. A failed T1 increments the consecutive failure count and may move the row into quarantine once the configured limit is reached. Unlike T2 failures, a regular T1 failure does not set the “T2 suppression” flag because a closed TCP/TLS port does not imply a failed protocol tunnel.

```mermaid
flowchart TD
    Start["Start T1 check"] --> Decide["Choose TCP or TLS based on scheme<br/>and node parameters"]
    Decide --> Resolve["Resolve target and SSRF-gate addresses"]
    Resolve --> VetCheck{"Address rejected?"}
    VetCheck -->|Yes| Block["Record blocked check<br/>and charge regular failure"]
    VetCheck -->|No| DialAll["Dial all vetted addresses concurrently"]
    DialAll --> FirstSuccess{"Any connection succeed?"}
    FirstSuccess -->|Yes| Handshake{"TLS requires handshake?"}
    Handshake -->|No| Success["Record success, latency_ms, status=alive"]
    Handshake -->|Yes| VerifyDone{"Handshake completes?"}
    VerifyDone -->|Yes| Success
    VerifyDone -->|No| Fail["Sanitize error,<br/>record failure, charge fail counter"]
    FirstSuccess -->|No| Fail
    Block --> End["End"]
    Success --> End
    Fail --> End
```

**Diagram sources**
- [crates/fumox-probe/src/t1.rs:35-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L35-L100)
- [crates/fumox-probe/src/t1.rs:100-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L100-L160)
- [crates/fumox-probe/src/t1.rs:160-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L160-L220)
- [crates/fumox-probe/src/main.rs:1290-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1290-L1405)

**Section sources**
- [crates/fumox-probe/src/t1.rs:1-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L1-L220)
- [crates/fumox-probe/src/main.rs:1290-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1290-L1405)

### T2 Probing: Tunnel-Level Verification Through Meow-rs

#### Purpose
T2 confirms that a proxy can be used through meow-rs’ test path. This catches problems invisible to T1, such as bad credentials, unsupported protocol parameters, upstream routing issues, endpoint misconfigurations, or broken tunnel behavior even though the underlying port is open.

#### Meow-rs Integration Model
The probe uses the external controller REST API for:
- Liveness checks (`/version`).
- Hot-reload of generated Clash YAML.
- Listener enumeration (required for pinning download speeds through a specific port).
- Delay tests (`GET /proxies/{name}/delay`).
- Memory monitoring (`/memory`).

#### Verdict vs Engine Fault
The distinction is central:
- `ProxyFailed`: the engine completed the check and decided the proxy is unusable. This charges the fail budget.
- `ServiceUnavailable`: meow-rs is down, refuses the request, or cannot judge the proxy. This never charges the proxy and instead drives backoff or marks the attempt unverified.

```mermaid
sequenceDiagram
    participant Cycle as "Probe Cycle"
    participant Client as "MeowClient"
    participant Controller as "meow-rs REST API"
    participant DB as "SQLite"

    Cycle->>Cycle: select T2 candidates
    Cycle->>Controller: GET /version
    alt Liveness fails
        Cycle->>DB: insert t2_unverified
        Cycle->>Cycle: backoff_engine()
        Cycle-->>Cycle: skip remaining tests
    else Liveness ok
        Cycle->>Controller: PUT /configs
        Cycle->>Controller: POST delay test per proxy
        alt Proxy-specific failure
            Cycle->>DB: insert t2 failure
            Cycle->>DB: apply_t2_failure_ladder
        else Engine refusal/unreachable
            Cycle->>DB: insert t2_unverified
            Cycle->>Cycle: backoff_engine()
        end
        alt Batch recovers
            Cycle->>Cycle: clear_backoff()
        end
    end
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:2892-2935](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2892-L2935)
- [crates/fumox-probe/src/main.rs:1575-1689](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1575-L1689)
- [crates/fumox-probe/src/meow.rs:100-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L100-L200)

**Section sources**
- [crates/fumox-probe/src/meow.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L120)
- [crates/fumox-probe/src/main.rs:1575-1689](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1575-L1689)
- [crates/fumox-probe/src/main.rs:2892-2935](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2892-L2935)

### Meow Client Safety and Decision Logic

| Concept | Behavior |
|---|---|
| Configuration scope | Controller must resolve to loopback or a private-network address. Public IPs are refused. |
| Token exposure | Every request carries a bearer token; this is why public resolver results are rejected. |
| Tunnel verdict detection | 503/504 responses are treated as proxy failures. A 400 response is treated as a proxy verdict only when the message contains proxy-related markers. Otherwise it counts as engine unavailability. |
| Mid-batch collapse | Repeated service-unavailable outcomes across parallel tasks raise an abort threshold; the rest of the batch is skipped without charging proxies. |
| Recovery | A healthy liveness ping or enough successful delays clears the persisted backoff state so future cycles resume normal T2 traffic. |

```mermaid
flowchart TD
    Start["meow delay task"] --> CallDelay["Call delay endpoint"]
    CallDelay --> Status{"HTTP status"}
    Status -->|200 OK| Measure["Convert to millisecond delay"]
    Record["Record t2 success"]
    RecordFail["Record t2 failure"]
    Unver["Record t2_unverified"]
    AbortBatch["Abort remaining probes in batch"]
    Backoff["Engage exponential backoff"]
    Recover["Clear backoff"]

    Measure --> Record
    Status -->|503/504| RecordFail
    Status -->|400 + proxy marker| RecordFail
    Status -->|Other/ambiguous| Unver
    Unver --> AbortThreshold{"Aborts reached?"}
    RecordFail --> Collect["Collect verdict for batch settle"]
    AbortThreshold -->|Yes| AbortBatch
    AbortThreshold -->|No| Continue["Let batch complete normally"]
    AbortBatch --> Backoff
    Continue --> NextTask["Proceed to next task/batch outcome"]
    Record --> NextTask
    RecordFail --> Collect
    Collect --> BatchHealthy{"Batch healthy?"}
    BatchHealthy -->|Yes| Recover
    BatchHealthy -->|No| MaybeBackoff["Escalate or stay backoff"]
```

**Diagram sources**
- [crates/fumox-probe/src/meow.rs:80-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L80-L200)
- [crates/fumox-probe/src/main.rs:38-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L38-L100)
- [crates/fumox-probe/src/main.rs:2084-2113](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2084-L2113)
- [crates/fumox-probe/src/main.rs:369-401](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L369-L401)

**Section sources**
- [crates/fumox-probe/src/meow.rs:80-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L80-L200)
- [crates/fumox-probe/src/main.rs:38-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L38-L100)
- [crates/fumox-probe/src/main.rs:369-401](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L369-L401)
- [crates/fumox-probe/src/main.rs:2084-2113](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2084-L2113)

### Probe Sampling Strategies and Workload Distribution

The probe cycle is structured around quotas rather than uniform global concurrency. Its main passes are:

1. Quarantine dues.
2. Priority queue of freshly ingested `unknown` proxies.
3. T1 sample drawn from `unknown`/`alive` rows.
4. T2 tunnel batch prioritized by recency.
5. Optional speed trace/delay-throughput measurement.

Important distribution rules:
- Each phase consumes its own quota resource, preventing one heavy lane from consuming the full `sample_size`.
- The quarantine revival lane shares the tunnel group quota with the regular T2 batch; revival typically receives half the tunnel quota before the remainder goes to regular T2 candidates.
- The cycle has a wall-clock budget equal to three-quarters of the configured period; lanes ask remaining time before starting expensive work.
- Meow-rs access is independently gated by the persistent backoff window, so T1 may continue even when T2 is paused.

```mermaid
flowchart TD
    Cycle["One probe cycle"] --> Quarantine["Quarantine dues<br/>ladder/at steps"]
    Cycle --> Queue["Priority queue<br/>freshly ingested unknowns"]
    Cycle --> T1["Random sample from unknown/alive"]
    Cycle --> T2["Recency-prioritized tunnel batch"]
    Cycle --> SpeedTrace["Optional speed trace<br/>per tunnel-successful proxy"]

    Quarantine --> Revival["Revival lane (for certain schemes)"]
    Revival --> T2Group["Tunnel group budget"]
    T2 --> T2Group
    T2Group --> End["Persist outcomes and refresh meow metadata"]
    T1 --> End
    SpeedTrace --> End
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:578-649](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L578-L649)
- [crates/fumox-probe/src/main.rs:1231-1305](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1231-L1305)
- [crates/fumox-probe/src/main.rs:1430-1464](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1430-L1464)
- [crates/fumox-probe/src/main.rs:2824-2892](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2824-L2892)

**Section sources**
- [crates/fumox-probe/src/main.rs:578-649](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L578-L649)
- [crates/fumox-probe/src/main.rs:1231-1305](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1231-L1305)
- [crates/fumox-probe/src/main.rs:1430-1464](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1430-L1464)
- [crates/fumox-probe/src/main.rs:2824-2892](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2824-L2892)

### Exponential Backoff and Recovery Ladders

#### Meow-rs Backoff
When repeated service-unavailable outcomes exceed thresholds, the probe engages a backoff that persists to the database. On restart, the saved retry timestamp and backoff length are restored to avoid hammering a still-down engine. Successful contact clears the backoff.

#### Quarantine Recovery Ladder
A proxy entering quarantine is given:
- A short second chance scheduled at `quarantined_at + min + jitter`.
- If it fails again, an ordered ladder of increasingly delayed rechecks.
- Each step advances the ladder until either revival succeeds or the ladder is exhausted, promoting the row to removed.

This design protects operators from noisy rechecks while keeping unhealthy entries under observation until a definitive decision or administrative intervention.

```mermaid
flowchart TD
    EnterQ["Consecutive failures >= limit"] --> SecondChance["Second chance<br/>min + random jitter"]
    SecondChance --> Pass["Revival or T1/T2 succeeds"]
    SecondChance --> FailStep["Fails at ladder step N"]
    FailStep --> ScheduleNext["Schedule step N+1<br/>with longer delay"]
    ScheduleNext --> MoreSteps{"More ladder steps?"}
    MoreSteps -->|Yes| FailStep
    MoreSteps -->|No| Remove["Move to removed"]
    Pass --> BackToUnknown["Return to unknown"]
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:369-401](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L369-L401)
- [crates/fumox-core/src/repo/proxies.rs:3401-3500](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3401-L3500)
- [crates/fumox-core/src/repo/proxies.rs:3566-3646](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3566-L3646)

**Section sources**
- [crates/fumox-probe/src/main.rs:369-401](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L369-L401)
- [crates/fumox-core/src/repo/proxies.rs:3401-3646](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3401-L3646)

### Speed Trace Measurements

Speed tracing is auxiliary. It runs against meow-rs listeners after the T2 delay pipeline where supported, measuring throughput through the pinned listener or collecting Cloudflare-style egress information.

Important properties:
- A failed speed attempt does not affect proxy health status or the fail ladder.
- Egress facts and speed measurements are logged as separate journal kinds and are owner decisions.
- Speed URLs support templates expanded with payload size and a random anti-cache value.
- Trace answers are filtered to safe fields; malformed IP values are dropped to protect downstream GeoIP backfill.

**Section sources**
- [crates/fumox-probe/src/speed.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L1-L60)
- [crates/fumox-probe/src/speed.rs:60-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L60-L150)
- [crates/fumox-probe/src/speed.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L150-L220)

### ProbeResult Records and Persistence

Every T1 and T2 attempt is written as a row in `probe_results`. The key fields include:
- Identifier of the checked proxy.
- Checked timestamp.
- Boolean result indicating success or failure.
- Optional measured latency in milliseconds.
- Optional sanitized error string.
- Probe kind identifying the stage: TCP, TLS, T2, unverified T2, speed, or trace.

Unverified T2 attempts are specially labeled so consumers can distinguish between “meow-rs failed” and “the proxy tunnel actually failed”. Retention rotates old probe results according to a configured window.

| Field | Meaning |
|---|---|
| `proxy_id` | Row identifying the proxy under test. |
| `checked_at` | Unix timestamp when the attempt was recorded. |
| `ok` | Whether the attempt reached a successful conclusion. |
| `latency_ms` | Wall-clock duration in milliseconds; typically present on successful T1 and T2 delay results. |
| `error` | Sanitized diagnostic string for failed attempts. |
| `probe_kind` | One of `tcp`, `tls`, `t2`, `t2_unverified`, `speed`, or `trace`. |

**Section sources**
- [crates/fumox-core/src/repo/probe.rs:280-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L280-L320)
- [crates/fumox-core/src/repo/probe.rs:340-456](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L340-L456)
- [crates/fumox-probe/src/main.rs:1318-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1318-L1405)
- [crates/fumox-probe/src/main.rs:3024-3130](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L3024-L3130)

## Dependency Analysis

```mermaid
graph LR
    Models["Models"]
    RepoProbe["Repository Probe"]
    RepoProxies["Repository Proxies"]
    Main["Probe Main Cycle"]
    T1Mod["T1 Implementation"]
    MeowMod["Meow REST Client"]
    SpeedMod["Speed and Trace"]

    Models --> RepoProbe
    Models --> RepoProxies
    Models --> Main
    T1Mod --> Main
    MeowMod --> Main
    SpeedMod --> Main
    RepoProbe --> Main
    RepoProxies --> Main
```

**Diagram sources**
- [crates/fumox-core/src/models.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L80)
- [crates/fumox-core/src/repo/probe.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L50)
- [crates/fumox-core/src/repo/proxies.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L35)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-probe/src/t1.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L1-L35)
- [crates/fumox-probe/src/meow.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L40)
- [crates/fumox-probe/src/speed.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs#L1-L25)

Coupling observations:
- T1 is tightly coupled to `fumox_core::models::Scheme` for transport selection.
- Meow integration is isolated behind `MeowClient`, making T2 faults recoverable without breaking T1.
- `probe_results` writes are part of the repository layer and are reused by both T1 and T2 paths.
- State transitions are owned by `proxies.rs`, which keeps the quarantine ladder, fail counters, and lifecycle helpers out of the scheduling loop.

**Section sources**
- [crates/fumox-core/src/models.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L80)
- [crates/fumox-core/src/repo/probe.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L50)
- [crates/fumox-core/src/repo/proxies.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L35)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)

## Performance Considerations
- Concurrency helps mask network tail latency but increases transient load; use cycle quotas to prevent lanes from competing aggressively.
- T1 retries occur across concurrent addresses, not per-cycle sample items, so very small hostnames resolving to many IPs can increase outbound connections momentarily.
- T2 depends on a single external service; a down engine pauses tunnel verification but not basic reachability checks.
- Speed/trace work rides existing listeners and adds additional HTTP activity; it is optional and does not influence health state.
- Backlogs of quarantined proxies can become computationally expensive to drain if sample and concurrency are too low relative to tunnel-check durations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Quarantine Loop
Symptoms:
- A proxy stays in quarantine even though the port eventually opens.
- The dashboard shows long drain estimates or “all idle”.

Diagnostic path:
1. Inspect the quarantine status, `quarantined_at`, `ladder_at`, and `ladder_step`.
2. Determine whether the proxy needs revival through T2 (QUIC-only or tunnel-dependent protocols).
3. Check whether T1 succeeds but T2 still fails; T1 alone cannot revive those schemes through meow-rs.
4. Review the recovery ladder: the second chance and subsequent rechecks may require hours before the proxy leaves quarantine.
5. For immediate remediation, consider bulk revival to `unknown` or administrative removal if the entry is stale.

Relevant evidence:
- Quarantine query structure, ladder fields, and revival routes.
- Ladder application and step advancement.
- Backlog heuristic factors such as deep queue, due overflow, stale oldest quarantine, and all idle.

**Section sources**
- [crates/fumox-core/src/repo/proxies.rs:1879-1903](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1879-L1903)
- [crates/fumox-core/src/repo/proxies.rs:3158-3225](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3158-L3225)
- [crates/fumox-core/src/repo/proxies.rs:3566-3646](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3566-L3646)
- [crates/fumox-probe/src/main.rs:1464-1509](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1464-L1509)

### Slow Probes
Symptoms:
- Cycles run longer than their interval.
- Quarantine drain exceeds target minutes.
- UI suggests increasing sample size, concurrency, or reducing cycle interval.

Diagnostic path:
- Compare `cycle_interval_secs` with the estimated lane duration.
- Increase `concurrency` only if each probe remains bounded by per-check timeouts.
- Raise `sample_size` only if the due queue grows faster than the current lane can retire rows.
- Reduce cycle interval carefully; shorter periods do not help when the lane itself is slower.

**Section sources**
- [crates/fumox-probe/src/main.rs:120-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L120-L160)
- [crates/fumox-core/src/probe_backlog.rs:200-280](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/probe_backlog.rs#L200-L280)
- [crates/fumox-core/src/probe_backlog.rs:280-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/probe_backlog.rs#L280-L420)

### TLS Failures
Symptoms:
- T1 reports TLS handshake errors.
- A proxy is marked alive by TCP but later fails in T2.

Diagnostic path:
- Confirm the chosen check kind matches the protocol wiring.
- Distinguish between TCP-level rejection and TLS handshake rejection.
- Treat TLS failures as transport failures: they charge the regular failure counter unless they come from T2 verification of a different protocol boundary.
- Investigate whether the error involves a mismatched SNI, a self-signed certificate, or a wrong destination.

**Section sources**
- [crates/fumox-probe/src/t1.rs:35-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L35-L100)
- [crates/fumox-probe/src/t1.rs:100-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs#L100-L160)
- [crates/fumox-probe/src/main.rs:1290-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1290-L1405)

### Meow-rs Integration Problems
Symptoms:
- T2 checks disappear or remain `unknown`/`alive`.
- Dashboard shows meow-rs stale or backoff engaged.
- Many attempts appear as `t2_unverified`.

Diagnostic path:
1. Check whether `/version` succeeds.
2. Validate that `api_addr` resolves to loopback or a private address and includes a port.
3. Ensure the bearer token is correct; authentication or missing tokens usually surface as service-unavailable, not proxy failure.
4. Inspect generated configuration and the path where meow-rs reads its YAML.
5. Watch for mid-batch aborts caused by repeated engine failures.
6. Clear backoff only after confirming the engine is stable; the probe will otherwise restore it automatically.

**Section sources**
- [crates/fumox-probe/src/meow.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L60-L120)
- [crates/fumox-probe/src/main.rs:369-401](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L369-L401)
- [crates/fumox-probe/src/main.rs:1575-1689](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1575-L1689)
- [crates/fumox-probe/src/main.rs:1806-1951](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1806-L1951)
- [crates/fumox-probe/src/main.rs:2892-3130](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L2892-L3130)

### Interpreting ProbeResult Records
Use `probe_kind` to identify the stage that failed:
- `tcp`: raw connection attempt failed.
- `tls`: connection succeeded but handshake did not.
- `t2`: tunnel verification ran and judged the proxy failed.
- `t2_unverified`: no authoritative tunnel verdict; investigate engine connectivity, token, or configuration.
- `speed`/`trace`: auxiliary measurement attempt, independent of proxy health state.

For slow results, compare `checked_at` with the observed event timestamp and inspect `latency_ms`. For network issues, search the `error` column after applying sanitization, focusing on DNS resolution, address vetting, remote ports, and TLS messages.

**Section sources**
- [crates/fumox-core/src/repo/probe.rs:280-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L280-L320)
- [crates/fumox-probe/src/main.rs:1318-1405](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1318-L1405)
- [crates/fumox-probe/src/main.rs:3024-3130](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L3024-L3130)

## Conclusion
Fumox’s verification system cleanly separates cheap reachability checks from protocol-level tunnel validation. T1 protects the pool from obviously unreachable nodes; T2 ensures that a working connection can express the intended proxy protocol through meow-rs. State transitions favor conservatism: reaching the backend does not make a proxy `ready` until a tunnel is proven, and tunnel health failures demote verified entries back to `alive`. Failed engines and failed proxies are clearly distinguished, allowing backoff and quarantine mechanisms to stabilize the system without falsely penalizing individual entries. All verification events persist with timestamps, optional durations, and actionable errors, making quarantine loops, slow probes, TLS failures, and integration problems diagnosable through logs and database records.