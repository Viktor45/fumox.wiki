# Local Development Environment

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [config/app.toml](https://github.com/viktor45/fumox/blob/main/config/app.toml)
- [crates/fumox-core/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [crates/fumox-server/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [crates/fumox-probe/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Toolchain and Workspace Setup](#toolchain-and-workspace-setup)
4. [Build, Run, and Test Commands](#build-run-and-test-commands)
5. [Minimal SQLite Server Workflow](#minimal-sqlite-server-workflow)
6. [Configuration: File and Environment Variables](#configuration-file-and-environment-variables)
7. [Verifying Health and the Admin Panel](#verifying-health-and-the-admin-panel)
8. [Importing Source Data or Fixtures](#importing-source-data-or-fixtures)
9. [Initializing GeoLite Databases](#initializing-geolite-databases)
10. [Running the Probe](#running-the-probe)
11. [Architecture Overview](#architecture-overview)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction
This document explains how to build and run Fumox locally from source. It covers Rust toolchain requirements, the Cargo workspace containing `fumox-core`, `fumox-server`, and `fumox-probe`, and an end-to-end workflow for starting a minimal server with SQLite, loading data, initializing GeoIP databases, running the probe, and validating service health.

The workspace root is defined at `Cargo.toml` and declares three members:
- `crates/fumox-core`: shared models, SQLite schema, parsing logic, GeoIP resolver, TLS bootstrap, configuration loading, and migrations.
- `crates/fumox-server`: subscription endpoints (`/sub`, `/src`), export links, the admin panel, background fetcher/scheduler, and initialization routines.
- `crates/fumox-probe`: health-check daemon that probes proxy entries and updates their lifecycle status through SQLite.

**Section sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [README.md:1-15](https://github.com/viktor45/fumox/blob/main/README.md#L1-L15)

## Project Structure
Fumox is a Rust workspace using Cargo's workspace resolver and shared metadata. Every package inherits the workspace edition and minimum Rust version rather than declaring them again.

```mermaid
graph TB
    Workspace["Workspace root<br/>Cargo.toml"]
    Core["fumox-core<br/>crates/fumox-core/Cargo.toml"]
    Server["fumox-server<br/>crates/fumox-server/Cargo.toml"]
    Probe["fumox-probe<br/>crates/fumox-probe/Cargo.toml"]
    Config["Application config<br/>config/app.toml"]
    Database["SQLite database<br/>default path: fumox.db"]

    Workspace --> Core
    Workspace --> Server
    Workspace --> Probe
    Server --> Config
    Server --> Database
    Probe --> Database
```

**Diagram sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [crates/fumox-core/Cargo.toml:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L5)
- [crates/fumox-server/Cargo.toml:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L5)
- [crates/fumox-probe/Cargo.toml:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L5)
- [config/app.toml:1-20](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L20)

### Key directories
| Path | Purpose |
|---|---|
| `crates/fumox-core/` | Shared library with models, database access, parsers, GeoIP lookup, TLS bootstrap, configuration loader, and SQL migrations. |
| `crates/fumox-server/` | HTTP server built on Axum, including subscriptions, admin UI, scheduling, caching, and geolocation integration. |
| `crates/fumox-probe/` | Standalone CLI process that runs health checks against proxies and writes results into SQLite. |
| `migrations/` (inside `fumox-core`) | Ordered SQL migration files executed by sqlx-migrate. |
| `config/` | Shipped application defaults in `app.toml`; also used as the default directory for GeoLite databases. |
| `scripts/` | Container and smoke scripts; useful references but not required for building local Rust binaries. |
| `docker/` | Compose, Quadlet, Kubernetes manifests, and container recipes; helpful context, but this guide focuses on direct `cargo` execution. |

**Section sources**
- [README.md:16-41](https://github.com/viktor45/fumox/blob/main/README.md#L16-L41)
- [config/app.toml:1-20](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L20)

## Toolchain and Workspace Setup
Fumox requires the following:

| Requirement | Specification | Why it matters |
|---|---|---|
| Rust toolchain | Edition 2024 and `rustc ≥ 1.98` | Declared through the workspace `[package]` section as `edition = "2024"` and `rust-version = "1.98"`. |
| Cargo | Installed with Rustup | Used for workspace-level build, test, and example target selection. |
| Git repository state | The checkout should contain all commits | Migration files and compiled artifacts may depend on repository content. |
| Write access to CWD | Required for SQLite and temporary assets | Default database path resolves relative to the working directory; Geo files are written to the configured `db_dir`. |
| Network access | Required when downloading sources, GeoLite files, or checking external proxies | The server fetches feeds and downloads missing GeoLite `.mmdb` files unless shipped by the operator. |

To verify your environment before proceeding:
- Check the installed toolchain: `rustc --version`
- Ensure rustup is managing a compatible version: install or switch to the workspace-required version if necessary.
- Confirm you can execute Cargo commands from the repository root.

**Section sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [config/app.toml:12-21](https://github.com/viktor45/fumox/blob/main/config/app.toml#L12-L21)

## Build, Run, and Test Commands
All commands below are intended to be run from the repository root.

### Workspace-wide commands
| Command | Meaning |
|---|---|
| `cargo build` | Builds every crate member with the default profile. |
| `cargo build -p fumox-core` | Builds only the shared core crate. |
| `cargo build -p fumox-server` | Builds the subscription and admin HTTP server. |
| `cargo build -p fumox-probe` | Builds the proxy health-check daemon. |
| `cargo build --profile release` | Builds optimized release profiles; the workspace enables thin LTO and stripping in the release profile. |

### Running services
| Target | Command | Primary role |
|---|---|---|
| Core utility | `cargo run -p fumox-core` | Runs shared core utilities exposed as crates' bin targets. The notable binary is the repair utility. |
| Server | `cargo run -p fumox-server` | Starts the HTTP server with subscription endpoints and the admin panel. |
| Probe | `cargo run -p fumox-probe` | Starts the health-check loop that queries meow-rs and updates proxy status. |

Example combinations:
- Build both binaries without installing dependencies again when possible: `cargo build -p fumox-server -p fumox-probe`
- Run the server with verbose logging through the tracing subscriber: set `RUST_LOG` and run `cargo run -p fumox-server`

### Testing
| Command | Scope | Notes |
|---|---|---|
| `cargo test` | All workspace members | Runs unit tests for every crate. |
| `cargo test -p fumox-core` | Core crate only | Includes migrations, model/parser tests, GeoIP behavior, and SQLite integration fixtures. |
| `cargo test -p fumox-server` | Server crate only | Includes admin routes and HTTP behaviors. |
| `cargo test -p fumox-probe` | Probe crate only | Uses a paused-clock test setup and generated TLS certificates for probe validation. |

For faster feedback during development, prefer per-crate commands after a full workspace build.

### Debugging builds
- Debug builds are the default profile. They retain symbols and disable linker optimization, which makes debugging slower binaries more practical.
- Release builds apply `lto = "thin"` and `strip = true` as declared at the workspace level. Use these when profiling performance rather than debugging failures.
- If build performance matters, consider enabling cargo parallelism through Cargo's own options (for example, `-j` when invoking make-style tasks that wrap Cargo); native compilation still depends on the available CPU cores and C toolchain support for vendored SQLite.

**Section sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [Cargo.toml:135-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L135-L141)
- [README.md:27-41](https://github.com/viktor45/fumox/blob/main/README.md#L27-L41)
- [crates/fumox-core/Cargo.toml:10-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L10-L17)
- [crates/fumox-server/Cargo.toml:37-44](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L37-L44)
- [crates/fumox-probe/Cargo.toml:17-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L17-L32)

## Minimal SQLite Server Workflow
The fastest local path is to rely on the shipped default `config/app.toml` file. Its defaults define a public listener, a SQLite file, and sensible fallback values. You do not need to edit every section; omit keys to keep their built-in defaults.

### Expected defaults after editing only what you need
| Configuration area | Default meaning for local development |
|---|---|
| `[server].bind` | Public listener bound to all interfaces, port `8080`. |
| `[database].path` | SQLite file named `fumox.db` in the working directory. |
| `[database].busy_timeout_ms` | Database write lock timeout; two processes write the database and need retry behavior instead of failing immediately. |
| `[fetch].connect_timeout_secs` | Reasonable connect timeout for remote sources. |
| `[fetch].read_timeout_secs` | Read timeout for fetching proxy lists. |
| `[geo].db_dir` | Directory where GeoLite `.mmdb` files are located; defaults to `config/`. |
| `[meow]` | Controls whether the probe can perform deeper T2 checks through meow-rs; leave defaults until you have a running tunnel target. |
| `[admin]` | Admin panel token, bind address, and cookies behavior override through environment variables. |

### Step-by-step minimal startup
1. Open a terminal in the repository root.
2. Verify the default configuration exists: `ls config/app.toml`
3. Start the server:
   ```
   cargo run -p fumox-server
   ```
4. Wait until the log indicates that listeners are ready. The public listener serves `/healthz`; the admin panel, when enabled, binds separately according to `[admin].bind`.
5. In another terminal, check health:
   ```
   curl http://127.0.0.1:8080/healthz
   ```

The health-check mode does not require the caller to have `curl` installed inside containers: the server binary itself supports checking its own `/healthz`. See the next section for details.

**Section sources**
- [config/app.toml:22-41](https://github.com/viktor45/fumox/blob/main/config/app.toml#L22-L41)
- [config/app.toml:46-78](https://github.com/viktor45/fumox/blob/main/config/app.toml#L46-L78)
- [crates/fumox-server/src/main.rs:35-82](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L82)

## Configuration: File and Environment Variables
Fumox loads configuration in layers:
1. Built-in defaults.
2. TOML file resolved from `--config`, `FUMOX_CONFIG`, or the default `config/app.toml`.
3. Environment variables with the `FUMOX_` prefix and double underscore separating sections.

Environment names match TOML sections and keys. For example:
- `FUMOX_ADMIN__TOKEN=secret` sets the admin panel token.
- `FUMOX_SERVER__BIND=127.0.0.1:8080` overrides the public listener.
- `FUMOX_DATABASE__BUSY_TIMEOUT_MS=30000` overrides the SQLite busy timeout.
- `FUMOX_GEO__DB_DIR=./custom-geo` overrides the GeoLite database directory.

For list-valued keys, pass JSON arrays through the environment because values arrive as strings and use the key's dedicated deserializer. Example:
- `FUMOX_SERVER__TRUST_PROXY_IPS='["127.0.0.1/32"]'`
- `FUMOX_SERVER__ALLOWED_HOSTS='["fumox.local"]'`

### Resolving the effective configuration
Useful server flags:
- `cargo run -p fumox-server -- --print-config`: prints the merged configuration with TOML precedence applied; sensitive values such as the admin token are redacted.
- `cargo run -p fumox-server -- --config /path/to/app.toml`: explicitly selects a TOML file stronger than `FUMOX_CONFIG`.
- `FUMOX_CONFIG=/etc/fumox/app.toml cargo run -p fumox-server`: delegates the TOML location to an environment variable.

Unknown configuration keys are rejected rather than silently ignored, making typos visible at startup. Unknown `FUMOX_*` names are generally rejected unless they belong to a small list of non-config deployment variables recognized for compose and container orchestration purposes.

**Section sources**
- [config/app.toml:1-20](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L20)
- [crates/fumox-core/src/config.rs:1-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L14)
- [crates/fumox-core/src/config.rs:42-98](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L42-L98)
- [crates/fumox-core/src/config.rs:100-166](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L100-L166)
- [crates/fumox-server/src/main.rs:35-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L57)
- [README.md:33-39](https://github.com/viktor45/fumox/blob/main/README.md#L33-L39)

## Verifying Health and the Admin Panel
### Service health endpoint
The public listener exposes `GET /healthz`. A successful response means the server has started its HTTP layer. When invoked with `--health-check`, the server acts as its own health client and exits with status code 0 on success or non-zero otherwise.

Recommended verification:
- Direct HTTP: `curl http://127.0.0.1:8080/healthz`
- Binary-based health check suitable for containers:
  ```
  cargo run -p fumox-server -- --health-check
  ```

Note: the embedded health checker reuses the same configuration the server would load, so it must see the same `--config` value or `FUMOX_CONFIG` as the main server.

### Admin panel authentication
The admin panel is separate from the subscription API and normally listens on a different socket configured under `[admin].bind`. On fresh installs:
- Set `FUMOX_ADMIN__TOKEN` before exposing the admin interface.
- Login to the panel through the configured admin URL.
- Keep `secure_cookies` disabled when accessing the panel over plain HTTP; enable it only when HTTPS terminates at a reverse proxy.

```mermaid
sequenceDiagram
    participant Dev as "Developer Browser"
    participant Server as "fumox-server"
    participant DB as "SQLite Database"

    Dev->>Server: GET /healthz
    Server-->>Dev: 200 OK if healthy

    Dev->>Server: GET /admin/login
    Server->>Server: Read admin token configuration
    Server-->>Dev: Render login form when enabled

    Dev->>Server: POST /admin/login with token
    Server->>DB: Authenticate and issue session cookie
    Server-->>Dev: Redirect to admin dashboard when authorized
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:35-82](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L82)
- [config/app.toml:22-41](https://github.com/viktor45/fumox/blob/main/config/app.toml#L22-L41)
- [config/app.toml:95-116](https://github.com/viktor45/fumox/blob/main/config/app.toml#L95-L116)

**Section sources**
- [config/app.toml:22-41](https://github.com/viktor45/fumox/blob/main/config/app.toml#L22-L41)
- [config/app.toml:95-116](https://github.com/viktor45/fumox/blob/main/config/app.toml#L95-L116)
- [crates/fumox-server/src/main.rs:35-82](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L82)
- [README.md:17-39](https://github.com/viktor45/fumox/blob/main/README.md#L17-L39)

## Importing Source Data or Fixtures
After the server starts and the database is created and migrated, populate proxies using the admin panel's import functionality or feed live sources.

Typical approaches:
- Use the admin panel's import endpoint to load an existing proxy list in a supported format.
- Configure one or more sources under `[sources]` and let the server scheduler fetch, parse, reconcile, and journal them periodically.
- Import sample or fixture data for local testing when no real proxies are available.

### What happens during startup
```mermaid
flowchart TD
    Start["Server starts"] --> ResolveConfig["Load configuration<br/>TOML + environment"]
    ResolveConfig --> ConnectDB["Connect to SQLite pool"]
    ConnectDB --> RunMigrations["Run sqlx migrations"]
    RunMigrations --> InitState["Initialize caches,<br/>export token, retention windows"]
    InitState --> SpawnScheduler["Spawn background fetcher scheduler"]
    SpawnScheduler --> BindListeners["Bind public and admin listeners"]
    BindListeners --> Ready["Service accepts requests"]
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:62-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L62-L110)
- [config/app.toml:46-78](https://github.com/viktor45/fumox/blob/main/config/app.toml#L46-L78)

### Where import functionality lives
- Admin imports are implemented under the admin module; handlers include route-specific modules for proxy, profile, and pipeline operations.
- Sources, pipelines, and ingest behavior are coordinated by the fetcher and scheduler components.
- For local development without internet access, import a prepared fixture file directly rather than relying on remote sources.

**Section sources**
- [crates/fumox-server/src/main.rs:62-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L62-L110)
- [config/app.toml:79-105](https://github.com/viktor45/fumox/blob/main/config/app.toml#L79-L105)
- [crates/fumox-server/Cargo.toml:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L5)

## Initializing GeoLite Databases
Geo enrichment uses MaxMind GeoLite2 databases stored under `[geo].db_dir`, which defaults to `config/`.

Two ways to provide the files:
1. Let the server download them automatically. At startup it inspects the configured directory and downloads missing, broken, or stale `.mmdb` files up to `[geo].startup_download_budget_secs` before marking the server start-up safe; slower downloads continue in the background and take effect after restart.
2. Manually place canonical files in `[geo].db_dir` before starting the server. The expected files are `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb`.

If no database file is available, Geo enrichment disables itself with a warning, but the server continues running.

```mermaid
flowchart TD
    Start["Server starts"] --> CheckConfig["Read [geo].db_dir"]
    CheckConfig --> Exists{"Database file present?"}
    Exists -->|Yes| Validate["Validate size/checksum/staleness"]
    Exists -->|No| Download["Download from GeoLite source"]
    Validate --> Valid{"Valid enough?"}
    Valid -->|Yes| Use["Use existing databases"]
    Valid -->|No| Download
    Download --> Done["Start enrichment with latest downloaded file"]
```

**Diagram sources**
- [README.md:42-70](https://github.com/viktor45/fumox/blob/main/README.md#L42-L70)
- [config/app.toml:117-136](https://github.com/viktor45/fumox/blob/main/config/app.toml#L117-L136)
- [crates/fumox-server/src/main.rs:93-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L93-L110)

**Section sources**
- [README.md:42-70](https://github.com/viktor45/fumox/blob/main/README.md#L42-L70)
- [config/app.toml:117-136](https://github.com/viktor45/fumox/blob/main/config/app.toml#L117-L136)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)

## Running the Probe
The probe is a separate process from the server. After you have proxy entries in SQLite, start it like any other workspace binary:

```
cargo run -p fumox-probe
```

### What the probe does
Each cycle performs several passes:
1. Process quarantine dues.
2. Drain the priority queue for recently inserted proxies.
3. Run T1 checks: basic connectivity and TLS handshake attempts against unknown or alive proxies.
4. Run T2 tunnel checks through the meow-rs REST API, skipping proxies when the engine appears unavailable and recovering when it returns.

The probe persists all proxy lifecycle state in SQLite, so restarting resumes scheduled actions based on the database rather than rebuilding state from memory.

### Probe lifecycle overview
```mermaid
sequenceDiagram
    participant Probe as "fumox-probe"
    participant DB as "SQLite Database"
    participant Meow as "meow-rs tunnel engine"

    Probe->>DB: Load pending proxies and schedules
    Probe->>Probe: Quarantine due-date checks
    Probe->>DB: Priority queue for recent unknown/alive proxies
    Probe->>DB: T1 sample selection
    Probe->>Meow: Optional T2 tunnel checks
    Meow-->>Probe: Success, failure, or unavailable
    Probe->>DB: Update status, failure counters, quarantine, trace
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L17)
- [crates/fumox-probe/Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L10)

### Sample proxy endpoints
When testing locally:
- Use real proxies supplied by a source or imported fixture.
- If no working tunnel proxies are available, configure the probe and server for conservative behavior and review failed rows in the admin panel. The probe treats unconfirmed batch outcomes conservatively and applies backoff when the tunnel engine is unavailable.
- Do not expect T2 tunnel checks to succeed if no valid tunnel-capable proxy is in the database or if meow-rs cannot reach it.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L17)
- [crates/fumox-probe/Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L10)
- [config/app.toml:158-200](https://github.com/viktor45/fumox/blob/main/config/app.toml#L158-L200)

## Architecture Overview
At runtime, the server and probe are distinct processes sharing SQLite as their single source of truth. The core crate contains the schema, persistence helpers, protocol parsers, GeoIP resolution, and TLS bootstrap.

```mermaid
graph LR
    Client["Client"] --> Subscriptions["Public listener<br/>/sub, /src, /healthz"]
    Client --> Admin["Admin panel<br/>SSR + session"]
    Server["fumox-server"] --> Fetcher["Fetcher & Scheduler"]
    Fetcher --> DB[("SQLite")]
    Server --> Geo["GeoResolver"]
    Geo --> GeoFiles["GeoLite2-City.mmdb,<br/>GeoLite2-ASN.mmdb"]
    Server --> Caches["In-memory caches"]
    Probe["fumox-probe"] --> Probes["T1 & T2 checks"]
    Probes --> DB
    Probe --> Meow["Optional meow-rs tunnel engine"]
```

**Diagram sources**
- [crates/fumox-core/Cargo.toml:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L17)
- [crates/fumox-server/Cargo.toml:1-44](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L44)
- [crates/fumox-probe/Cargo.toml:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L32)
- [crates/fumox-server/src/main.rs:62-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L62-L110)
- [crates/fumox-probe/src/main.rs:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L17)

### Process roles and coupling
| Component | Role | Coupling |
|---|---|---|
| `fumox-core` | Shared types, SQLite pool, migrations, GeoIP, parsers, TLS bootstrap, configuration loader. | Dependended on by server and probe. |
| `fumox-server` | HTTP server, admin UI, fetch scheduling, caching, Geo enrichment. | Depends on core, Axum, sqlx, reqwest, maxminddb. |
| `fumox-probe` | Background health checker writing lifecycle status to SQLite. | Depends on core, sqlx, optional tunnel engine. |
| SQLite | Persistent state shared between server and probe. | Constrained through the shared schema; probe gains stricter write permissions via an authorizer. |
| meow-rs | Optional second-stage tunnel validator. | Checked lazily; probe backoffs when unavailable. |

**Section sources**
- [README.md:1-15](https://github.com/viktor45/fumox/blob/main/README.md#L1-L15)
- [Cargo.toml:53-73](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L53-L73)
- [Cargo.toml:74-104](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L74-L104)
- [config/app.toml:117-136](https://github.com/viktor45/fumox/blob/main/config/app.toml#L117-L136)

## Troubleshooting Guide

### Missing dependencies or failed dependency downloads
**Symptoms**
- Cargo fails while compiling native parts linked to SQLite.
- The build complains about missing system libraries or unsupported toolchain versions.
- GeoLite downloads fail.

**Checks**
- Confirm `rustc ≥ 1.98` and Rust Edition 2024 through the workspace declaration.
- Ensure the repository root is the working directory so `config/app.toml` and relative SQLite paths resolve correctly.
- Allow network access for Cargo crates and for the server downloading GeoLite files.

**Actions**
- Upgrade Rust: install a Rust installation equal to or newer than the workspace requirement.
- Clean and rebuild if stale artifacts remain:
  ```
  cargo clean
  cargo build -p fumox-core -p fumox-server -p fumox-probe
  ```
- Retry the server startup after fixing network access.

**Section sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [README.md:42-70](https://github.com/viktor45/fumox/blob/main/README.md#L42-L70)

### Failed or rejected migrations
**Symptoms**
- Server refuses to start after a manual edit of a migration file.
- The error mentions a checksum mismatch for an already-applied migration.

**Explanation**
Migration checksums are computed over the whole file. Editing a comment changes the hash even though the effective schema did not change intentionally, so the server stops and reports the problematic version rather than silently hiding a schema drift.

**Resolution order**
1. Restore the original migration file if its contents were changed unintentionally.
2. If intentional, use the supplied repair utility:
   ```
   cargo run -p fumox-core --bin repair_migration_checksums -- <path_to_database>
   ```
   Alternatively, enable the configuration flag only for that run through `allow_checksum_repair`.
3. Re-run migrations and restart the server.
4. Avoid editing applied migration files in production-like workflows; treat them as immutable history once applied.

**Section sources**
- [config/app.toml:55-78](https://github.com/viktor45/fumox/blob/main/config/app.toml#L55-L78)
- [crates/fumox-core/Cargo.toml:10-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L10-L17)

### Port conflicts
**Symptoms**
- Server fails to bind the public listener.
- Admin panel fails to bind its separate listener.

**Remedies**
- Change `[server].bind` or set `FUMOX_SERVER__BIND`.
- Change `[admin].bind` or set `FUMOX_ADMIN__BIND`.
- Stop another process already holding port 8080, or pick unused ports for local development.

**Section sources**
- [config/app.toml:22-41](https://github.com/viktor45/fumox/blob/main/config/app.toml#L22-L41)
- [crates/fumox-core/src/config.rs:42-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L42-L55)

### TLS issues
**Symptoms**
- TLS handshakes in probe tests fail.
- Reverse proxy TLS or `Host` header handling causes unexpected redirects or link generation.

**Guidance**
- In development, avoid enabling TLS at the Rust process unless you have configured server-side certificates; expose the server behind a reverse proxy terminating TLS when needed.
- When TLS terminates at a reverse proxy:
  - Set trusted proxy IPs so per-IP rate limiting works correctly.
  - Set allowed hosts to pin export URLs and rendered admin URLs.
  - Enable `secure_cookies` when the browser reaches the panel over HTTPS.
- TLS implementation uses rustls with an explicit crypto provider installation; do not assume the presence of system TLS trust stores beyond normal Cargo build outputs.

**Section sources**
- [README.md:70-101](https://github.com/viktor45/fumox/blob/main/README.md#L70-L101)
- [Cargo.toml:31-51](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L31-L51)
- [config/app.toml:22-41](https://github.com/viktor45/fumox/blob/main/config/app.toml#L22-L41)
- [config/app.toml:95-116](https://github.com/viktor45/fumox/blob/main/config/app.toml#L95-L116)

### SQLITE_BUSY and concurrent writers
**Symptoms**
- Errors about database locks or busy conditions when both the server and probe run simultaneously.

**Cause**
The server and probe write SQLite concurrently. Without a meaningful busy timeout, the second writer fails immediately.

**Resolution**
Ensure `[database].busy_timeout_ms` is set to a nonzero value. The configuration includes a range-oriented default purpose: two processes write, so locking behavior must be tuned for cooperative retries.

**Section sources**
- [config/app.toml:46-67](https://github.com/viktor45/fumox/blob/main/config/app.toml#L46-L67)

### Admin panel redirect loops over HTTP
**Symptoms**
- Login succeeds, but the browser receives a permanent redirect to `/admin/login`.

**Cause**
Cookies marked `Secure` are dropped over plain HTTP.

**Resolution**
Set `FUMOX_ADMIN__SECURE_COOKIES=false` when the panel is reached over HTTP. Only enable it when HTTPS termination is in front of the server.

**Section sources**
- [README.md:90-101](https://github.com/viktor45/fumox/blob/main/README.md#L90-L101)
- [config/app.toml:95-116](https://github.com/viktor45/fumox/blob/main/config/app.toml#L95-L116)

### GeoLite files not found
**Symptoms**
- Warning logs that geo enrichment is disabled, although the server remains operational.

**Resolution**
1. Check `[geo].db_dir`; the default is `config/`.
2. Place both `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb` there.
3. Alternatively, allow the server to download them during startup.
4. Restart the server if the files existed before boot but were placed later.

**Section sources**
- [README.md:42-70](https://github.com/viktor45/fumox/blob/main/README.md#L42-L70)
- [config/app.toml:117-136](https://github.com/viktor45/fumox/blob/main/config/app.toml#L117-L136)

### Proxy checks show constant failure
**Symptoms**
- All proxies become unhealthy quickly.

**Investigation**
- Review whether proxies are real or sample data.
- Inspect T1 and T2 behavior: T1 validates connectivity; T2 validates tunnels through the engine when available.
- Reduce aggressive filtering temporarily to isolate bad rules versus bad proxies.
- Check whether the meow tunnel engine is reachable; the probe backoffs and marks unverified cases rather than permanently blaming proxies.

**Section sources**
- [crates/fumox-probe/src/main.rs:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L17)
- [config/app.toml:158-200](https://github.com/viktor45/fumox/blob/main/config/app.toml#L158-L200)

## Conclusion
Fumox's local development flow centers on a Cargo workspace with one shared library and two executable services. Start by confirming Rust Edition 2024 and `rustc ≥ 1.98`, then build and run the server with SQLite enabled via the default `config/app.toml`. Populate data through the admin panel or configured sources, initialize GeoLite files either manually or automatically, and launch the probe to exercise the proxy health lifecycle. Use `--print-config` and environment variables to inspect merged configuration, validate `/healthz`, and debug common issues such as failed migrations, TLS settings, port conflicts, and missing dependencies.