# Workspace Structure and Build Targets

<cite>
**Referenced Files in This Document**
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [Cargo.lock](https://github.com/viktor45/fumox/blob/main/Cargo.lock)
- [crates/fumox-core/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [crates/fumox-server/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [crates/fumox-probe/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [scripts/container-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh)
- [scripts/tests/smoke-up.test.sh](https://github.com/viktor45/fumox/blob/main/scripts/tests/smoke-up.test.sh)
- [crates/fumox-core/tests/fixtures/singbox-config.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-config.json)
- [crates/fumox-core/tests/fixtures/singbox-share.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-share.json)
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
This document explains the Fumox Cargo workspace layout and how its three crate targets fit together at build time and runtime. It is intended for developers who want to understand which binary corresponds to which crate, why smoke tests should exercise all binaries, how to isolate builds during development, and how tests share fixtures across crates.

The project is organized as a single Cargo workspace containing:
- `fumox-core`: the shared Rust library crate providing models, parsers, repository helpers, configuration, format writers, SQLite schema, fingerprinting, geolocation, security helpers, and logging.
- `fumox-server`: the Axum-based HTTP service that exposes subscription endpoints and the server-side-rendered admin panel.
- `fumox-probe`: a standalone health-check daemon that runs T1 connectivity checks and T2 tunnel checks through meow-rs and updates proxy lifecycle state in the same SQLite database used by the server.

```mermaid
graph TB
  Workspace["Cargo workspace<br/>members = fumox-core, fumox-server, fumox-probe"] --> Core["fumox-core<br/>shared library + repair_migration_checksums binary"]
  Workspace --> Server["fumox-server<br/>HTTP service / admin panel"]
  Workspace --> Probe["fumox-probe<br/>health-check daemon"]
  Server --> Core
  Probe --> Core
```

**Diagram sources**
- [Cargo.toml:1-6](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L6)
- [crates/fumox-core/Cargo.toml:14-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L14-L20)
- [crates/fumox-server/Cargo.toml:12-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L12-L18)
- [crates/fumox-probe/Cargo.toml:12-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L12-L20)

**Section sources**
- [Cargo.toml:1-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L141)

## Project Structure
At the repository root, `Cargo.toml` declares the workspace and its three members. Common package metadata such as version, edition, target Rust version, license, and cross-crate dependency versions are defined once at the workspace level; individual crate manifests opt into these values instead of repeating them.

| Item | Role | Primary responsibility |
|---|---|---|
| `Cargo.toml` (root) | Workspace manifest | Declares resolver, members, shared package metadata, shared dependencies, and release profile. |
| `Cargo.lock` | Lockfile | Records the exact resolved dependency tree so every developer and CI run gets the same transitive graph. |
| `crates/fumox-core/Cargo.toml` | Shared library manifest | Defines the `fumox-core` library and the `repair_migration_checksums` utility binary declared explicitly because its source lives in `examples/`. |
| `crates/fumox-server/Cargo.toml` | HTTP service manifest | Depends on `fumox-core`, Axum, SQLx, and the admin UI template engine. |
| `crates/fumox-probe/Cargo.toml` | Health-check daemon manifest | Depends on `fumox-core`, SQLx, async networking, TLS, and the meow client. |

```mermaid
graph LR
  A["Root Cargo.toml<br/>workspace members"] --> B["crates/fumox-core<br/>library + binary"]
  A --> C["crates/fumox-server<br/>binary"]
  A --> D["crates/fumox-probe<br/>binary"]
```

**Diagram sources**
- [Cargo.toml:1-6](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L6)

Key observations:
- The workspace uses resolver `"2"`, Edition 2024, and Rust 1.98 for all members unless overridden.
- `fumox-core` disables auto-discovery of examples (`autoexamples = false`) because it defines one custom binary, `repair_migration_checksums`, in `examples/`. Cargo still needs that file present even though it is not treated as a normal example.
- `fumox-core` exposes an optional `test-util` feature to compile test helper code (for example `Source::fixture`) without pulling it into production builds. Both `fumox-server` and `fumox-probe` use this feature only in `dev-dependencies`.

**Section sources**
- [Cargo.toml:1-20](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L20)
- [Cargo.toml:121-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L121-L141)
- [crates/fumox-core/Cargo.toml:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L26)

## Core Components

### fumox-core: shared domain library
`fumox-core` is intentionally a library-only surface, with one exception: `repair_migration_checksums`. Its public module map shows ownership of the shared domain:

- Domain data: `models`, `params`, `token`, `fingerprint`.
- Configuration: `config`, `config_writer`, `bootstrap`.
- Storage: `db`, `repo` (fetch log, probe results, profiles, proxies, retention, sources), `sqlite_guard`.
- Protocol ingestion: `parsers`, `formats`, `ingest`.
- Networking and security: `geo`, `tls`, `ssrf`.
- Operational utilities: `logging`, `probe_backlog`, `error`.

```mermaid
classDiagram
    class FumoxCore {
        <<library>>
        +config
        +config_writer
        +db
        +repo
        +parsers
        +formats
        +ingest
        +models
        +geo
        +fingerprint
        +logging
        +probe_backlog
        +sqlite_guard
        +ssrf
        +tls
        +token
        +Error, Result
    }
```

The crate also packages a custom binary called `repair_migration_checksums`, whose source resides under `examples/`. This is important for local builds: targeted test execution against that integration test does not require a prior manual build because Cargo builds bin targets before compiling the tests that rely on them.

**Section sources**
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-core/Cargo.toml:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L26)

### fumox-server: Axum HTTP service and admin panel
`fumox-server` is a `main` application. Its entry point parses CLI arguments, loads merged configuration from TOML plus environment variables, initializes tracing, connects to and migrates SQLite, starts background source fetch and scheduling tasks, and binds:
- Public listeners for subscription endpoints such as `/sub` and `/src`.
- An admin panel listener, normally on loopback when configured.
- Optional health-check mode via `--health-check`, used by container orchestration and the compiled-in process health check.

The server imports from `fumox_core::bootstrap`, `fumox_core::db`, `fumox_core::geo`, and `fumox_core::logging`, demonstrating the intended boundary: the server composes capabilities but keeps protocol parsing, persistence schemas, and domain models in the core crate.

```mermaid
sequenceDiagram
    participant Runtime as "Process startup"
    participant CLI as "Cli::parse"
    participant Bootstrap as "fumox_core::bootstrap"
    participant DB as "Sqlite pool"
    participant Scheduler as "Fetcher scheduler"
    participant Router as "Axum router"

    Runtime->>CLI: parse argv
    CLI->>Bootstrap: load_or_print(config, print_config)
    alt health_check enabled
      Bootstrap-->>Runtime: resolve bind address
      Runtime-->>Runtime: run_health_check()
    else normal startup
      Bootstrap-->>Runtime: AppConfig + resolved path
      Runtime->>DB: connect_pool + migrate_with
      Runtime->>Scheduler: spawn refresh loop
      Runtime->>Router: build_public_app + admin_router
      Scheduler-->>Router: events channel
    end
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L100)

**Section sources**
- [crates/fumox-server/src/main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L100)
- [crates/fumox-server/Cargo.toml:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L25)

### fumox-probe: standalone health-check process
`fumox-probe` implements a restart-safe probe cycle:
1. Process quarantine dues.
2. Scan the priority queue of recently inserted or promoted proxies.
3. Run T1 checks (connectivity/TLS handshakes).
4. Run T2 batch tunnel checks through meow-rs, using per-request retries, backoff gating, and batch-level liveness detection.

All outcome and lifecycle state is persisted in SQLite through `fumox_core::repo`, so the probe can be stopped and restarted without losing schedules.

```mermaid
flowchart TD
    Start(["Probe cycle"]) --> Quarantine["Process quarantine dues"]
    Quarantine --> Priority["Scan priority queue"]
    Priority --> T1["Run T1 samples<br/>connect / TLS handshake"]
    T1 --> T2{"meow-rs available?"}
    T2 -->|Yes| T2Batch["Run T2 tunnel batch<br/>with retries and backoff"]
    T2 -->|No| Abort["Abort remaining batch<br/>apply backoff gate"]
    T2Batch --> Journal["Write outcomes to SQLite"]
    Abort --> Journal
    Journal --> End(["Next cycle"])
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L100)

**Section sources**
- [crates/fumox-probe/src/main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L100)
- [crates/fumox-probe/Cargo.toml:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L25)

## Architecture Overview
The runtime architecture separates responsibilities cleanly across processes and one shared library:

| Layer | Binary or Library | Responsibilities |
|---|---|---|
| Shared domain | `fumox-core` | Models, SQLite schema, migrations, parsers, format writers, repository accessors, configuration loading, geolocation, SSL/TLS, logging. |
| Admin and subscribers | `fumox-server` | HTTP API, admin panel templates, source fetching pipeline, scheduled ingestion, cache, background workers, graceful shutdown. |
| Health verification | `fumox-probe` | Scheduled T1 and T2 probes, quarantine recovery, speed traces, backoff management. |

```mermaid
graph TB
  subgraph "Fumox Process Space"
    ServerProc["fumox-server process"]
    ProbeProc["fumox-probe process"]
    CoreLib["fumox-core library"]
  end

  subgraph "Persistence"
    Sqlite["SQLite database<br/>proxies, profiles, sources,<br/>probe results, retention, meta"]
  end

  subgraph "External Systems"
    Sources["Proxy source sites"]
    Meow["meow-rs REST API"]
    Geo["MaxMind geo data"]
  end

  ServerProc -- "reads / writes" --> Sqlite
  ProbeProc -- "reads / writes" --> Sqlite
  ServerProc -- "uses types & repo helpers" --> CoreLib
  ProbeProc -- "uses types & repo helpers" --> CoreLib
  ServerProc -- "fetches proxy lists" --> Sources
  ProbeProc -- "T2 tunnel checks" --> Meow
  ServerProc -- "geographic enrichment" --> Geo
```

The dependency direction is deliberately one-way: server and probe both depend on core, but core does not depend on either. This makes core a stable integration contract between two independently schedulable services sharing the same storage format.

**Section sources**
- [crates/fumox-server/Cargo.toml:12-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L12-L18)
- [crates/fumox-probe/Cargo.toml:12-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L12-L20)

## Detailed Component Analysis

### Crate-level build targets
| Target | Workspace member | Build command | Notes |
|---|---|---|---|
| Default workspace build | All three crates | `cargo build` | Compiles library + all binary targets in members. |
| `fumox-core` | `crates/fumox-core` | `cargo build -p fumox-core` | Builds the shared library and the `repair_migration_checksums` binary declared in that crate's manifest. |
| `fumox-server` | `crates/fumox-server` | `cargo build -p fumox-server` | Builds the HTTP server binary. Use this to develop the admin panel and subscription endpoints in isolation. |
| `fumox-probe` | `crates/fumox-probe` | `cargo build -p fumox-probe` | Builds the health-check daemon. Use this to validate probe behavior without running the HTTP stack. |
| Repair utility | `fumox-core::repair_migration_checksums` | `cargo build -p fumox-core` | Declared as a named binary under `examples/`; no separate `-p` name is required by users, but it is still part of the core crate build. |

Workspace defaults apply the same version, edition, rust-version, and license to each member. If you override anything locally in a crate's `Cargo.toml`, prefer changing the workspace declaration so reproducible metadata stays consistent.

```mermaid
graph LR
  WS["cargo build"] --> Core["fumox-core lib + repair_migration_checksums"]
  WS --> ServerBin["fumox-server bin"]
  WS --> ProbeBin["fumox-probe bin"]
  Sub1["cargo build -p fumox-server"] --> ServerBin
  Sub2["cargo build -p fumox-probe"] --> ProbeBin
  CoreBin["cargo build -p fumox-core"] --> Core
```

**Diagram sources**
- [Cargo.toml:1-6](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L6)
- [crates/fumox-core/Cargo.toml:14-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L14-L20)

**Section sources**
- [Cargo.toml:1-6](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L6)
- [crates/fumox-core/Cargo.toml:14-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L14-L20)

### Internal crate dependencies and debugging
Because smoke tests need to verify every executable that reaches production, they must exercise more than just unit paths inside libraries. Specifically:

- `fumox-server`'s smoke coverage includes `/healthz`, administrative flows, and the rendered admin panel.
- `fumox-probe`'s smoke coverage validates T1/T2 scheduling, quarantine logic, backoff, and persistence.
- `fumox-core`'s integration tests cover migrations, SQLite guard behavior, and protocol parsing using shared fixtures.

For local development:
- When changing shared domain logic, start with `cargo test -p fumox-core`.
- When changing HTTP routes or admin views, build and run `cargo build -p fumox-server` and test the corresponding endpoints.
- When changing probe scheduling, isolation, or network behavior, build and run `cargo build -p fumox-probe`.
- Before merging changes touching multiple crates, run the full workspace build and smoke suite so both binaries, their dependencies, and their interaction with SQLite are validated.

Cross-crate debugging usually involves:
1. Adding structured logs through `tracing`.
2. Using `--print-config` on the server to inspect effective configuration.
3. Verifying SQLite state directly after a run since both binaries persist lifecycle state there.
4. Reproducing deterministically from `Cargo.lock` so transient failures due to changed transitive dependencies are ruled out first.

**Section sources**
- [crates/fumox-server/src/main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L100)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)

### Test organization and shared fixtures
The project follows conventional Rust test placement:
- Unit and module-level tests live next to the code they exercise.
- Integration tests live under `<crate>/tests/` and compile against the crate's public API.
- Fixtures used across parsing and serialization tests are placed under `crates/fumox-core/tests/fixtures/`.

Two notable fixtures are:
- `singbox-config.json`: a minimal Sing-box-style configuration shaped like what a parsed source might produce.
- `singbox-share.json`: a larger multi-profile sample used to exercise batch parsing and output-formatting paths.

These fixtures belong in `fumox-core/tests/fixtures` because `fumox-core` owns the relevant parsers and format writers; consumer crates reference the core crate's public interface rather than reimplementing parsing assumptions.

```mermaid
graph TB
  Fixtures["crates/fumox-core/tests/fixtures"] --> ParserTest["Parser / format integration tests"]
  ParserTest --> CoreCore["fumox-core parsers + formats"]
  ConsumerTests["Consumer crate integration tests"] --> CorePublicAPI["fumox-core public API"]
```

**Diagram sources**
- [crates/fumox-core/tests/fixtures/singbox-config.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-config.json)
- [crates/fumox-core/tests/fixtures/singbox-share.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-share.json)

**Section sources**
- [crates/fumox-core/tests/fixtures/singbox-config.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-config.json)
- [crates/fumox-core/tests/fixtures/singbox-share.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-share.json)
- [crates/fumox-core/Cargo.toml:12-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L12-L20)

### Docker and smoke integration
The repository ships container-oriented smoke testing:

- `scripts/container-smoke.sh` runs the Fumox runtime image with bind-mounted `/app/data` and read-only `/app/config`, waits for `/healthz`, verifies SQLite creation in the data mount, and asserts that starting with a read-only data mount fails fast rather than appearing alive.
- `scripts/tests/smoke-up.test.sh` is a shell-based unit test for `scripts/smoke-up.sh` that stubs `docker`, `curl`, and `lsof` to validate compose invocation, port-scoping, token handling, and preflight checks.

These scripts drive real containers, making them appropriate for CI smoke testing rather than ordinary `cargo test` execution.

**Section sources**
- [scripts/container-smoke.sh:1-30](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L30)
- [scripts/container-smoke.sh:60-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L60-L128)
- [scripts/tests/smoke-up.test.sh:1-30](https://github.com/viktor45/fumox/blob/main/scripts/tests/smoke-up.test.sh#L1-L30)

## Dependency Analysis

```mermaid
graph TB
  Cfg["Root workspace Cargo.toml"] --> CoreDep["fumox-core"]
  Cfg --> ServerDep["fumox-server"]
  Cfg --> ProbeDep["fumox-probe"]

  ServerDep --> CoreDep
  ProbeDep --> CoreDep

  ServerDep --> Axum["Axum HTTP"]
  ProbeDep --> Tokio["Tokio / Rustls"]
  ServerDep --> Tokio
  CoreDep --> Sqlx["SQLx / SQLite"]
  CoreDep --> Moka["Moka cache"]
```

Important dependency properties:
- The workspace centralizes version selection for `tokio`, `axum`, `reqwest`, `sqlx`, `serde*`, `figment`, `toml*`, `rustls`, `maxminddb`, `askama`, and others, reducing drift between crates.
- `fumox-core` has no reverse dependency on server or probe, preserving its role as the lowest integration boundary.
- `fumox-server` depends on additional infrastructure: `tower`, `http-body-util`, `bytes`, `askama`, and HTTP client utilities needed for the admin panel, exports, and integration tests.
- `fumox-probe` explicitly links against `tokio-rustls` and `rustls`, reflecting its direct TLS work for T1 health checks and the crypto provider installation strategy documented in the workspace comment block.

### `Cargo.lock` and deterministic builds
`Cargo.lock` records the exact resolved versions for every dependency and transitive dependency selected from the workspace dependency table. Maintainers should keep it updated because:

- New releases in workspace dependency tables can change transitive graphs without changing the top-level constraint.
- Vulnerability fixes often land in patch or minor releases picked up only by re-resolving dependencies.
- CI reproducibility depends on committing `Cargo.lock` alongside the code.
- When updating shared dependencies, prefer running `cargo update` or reviewing the diff in pull requests so reviewers can assess performance and breaking-change impact.

```mermaid
flowchart TD
  Dev["Developer changes Cargo.toml constraints"] --> Resolve["cargo update / cargo build resolves"]
  Resolve --> Lock["Updates Cargo.lock with exact graph"]
  Lock --> CI["CI reads committed Cargo.lock"]
  CI --> Reproducible["Reproducible build + tests"]
```

**Diagram sources**
- [Cargo.toml:21-120](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L21-L120)
- [Cargo.lock](https://github.com/viktor45/fumox/blob/main/Cargo.lock)

**Section sources**
- [Cargo.toml:21-120](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L21-L120)
- [Cargo.lock](https://github.com/viktor45/fumox/blob/main/Cargo.lock)

## Performance Considerations
- The workspace release profile enables thin LTO and binary stripping. These settings improve the size and potentially the runtime performance of every produced binary, including both server and probe builds.
- `reqwest` is pinned with explicit features rather than default features; this avoids pulling in extra TLS providers unnecessarily. The workspace comment documents that the single installed crypto provider comes from `ring` in `rustls`, not from multiple competing implementations.
- The probe avoids writing large payload buffers during speed measurements by streaming response bytes and counting them incrementally.
- Server-side caches (`moka`) help reduce repeated database or geolocation work, especially under admin dashboard queries.

These characteristics make it useful to compare build artifacts across branches and to measure whether new shared dependency choices affect both `fumox-server` and `fumox-probe`.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### I only want to build the server or the probe
Use `-p <crate>` to isolate the affected crate:

| Goal | Command |
|---|---|
| Build the shared library and its repair utility | `cargo build -p fumox-core` |
| Build only the HTTP server | `cargo build -p fumox-server` |
| Build only the probe daemon | `cargo build -p fumox-probe` |
| Build everything in the workspace | `cargo build` |

If compilation errors mention symbols that live in another crate, remember that the relationship is one-way: server and probe consume core, but core never references server or probe symbols.

### My tests use paused clocks but do not compile
The server and probe test suites enable `tokio::time::pause()` and `advance()` through the `test-util` feature. Ensure your test dependency pulls in tokio with that feature, as already shown in each crate's `dev-dependencies`. Do not add it to regular dependencies unless you truly need paused-time behavior in production code.

### The `repair_migration_checksums` binary does not appear as a normal example
Its source lives under `examples/`, but `autoexamples` is disabled because Cargo would otherwise treat it as an example target and emit duplicate-target warnings. It is declared explicitly as `[[bin]]`, so building `fumox-core` produces the binary without being advertised as a normal example.

### Smoke tests fail outside CI
The shell-based smoke scripts may require `docker` or `podman`, `curl`, and `lsof`. The container smoke script creates temporary directories under `target/container-smoke` and expects the repository root to be mounted or accessible. The script test for `smoke-up.sh` substitutes all external tools, making it suitable for environments without active container engines.

**Section sources**
- [crates/fumox-probe/Cargo.toml:26-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L26-L33)
- [crates/fumox-server/Cargo.toml:36-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L36-L45)
- [crates/fumox-core/Cargo.toml:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L20)
- [scripts/container-smoke.sh:1-25](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L25)
- [scripts/tests/smoke-up.test.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/tests/smoke-up.test.sh#L1-L20)

## Conclusion
Fumox is a focused three-crate workspace: a shared domain library at the center, an HTTP server and admin panel on one side, and a health-check probe on the other. This layout gives clean boundaries, encourages reusable persistence and parsing logic, and allows developers to build, test, and debug each binary independently.

For maintainers, the recommended workflow is:
1. Change code in the smallest crate that owns the behavior.
2. Compile and test that crate with `cargo build -p <crate>` and `cargo test -p <crate>`.
3. Run smoke tests covering both server and probe to validate cross-cutting behavior through SQLite and external systems.
4. Keep `Cargo.lock` in sync so reproducing the exact dependency graph remains reliable across local development and CI.