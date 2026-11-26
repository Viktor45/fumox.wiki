# Component Interactions and Integration Points

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-core/src/tls.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs)
- [crates/fumox-core/src/geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)
- [crates/fumox-server/src/cache.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs)
- [crates/fumox-server/src/host_gate.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs)
- [crates/fumox-server/src/admin/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [crates/fumox-server/src/admin/auth.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [crates/fumox-probe/src/meow.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document explains how Fumox’s server, probe, database, external sources, meow-rs, MaxMind GeoLite2 files, and admin/UI consumers interact beyond ordinary code imports. It covers:

- How the admin panel shares process state through `AdminState`.
- How the event bus broadcasts fetch lifecycle notifications to SSE clients.
- How Moka-powered caches accelerate subscription endpoints while SQLite remains the source of truth.
- How host-gating and SSRF protection constrain both inbound and outbound network paths.
- How TLS/crypto providers are installed once per process for Rustls and reqwest.
- How MaxMind databases are resolved at runtime from a directory.
- How the probe integrates with the meow-rs REST API.
- How upstream proxy sources and reverse proxies such as Nginx integrate with the application.
- Shared infrastructure concerns: SQLite WAL mode, migrations before listeners bind, logging, redaction, token generation, and configuration validation.

## Project Structure
The project is split into two Rust binaries sharing shared logic:

- `fumox-server`: subscription service, admin panel, scheduler, ingestion, caching, event bus, and HTTP listener wiring.
- `fumox-probe`: background health checker for proxies, writing verdicts back into the same database.
- `fumox-core`: shared library for configuration, database access, logging, model types, geo resolution, SSRF vetting, TLS provider installation, and more.
- Docker artifacts describe containerized deployment, including Nginx examples and shared volumes.

```mermaid
graph TB
  Browser["Client Browsers<br/>Subscription Consumers"] --> Public["Server Listener<br/>/sub, /src, /healthz"]
  AdminBrowser["Admin UI Consumer"] --> AdminListener["Admin Listener<br/>Loopback"]
  Scheduler["Scheduler Task"] --> Fetcher["Fetcher + Sources"]
  Fetcher --> Upstreams["Upstream Proxy Sources"]
  Scheduler --> DB["SQLite (WAL)"]
  Public --> DB
  Public --> Cache["Processed Subscription Cache<br/>(Moka, bytes-bounded)"]
  AdminListener --> AdminStateNode["AdminState<br/>Shared Process State"]
  AdminStateNode --> DB
  AdminStateNode --> EventBus["EventBus<br/>Broadcast Channel"]
  EventBus --> AdminListener
  GeoResolver["GeoResolver<br/>(MaxMind .mmdb)"] --> Public
  GeoResolver --> AdminStateNode
  Probe["Probe Process"] --> DB
  Probe --> MeowClient["meow-rs REST Client"]
  MeowClient --> MeowService["meow-rs Controller"]
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:45-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L45-L190)
- [crates/fumox-server/src/events.rs:27-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L27-L92)
- [crates/fumox-server/src/cache.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L1-L180)
- [crates/fumox-core/src/geo.rs:1-65](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L65)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-probe/src/meow.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L35)
- [docker-compose.yml:1-55](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L55)

**Section sources**
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [README.md:1-55](https://github.com/viktor45/fumox/blob/main/README.md#L1-L55)
- [docker-compose.yml:1-55](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L55)

## Core Components
- **Server binary**: Loads configuration, installs logging, connects SQLite, runs migrations, spawns geo download, starts the fetch scheduler, builds public and admin routers, then binds listeners. The health-check flag exercises the bootstrap path without binding sockets.
- **Admin panel**: A separate loopback listener driven by `AdminState`, which aggregates database access, cached render results, geo resolvers, scheduler channels, event bus, rate limiters, trust-proxy settings, host allowlists, locales, live config snapshot, export tokens, journal-count caches, flash messages, and session management.
- **Event bus**: An in-process broadcast channel carrying structured fetch lifecycle events. Subscribers include the admin SSE endpoint; polls and page loads remain the fallback source of truth.
- **Caching layer**: A Moka-backed cache bounded by rendered body bytes. It implements stale-while-revalidate semantics, generation invalidation tied to source changes, source-to-key indexing, and deduplication of concurrent inline renders.
- **Host gate**: A shared canonicalization and allowlist facility for `Host` headers, used by both request gating and link building.
- **Probe binary**: Runs T1 connectivity checks and T2 tunnel checks via meow-rs, persisting results and quarantine state back to SQLite.
- **TLS/crypto provider**: Provides one-time installation of the Ring-based Rustls crypto provider so every HTTP client built later can use TLS without panics.

**Section sources**
- [crates/fumox-server/src/main.rs:28-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L28-L190)
- [crates/fumox-server/src/admin/mod.rs:1-1085](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L1085)
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)
- [crates/fumox-server/src/cache.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L1-L180)
- [crates/fumox-server/src/host_gate.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L1-L60)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-core/src/tls.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs#L1-L30)

## Architecture Overview
The system separates responsibility across three main layers:

1. **Network interfaces**: Public `/sub` and `/src` subscriptions, health checks, and an optional admin panel behind its own listener.
2. **Application internals**: Scheduler-driven source ingestion, pipeline rendering, result reconciliation, geo enrichment, caching, event broadcasting, and admin-session security.
3. **External systems**: SQLite database, MaxMind GeoLite2 databases under a configured directory, upstream proxy sources, the meow-rs controller, and reverse proxies such as Nginx.

```mermaid
sequenceDiagram
    participant C as "HTTP Client"
    participant Public as "Public Listener"
    participant Cache as "Caches"
    participant Pipeline as "Pipeline Renderer"
    participant DB as "SQLite Database"
    participant Geo as "GeoResolver"
    participant Events as "EventBus"
    participant AdminUI as "Admin UI"

    C->>Public: "GET /sub/{profile_id}"
    Public->>Cache: "Lookup processed output"
    alt Cache hit and fresh
        Cache-->>Public: "Rendered entry"
        Public-->>C: "200 + profile"
    else Cache miss or stale
        Public->>Pipeline: "Render inline"
        Pipeline->>DB: "Read profiles, sources, proxies"
        DB-->>Pipeline: "Rows"
        Pipeline->>Geo: "Resolve host facts"
        Geo-->>Pipeline: "Country/city/ASN facts"
        Pipeline-->>Cache: "Store Rendered entry"
        Cache-->>Public: "Body"
        Public-->>C: "200 + profile"
    end

    AdminUI->>Events: "Subscribe to /admin/events"
    Events-->>AdminUI: "fetch.queued | started | done | failed"
```

**Diagram sources**
- [crates/fumox-server/src/serve.rs:120-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L120-L190)
- [crates/fumox-server/src/cache.rs:60-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L60-L180)
- [crates/fumox-core/src/geo.rs:18-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L18-L30)
- [crates/fumox-server/src/events.rs:13-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L13-L60)

## Detailed Component Analysis

### Admin State Sharing Through `AdminState`
The admin panel is not backed by a traditional user table. Instead, its handlers share a single `AdminState` structure containing nearly all runtime dependencies. This design ensures that:

- Database connections come from a shared pool.
- Rendered subscriptions are drawn from the same Moka-backed cache used by the public listener.
- Geo enrichment uses a shared resolver for normal processing and another full resolver for on-demand card enrichment.
- The scheduler refresh channel lets admin requests trigger immediate source refreshes without blocking when the queue is full.
- Fetch status comes from the shared scheduler state and event bus.
- Rate limiters, trusted-proxy CIDRs, allowed-host allowlists, i18n catalogs, live configuration snapshots, export capability tokens, journal counts, and session flashes are owned once per process.

This shared ownership means rotations such as exporting tokens or updating configuration are visible to the serving layer immediately within the process.

```mermaid
classDiagram
    class AdminState {
        +DbPool pool
        +Caches caches
        +GeoResolver geo
        +FullResolver geo_full
        +Sender~String~ refresh_tx
        +SchedulerState scheduler
        +EventBus events
        +Fetcher fetcher
        +SocketAddr server_bind
        +RateLimiter login_limiter
        +RateLimiter admin_limiter
        +Vec~IpNet~ trusted_cidrs
        +TrustedHeader trusted_header
        +HostAllowlist host_allowlist
        +Locales locales
        +ResolvedConfigPath config_path
        +bool config_writable
        +RwLock~AppConfig~ live_config
        +TokenCache export_token
        +JournalCounts journal_counts
        +FlashStore flashes
    }

    class Caches
    class EventBus
    class GeoResolver
    class FullResolver
    class Fetcher
    class SchedulerState
    class DbPool

    AdminState --> Caches : "cloned"
    AdminState --> EventBus : "broadcast updates"
    AdminState --> GeoResolver : "pipeline enrichment"
    AdminState --> FullResolver : "on-demand admin card lookup"
    AdminState --> Fetcher : "dry-run previews"
    AdminState --> SchedulerState : "refresh status"
    AdminState --> DbPool : "all queries"
```

**Diagram sources**
- [crates/fumox-server/src/admin/mod.rs:45-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L45-L190)

**Section sources**
- [crates/fumox-server/src/admin/mod.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L200)
- [crates/fumox-server/src/main.rs:120-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L120-L190)

### Event Bus and Real-Time SSE Notifications
The scheduler publishes structured fetch lifecycle events onto an in-process broadcast channel:

1. A source becomes queued because of concurrency limits.
2. A fetch begins.
3. A fetch finishes successfully.
4. A fetch fails.

The admin panel subscribes over SSE. If the SSE stream is lost or unavailable, polling fragments continue working. Dropped events are acceptable because they are notifications, not the source of truth.

```mermaid
flowchart TD
    SourceFetch["Source Refresh Triggered"] --> QueueEvent["Publish FETCH_QUEUED"]
    QueueEvent --> StartEvent["Publish FETCH_STARTED"]
    StartEvent --> Success{"Fetch Succeeds?"}
    Success -->|Yes| DoneEvent["Publish FETCH_DONE"]
    Success -->|No| FailedEvent["Publish FETCH_FAILED"]
    DoneEvent --> SSE["Admin Panel Receives Notification"]
    FailedEvent --> SSE
```

**Diagram sources**
- [crates/fumox-server/src/events.rs:14-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L14-L60)

**Section sources**
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)

### Moka-Powered Cached Subscription Rendering
The subscription rendering path treats SQLite as the source of truth and caches only the rendered response bodies. Key characteristics include:

- Cache entries are keyed by processed endpoints such as `sub:{profile_id}` and `src:{source_id}`.
- Capacity is measured in bytes, not entries, because rendered subscriptions can be large.
- Entries carry a freshness timestamp; stale entries may still be served while a background re-render is scheduled.
- Invalidations run where data changes rather than relying purely on time-to-live.
- Each cached key records which source identifiers contributed to it. When a source changes, only affected keys are invalidated.
- Concurrent requests for the same key cooperate: duplicate inline renders are suppressed, and readers wait briefly for a leader instead of repeatedly re-rendering.

```mermaid
flowchart TD
    Request["Render Request"] --> CheckCache["Check Moka Processed Cache"]
    CheckCache --> Hit{"Hit and Fresh?"}
    Hit -->|Yes| ReturnCached["Return Cached Body"]
    Hit -->|No| Claim["Claim Inline Render Scope"]
    Claim --> Leader{"Another Render In Progress?"}
    Leader -->|Yes| WaitLeader["Wait for Leader Result"]
    Leader -->|No| BuildFromDB["Render From Profiles, Sources, Proxies"]
    BuildFromDB --> Enrich["Apply Pipeline + Geo Facts"]
    Enrich --> Store["Put Rendered Entry Into Cache"]
    WaitLeader --> Result{"Result Valid?"}
    Result -->|Yes| CacheUpdate["Store Successful Result"]
    Result -->|No| FailTTL["Record Failure TTL"]
    Store --> ReturnRendered["Return Rendered Response"]
    CacheUpdate --> ReturnRendered
    FailTTL --> ReturnStale["Return Failure-Friendly Output"]
    ReturnStale --> End(["End"])
    ReturnCached --> End
    ReturnRendered --> End
```

**Diagram sources**
- [crates/fumox-server/src/cache.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L1-L180)

**Section sources**
- [crates/fumox-server/src/cache.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L1-L180)

### Host-Gating and SSRF Protection
Outbound safety is enforced in multiple places:

- The host-gate module canonicalizes `Host` header values and compares them against an allowlist constructed at configuration load time. Malformed values are rejected safely without echoing attacker-controlled content.
- Public listeners accept only hosts matching their configured allowlist; when set, the host-gate also prevents exported token URLs from pointing at an arbitrary `Host`.
- Outbound fetch paths, including geo DNS resolution and the meow-rs controller address, use shared SSRF vetting. Public addresses are rejected unless explicitly enabled for isolated testing.
- The meow-rs controller must resolve to loopback or private addresses; otherwise the probe refuses it because the controller carries a bearer token and can rewrite the kernel configuration.

```mermaid
graph LR
  Inbound["Inbound Request"] --> HostGate["Host Allowlist Check"]
  HostGate --> Allowed{"Host Allowed?"}
  Allowed -->|No| Reject["Reject Request"]
  Allowed -->|Yes| Handle["Serve Subscription or Admin Page"]

  Outbound["Outbound Request"] --> SSRF["SSRF Vet Address / Resolver"]
  SSRF --> Public{"Is Public?"}
  Public -->|Yes| Deny["Deny Unless Explicitly Allowed"]
  Public -->|No| Dial["Dial Target"]
```

**Diagram sources**
- [crates/fumox-server/src/host_gate.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L1-L120)
- [crates/fumox-server/src/serve.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L60-L120)
- [crates/fumox-core/src/geo.rs:18-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L18-L30)
- [crates/fumox-probe/src/meow.rs:70-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L70-L150)

**Section sources**
- [crates/fumox-server/src/host_gate.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L1-L120)
- [crates/fumox-server/src/serve.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L60-L120)
- [crates/fumox-probe/src/meow.rs:70-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L70-L150)

### TLS and Crypto Provider Installation
Both binaries use Rustls-backed HTTP clients through reqwest. The shared TLS module installs the Ring crypto provider once per process using a synchronization primitive that rejects repeated replacement but does not panic if another provider was already installed. Any HTTP client created after this initialization is expected to work.

```mermaid
flowchart TD
    Start["Process Startup"] --> Install["Install Ring Crypto Provider"]
    Install --> Installed{"Provider Already Installed?"}
    Installed -->|Yes| Keep["Keep Existing Provider"]
    Installed -->|No| SetDefault["Set As Default Provider"]
    SetDefault --> Ready["Clients Can Use rustls/TLS"]
    Keep --> Ready
```

**Diagram sources**
- [crates/fumox-core/src/tls.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs#L1-L30)

**Section sources**
- [crates/fumox-core/src/tls.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs#L1-L30)

### MaxMind GeoLite2 Runtime Resolution
Geo enrichment reads `.mmdb` files from a configured directory rather than embedding them. The server resolves missing, corrupted, or aged files during startup within a bounded download budget, and continues slower downloads in the background. Multiple `moka::future::Cache` instances exist:

- Per-process GeoLite2 file readers are opened once per directory and reused, preventing repeated multi-megabyte file reads.
- Resolved host facts are cached, distinguishing between negative DNS results, known-address facts, and resolver failures.
- The admin panel has a separate full resolver instance for on-demand proxy card enrichment, independent of whether pipeline-level geo enrichment is enabled.
- Without usable databases, geo enrichment degrades gracefully with a warning instead of failing the server.

```mermaid
flowchart TD
    Init["Startup"] --> Scan["Scan Geo Database Directory"]
    Scan --> Missing{"Any Missing or Stale .mmdb?"}
    Missing -->|Yes| Download["Download Within Budget"]
    Missing -->|No| Skip["Use Provided Files"]
    Download --> OpenReaders["Open Readers Once Per Process"]
    Skip --> OpenReaders
    OpenReaders --> Resolve["Resolve IP to Country/City/ASN"]
    Resolve --> FactCache["Fact Cache Per Host"]
    Resolve --> Display["Display Name Template"]
```

**Diagram sources**
- [crates/fumox-core/src/geo.rs:1-65](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L65)
- [README.md:38-67](https://github.com/viktor45/fumox/blob/main/README.md#L38-L67)

**Section sources**
- [crates/fumox-core/src/geo.rs:1-65](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L65)
- [README.md:38-67](https://github.com/viktor45/fumox/blob/main/README.md#L38-L67)

### meow-rs Probe Integration
The probe performs T2 tunnel checks by talking to meow-rs over a REST API. Its client:

- Pings `/version` for liveness.
- Sends hot-reload YAML to `/configs`.
- Requests `/proxies/{name}/delay` for each proxy.
- Reads `/memory` for admin presentation.
- Attaches a bearer token when configured.
- Validates the configured controller host:port at startup and again before batches.
- Treats engine unavailability as non-fatal, skipping T2 checks while preserving T1 behavior.

```mermaid
sequenceDiagram
    participant Probe as "Probe Process"
    participant Meow as "MeowREST Client"
    participant MeowSvc as "meow-rs Controller"
    participant DB as "SQLite Database"

    Probe->>Meow: "Check liveness"
    Meow->>MeowSvc: "GET /version"
    MeowSvc-->>Meow: "Version or error"
    Probe->>Meow: "Reload generated Clash YAML"
    Meow->>MeowSvc: "PUT /configs"
    Probe->>Meow: "Run proxy delay checks"
    Meow->>MeowSvc: "GET /proxies/{name}/delay"
    MeowSvc-->>Meow: "Verdict or ServiceUnavailable"
    Meow-->>Probe: "Collect outcomes"
    Probe->>DB: "Persist T1/T2/results"
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-probe/src/meow.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L35)

**Section sources**
- [crates/fumox-probe/src/meow.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L35)
- [crates/fumox-probe/src/meow.rs:70-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L70-L150)
- [docker-compose.yml:20-55](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L20-L55)

### Server Lifecycle and Shared Infrastructure
At process startup, the server:

1. Parses CLI flags and loads configuration from a TOML file merged with environment overrides.
2. Initializes tracing/logging once.
3. Connects to SQLite and runs schema migrations.
4. Generates or loads an export capability token.
5. Spawns geo database downloader logic.
6. Builds a fetcher and scheduler with concurrency and retention settings.
7. Creates the shared caches, geo resolver, event bus, and refresh channel.
8. Builds the public router and, if enabled, the admin router.
9. Binds listeners only after migration completion.

Key shared infrastructure patterns:

- **SQLite WAL mode**: The core database connector initializes the pool used by both binaries.
- **Migrations before listeners**: A health-check path exercises setup without binding sockets; docker compose depends on service health to prevent the probe from racing the migration phase.
- **Logging and redaction**: Logging is initialized once and secrets such as the admin token are redacted in printed configuration output.
- **Configuration validation**: Trusted-proxy IP lists and host allowlists are validated and canonicalized early, rejecting invalid entries rather than silently accepting unsafe values.
- **Token generation**: Stable capability tokens are persisted in metadata and cached in memory so subscription exports avoid per-request database reads.
- **Admin session tokens**: Session cookies are HMAC-signed, bound to a version tag, expiration, and a persistent revocation epoch in the `meta` table. Rotation or logout increments the epoch, invalidating older copies.

```mermaid
flowchart TD
    Bootstrap["Load Config"] --> Tracing["Initialize Tracing and Warnings"]
    Tracing --> DBConnect["Connect SQLite Pool"]
    DBConnect --> Migrate["Run Database Migrations"]
    Migrate --> ExportToken["Ensure Capability Token"]
    ExportToken --> GeoInit["Initialize Geo Downloader + Resolver"]
    GeoInit --> SchedulerBuild["Build Fetcher, Scheduler, Caches, EventBus"]
    SchedulerBuild --> BuildRouter["Build Public + Admin Routers"]
    BuildRouter --> BindListeners["Bind Listeners"]
    BindListeners --> Running["Serve Subscriptions + Admin + SSE"]
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:45-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L45-L190)
- [crates/fumox-server/src/admin/auth.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L80)
- [docker-compose.yml:132-170](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L132-L170)

**Section sources**
- [crates/fumox-server/src/main.rs:45-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L45-L190)
- [crates/fumox-server/src/admin/auth.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L120)
- [docker-compose.yml:132-170](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L132-L170)

### External Integrations

#### Upstream Proxy Sources
Sources behind varying authentication methods are handled through the shared fetcher and scheduler, which are wired with configuration controls such as private URL allowances and SSRF DNS timeouts. The handler code validates incoming requests and routes them through pipeline rendering and ingestion; the cache layer accelerates repeated rendering of successful responses.

#### Reverse Proxies and Nginx
When running behind a reverse proxy:

- `[server].trust_proxy_ips` and `[admin].trust_proxy_ips` must contain the proxy’s subnet so per-IP rate limiting distinguishes real clients rather than collapsing all traffic to the proxy’s IP.
- `trust_proxy_header` identifies which forwarding header is honored.
- Both listeners require `[server].allowed_hosts` and `[admin].allowed_hosts` to contain the public hostname. Without these, the public export links and admin-rendered URLs can reflect untrusted `Host` headers.
- The Compose file documents placing nginx in front of HTTPS termination while keeping server ports internal, or exposing the admin panel through SSH tunnels.

**Section sources**
- [README.md:69-108](https://github.com/viktor45/fumox/blob/main/README.md#L69-L108)
- [docker-compose.yml:170-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L170-L272)
- [crates/fumox-server/src/host_gate.rs:100-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L100-L180)
- [crates/fumox-server/src/serve.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L60-L120)

## Dependency Analysis
The architecture favors shared, typed process objects rather than tight coupling between request handlers and infrastructure:

```mermaid
graph TB
  Core["fumox-core"] --> DB["SQLite Pool + Models"]
  Core --> Config["AppConfig Validation"]
  Core --> SSRTLS["SSRF Policy + TLS Provider"]
  Core --> GeoLib["GeoResolver"]

  ServerBin["fumox-server"] --> Core
  ServerBin --> Admin["AdminState + Handlers"]
  ServerBin --> Pub["Public Routes + Caches"]
  ServerBin --> Events["EventBus"]
  ServerBin --> Sch["Scheduler + Fetcher"]

  ProbeBin["fumox-probe"] --> Core
  ProbeBin --> Meow["MeowClient"]
  Meow --> Ext["meow-rs REST API"]

  ServerBin --> DB
  ProbeBin --> DB
  Sch --> ExtS["External Upstream Sources"]
  GeoLib --> MMDB["MaxMind .mmdb Files"]
```

**Diagram sources**
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-server/src/main.rs:28-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L28-L190)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-probe/src/meow.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L35)

**Section sources**
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-server/src/main.rs:28-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L28-L190)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)

## Performance Considerations
- The processed subscription cache is byte-bounded to avoid unbounded growth from megabyte-sized outputs.
- Stale-while-revalidate semantics reduce request latency and prevent repeated expensive renders when upstream feeds are degraded.
- Generation tracking prevents storing a pre-change render after an invalidation.
- Geo fact lookups are capped in concurrency and cached per host.
- GeoLite2 database readers are opened once per directory per process.
- The event bus buffers only recent notifications; dropping an SSE event is safe because polling is the authoritative update mechanism.
- Health checks exercise startup and migration logic without binding sockets, reducing false alarms during startup or reload.
- The probe’s meow-rs backoff avoids charging failures in probes against healthy proxies when the control plane itself is down.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common integration points to inspect:

- **Admin panel not reachable or rate limited**: Verify `FUMOX_ADMIN__SECURE_COOKIES` matches the protocol, that reverse proxy CIDRs are configured, and trusted proxy headers match what the frontend writes.
- **Export URLs point at wrong hosts**: Ensure both listeners have matching `allowed_hosts`; otherwise the admin link builder and public listener trust uncontrolled `Host` headers.
- **Geo enrichment missing**: Confirm `.mmdb` files exist in the configured Geo directory and are readable. On first start, downloads are attempted within the configured budget.
- **Probe stops probing T2 tunnels**: Check whether the meow-rs REST API is available, the configured controller address is loopback or private, and the bearer token is valid. Engine outages are retried with backoff rather than causing probe failure.
- **SQLite race on startup**: Rely on compose health checks or equivalent readiness signals; migrations finish before listeners bind, and the health-check command validates this sequence.
- **Session surviving logout**: Logout bumps a server-side epoch in the `meta` table. Persistent database write failures warn in logs and do not instantly revoke copied cookies.

**Section sources**
- [README.md:69-108](https://github.com/viktor45/fumox/blob/main/README.md#L69-L108)
- [crates/fumox-server/src/admin/auth.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L60-L120)
- [crates/fumox-probe/src/meow.rs:120-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L120-L160)
- [docker-compose.yml:140-210](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L140-L210)

## Conclusion
Fumox organizes component interactions around a few durable boundaries:

- `AdminState` centralizes admin-panel dependencies.
- `EventBus` decouples scheduler results from admin UI presentation.
- Moka caches speed up repeated subscription rendering without becoming authoritative storage.
- Host-gating and SSRF policies harden both inbound and outbound paths.
- TLS provider installation is process-wide and idempotent.
- Geo enrichment integrates MaxMind `.mmdb` files at runtime and degrades safely.
- The probe coordinates with meow-rs and persists measurable health back into SQLite.
- Reverse proxies and upstream sources are integrated through explicit trust and allowlist configuration.

Together, these interactions form a service whose external dependencies are clearly separated from internal processing, while shared startup infrastructure keeps the server and probe consistent across restarts.