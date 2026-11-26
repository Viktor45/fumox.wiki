# Crate Workspace and Shared Domain

<cite>
**Referenced Files in This Document**
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [crates/fumox-core/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [crates/fumox-server/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [crates/fumox-probe/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-core/src/bootstrap.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/repo/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [crates/fumox-server/src/admin/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [crates/fumox-probe/src/meow.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Workspace Overview](#workspace-overview)
3. [Fumox Core: Shared Domain Library](#fumox-core-shared-domain-library)
4. [Fumox Server: HTTP Runtime and Admin Panel](#fumox-server-http-runtime-and-admin-panel)
5. [Fumox Probe: Health-Check Daemon](#fumox-probe-health-check-daemon)
6. [Workspace Dependency Direction](#workspace-dependency-direction)
7. [Developer Modification Guide](#developer-modification-guide)
8. [Architecture Diagrams](#architecture-diagrams)
9. [Performance and Deployment Considerations](#performance-and-deployment-considerations)
10. [Troubleshooting Checklist](#troubleshooting-checklist)
11. [Conclusion](#conclusion)

## Introduction

Fumox is a proxy-subscription service built as a Rust Cargo workspace with three sibling binaries, each deployed as its own process:

| Crate | Runtime | Primary job | Exposed through public API? |
|---|---|---|---|
| `fumox-core` | Library | Shared domain models, configuration schema, repository layer over SQLite, parsers/formats, geolocation lookup, security guards, logging helpers, bootstrap helpers | Yes |
| `fumox-server` | Tokio + Axum | Public `/sub` and `/src` endpoints, background source fetch/pipeline, admin panel with server-side-rendered UI, scheduler, caching, lifecycle wiring | Binary only |
| `fumox-probe` | Tokio daemon | Background T1 (TCP/TLS health checks) and T2 (meow-rs tunnel latency checks), quarantine and second-chance recovery | Binary only |

The central design principle is **unidirectional dependency**. Both binaries depend on the shared library so they can read the same `AppConfig`, use the same `ProxyEntry` schema, write to the same tables through the same repository functions, and share bootstrap/logging behavior. Nothing in `fumox-core` depends on Axum, Askama templates, HTML rendering, scheduler state, or process-shutdown plumbing. That keeps database/domain changes safe for both consumers while letting web and probe concerns evolve independently.

## Workspace Overview

The workspace root declares:

- Resolver version 2.
- Three workspace members under `crates/`.
- A shared `[workspace.package]` section setting version `0.2.0`, edition `2024`, rust-version `1.98`, and license `MIT`.
- Centralized dependency versions in `[workspace.dependencies]` so internal crates do not pin their own unrelated versions.
- A release profile enabling thin LTO and stripping debug symbols.

Each member crate opts into the shared package metadata using `version.workspace = true`, `edition.workspace = true`, `rust-version.workspace = true`, and `license.workspace = true`. This guarantees that all three binaries are compiled with the same language toolchain and semantic version without duplicating values in every manifest.

Internal cross-crate dependency resolution goes through one workspace declaration:

```mermaid
graph TB
    Workspace["Root Cargo.toml"] --> Core["fumox-core"]
    Workspace --> Server["fumox-server"]
    Workspace --> Probe["fumox-probe"]
    Core -. "library" .-> Workspace
    Server --> Core
    Probe --> Core
```

**Diagram sources**
- [Cargo.toml:1-11](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L11)
- [Cargo.toml:16-20](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L16-L20)
- [Cargo.toml:37-37](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L37-L37)
- [crates/fumox-server/Cargo.toml:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L12)
- [crates/fumox-probe/Cargo.toml:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L12)

### Workspace-wide settings summary

| Setting | Value | Meaning |
|---|---:|---|
| `resolver` | `2` | Enables the Cargo v2 resolver used by edition 2024 and newer patterns. |
| `version` | `0.2.0` | Semantic version applied to all workspace members unless overridden. |
| `edition` | `2024` | Language edition required across the workspace. |
| `rust-version` | `1.98` | Minimum supported Rust version. |
| `license` | `MIT` | License propagated to workspace packages. |
| Internal crate entry | `fumox-core = { path = "crates/fumox-core" }` | Single canonical reference point for both consumers. |
| External dependencies | Centralized under `[workspace.dependencies]` | Prevents conflicting feature sets between crates. |

**Section sources**
- [Cargo.toml:1-11](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L11)
- [Cargo.toml:13-20](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L13-L20)
- [Cargo.toml:140-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L140-L141)

## Fumox Core: Shared Domain Library

`fumox-core` is the only crate without an HTTP server, browser-facing templates, scheduler loop, or separate binary lifecycle. Its public surface in `lib.rs` exposes modules and re-exports focused around:

| Area | Responsibility | Why it belongs here |
|---|---|---|
| Models | `ProxyEntry`, `Scheme`, domain error representation | Both web rendering and probing reason about the same wire shapes. |
| Configuration | Layered TOML → environment-variable config schema | The server and probe must agree on defaults, override rules, and validation. |
| Repository | Free async functions per table family (`proxy`, `sources`, `profiles`, `probe`, …) | Encapsulates queries behind the SQLite schema rather than scattering SQL inside handlers. |
| Parsers/formats | Protocol parse logic (Clash, Sing-box, URI/SS/Vmess) and output formats | Parsing does not need HTTP; output formats are needed by both endpoints and exports. |
| Geo lookup | MaxMind-based IP-to-country mapping | Used by server routes and probe results. |
| Security guards | SSRF validation, trusted headers, SQLite guard, TLS crypto provider setup | Protection logic is useful regardless of whether it runs next to an HTTP listener. |
| Logging | Tracing initialization wrapper | The server uses server tracing; the probe uses probe tracing. Both call shared helpers. |
| Bootstrap | Crypto-provider install, config load/print, runtime report helpers | Prevents server and probe from diverging in startup wording and ordering. |

```mermaid
graph TB
    Lib["fumox-core/src/lib.rs"] --> Bootstrap["bootstrap.rs"]
    Lib --> Config["config.rs"]
    Lib --> ConfigWriter["config_writer.rs"]
    Lib --> Db["db.rs"]
    Lib --> Error["error.rs"]
    Lib --> Fingerprint["fingerprint.rs"]
    Lib --> Formats["formats"]
    Lib --> Geo["geo.rs"]
    Lib --> Ingest["ingest.rs"]
    Lib --> Logging["logging.rs"]
    Lib --> Models["models.rs"]
    Lib --> Params["params.rs"]
    Lib --> Parsers["parsers"]
    Lib --> ProbeBacklog["probe_backlog.rs"]
    Lib --> Repo["repo"]
    Lib --> SqliteGuard["sqlite_guard.rs"]
    Lib --> Ssrf["ssrf.rs"]
    Lib --> Tls["tls.rs"]
    Lib --> Token["token.rs"]
    Models --> Schemes["Protocol schemes<br/>Wire names & aliases"]
    Repo --> Tables["SQLite table families<br/>probes / proxies / sources / profiles"]
```

**Diagram sources**
- [crates/fumox-core/src/lib.rs:3-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L26)
- [crates/fumox-core/src/models.rs:9-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L9-L100)
- [crates/fumox-core/src/repo/mod.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L15)

### Configuration model

Configuration follows a layered approach:

1. Built-in defaults.
2. TOML file at the resolved path.
3. Environment variables prefixed with `FUMOX_` using double underscores for sections.
4. Unknown keys are rejected to fail fast on typos.

The top-level configuration structure groups server, database, fetch, ingest, geo, network, admin, probe, meow, retention, and log settings. Because both binaries read this shape, it is deliberately free of runtime-only concepts like Axum `Router`, SSE channels, or askama template buffers.

```mermaid
classDiagram
    class AppConfig {
        +ServerConfig server
        +DatabaseConfig database
        +FetchConfig fetch
        +IngestConfig ingest
        +GeoConfig geo
        +NetworkConfig network
        +AdminConfig admin
        +ProbeConfig probe
        +MeowConfig meow
        +RetentionConfig retention
        +LogConfig log
    }

    class LoadedConfig {
        +AppConfig config
        +ResolvedConfigPath path
    }

    class ResolvedConfigPath {
        <<enum>>
        +Loaded(path)
        +Missing
        +path_or_default()
    }

    LoadedConfig --> AppConfig : "contains"
    LoadedConfig --> ResolvedConfigPath : "resolves to"
```

**Diagram sources**
- [crates/fumox-core/src/config.rs:40-88](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L40-L88)

**Section sources**
- [crates/fumox-core/src/lib.rs:3-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L26)
- [crates/fumox-core/src/config.rs:4-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L4-L110)
- [crates/fumox-core/src/models.rs:4-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L4-L25)
- [crates/fumox-core/src/repo/mod.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L15)

## Fumox Server: HTTP Runtime and Admin Panel

`fumox-server` is responsible for:

- Command-line parsing via Clap.
- Loading effective configuration and printing it when requested.
- Initializing tracing for server logging.
- Connecting to SQLite and running migrations.
- Spawning background source refreshes through a scheduler.
- Serving public subscription endpoints over an exposed listener.
- Serving a server-side-rendered administrative interface over a loopback listener.
- Performing graceful shutdown after SIGINT/SIGTERM, including draining long-lived routes such as server-sent events and large exports.

Its entry point imports from `fumox-core`:

| Import area | Purpose |
|---|---|
| `fumox_core::bootstrap` | Loads config, installs TLS provider, supports `--print-config`. |
| `fumox_core::logging::init_tracing` | Sets up server tracing level. |
| `fumox_core::db::{connect_pool, migrate_with}` | Opens SQLite pool and applies migrations. |
| `fumox_core::geo::GeoResolver` | Converts IPs to country information. |
| `fumox_core::{config, models, repo}` | Reads config types, maps domain models, accesses repository functions. |

```mermaid
flowchart TD
    Start(["Binary start"]) --> ParseCli["Parse CLI arguments"]
    ParseCli --> CheckHealth{"health_check mode?"}
    CheckHealth -->|Yes| RunHealth["Run lightweight HTTP health check"]
    CheckHealth -->|No| LoadBootstrap["fumox_core::bootstrap::load_or_print"]
    LoadBootstrap --> InitLogging["Init tracing"]
    InitLogging --> ConnectDb["Connect SQLite pool"]
    ConnectDb --> Migrate["Run database migrations"]
    Migrate --> BuildState["Build caches, geo, event bus, scheduler"]
    BuildState --> PublicApp["Build public Axum app"]
    BuildState --> AdminRouter["Build admin router"]
    PublicApp --> Listeners["Bind listeners"]
    AdminRouter --> Listeners
    Listeners --> Shutdown["Graceful drain on signal"]
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:3-85](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L3-L85)
- [crates/fumox-server/src/main.rs:86-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L86-L180)
- [crates/fumox-core/src/bootstrap.rs:10-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L10-L55)

### Public subscription route responsibilities

The public route module implements:

- Profile subscriptions at `/sub/{token|slug}`.
- Source data at `/src/{token|slug}`.
- Export endpoints for alive/ready lists.
- Health endpoint.

Its documentation explains how failures map to response behavior: recoverable upstream errors produce stale-but-valid responses marked stale, client-network errors return the upstream status without caching, parse errors can fall back to cached snapshots, quarantined proxies can produce empty valid output with warnings, and entries unsupported by the output format are skipped with a warning count. These choices belong in the server because they are part of the HTTP contract, not the database row shape.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Serve as "Public handler"
    participant Cache as "Caches"
    participant Repo as "Repository"
    participant Pipeline as "Pipeline"
    participant Format as "Format writer"

    Client->>Serve: GET "/sub/:identifier"
    Serve->>Cache: Try rendered snapshot
    alt Cache hit
        Cache-->>Serve: Rendered result
    else Cache miss or invalid
        Serve->>Repo: Read profiles/proxies/sources
        Repo-->>Serve: Domain rows
        Serve->>Pipeline: Compile and run pipeline
        Pipeline-->>Serve: Candidate entries
        Serve->>Format: Write selected output format
        Format-->>Serve: Serialized payload
        Serve->>Cache: Store fresh result
    end
    Serve-->>Client: 200 with subscription body
```

**Diagram sources**
- [crates/fumox-server/src/serve.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L30)
- [crates/fumox-core/src/repo/mod.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L15)

**Section sources**
- [crates/fumox-server/src/main.rs:3-85](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L3-L85)
- [crates/fumox-server/src/main.rs:86-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L86-L180)
- [crates/fumox-server/src/serve.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L35)
- [crates/fumox-server/src/admin/mod.rs:3-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L3-L40)

## Fumox Probe: Health-Check Daemon

`fumox-probe` runs separately from the web server. Its documentation describes each cycle:

1. Process quarantine-due proxies.
2. Handle the priority queue for recently inserted proxies.
3. Perform T1 sampling against TCP connect / TLS handshake targets.
4. Run T2 tunnel checks through the external `meow-rs` REST API.
5. Update proxy lifecycle state and retention records in SQLite.

The main module uses `fumox_core` types directly:

| Symbol | Consumed meaning |
|---|---|
| `fumox_core::AppConfig` | Reads probe, meow, database, and retention settings. |
| `fumox_core::db::DbPool` | Reuses the shared connection handle configuration pattern. |
| `fumox_core::models::ProxyEntry, Scheme, now_ts` | Uses the same scheme enumeration and timestamp function as other crates. |
| `fumox_core::repo::probe, proxies, retention, meta_get, meta_set` | Writes probe outcomes and updates persistent lifecycle state. |

The meow integration is intentionally isolated in its own module. It talks to an external controller over HTTP but remains part of the probe binary, not part of the shared library, because HTTP interaction with an external component is part of probe-specific lifecycle logic. Still, it reads configuration and returns protocol-safe verdicts through `fumox_core` types.

```mermaid
flowchart TD
    CycleStart(["Probe cycle start"]) --> Quarantine["Quarantine due"]
    Quarantine --> Coverage["Coverage lanes"]
    Coverage --> T1["T1 sample: TCP / TLS"]
    T1 --> MeowReady{"meow-rs available?"}
    MeowReady -->|No| T1Only["Skip T2 batch<br/>journal unavailable"]
    MeOWUnavailable --> T1Only
    MeowReady -->|Yes| T2Batch["T2 tunnel batch"]
    T2Batch --> Aggregate["Aggregate successes, failures, unavailable"]
    Aggregate --> BatchPing["Batch liveness ping"]
    BatchPing --> ApplyVerdicts["Apply proxy verdicts and quarantine ladder"]
    ApplyVerdicts --> ScheduleNext["Schedule next period"]
    ScheduleNext --> CycleEnd(["Cycle ends"])
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L25)
- [crates/fumox-probe/src/meow.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L25)

**Section sources**
- [crates/fumox-probe/src/main.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L35)
- [crates/fumox-probe/src/meow.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L25)
- [crates/fumox-probe/Cargo.toml:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)

## Workspace Dependency Direction

```mermaid
graph LR
    SubA["HTTP concerns<br/>Axum, routes, admin UI"] --> Core["Shared domain<br/>Models + Config + Repository"]
    SubB["Background scheduling<br/>Fetcher + Scheduler + Caching"] --> Core
    SubC["Process lifecycle<br/>CLI + Graceful shutdown"] --> Core
    ProbeDaemon["Probe lifecycle<br/>T1/T2 batches + Backoff"] --> Core
```

This dependency direction was chosen for clear architectural separation:

| Concern | Lives in | Reason it stays there |
|---|---|---|
| HTTP request/response | `fumox-server` | Web framework, content negotiation, rate-limit middleware, and routing should not leak into the shared library. |
| Browser UI and server-side templates | `fumox-server/admin` | Askama templates, HTMX-driven admin flows, translations, and themes are presentation-layer details. |
| Scheduled fetching | `fumox-server/scheduler` | Job loops, refresh channels, and retention scheduling are runtime orchestration tasks. |
| Process startup/shutdown | `fumox-server` and `fumox-probe` | Each binary may initialize tracing differently and has its own signal-drain semantics. |
| Database schema interpretation | `fumox-core` | Both binaries must interpret the same SQLite layout consistently. |
| Configuration schema | `fumox-core` | Changing defaults or adding a setting affects both services; keeping it in one place avoids drift. |
| Repository layer | `fumox-core` | Keeps SQL and transaction boundaries close to the schema definition rather than repeating them in controllers. |
| Proxy models and protocol schemes | `fumox-core` | Ensures parser, server endpoint, admin view, and probe verdict all describe the same type. |

This arrangement also helps tests: internal test utilities (such as the optional `test-util` feature in `fumox-core`) can be enabled by consumer crates without pulling production HTTP dependencies into the core build.

**Section sources**
- [crates/fumox-core/Cargo.toml:10-21](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L10-L21)
- [crates/fumox-server/Cargo.toml:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L27)
- [crates/fumox-probe/Cargo.toml:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L27)

## Developer Modification Guide

### Adding a new proxy parser

Modify `fumox-core`.

1. Add or extend the protocol handling under `fumox-core/src/parsers`.
2. If the output encoding matters, add or adjust `fumox-core/src/formats`.
3. Extend `Scheme` only if the new protocol introduces a new wire name.
4. Add unit tests in the same crate so parsers can be validated without running the HTTP server or probe.

Do not introduce Axum extractors, request bodies, or response writers into the parser module. Let the server's fetch or export path consume the parser and render the result.

Common places to inspect:

- Protocol enum and wire spelling normalization.
- Parser dispatcher and existing examples.
- Output serialization for Clash/Sing-box-style formats.
- Shared fixtures used by integration tests.

**Section sources**
- [crates/fumox-core/src/lib.rs:8-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L8-L22)
- [crates/fumox-core/src/models.rs:9-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L9-L25)
- [crates/fumox-core/Cargo.toml:1-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)

### Adding a new HTTP endpoint

Modify `fumox-server`, but keep business logic thin.

1. Choose whether the route is public or admin-only.
2. For admin endpoints, register the handler under the admin router and reuse `AdminState`.
3. For public endpoints, register it under the public router and reuse `AppState`.
4. Fetch data from the repository layer in `fumox-core`, not by constructing raw SQL in the handler.
5. Map `fumox_core::models` types to view structures before rendering.
6. Keep validation, authentication, rate limiting, and cache behavior in dedicated server-side components.

If the route renders an admin page, add the Askama template under the corresponding admin template directory. If it serves data in a format already represented in `fumox-core`, reuse that format serializer rather than duplicating output logic.

**Section sources**
- [crates/fumox-server/src/main.rs:86-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L86-L180)
- [crates/fumox-server/src/serve.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L30)
- [crates/fumox-server/src/admin/mod.rs:3-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L3-L40)

### Changing health-check logic

Modify `fumox-probe`, and reach into `fumox-core` only through established interfaces.

The probe owns the retry/backoff policy, the batch budget, quarantine-ladder decisions, and communication with meow-rs. When a change affects how outcomes are classified:

1. Decide whether the fault belongs to the proxy or to the engine.
2. Keep that distinction explicit: it controls whether the proxy's failure counter increases.
3. Persist results through `fumox_core::repo`.
4. Do not move the batch schedule or T1/T2 control flow into `fumox-core`.
5. Use the shared domain types so probes and server reporting stay aligned.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L35)
- [crates/fumox-probe/src/meow.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/meow.rs#L1-L25)
- [crates/fumox-core/src/repo/mod.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L15)

### Adding a database field

Modify `fumox-core`:

1. Add the database migration under `fumox-core/migrations`.
2. Update the relevant repository query if it participates in persistence or selection.
3. Extend the matching model if the field appears in domain-facing structs.
4. Ensure both binaries continue compiling: this is exactly why the dependency points one way.

Never add a migration file into `fumox-server` or `fumox-probe`; the schema is the single owner of persistence state.

**Section sources**
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/src/repo/mod.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L15)

### Changing configuration schema

Modify `fumox-core`'s configuration module.

Because the server and probe read the same `AppConfig`, any new setting needs:

- A field on the right configuration struct.
- A default value so the service still starts without user overrides.
- A serde attribute describing TOML/environment behavior.
- Validation if the value restricts addresses, ports, durations, or security posture.
- Documentation if the setting is operator-visible, since `--print-config` exposes effective values.

**Section sources**
- [crates/fumox-core/src/config.rs:4-88](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L4-L88)
- [crates/fumox-core/src/bootstrap.rs:22-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L22-L55)

## Architecture Diagrams

### End-to-end runtime diagram

```mermaid
graph TB
    subgraph "Workspace Root"
        WCore["fumox-core"]
        WServer["fumox-server"]
        WProbe["fumox-probe"]
    end

    subgraph "Database"
        DBFile["SQLite"]
        Migrations["migrations/*.sql"]
    end

    subgraph "External Services"
        Sources["Subscription Sources"]
        MeowRs["meow-rs REST API"]
        GeoDB["MaxMind GeoLite2"]
    end

    Sources -- "fetch, parse, reconcile" --> WServer
    WServer -- "SQL" --> DBFile
    WProbe -- "SQL" --> DBFile
    WProbe -- "T2 tunnel check" --> MeowRs
    WServer -- "geolocation" --> GeoDB
    WProbe -- "geolocation" --> GeoDB
    WServer --> WCore
    WProbe --> WCore
    Migrations --> DBFile
```

[No diagram sources attached because this is a deployment/runtime concept not bound to a single source fragment; however, all roles map to files cited earlier.]

### Module-level dependency graph

```mermaid
graph LR
    Config["config.rs"] --> AppSchema["AppConfig tree"]
    Models["models.rs"] --> Schemes["Scheme / ProxyEntry"]
    Repo["repo/mod.rs"] --> Families["Table families"]
    Bootstrap["bootstrap.rs"] --> Config
    Bootstrap --> Tls["tls.rs"]
    Logging["logging.rs"] --> Tracing["tracing subscribers"]
    FumoxServer["fumox-server"] -->|imports| Core["fumox-core"]
    FumoxProbe["fumox-probe"] -->|imports| Core
```

**Diagram sources**
- [crates/fumox-core/src/lib.rs:3-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L3-L26)
- [crates/fumox-core/src/bootstrap.rs:10-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L10-L25)
- [crates/fumox-server/Cargo.toml:14-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L14-L16)
- [crates/fumox-probe/Cargo.toml:14-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L14-L16)

### Request lifecycle sequence

```mermaid
sequenceDiagram
    participant Admin as "Admin user"
    participant Server as "Axum admin router"
    participant AdminState as "AdminState"
    participant CoreModel as "fumox-core models"
    participant Repo as "fumox-core repo"
    participant Database as "SQLite"

    Admin->>Server: Admin panel request
    Server->>AdminState: Route handler
    AdminState->>CoreModel: Read / validate domain types
    AdminState->>Repo: Query / mutate repository
    Repo->>Database: Exec transaction
    Database-->>Repo: Rows or success
    Repo-->>AdminState: Domain object(s)
    AdminState-->>Admin: Rendered page or JSON
```

**Diagram sources**
- [crates/fumox-server/src/admin/mod.rs:41-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L41-L80)
- [crates/fumox-core/src/repo/mod.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L15)
- [crates/fumox-core/src/models.rs:9-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L9-L25)

## Performance and Deployment Considerations

Several workspace-level characteristics affect performance and operational predictability:

- **Edition 2024 and rust-version 1.98**: All crates must compile with the minimum Rust version declared in the workspace. Consumers cannot accidentally opt into a lower MSRV.
- **Thin LTO and strip in release builds**: Reduces final binary size and can improve runtime performance for both server and probe.
- **SQLite vendor choice**: The workspace pins a specific SQLite binding that matches the lockfile and includes the relevant bugfix revision referenced in comments. Probe authorizing SQL is linked against the same underlying library as sqlx.
- **Single cargo audit configuration**: Security auditing is centralized rather than repeated per crate.
- **Separate processes**: Running `fumox-server` and `fumox-probe` separately avoids making the web listener block on health checking, and allows scaling or replacing one side without touching the other.
- **Caching**: The server uses an in-process cache for rendered output; the probe uses bounded channels and batch budgets instead of unbounded queues.
- **TLS provider control**: The workspace documents why `ring` is chosen explicitly and how both binaries avoid carrying multiple providers.

These traits make the workspace safer to deploy but also mean that database, schema, and core library changes require testing both consumers.

[No sources needed since this section summarizes deployment characteristics referenced above but does not analyze new code paths]

## Troubleshooting Checklist

| Symptom | Where to look first | Diagnostic clue |
|---|---|---|
| Server reports missing configuration | `--config` and `FUMOX_CONFIG` | Bootstrap logs resolved path and counts unknown `FUMOX_*` variables. |
| Print-config exits early | `bootstrap::load_or_print` | `--print-config` consumes the normal startup run. |
| Health check fails even though config loads | Separate path before DB/migration | The health-check path avoids opening the database or migrations. |
| Proxy never becomes live | Probe lifecycle and meow-client behavior | Look for quarantine ladder, backoff thresholds, and `ServiceUnavailable` vs `ProxyFailed`. |
| Admin endpoint works but shared model changed elsewhere | `fumox-core` compilation | If the shared library compiles, both consumers usually adapt without extra HTTP code. |
| Parsing succeeds but output is empty | Parsers/formats vs pipeline filtering | Check whether filters removed entries because they were quarantined, incompatible, or unsupported by the format. |
| New setting does not take effect | Configuration loader | Verify section separator and unknown-key rejection behavior. |

**Section sources**
- [crates/fumox-core/src/bootstrap.rs:10-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L10-L55)
- [crates/fumox-core/src/config.rs:4-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L4-L110)
- [crates/fumox-server/src/main.rs:30-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L30-L55)
- [crates/fumox-probe/src/main.rs:15-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L15-L45)

## Conclusion

The Fumox workspace enforces a clean separation between shared domain state and application-specific runtime concerns. `fumox-core` owns what must be identical across processes: models, configuration schema, repository operations, protocol formats, geolocation utilities, security guards, and bootstrap sequencing. `fumox-server` owns HTTP delivery, server-side rendering, scheduled ingestion, and operator UI. `fumox-probe` owns background health-check cycles and recovery policies.

For developers, the most important rule is simple: prefer changing the shared library when the change crosses process boundaries, and prefer changing a consumer crate when the concern involves HTTP, UI, scheduling, or that process's lifecycle. The workspace manifest ties everything together with a common version, edition, toolchain floor, and dependency graph, which makes it easier to keep the three members consistent as the project grows.