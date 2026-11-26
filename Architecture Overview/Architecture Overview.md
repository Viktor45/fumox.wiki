# Architecture Overview

<cite>
**Referenced Files in This Document**
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [docker/quadlet/fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod)
- [crates/fumox-core/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [crates/fumox-server/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [crates/fumox-probe/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/repo/proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-server/src/scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)
- [crates/fumox-server/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [crates/fumox-server/src/pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [crates/fumox-server/src/geo_backfill.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [crates/fumox-probe/src/t1.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs)
- [crates/fumox-probe/src/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/clash.rs)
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

Fumox is a Rust application that turns proxy subscription feeds into healthy, formatted proxy lists. It supports a wide range of proxy schemes, ingests upstream sources, transforms and filters them through an editable processing pipeline, enriches entries with geolocation data, continuously checks health using meow-rs, and exposes public subscription endpoints plus a secure admin interface.

The codebase is organized as a Cargo workspace containing three top-level crates:

- **fumox-core**: A library crate providing the shared domain model, SQLite repository layer, source parsers, output formats, configuration, geolocation resolution, security guards, and common utilities. Both runtime processes depend on it.
- **fumox-server**: An Axum-based HTTP server hosting public subscription routes, asynchronous ingestion scheduling, GeoIP backfilling, the admin panel, and administrative APIs.
- **fumox-probe**: A background daemon that maintains proxy health state, performs T1 (connect/TLS/sample) and T2 (meow-rs tunnel) probes, and drives the quarantine-revival lifecycle.

```mermaid
flowchart LR
    subgraph "Workspace"
        CORE["fumox-core<br/>Shared library"]
        SERVER["fumox-server<br/>Axum server + admin"]
        PROBE["fumox-probe<br/>Health-check daemon"]
    end

    DB["SQLite"]
    SOURCES["External proxy sources"]
    GEO["MaxMind GeoLite2"]
    MEOW["meow-rs<br/>Proxy tunnel tester"]

    SOURCES -->|fetch + parse| SERVER
    SERVER -->|reconcile + journal| DB
    GEO -->|enrichment| SERVER
    PROBE -->|health results| DB
    PROBE -->|T2 tests| MEOW
    SERVER -->|subscription export| DB
```

**Diagram sources**
- [Cargo.toml:1-9](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L9)
- [crates/fumox-core/Cargo.toml:1-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)
- [crates/fumox-server/Cargo.toml:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)
- [crates/fumox-probe/Cargo.toml:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)

## Project Structure

### Workspace Layout

Fumox uses Cargo 2024 edition with resolver version 2 and declares three members in the root `Cargo.toml`. Dependencies are declared centrally under `[workspace.dependencies]` so both crates share the same versions for networking, SQLx, TLS, serialization, tracing, Redis-like cache abstraction through moka, and MaxMind GeoIP lookup.

```mermaid
graph TB
    Root["Root Cargo.toml"]
    Core["crates/fumox-core/"]
    Server["crates/fumox-server/"]
    Probe["crates/fumox-probe/"]

    Root --> Core
    Root --> Server
    Root --> Probe

    Server --> Core
    Probe --> Core
```

**Diagram sources**
- [Cargo.toml:1-9](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L9)

### Crate Responsibilities

| Crate | Binary / Library | Primary Role | External Systems |
| --- | --- | --- | --- |
| `fumox-core` | Library (+ repair migration utility) | Domain model, persistence mapping, parsers, format builders, config, geo lookup, SSRF guard, token helpers | SQLite schema, MaxMind databases |
| `fumox-server` | `fumox-server` | HTTP routes, administration UI, scheduler, ingestion pipeline, Geo backfiller | SQLite, external sources, meow-rs status (metadata), admin authentication |
| `fumox-probe` | `fumox-probe` | Periodic health check cycle, T1 and T2 evaluation, quarantine ladder | SQLite, meow-rs REST API, TCP/TLS endpoints |

The root Docker and deployment artifacts provide images, quadlet definitions, Kubernetes manifests, and optional Nginx and meow-rs service helpers, but Fumox itself is a pure Rust binary without an embedded web framework beyond Axum.

**Section sources**
- [Cargo.toml:1-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L141)
- [crates/fumox-core/Cargo.toml:1-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)
- [crates/fumox-server/Cargo.toml:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)
- [crates/fumox-probe/Cargo.toml:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)

## Core Components

### Shared Domain Layer: fumox-core

`fumox-core` is intentionally process-agnostic. Its `lib.rs` exposes modules covering bootstrap, configuration, database connection handling, models, repositories, protocol parsers, output formats, geolocation, fingerprinting, request security, logging, and token management.

Key boundaries:

- **Models** such as `ProxyEntry`, `Scheme`, and `ProxyStatus` are database-agnostic serializable types mirroring the schema but not coupled to SQL.
- **Repository layer** wraps sqlx queries behind module-specific accessors for proxies, profiles, sources, probe results, fetch logs, retention policies, and meta settings.
- **Parsers** support multiple input representations: Clash, sing-box, generic URI schemes (`vmess`, `ss`), and others.
- **Formats** generate structured subscription outputs compatible with clients expecting Clash or sing-box style feeds.
- **Geo lookup** combines MaxMind's country/city/ASN data into structured `GeoInfo` values consumed by reconciliation and reporting.

```mermaid
classDiagram
    class AppConfig {
        +server
        +admin
        +database
        +fetch
        +geo
        +probe
        +ingest
        +log
        +network
    }

    class ProxyEntry {
        +fingerprint
        +scheme
        +name
        +host
        +port
        +credential
        +params
        +raw_line
        +raw_path
        +geo_*
    }

    class ProxyRow {
        +id
        +status
        +fail_count
        +quarantined_at
        +ladder_step
        +speed_mbps
        +egress_*
        +last_t2_failed_at
    }

    class GeoResolver

    class RepoProxies

    RepoProxies --> ProxyRow : "reads"
    RepoProxies --> ProxyEntry : "transforms"
    ProxyEntry --> Scheme : "uses"
    ProxyEntry --> GeoInfo : "enriched by"
    GeoResolver --> GeoInfo : "produces"
```

**Diagram sources**
- [crates/fumox-core/src/lib.rs:3-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L25)
- [crates/fumox-core/src/models.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L200)
- [crates/fumox-core/src/repo/proxies.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L150)

**Section sources**
- [crates/fumox-core/src/lib.rs:3-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L25)
- [crates/fumox-core/Cargo.toml:1-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)

### Subscription Models and Health Lifecycle

The `models` module centralizes two important concepts:

1. **Scheme selection**: a single canonical list maps wire spellings like `vless`, `vmess`, `trojan`, `ss`, `hysteria2`, `tuic`, `mieru`, `socks5`, `naive`, `snell`, and `anytls` into an enum. Some schemes have aliases; TUIC and Mieru are explicitly marked non-probable because they are UDP-only and bypass T2 validation, remaining permanently classified as unknown by health filtering.
2. **Proxy lifecycle**: five statuses form the state machine:
   - `unknown`: initial or reset.
   - `alive`: T1 passed; waiting for confirmed T2.
   - `ready`: T1 alive and last T2 success within the configured freshness window.
   - `quarantine`: consecutive failures pushed through the fail ladder; revival schedules use configurable delay steps.
   - `removed`: terminal until revived via ingest or admin reset.

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Alive : "T1 success"
    Unknown --> Removed : "never restored"
    Alive --> Ready : "T2 success within age limit"
    Alive --> Unknown : "T2 missed / old"
    Alive --> Quarantine : "fail_limit reached"
    Ready --> Alive : "T2 failed or expired"
    Quarantine --> Quarantine : "next ladder step"
    Quarantine --> Unknown : "revival success"
    Quarantine --> Removed : "exhausted ladder"
    Removed --> Unknown : "ingest revive or admin reset"
```

**Diagram sources**
- [crates/fumox-core/src/models.rs:60-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L60-L150)
- [crates/fumox-core/src/repo/proxies.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L60)

The full set of fields in `ProxyRow` extends these base states with timing, failure counters, speed measurements, egress metadata, GeoIP facts, and backfill tracking. Importantly, most mutable proxy fields are updated during source reconciliation, whereas lifecycle ownership remains with the probe process and the repository helper methods that apply fail ladder transitions.

**Section sources**
- [crates/fumox-core/src/models.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L200)
- [crates/fumox-core/src/repo/proxies.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L150)

## Architecture Overview

### Process Boundaries

```mermaid
sequenceDiagram
    participant Admin as "Admin browser"
    participant Server as "fumox-server"
    participant Scheduler as "Scheduler loop"
    participant Repo as "Core repository"
    participant DB as "SQLite"
    participant Probe as "fumox-probe"
    participant Meow as "meow-rs"

    Admin->>Server: "API call"
    Server->>Repo: "Query/mutate"
    Repo->>DB: "SQL"
    DB-->>Repo: "Rows"

    Admin->>Server: "Trigger refresh"
    Server->>Scheduler: "Refresh channel send"
    Scheduler->>Repo: "Fetch + parse + reconcile"
    Repo->>DB: "Upsert + links + logs"

    Note over Probe,DB: "Probe owns lifecycle state"
    Probe->>DB: "Read unknown/alive candidates"
    Probe->>Meow: "T2 tunnel checks"
    Meow-->>Probe: "Verdicts"
    Probe->>DB: "Write status + traces"
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L200)
- [crates/fumox-server/src/events.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L200)
- [crates/fumox-probe/src/main.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L150)

### High-Level Deployment Model

In a typical containerized deployment, Fumox can run as:

- One server process exposing the admin listener and public subscription endpoints.
- One probe process sharing the same persistent SQLite volume.
- One or more meow-rs containers providing T2 tunnel probing for supported proxies.
- Optionally, an Nginx reverse proxy routing `/sub` traffic externally and protecting admin access locally.

```mermaid
flowchart TB
    Client["Client App"] --> PublicHttp["Public HTTPS/Nginx"]
    PublicHttp --> ServerContainer["fumox-server container"]
    Client --> AdminHttp["Admin UI"]
    AdminHttp --> AdminProtected["Loopback/Admin listener"]

    ServerContainer --> DbVolume[("Shared volume")]
    ProbeContainer["fumox-probe container"] --> DbVolume

    ServerContainer --> SourceA["External Source A"]
    ServerContainer --> SourceB["External Source B"]

    ProbeContainer --> MeowContainer["meow-rs container(s)"]
    DbVolume --> MetaDB["SQLite metadata"]
```

**Diagram sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/quadlet/fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod)
- [crates/fumox-server/src/main.rs:100-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L100-L200)

### Technology Stack Decisions

| Area | Choice | Rationale Observed in Code |
| --- | --- | --- |
| Runtime | Tokio | Full-featured async runtime used by server, probe, and shared libraries. |
| Web framework | Axum | Declared in both server dependency declarations and test helpers. |
| Database | SQLite | Chosen via sqlx features, migrations directory, inline schema evolution, and lightweight single-process persistence. |
| TLS/crypto | rustls + ring | Explicit provider installation avoids pulling multiple crypto providers into one process. |
| Outbound HTTP | reqwest with stream support | Used by ingestion, GeoIP downloads, and probe speed measurement without writing entire responses to disk. |
| Caching | moka | Concurrent in-memory caches for resolved DNS, GeoIP layers, and scheduler state. |
| Templates | Askama | Server-rendered admin pages live under `templates/`; the default feature is disabled to avoid an unmaintained TOML parser. |
| Serialization | serde, serde_json, serde_norway | YAML support uses `serde_norway` to work around known unsoundness/unmaintained issues with older dependencies. |
| Configuration | figment + TOML/env | File-backed config merged with environment variables; edit path round-trips comments through `toml_edit`. |
| Observability | tracing + tracing-subscriber | Structured logging initialized early with filter levels per component. |

**Section sources**
- [Cargo.toml:10-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L10-L141)

## Detailed Component Analysis

### Server Orchestration

The server entry point follows a startup pipeline:

1. Parse CLI arguments (`--config`, `--print-config`, `--health-check`).
2. Load effective `AppConfig` from file and environment.
3. If invoked with health-check mode, connect to the database and return 200 only after migrations are satisfied.
4. Initialize tracing, log configuration warnings, and report database connectivity.
5. Establish the SQLx pool and run migrations, optionally performing checksum repair based on configuration.
6. Initialize export token state, legacy upgrades, Geo backfill task, fetcher, scheduler, caches, Geo resolver, event bus, and refresh channel.
7. Build the public Axum router and, if enabled, the admin router.
8. Start listeners and keep running until shutdown signal, draining tasks with a bounded timeout.

```mermaid
flowchart TD
    Start["Process start"] --> Parse["Parse CLI args"]
    Parse --> Config["Load config"]
    Config --> HealthCheck{"health_check?"}
    HealthCheck -->|Yes| HealthExit["Connect DB + migrations + exit"]
    HealthCheck -->|No| Logging["Initialize tracing"]
    Logging --> DB["Connect pool + migrate"]
    DB --> State["Build caches, geo, fetcher, events"]
    State --> Router["Build public + admin routers"]
    Router --> Listen["Bind listeners"]
    Listen --> Run["Run main loop"]
    Run --> Shutdown["Graceful drain + exit"]
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L200)

The server keeps several coordination channels:

- An event bus for publishing fetch and lifecycle events toward the admin SSE surface.
- A bounded sender/receiver channel carrying refreshed source identifiers to inject immediate jobs into the scheduler loop.
- Scheduler-owned state tracking in-flight source names and concurrency limits.

**Section sources**
- [crates/fumox-server/src/main.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L200)

### Repository Pattern

fumox-core isolates persistence behind module-scoped repository modules. Proxies are the most complex repository:

- Upserts entries by normalized fingerprint.
- Updates mutable client-facing fields and raw content without touching lifecycle counters.
- Tracks `proxy_source_links` seen timestamps so stale links disappear on subsequent passes.
- Marks newly link-less rows removed rather than deleting the row, giving later ingestion a chance to revive it.
- Encapsulates GeoIP stamp updates and masked debug formatting.
- Applies lifecycle changes only through explicit repository helpers rather than ad hoc queries.

```mermaid
flowchart TD
    SourceFeed["Parsed ProxyEntry"] --> Reconcile["Reconciliation pass"]
    Reconcile --> Upsert["Upsert by fingerprint"]
    Upsert --> Link["Update source-link timestamp"]
    Link --> Stale{"Source no longer references row?"}
    Stale -->|Yes| MaybeRemoved["Mark removed if orphan"]
    Stale -->|No| Done["Done"]
    MaybeRemoved --> Done
```

**Diagram sources**
- [crates/fumox-core/src/repo/proxies.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L150)

This pattern gives the server predictable semantics for data ingestion and keeps lifecycle mutation separate from normalization.

**Section sources**
- [crates/fumox-core/src/repo/proxies.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L150)

### Event Bus and Administrative API

The server exposes a separation between:

- Synchronous HTTP APIs backed directly by the database.
- Asynchronous background work triggered by administrative actions and timers.

Administrative operations may publish notifications over the in-process event bus instead of making direct synchronous database writes visible to the whole system immediately. This allows long-running scheduler loops, ingestion pipelines, and real-time admin page updates to stay coordinated.

```mermaid
sequenceDiagram
    participant AdminPanel as "Admin Panel"
    participant EventBus as "EventBus"
    participant Scheduler as "Scheduler Loop"
    participant Fetcher as "Fetcher"
    participant Repo as "Repositories"

    AdminPanel->>EventBus: "Publish lifecycle event"
    AdminPanel->>Scheduler: "Send refresh id"
    Scheduler->>Fetcher: "Execute job"
    Fetcher->>Repo: "Persist ingestion result"
    Repo-->>Scheduler: "Stats"
    EventBus-->>AdminPanel: "SSE update"
```

**Diagram sources**
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)
- [crates/fumox-server/src/main.rs:80-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L80-L200)

The exact handlers for import/export, logs, pipeline, probe inspection, profiles, proxies, settings, and sources reside under `src/admin/handlers/` and render or operate on core models through shared repositories.

**Section sources**
- [crates/fumox-server/src/main.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L120-L200)
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)

### Processing Pipelines

Subscription data flows through a processing pipeline after ingestion:

1. Fetch the remote source using the configured outbound client.
2. Parse the response body into domain `ProxyEntry` objects.
3. Apply user-defined transformation steps defined in the pipeline editor.
4. Normalize, de-duplicate by fingerprint, and reconcile against existing records.
5. Journal fetch results, durations, and errors.

```mermaid
flowchart LR
    Response["HTTP Response"] --> Parser["Protocol Parsers"]
    Parser --> Entries["ProxyEntry[]"]
    Entries --> Pipeline["Transformation Pipeline"]
    Pipeline --> Filter["Filtering & Sorting"]
    Filter --> Reconcile["Reconciliation + Journal"]
```

**Diagram sources**
- [crates/fumox-server/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [crates/fumox-server/src/pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [crates/fumox-core/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)

Pipeline editing is exposed through the admin panel alongside previews, row renaming, dropping rows, and output rendering for Clash and sing-box-compatible subscriptions.

**Section sources**
- [crates/fumox-server/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [crates/fumox-server/src/pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)

### Geolocation Backfill

Geo lookup uses MaxMind's layered database drivers through the `maxminddb` dependency. The server coordinates:

- Downloading fresh GeoLite2 files through a dedicated download task.
- Resolving IP addresses into country/city/ASN information.
- Writing non-sensitive geographic facts into proxy rows during ingestion.
- Running periodic or manual backfill for existing proxies when GeoIP data or address resolution changes.

```mermaid
flowchart TD
    Resolver["GeoResolver"] --> Lookup["Resolve IP -> GeoInfo"]
    Lookup --> Stamp["GeoStamp {country, city, asn}"]
    Stamp --> Repo["proxies repo write"]
    Repo --> DB["SQLite"]
```

**Diagram sources**
- [crates/fumox-core/src/geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [crates/fumox-core/src/repo/proxies.rs:20-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L20-L70)
- [crates/fumox-server/src/geo_backfill.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs)
- [crates/fumox-server/src/geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)

When an IP lookup fails transiently, the repository stores `None` geo facts without overwriting previously stored data, preserving resilience against DNS or GeoIP outages.

**Section sources**
- [crates/fumox-core/src/repo/proxies.rs:20-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L20-L70)
- [crates/fumox-server/src/geo_backfill.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs)

### Health Check Daemons: T1 and T2

The probe daemon runs repeating cycles with four conceptual passes:

1. Clear due quarantine dues.
2. Enqueue priority queue entries for newly added or changed proxies.
3. Sample unknown and alive candidates with T1 checks.
4. Batch Tunnel 2 checks through the meow-rs REST API.

```mermaid
flowchart TD
    Cycle["Probe Cycle"] --> Dues["Quarantine dues"]
    Dues --> Priority["Priority Queue"]
    Priority --> T1["T1: Connect/TLS/Sample"]
    T1 --> T2["T2: meow-rs tunnel"]
    T2 --> Verdict["Apply verdicts"]
    Verdict --> DB["Persist lifecycle state"]
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L150)

#### T1 Pass

T1 handles transport-layer verification before tunnel testing. It operates on schemes considered probeable and avoids attempting meaningful checks for known UDP-only protocols such as TUIC and Mieru.

#### T2 Pass

T2 delegates protocol-level tunnel verification to meow-rs. The implementation tracks batch-level availability through atomic counters:

- Per-request blips raise the unavailable counter.
- Once the configured threshold is reached, the batch abort gate activates.
- Unchecked rows are recorded as unavailable.
- At batch end, collected outcomes determine whether to arm a backoff window.

This design prevents a failing or blocked endpoint from penalizing proxies unfairly.

```mermaid
flowchart TD
    BatchStart["Start T2 Batch"] --> Parallel["Run per-proxy tunnel tasks"]
    Parallel --> Result{"Success?"}
    Result -->|Yes| Success["Record success"]
    Result -->|No| Retry["Per-request retry"]
    Retry --> Blip{"Still failed?"}
    Blip -->|Yes| RecordUnavailable["Increase unavailable counter"]
    Blip -->|No| Success
    RecordUnavailable --> Threshold{"Above threshold?"}
    Threshold -->|Yes| Abort["Abort remaining checks"]
    Threshold -->|No| Next["Continue batch"]
    Abort --> BatchEnd["Batch end liveness ping"]
    Next --> BatchEnd
    BatchEnd --> Decide["Arm backoff or resume"]
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L150)

#### Speed Measurements

Speed measurement streams response bytes incrementally and aggregates throughput metrics without storing payloads on disk. These values populate `speed_mbps`, `speed_at`, and associated egress trace fields.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L150)
- [crates/fumox-probe/src/t1.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/t1.rs)
- [crates/fumox-probe/src/meow.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs)
- [crates/fumox-probe/src/speed.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/speed.rs)
- [crates/fumox-probe/src/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/clash.rs)

### Source Ingestion Flow

Source ingestion is asynchronous and observable:

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduler"
    participant Fetcher as "Fetcher"
    participant Parsers as "Parsers"
    participant Pipeline as "Processing pipeline"
    participant Repo as "Repositories"
    participant EventBus as "EventBus"

    Scheduler->>Fetcher: "Schedule source job"
    Fetcher->>Fetcher: "HTTP request"
    Fetcher->>Parsers: "Decode response"
    Parsers->>Pipeline: "Transform entries"
    Pipeline->>Repo: "Upsert + reconcile"
    Repo-->>Pipeline: "Statistics"
    Pipeline-->>Scheduler: "Results"
    Scheduler->>EventBus: "Publish event"
```

**Diagram sources**
- [crates/fumox-server/src/scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [crates/fumox-server/src/fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [crates/fumox-server/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [crates/fumox-core/src/parsers/](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [crates/fumox-core/src/formats/](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs)

## Dependency Analysis

### Crate Dependency Graph

```mermaid
graph LR
    ROOT["Cargo.toml workspace"]
    CORE["fumox-core"]
    SERVER["fumox-server"]
    PROBE["fumox-probe"]

    ROOT --> CORE
    ROOT --> SERVER
    ROOT --> PROBE

    SERVER --> CORE
    PROBE --> CORE
```

**Diagram sources**
- [Cargo.toml:1-9](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L9)
- [crates/fumox-core/Cargo.toml:33-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L33-L57)
- [crates/fumox-server/Cargo.toml:8-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L8-L45)
- [crates/fumox-probe/Cargo.toml:8-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L8-L33)

### Cross-Crate Boundary Rules

| Boundary | Direction | Reason |
| --- | --- | --- |
| `fumox-core` depends on neither other runtime crate | No upward edge | Keeps the domain layer reusable across processes. |
| `fumox-server` depends on `fumox-core` | Yes | Uses models, repository, config, geo, security, and parsers. |
| `fumox-probe` depends on `fumox-core` | Yes | Reads/writes schema-aligned rows and applies lifecycle rules. |
| `fumox-server` and `fumox-probe` never directly import each other | None | They communicate exclusively through SQLite and the optional meow-rs backend. |

### Internal Module Relationships in Core

```mermaid
flowchart LR
    Lib["lib.rs"]
    Models["models.rs"]
    Repo["repo/*.rs"]
    Config["config.rs"]
    DB["db.rs"]
    Geo["geo.rs"]
    Parsers["parsers/*.rs"]
    Formats["formats/*.rs"]
    Security["ssrf.rs, tls.rs, sqlite_guard.rs"]
    Token["token.rs"]
    Log["logging.rs"]

    Lib --> Models
    Lib --> Repo
    Lib --> Config
    Lib --> DB
    Lib --> Geo
    Lib --> Parsers
    Lib --> Formats
    Lib --> Security
    Lib --> Token
    Lib --> Log
```

**Diagram sources**
- [crates/fumox-core/src/lib.rs:3-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L25)

**Section sources**
- [Cargo.toml:1-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L141)
- [crates/fumox-core/Cargo.toml:1-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)
- [crates/fumox-server/Cargo.toml:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)
- [crates/fumox-probe/Cargo.toml:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)
- [crates/fumox-core/src/lib.rs:3-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L25)

## Performance Considerations

### Concurrency

The server caps concurrent source fetches through scheduler concurrency configuration. Background jobs use Tokio tasks; the event bus and refresh channel decouple UI requests from ingestion work. Long-lived requests such as admin SSE streams and large subscription exports benefit from streaming rather than buffering entirely in memory.

### Database

SQLite is the single source of truth. The schema evolves through migration files, and checksum repair is available under configuration control. The probe restricts what SQL the database writer may perform in constrained contexts through SQLite authorizer mechanisms declared in the core crate build and safety notes.

Index usage is visible in many migrations, targeting frequently scanned columns such as proxy status, timestamps, source linkage keys, fetch log severity, and probe result keys.

### Networking

Outbound connections use rustls with ring, gzip/brotli compression, JSON decoding, and stream responses. This reduces memory pressure for large feed bodies and probe speed samples.

### Cache Strategy

moka provides concurrent asynchronous caches for performance-sensitive lookups. Geo lookup and DNS resolution paths should leverage caching to minimize redundant external calls.

### Scaling Considerations

| Concern | Current Approach | Practical Implication |
| --- | --- | --- |
| Multiple server instances | Possible, but SQLite needs careful coordination. | Horizontal replication requires a shared durable store or leader selection strategy. |
| Multiple probe instances | Possible, but requires partitioning candidate sets or locking. | Without distributed locks, overlapping quarantine and recheck work could duplicate effort. |
| External source scaling | Controlled by `fetch.max_concurrency`. | Increasing capacity requires tuning I/O, CPU, and rate limits. |
| Geo updates | Download task driven by scheduler/config. | Large GeoLite2 databases benefit from read-ahead and warm-up before first query. |
| meow-rs scaling | Probe batches T2 checks and backs off when the engine becomes unavailable. | Additional meow-rs replicas can be addressed by configuring alternate endpoints or load balancing. |

## Troubleshooting Guide

### Server Startup Failures

Common diagnostic paths include:

- Invalid or unreadable configuration file location.
- Database schema mismatch causing migration failure.
- Missing or untrustworthy TLS provider configuration.
- Disabled admin panel still binding a minimal listener returning 404s.

The health-check mode connects to the database early and returns a plain health status, making it suitable for container orchestrators.

**Section sources**
- [crates/fumox-server/src/main.rs:20-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L20-L120)

### Source Ingestion Problems

Symptoms include empty subscriptions, stale proxies, or missing GeoIP data. Check the following flow:

1. Is the source reachable through the configured network boundary?
2. Are parsers matching the expected protocol representation?
3. Does the pipeline reject entries or rename fields unexpectedly?
4. Did reconciliation upsert the same fingerprint again?
5. Did the fetch journal record timeouts, malformed bodies, or parsing errors?

Use the admin pipeline preview and fetch logs to inspect intermediate transformations and raw line visibility before secrets are redacted by the debug formatter.

**Section sources**
- [crates/fumox-core/src/repo/proxies.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L150)
- [crates/fumox-server/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [crates/fumox-server/src/redact.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/redact.rs)

### Unexpected Proxy Lifecycle State

When a proxy appears in the wrong health tier:

1. Verify its scheme: UDP-only schemes remain outside normal T2 readiness.
2. Check `fail_count`, `quarantined_at`, and `ladder_step`.
3. Inspect the last T2 failure timestamp to determine why a row was demoted.
4. Confirm that the latest successful ingestion did not accidentally revive or remove the entry.
5. Use the admin reset path cautiously: it can change lifecycle state independently of ingestion behavior.

```mermaid
flowchart TD
    BadState["Unexpected Status"] --> CheckScheme["Is scheme probeable?"]
    CheckScheme -->|No| ExpectUnknown["TUIC/Mieru expected unknown"]
    CheckScheme -->|Yes| CheckFail["Check fail_count and ladder"]
    CheckFail --> T2Miss["T2 missed or outdated?"]
    T2Miss --> RevivePath{"Revived by ingest?"}
    RevivePath -->|No| CheckRemoved["Orphaned by source removal?"]
    RevivePath -->|Yes| CheckAdmin["Admin override or reset?"]
```

**Diagram sources**
- [crates/fumox-core/src/models.rs:120-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L120-L180)
- [crates/fumox-core/src/repo/proxies.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L60)

**Section sources**
- [crates/fumox-core/src/models.rs:60-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L60-L180)
- [crates/fumox-core/src/repo/proxies.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L60)

### meow-rs Availability Issues

The probe recognizes short-lived unavailability separately from total engine outage:

- Blips increment per-request failure tracking.
- A higher batch threshold arms a backoff and marks outstanding checks unavailable.
- Surviving proxies are not charged additional failures for engine-side problems.

If all tunnel checks become unreliable despite healthy transports, inspect the batch unavailability tracking, last successful `/version` or liveness indicator, and the scheduled backoff period.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L150)

## Conclusion

Fumox divides responsibilities cleanly between a reusable domain library, a server responsible for configuration, ingestion, presentation, and exposure, and a probe process owning proxy lifecycle. The repository pattern abstracts the SQLite schema, allowing server and probe code to focus on business rules rather than individual queries. The event bus decouples administrative triggers from background work, and the meow-rs-backed T2 pipeline adds protocol-level confidence on top of simpler T1 connectivity checks.

For new deployments, the primary decisions are around container layout, SQLite durability and backup strategy, external source trust boundaries, meow-rs availability, and GeoIP update frequency. For future extensions, adding new protocols involves extending the shared scheme model, parsers, formats, and possibly T1/T2 probes, while keeping lifecycle transitions inside the repository layer to preserve consistency across both processes.