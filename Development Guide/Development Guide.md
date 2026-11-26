# Development Guide

<cite>
**Referenced Files in This Document**
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [rustfmt.toml](https://github.com/viktor45/fumox/blob/main/rustfmt.toml)
- [.cargo/audit.toml](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml)
- [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml)
- [crates/fumox-core/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [crates/fumox-server/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [crates/fumox-probe/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-core/src/parsers/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [crates/fumox-core/src/formats/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-core/src/bootstrap.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs)
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [scripts/smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Build, Test, and Quality Tooling](#build-test-and-quality-tooling)
4. [Local Development Workflow](#local-development-workflow)
5. [Core Components](#core-components)
6. [Architecture Overview](#architecture-overview)
7. [Extending the Codebase](#extending-the-codebase)
8. [Database Migration Workflow](#database-migration-workflow)
9. [Debugging Async Tokio Tasks](#debugging-async-tokio-tasks)
10. [Performance Considerations](#performance-considerations)
11. [Dependency Auditing](#dependency-auditing)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction
Fumox is a Rust-based proxy-subscription aggregation service. It fetches subscription lists from multiple sources, parses and filters them through a configurable pipeline, keeps proxies alive with background health checks, and serves clean client-ready subscriptions over HTTP. The admin panel manages sources, profiles, pipelines, logs, probes, settings, and import/export operations.

The workspace ships three Rust crates:

| Crate | Role |
|---|---|
| `fumox-core` | Shared library: models, SQLite schema, migrations, protocol parsers/serializers, geo resolution, configuration loading, ingestion, persistence, telemetry initialization, TLS provider setup, fingerprinting, and security helpers. |
| `fumox-server` | Binary that exposes public subscription endpoints, the admin web interface, source fetching, processing pipelines, scheduling, cache backfill, and geo database management. |
| `fumox-probe` | Health-check binary for T1 TCP/TLS reachability and T2 tunnel checks via meow-rs, plus proxy quarantine, second chance recovery, retry backoff, cycle budgeting, and batch lifecycle coordination. |

An external helper process, meow-rs (a mihomo-compatible proxy kernel), is invoked by the probe but is not installed or managed by Fumox itself; its REST controller endpoint receives generated configurations produced during probe batches.

**Section sources**
- [README.md:1-45](https://github.com/viktor45/fumox/blob/main/README.md#L1-L45)
- [USERGUIDE.md:180-225](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L180-L225)

## Project Structure
The repository root declares a Cargo workspace with resolver `2`, edition `2024`, and Rust version floor `1.98`. The workspace package metadata such as version, license, and shared dependency versions are defined once and inherited by every member crate.

```mermaid
graph TB
    Root["Workspace root<br/>version 0.2.0, Rust 1.98"]
    Core["crates/fumox-core<br/>shared library"]
    Server["crates/fumox-server<br/>HTTP server & admin panel"]
    Probe["crates/fumox-probe<br/>health-check daemon"]

    Root --> Core
    Root --> Server
    Root --> Probe
    Server --> Core
    Probe --> Core
```

**Diagram sources**
- [Cargo.toml:1-14](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L14)
- [crates/fumox-core/Cargo.toml:1-8](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L8)
- [crates/fumox-server/Cargo.toml:1-9](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L9)
- [crates/fumox-probe/Cargo.toml:1-9](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L9)

### Library surface
`fumox-core` deliberately exposes only cohesive modules: bootstrap, configuration, configuration writer, database helpers, errors, fingerprinting, output formats, geo lookup, ingestion, logging, models, parameter utilities, probe backlog, persistent repositories, a SQLite authorizer guard, SSRF defense, TLS provider installation, and token handling. It also re-exports `AppConfig`, a temporary-directory helper, the common error/result types, and `ProxyEntry`/`Scheme` so binaries do not need to depend directly on internal paths when they can use stable public symbols.

```mermaid
classDiagram
    class FumoxCore {
        +config::AppConfig
        +bootstrap
        +db
        +logging
        +models::ProxyEntry
        +parsers
        +formats
        +geo
        +fingerprint
        +ingest
        +repo
        +sqlite_guard
        +ssrf
        +tls
        +token
    }
```

**Diagram sources**
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

### Entry points
`fumox-server` and `fumox-probe` share an initial boot sequence implemented in `fumox_core::bootstrap`: install the process-wide `rustls` crypto provider, load configuration, optionally print the resolved TOML, initialize tracing, and log the effective file path and database location. After that, each binary takes responsibility for its own subsystems.

```mermaid
sequenceDiagram
    participant CLI as "CLI"
    participant Bootstrap as "bootstrap::load_or_print"
    participant Logger as "logging::init_tracing"
    participant Database as "db module"
    participant ServerMain as "server main"
    participant ProbeMain as "probe main"

    CLI->>Bootstrap: "--print-config or normal load"
    Bootstrap-->>CLI: "LoadedConfig or print-only exit"
    CLI->>Logger: "initialize tracing at configured level"
    Logger-->>CLI: "subscriber ready"
    CLI->>Database: "connect pool / run migrations"
    Database-->>CLI: "pool and schema"
    alt "server binary"
        CLI->>ServerMain: "start listeners, scheduler, admin panel"
    else "probe binary"
        CLI->>ProbeMain: "run T1/T2 probe lifecycle"
    end
```

**Diagram sources**
- [crates/fumox-core/src/bootstrap.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L1-L60)
- [crates/fumox-server/src/main.rs:1-75](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L75)
- [crates/fumox-probe/src/main.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L40)

**Section sources**
- [Cargo.toml:1-20](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L20)
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-core/src/bootstrap.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L1-L60)

## Build, Test, and Quality Tooling

| Task | Command | Notes |
|---|---|---|
| Build all workspace members | `cargo build` | Compiles the shared core plus both binaries. |
| Run all workspace tests | `cargo test` | Executes unit and integration tests across every crate. |
| Build one target | `cargo build -p fumox-server` | Builds `fumox-core` plus `fumox-server`. |
| Run tests for one target | `cargo test -p fumox-server` | Only compiles dependencies needed for that crate. |
| Run the server binary | `cargo run -p fumox-server` | Starts the subscription server and admin panel. |
| Run the probe binary | `cargo run -p fumox-probe` | Starts the health-check daemon. |
| Run migration-repair utility | `cargo run -p fumox-core --bin repair_migration_checksums -- <path>` | Uses the example binary declared in `fumox-core/Cargo.toml`. |
| Format code | `cargo fmt` | Applies `edition = "2024"` and `style_edition = "2024"`. |
| Check formatting without rewriting | `cargo fmt --check` | Useful in pre-commit or CI gates. |
| Lint | `cargo clippy` | No project-level Clippy config was found; use default lint levels and fix suggested diagnostics. |
| Audit dependencies | `cargo audit` | Reads `.cargo/audit.toml`; warnings fail because audit is configured to deny warnings. |
| Generate changelog draft | `git cliff --config cliff.toml` | Pipe to `scripts/make-changelog.py` for the rolling-image batch format described by the file comment. |

Important details:

- Workspace defaults apply globally: version `0.2.0`, edition `2024`, minimum Rust toolchain `1.98`, MIT license, and shared dependency versions.
- Release builds enable thin LTO and strip symbol tables.
- `fumox-core` disables autoexample discovery and explicitly registers `repair_migration_checksums` as a binary; this prevents cargo warning about duplicate example/bin targets for the same source.
- `rustfmt.toml` is intentionally minimal. Formatter compatibility between contributors depends on using a Rust toolchain supporting edition `2024`.
- `cliff.toml` maps conventional commits into Keep-a-Changelog-style categories, drops ordinary dependency bumps and merge noise, and sorts contributions oldest-first for the draft document consumed by changelog scripts.

**Section sources**
- [Cargo.toml:1-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L141)
- [crates/fumox-core/Cargo.toml:1-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L22)
- [crates/fumox-server/Cargo.toml:32-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L32-L45)
- [crates/fumox-probe/Cargo.toml:22-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L22-L33)
- [rustfmt.toml:1-2](https://github.com/viktor45/fumox/blob/main/rustfmt.toml#L1-L2)
- [.cargo/audit.toml:1-23](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml#L1-L23)
- [cliff.toml:1-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L1-L62)

## Local Development Workflow

### Prerequisites
- A Rust toolchain matching the workspace: `cargo`, `cargo-fmt`, and preferably `cargo-clippy`.
- Docker Compose or Podman Compose for the full stack smoke environment.
- `curl` is required by the smoke script when it validates the stand.
- An `.env` file derived from the deployment description is normally created before running the Compose stack; at minimum set `FUMOX_ADMIN__TOKEN`, and for meow-rs integration set `FUMOX_MEOW__API_TOKEN`.
- Optional: GeoLite2 MaxMind database files placed in the mounted `/shared/geo` directory if you do not want the server to download them.

### Start services with the compose stack
```bash
cp .env.example .env
# Edit .env and set FUMOX_ADMIN__TOKEN and FUMOX_MEOW__API_TOKEN.
docker compose up -d
# To build images locally instead of pulling them:
# docker compose up -d --build
```

After startup:
- Public subscription endpoints: `http://<host>:8080/`
- Admin panel: `http://127.0.0.1:8081/admin`

The server binds its admin panel to loopback by default and requires a non-placeholder admin token to be active. The public listener is bound to `0.0.0.0:8080` inside the container and exposed to the host through port mapping.

```mermaid
flowchart TD
    Dev["Developer machine"]
    Compose["Docker/Podman Compose"]
    Server["fumox-server<br/>ports 8080, 8081"]
    Probe["fumox-probe"]
    Meow["meow-rs kernel<br/>controller API"]
    Data["SQLite<br/>fumox-data volume"]
    Geo["MaxMind databases<br/>fumox-geo volume"]
    ConfigVol["./config/app.toml<br/>fumox-data and fumox-meow volumes"]

    Dev --> Compose
    Compose --> Server
    Compose --> Probe
    Compose --> Meow
    Server <--> Data
    Probe <--> Data
    Probe <--> Meow
    Server <--> Geo
    Server <--> ConfigVol
    Probe <--> ConfigVol
```

**Diagram sources**
- [docker-compose.yml:1-110](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L110)
- [USERGUIDE.md:180-225](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L180-L225)

### Use the disposable smoke stand
For an isolated development test, the smoke script creates separate host ports, generates secrets, mounts `./config` read-only from the server's perspective, and brings up local builds rather than pinned published images.

```bash
./scripts/smoke-up.sh
```

Options include:
- `--no-build`: do not rebuild local images; reuse existing ones.
- `--show-token`: print generated tokens rather than writing them into a private temp directory.
- Environment variables override bind addresses and ports: `SMOKE_PUBLIC_PORT`, `SMOKE_ADMIN_PORT`, `SMOKE_BIND`.

The script refuses project names other than `fumox-smoke` or `fumox-smoke-*` and requires `curl` for readiness checks.

**Section sources**
- [README.md:14-44](https://github.com/viktor45/fumox/blob/main/README.md#L14-L44)
- [docker-compose.yml:1-150](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L150)
- [scripts/smoke-up.sh:1-90](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L90)

### Seeding or importing sources
Two developer-friendly paths exist:

1. **Admin panel:** Open `http://127.0.0.1:8081/admin`, sign in with `FUMOX_ADMIN__TOKEN`, add a source URL, create a profile with the desired pipeline and output format, then poll `/sub/{profile id}` with your proxy client.
2. **Smoke or local server import page:** During development, the import/import-rotate pages under the admin UI provide manual entry points for bulk content.

Sources may return URI lines, base64-encoded lists, Clash YAML, or sing-box JSON. The fetcher resolves the payload encoding, the parser identifies per-line schemes, and valid entries enter the database and pipeline.

### Running the probe against live or test data
Run `cargo run -p fumox-probe` with an application configuration and the expected environment variables:
- `FUMOX_CONFIG` if the configuration is not at the default `config/app.toml`.
- `FUMOX_MEOW__API_ADDR` pointing at the running meow-rs controller API.
- `FUMOX_MEOW__CONFIG_PATH` pointing at the shared `meow.yaml`.
- `FUMOX_MEOW__API_TOKEN` for the meow controller secret.
- `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS=true` only in trusted isolated test environments; leaving it false blocks loopback, RFC1918, link-local, and CGNAT targets.

In the Compose stack, these values are already injected, the server waits for migrations and listeners through its built-in `--health-check` mode, and the probe waits until both server and meow are healthy before its first scheduled batches.

### Inspecting SQLite data
The database path defaults to `fumox.db` under the working directory (or the configured mount point). The server and probe share the SQLite file in WAL mode, and the SQLite connection pool enables `busy_timeout`, foreign keys, WAL, and the chosen synchronous durability level.

To inspect the database during development, open the file directly or copy it from the compose volume if running through containers:
```bash
docker compose cp server:/app/data/fumox.db ./fumox.db
sqlite3 fumox.db ".schema"
sqlite3 fumox.db "SELECT * FROM proxies LIMIT 10;"
```

The SQLite authorizer limits what the probe process can write: even if the probe has access to the file, it may change proxy health status, but it cannot rewrite subscription sources, credentials, or other server-owned tables.

**Section sources**
- [config/app.toml:90-170](https://github.com/viktor45/fumox/blob/main/config/app.toml#L90-L170)
- [crates/fumox-core/src/db.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L40)
- [crates/fumox-core/src/db.rs:41-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L41-L80)

### Exercising the admin panel
Common administrative tasks:

| Area | Purpose |
|---|---|
| Sources | Add, edit, enable/disable, dry-run, and delete subscription URLs. |
| Profiles | Create named sets of sources, pipelines, filtering, and output formats served by `/sub/{id}`. |
| Pipeline editor | Define protocol filters, renaming rules, geo behavior, deduplication, and sorting. |
| Probes | Trigger immediate inspection, view recent results, and diagnose meow-rs connectivity. |
| Logs | View fetch results, failures, duration, attempts, and retention state. |
| Settings | Adjust runtime-safe configuration options; changes are written through the preserved-TOML editor. |
| Import/Export | Bulk-import sources or export current state for backup or smoke testing. |

Behind a reverse proxy, configure trust proxy IPs, forwarded header names, and allowed hosts so per-IP rate limiting, Host-header checks, and rendered admin URLs remain correct.

**Section sources**
- [README.md:45-122](https://github.com/viktor45/fumox/blob/main/README.md#L45-L122)
- [USERGUIDE.md:120-180](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L120-L180)
- [docker-compose.yml:120-200](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L120-L200)

## Core Components

### fumox-core
Responsibilities:
- Configuration parsing with strict unknown-field rejection, environment overrides (`FUMOX_SECTION__KEY`), and validation of cross-field constraints.
- Database connection pooling, schema migration, checksum repair policy, and per-process SQLite guards.
- Protocol parsing and serialization for input and output.
- Proxy fingerprinting, ingestion, persistence, geo enrichment, telemetry initialization, TLS provider setup, SSRF protection, and token handling.
- Example binary for repair migration checksums, which is also tested as a cargo bin target.

Key configuration characteristics:
- Configuration is layered built-in defaults → `config/app.toml` → environment variables.
- Unknown keys are rejected.
- Every key has a default so the service can start out of the box.
- The loader reports which config file it used and how many `FUMOX_*` environment overrides were seen.

**Section sources**
- [crates/fumox-core/src/config.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L70)
- [crates/fumox-core/Cargo.toml:1-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)

### fumox-server
Responsibilities:
- Resolve CLI arguments including `--config`, `--health-check`, and `--print-config`.
- Load configuration and tracing early enough for reliable logs.
- Connect to the database, run migrations with the configured checksum-repair policy, prepare legacy upgrades.
- Spawn geo-download activity, source fetching, background scheduling, event publishing, request caching, and geolocation.
- Expose the public `/sub`, `/src`, and health endpoints alongside the separate admin panel router.
- Gracefully drain long-lived connections such as SSE streams and large exports.

Health check mode is deliberately lightweight: it connects to the database, runs migrations, and returns success only when the healthz listener will answer 200. It does not initialize tracing, so a failing migration is reported correctly without being hidden by a subscriber startup side effect.

**Section sources**
- [crates/fumox-server/src/main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L100)
- [crates/fumox-server/Cargo.toml:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)

### fumox-probe
Responsibilities:
- Schedule probe cycles split into quarantine dues, priority queue items, T1 samples, and T2 tunnel batches.
- Track batch-level engine availability, abort decisions, and second-chance recovery.
- Apply per-request retries before escalating transient failures to meow-rs backoff.
- Respect cycle budgets so longer-running cycles do not overlap future periods.
- Persist quarantine schedules and lifecycle state in SQLite for restart safety.

The main module introduces constants controlling unavailable-engine escalation, blip collection, abort journal text, and structured per-batch verdict collection. Its architecture assumes the meow-rs controller may become temporarily unavailable mid-batch, so each lane uses a budget-aware check and shared atomic counters before the batch settles.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L110)
- [crates/fumox-probe/Cargo.toml:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)

## Architecture Overview

```mermaid
graph LR
    subgraph Client
        ProxyClient["Your proxy client<br/>Clash, v2rayN, sing-box"]
        AdminBrowser["Browser<br/>/admin"]
    end

    subgraph FumoxServer
        PublicListener["Public listener :8080"]
        AdminListener["Admin listener :8081"]
        Scheduler["Source fetch scheduler"]
        Pipeline["Parse → Filter → Rename → Geo → Dedup → Sort → Encode"]
        Caches["Response & export caches"]
    end

    subgraph FumoxCore
        Models["Models & fingerprints"]
        Parser["Protocol parsers"]
        Storage["SQLite repositories"]
        GeoService["GeoResolver"]
    end

    subgraph FumoxProbe
        Lifecycle["Probe lifecycle"]
        T1["T1 TCP/TLS check"]
        T2["T2 tunnel batch"]
        Backoff["Engine backoff"]
    end

    SQLite[("SQLite WAL")]
    MeowRS["meow-rs REST controller"]

    ProxyClient --> PublicListener
    AdminBrowser --> AdminListener
    Scheduler --> Parser
    Parser --> Pipeline
    Pipeline --> PublicListener
    PublicListener --> Caches
    Pipeline --> Storage
    Pipeline --> GeoService
    Scheduler --> Storage
    Lifecycle --> Storage
    T2 --> MeowRS
    Backoff --> Lifecycle
```

**Diagram sources**
- [USERGUIDE.md:180-225](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L180-L225)
- [crates/fumox-server/src/main.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L140)
- [crates/fumox-probe/src/main.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L80)

At runtime:
- The server owns sources, profiles, pipeline definitions, ingested proxies, fetch logs, retention, and exported content.
- The probe owns proxy health status, failure counts, quarantine state, and speed trace metadata.
- Both processes communicate through the shared SQLite database.
- The probe contacts meow-rs only through its REST API; Fumox never installs or controls the meow-rs process itself.

**Section sources**
- [USERGUIDE.md:180-225](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L180-L225)
- [docker-compose.yml:1-60](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L60)

## Extending the Codebase

### Adding a new protocol parser
Parsers belong under `crates/fumox-core/src/parsers`. Each parser operates on a single line and follows a “log-and-skip” contract:
- Never panic on malformed feed lines.
- Return `LineOutcome::Parsed(ProxyEntry)` for recognized entries.
- Return `LineOutcome::Discarded` for recognized-but-intentionally-dropped protocols.
- Return `LineOutcome::Unrecognized` otherwise; failures are logged with scheme, kind, truncated host, truncated line, and error message.

The central dispatch route handles known URI schemes, deliberately discarded schemes, transport-prefixed `naive+<transport>` spellings, and a registry lookup for other schemes.

Steps:
1. Implement a parser module under `parsers/` that converts raw transport or serialized input into a `ProxyEntry`.
2. Add the module to `parsers/mod.rs`.
3. Wire the scheme in the central dispatcher, ensuring it appears in the expected form for subscribers.
4. If the protocol needs input-format decoding, implement the corresponding serializer under `formats/`.
5. Ensure `ProxyEntry` carries required fields: scheme, normalized host/port, credentials, security parameters, and display name.
6. Preserve unknown parameters unchanged wherever possible; semantic round-tripping is preferred for vmess/ss where stated, and raw URI fidelity is the goal otherwise.

Complexity notes:
- The parser entry cap is fixed at `MAX_ENTRIES`; oversized payloads stop parsing and truncate silently, so new formats inherit this attacker-control boundary.
- Log messages must bound feed-controlled strings: use the provided truncation helper for unsafe lengths.

**Section sources**
- [crates/fumox-core/src/parsers/mod.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L80)
- [crates/fumox-core/src/parsers/mod.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L120-L200)

### Extending output formats
Output encoders live under `crates/fumox-core/src/formats`. Encoders map parsed entries into a format-specific representation and report how many entries could not be represented. Supported structured outputs shown here are Clash and sing-box.

Steps:
1. Extend `OutputFormat` and related enums so the encoder is part of the pipeline’s encode step.
2. Implement format-specific logic under `formats/`, including support checks and mapper functions.
3. Ensure naming uniqueness: the shared deduplication helper appends numeric suffixes and avoids O(k²) worst-case behavior by tracking taken names and next suffix positions.
4. Record skipped-count information so clients can distinguish unsupported entries from missing ones.

Performance note:
The deduplicate implementation is documented specifically for its cost model because names originate from untrusted feeds; naive repeated scanning would degrade badly when many entries share one name.

**Section sources**
- [crates/fumox-core/src/formats/mod.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L80)
- [crates/fumox-core/src/formats/mod.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L60-L120)

### Writing unit or integration tests
Testing conventions visible in the repository:
- Use crate-scoped `tests/` directories for multi-module integration tests and sibling files like `*_tests.rs` for focused module tests.
- The `test-util` feature on `fumox-core` provides shared fixtures and paused-clock support; enabled only for tests, never in release builds.
- Asynchronous timeout/backoff tests use tokio’s paused time instead of sleeping real seconds.
- Self-signed TLS certificates for handshake tests are generated with `rcgen` in dev dependencies.

Recommendations:
- Prefer deterministic fixtures under `tests/fixtures/` for parser output.
- Separate protocol fuzz-like inputs from performance-sensitive scenarios.
- For database-backed tests, prefer an in-memory temporary database where sqlx supports it, or isolate the actual database path with cleanup.
- When testing parser behavior, assert on `LineOutcome` variants and parse error kinds rather than unstable display messages.

**Section sources**
- [crates/fumox-core/Cargo.toml:24-38](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L24-L38)
- [crates/fumox-server/Cargo.toml:37-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L37-L45)
- [crates/fumox-probe/Cargo.toml:25-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L25-L33)

### Commit and release conventions
Conventional commits control the structure of automated changelog drafts. Categories accepted by `cliff.toml`:

| Prefix | Changelog group |
|---|---|
| `feat` | Added |
| `fix` | Fixed |
| `perf`, `refactor`, `upd` | Changed |
| `docs`, `manual` | Docs |
| Ordinary commit subjects | Changed (unconventional subjects are retained) |
| Dependency bumps and merges | Dropped from image changelogs |

Recommended commit subject patterns:
- `feat(subsystem): add proxy protocol support`
- `fix(probe): handle meow-rs outage within batch`
- `refactor(formats): normalize output format naming`
- `perf(pipeline): avoid repeated string allocations in deduplication`
- `docs(userguide): explain geo database placement`
- `chore(deps): bump reqwest to ...` (dropped from image changelog)

The changelog generator produces dated rows for rolling image snapshots. Published releases match image sha tags; operators should compare their pulled image tag with the hash section or diff against dates.

**Section sources**
- [cliff.toml:1-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L1-L62)
- [USERGUIDE.md:220-280](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L220-L280)

## Database Migration Workflow

### Normal development migration flow
1. Edit or add SQL under `crates/fumox-core/migrations/`.
2. Name the file with an incremental zero-padded number following the latest migration, e.g., after `0022_proxies_speed_trace.sql` the next file would follow that numbering convention.
3. Run the server; migration applies automatically unless the checksum-policy forbids automatic repair.
4. Verify the applied schema through SQLite inspection or the admin logs.

Migration filenames imply the schema evolution order, and `fumox_server` invokes `migrate_with` immediately after connecting to the pool.

### Repair migration checksums
If a migration file changed after the migration had already been recorded (common when comments or formatting drift differs from sqlx’s checksum), the server can refuse to continue rather than silently applying unexpected DDL. The repository includes:
- A `Repair` variant used by the migration runner based on `allow_checksum_repair`.
- The example binary `repair_migration_checksums`, built as a cargo binary target, not an example.
- Tests exercising repair behavior under `crates/fumox-core/tests/migration_repair.rs`.

Development recommendation:
- Do not edit already-applied migrations lightly.
- If you must edit an applied migration, either regenerate the relevant file consistently and allow checksum repair for one controlled run, or reset the local SQLite database in development.

### Testing migrations
For a targeted integration test, construct an isolated temporary database through the library’s temporary-dir helper and drive migrations the same way production code does. The migration repair example is discovered as a bin target so targeted tests do not require a prior manual build step.

```mermaid
flowchart TD
    Start([Add or update migration file]) --> ServerStart["Server starts"]
    ServerStart --> Connect["Connect pool with WAL & foreign keys"]
    Connect --> Migrate["Apply sqlx migrations"]
    Migrate --> Checksum{"Checksum matches?"}
    Checksum -->|Yes| Ready["Schema ready"]
    Checksum -->|No| Policy{"allow_checksum_repair enabled?"}
    Policy -->|No| Abort["Abort with missing migration version"]
    Policy -->|Yes| Repair["Repair migration checksum"]
    Repair --> Ready
    Abort --> End([Fix migration file or flag])
    Ready --> End
```

**Diagram sources**
- [crates/fumox-core/src/db.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L80)
- [config/app.toml:120-165](https://github.com/viktor45/fumox/blob/main/config/app.toml#L120-L165)
- [crates/fumox-core/Cargo.toml:9-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L9-L22)

**Section sources**
- [crates/fumox-core/src/db.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L80)
- [config/app.toml:120-165](https://github.com/viktor45/fumox/blob/main/config/app.toml#L120-L165)
- [crates/fumox-core/Cargo.toml:9-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L9-L22)

## Debugging Async Tokio Tasks

### Logging configuration
Both binaries use `tracing` and `tracing-subscriber` configured from `[log]` settings loaded through bootstrap. Common debug-level sections include server and probe log sinks. Set environment variables such as `RUST_LOG` when needed, though the application prefers the configuration file or environment-derived `[log]` levels.

Useful signals to look for:
- `config file loaded` or no-file-found messages from bootstrap.
- `database configured` showing the effective path and count of `FUMOX_*` overrides.
- `admin panel listening` and related startup warnings.
- Parser skip logs for malformed proxy lines, including scheme, kind, truncated host, and truncated line.
- Scheduler events when fetches are delayed, retried, or completed.

### Pausing tokio time
Tests that validate timeouts, backoff, and cycle budgets rely on tokio’s pause/advance facilities. When debugging similar async behaviors outside tests:
- Temporarily increase debug logging around the task.
- Avoid real sleep calls in tests that must finish deterministically; prefer the paused-clock feature.
- Be careful with long-running background loops; ensure shutdown drains have explicit deadlines so orchestrators do not kill the process before logs are flushed.

### Common async pitfalls
- Do not hold database locks across network I/O.
- Avoid unbounded fan-out from feed-controlled data; observe caps like `MAX_ENTRIES` and response byte limits.
- Separate slow operations (source fetches, geo downloads, heavy exports) from fast paths (subscription response serving).
- Respect cycle budgets in the probe so health checking remains predictable even under heavy workloads.

**Section sources**
- [crates/fumox-core/src/bootstrap.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L1-L60)
- [crates/fumox-core/src/parsers/mod.rs:150-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L150-L200)
- [crates/fumox-probe/src/main.rs:80-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L80-L160)

## Performance Considerations

### Proxy health checks
The probe balances correctness and responsiveness through several mechanisms:
- **Cycle budget:** Each probe cycle consumes roughly three-quarters of its period, preventing later phases from expanding into the next period.
- **Per-group quota:** Quarantine drain, coverage lanes, and tunnel lanes share quotas so one lane cannot multiply probing beyond the configured sample size.
- **Batch-level engine detection:** Repeated `ServiceUnavailable` outcomes across a batch trigger a mid-batch abort; pending rows receive a consistent reason instead of being charged incorrectly to proxies.
- **Per-request retry before escalation:** Individual failures are considered once per batch before arming backoff gates.
- **Quarantine and second-chance delay:** Known-backoff ladders prevent aggressive retry storms while preserving recovery opportunities.

When profiling health checks, focus on:
- Number of parallel outbound connections.
- DNS resolution latency behind the configured `network.dns_timeout_secs` policy.
- Whether the meow-rs controller is throttling or returning unstable responses.
- Cycle overrun caused by slower-than-expected T1/T2 requests.
- Database busy contention if the configured `busy_timeout_ms` is too low for concurrent writes.

### Subscription generation
The subscription pipeline is sensitive to:
- **Parse boundaries:** `MAX_ENTRIES` protects the entire ingestion pipeline from memory blowups.
- **Name deduplication:** Duplicate-name handling must avoid quadratic scanning over untrusted names.
- **Format skippage:** Structured output formats drop entries they cannot represent; servers should surface how many entries were skipped so consumers do not interpret short bodies as “zero proxies.”
- **Caching:** The server caches rendered subscriptions to reduce per-request CPU and database pressure. Cache invalidation should preserve stale-while-revalidate behavior unless data freshness is critical.
- **Streamed speed traces:** The probe counts bytes incrementally during streaming speed checks so payloads are measured without fully materializing downloaded content into disk-backed storage.

```mermaid
flowchart TD
    Fetch["Fetch source"]
    Cap["Cap response bytes"]
    Parse["Parse lines with MAX_ENTRIES limit"]
    Validate["Validate field sizes & params"]
    Model["Normalize to ProxyEntry"]
    Store["Store candidates"]
    Encode["Encode profile output"]
    Skip["Report skipped unsupported entries"]
    Cache["Cache response body"]

    Fetch --> Cap
    Cap --> Parse
    Parse --> Validate
    Validate --> Model
    Model --> Store
    Store --> Encode
    Encode --> Skip
    Encode --> Cache
```

**Diagram sources**
- [crates/fumox-core/src/parsers/mod.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L60-L120)
- [crates/fumox-core/src/formats/mod.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L60)
- [crates/fumox-core/src/formats/mod.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L60-L120)

### Best practices
- Bound every attacker-controlled string length before logging or storing it.
- Prefer incremental stream processing for large or network-driven data.
- Keep allocator work away from hot subscription paths.
- Normalize data early so downstream hashing, filtering, and serialization do not repeat expensive transformations.
- Measure real network paths separately from pure CPU-heavy transforms.
- Treat backend healthiness (meow-rs, upstream sources) as noisy: collapse transient failures into backoff rather than penalizing individual proxies.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L160)
- [crates/fumox-core/src/parsers/mod.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L60-L120)
- [crates/fumox-core/src/formats/mod.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L120)

## Dependency Auditing
Dependencies are audited through `cargo-audit`, reading the workspace lockfile rather than one crate at a time. The audit configuration has no active ignores. Because cargo-audit treats warnings as non-fatal by default, the configuration escalates advisory severity by denying warnings.

Developers should run auditing in CI or locally:
```bash
cargo audit
```

Notes:
- `Cargo.lock` represents every optional dependency of every crate even when features are disabled, so advisories about never-compiled features may appear.
- The audit file comments explain why historical RSA advisories can remain absent: sqlx pulls `rsa` only when MySQL/RSA features are enabled, but the workspace enables only runtime/tokio, sqlite, and migrate.
- Do not add blanket ignores for crates actually compiled into the graph.

**Section sources**
- [.cargo/audit.toml:1-23](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml#L1-L23)
- [Cargo.toml:21-76](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L21-L76)

## Troubleshooting Guide

| Symptom | Likely cause | Suggested action |
|---|---|---|
| Admin panel responds 404 or is inaccessible | Token empty, panel disabled, or binding address wrong | Ensure `FUMOX_ADMIN__TOKEN` is a real secret and the admin listener is reachable on loopback or the intended proxy front. |
| Cookies redirect repeatedly over plain HTTP | Secure cookies enabled while reaching the panel over HTTP | Set `FUMOX_ADMIN__SECURE_COOLES=false` when accessing the admin panel directly over `http://127.0.0.1:8081`. |
| Source fetch fails repeatedly with backoff | Last attempt failed, triggering exponential backoff up to one hour | Dry-run the source, inspect logs, and wait for the backoff window or manually refresh once restored. |
| Meow-rs appears down mid-probe | Engine returned `ServiceUnavailable` repeatedly | Review meow controller logs, verify API token, config path, and whether T2 test URL is reachable. |
| Probe writes `SQLITE_BUSY` | Concurrent writers with insufficient busy timeout | Increase `database.busy_timeout_ms` and confirm both server and probe use the same SQLite path. |
| Migration stops after editing an applied migration file | Checksum mismatch with checksum repair disabled | Review the mentioned migration version, restore consistent migration files, or run the repair binary with care. |
| Geo enrichment is disabled | Missing or unreadable MaxMind `.mmdb` file | Place correct database files in the configured `geo.db_dir`, typically the `/shared/geo` Compose volume. |
| SSRF checks reject trusted test URLs | Private target allowance off in production-like environment | Enable private targets only for trusted isolated test stacks. |
| Formatting fails in CI | Edition/style mismatch | Use a Rust toolchain supporting edition and style `2024`, matching `rustfmt.toml`. |

**Section sources**
- [README.md:45-122](https://github.com/viktor45/fumox/blob/main/README.md#L45-L122)
- [docker-compose.yml:80-150](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L80-L150)
- [config/app.toml:90-170](https://github.com/viktor45/fumox/blob/main/config/app.toml#L90-L170)
- [crates/fumox-core/src/db.rs:41-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L41-L80)
- [crates/fumox-core/src/bootstrap.rs:40-96](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L40-L96)

## Conclusion
Fumox is a small but complete Rust service: the server aggregates, normalizes, pipelines, caches, and publishes subscriptions; the probe continuously validates and repairs proxy health state; the shared core holds everything from models and parsers to persistence and configuration.

For contributors, the most important habits are:
- Work within the Cargo workspace layout and keep responsibilities near their crates.
- Treat feeds as untrusted: enforce parse, entry, log, and response caps.
- Prefer deterministic, paused-time tests for async paths.
- Follow configuration validation boundaries and treat unknown keys as developer feedback, not silent defaults.
- Write protocol changes consistently in parsers and formats, keeping logging bounded and semantics clear.
- Update migrations carefully and verify checksum and schema stability.
- Run formatter, clippy, tests, and cargo-audit before requesting reviews.