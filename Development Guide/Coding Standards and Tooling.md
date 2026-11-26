# Coding Standards and Tooling

<cite>
**Referenced Files in This Document**
- [rustfmt.toml](https://github.com/viktor45/fumox/blob/main/rustfmt.toml)
- [.cargo/audit.toml](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [.github/workflows/ci.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml)
- [crates/fumox-core/src/error.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/error.rs)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-core/src/logging.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/repo/proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [crates/fumox-core/src/repo/sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [crates/fumox-core/src/repo/fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Formatting and Style Enforcement](#formatting-and-style-enforcement)
4. [Pre-commit and CI Quality Workflow](#pre-commit-and-ci-quality-workflow)
5. [Naming and Module Organization](#naming-and-module-organization)
6. [Error Handling Pattern](#error-handling-pattern)
7. [Data Model and Repository Conventions](#data-model-and-repository-conventions)
8. [Logging and Observability](#logging-and-observability)
9. [Async and I/O Guidelines](#async-and-io-guidelines)
10. [Third-party Dependency Auditing](#third-party-dependency-auditing)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Conclusion](#conclusion)

## Introduction
Fumox is a Rust workspace containing the shared core library and two production binaries: the subscription server and the probe daemon. Code quality is enforced through formatting checks, clippy diagnostics, tests, MSRV verification, and dependency auditing. The repository uses an idiomatic layered design where `fumox-core` exposes domain models, repository methods, configuration, database access, and logging, while `fumox-server` and `fumox-probe` consume it rather than duplicating state or persistence logic.

**Section sources**
- [README.md:1-41](https://github.com/viktor45/fumox/blob/main/README.md#L1-L41)
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)

## Project Structure
The workspace has three members:

| Crate | Role | Entry point |
|---|---|---|
| `fumox-core` | Shared domain types, parsers, formats, configuration, SQLite repository, geo lookup, bootstrap, and logging. | Library crate; re-exports key types through its root module. |
| `fumox-server` | HTTP API, admin panel (Askama templates), background fetch scheduler, exports, geo downloads, and lifecycle management. | `crates/fumox-server/src/main.rs` |
| `fumox-probe` | Proxy health-check daemon that runs T1/T2 probes through the meow-rs engine and persists results back to SQLite. | `crates/fumox-probe/src/main.rs` |

```mermaid
graph TB
    Workspace["Fumox Workspace"]
    Core["fumox-core<br/>Models, parsers, repo,<br/>db, config, logging"]
    Server["fumox-server<br/>HTTP + admin + scheduler"]
    Probe["fumox-probe<br/>T1/T2 health checks"]
    SQL[(SQLite)]
    Meow["meow-rs engine"]

    Workspace --> Core
    Workspace --> Server
    Workspace --> Probe

    Server --> Core
    Probe --> Core

    Core --> SQL
    Server --> SQL
    Probe --> SQL
    Probe --> Meow
```

**Diagram sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-server/src/main.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L40)
- [crates/fumox-probe/src/main.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L30)

**Section sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-server/src/main.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L40)
- [crates/fumox-probe/src/main.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L30)

## Formatting and Style Enforcement
The repository enforces one formatting policy across all crates using a project-local `rustfmt.toml`:

- Edition: `2024`
- Style edition: `2024`

This means `cargo fmt` applies the same formatting rules to every crate in the workspace rather than allowing per-crate overrides. The CI `check` job runs `cargo fmt --check`, so unformatted files are rejected before merging.

### Formatter behavior inside comments, macros, and generated types
The configured `edition = "2024"` / `style_edition = "2024"` controls how rustfmt parses modern syntax and which default style rules are active. It does not disable special sections such as `#[rustfmt::skip]` blocks; those remain effective when deliberately used. Generated code should therefore prefer one of these approaches:

1. Keep generated code under a dedicated directory or file where developers can review formatter settings explicitly if needed.
2. Wrap the smallest problematic fragment in `#[rustfmt::skip]` instead of skipping an entire generated file, because bulk-skipped sections accumulate technical debt.
3. Avoid hand-formatting generated structs; let rustfmt format them on the next run unless their shape must match a non-Rust wire format.
4. Put explanatory comments outside of `rustfmt::skip` blocks when the justification needs to survive `cargo fmt`.

The repository’s own code is fully formatted and does not rely on `rustfmt::skip`, which makes its style decisions visible at the workspace level.

### Recommended pre-commit workflow
Use this local sequence before committing any Rust change:

1. Format the workspace: `cargo fmt`.
2. Re-run the formatter check so you know what CI will compare against: `cargo fmt --check`.
3. Run clippy with warnings treated as errors: `cargo clippy --all-targets -- -D warnings`.
4. Run tests: `cargo test`.
5. If your change affects Cargo dependencies, verify audit still passes locally: install `cargo-audit` and run `cargo audit`.

This mirrors the CI `check` job and avoids surprises during pull requests.

**Section sources**
- [rustfmt.toml:1-2](https://github.com/viktor45/fumox/blob/main/rustfmt.toml#L1-L2)
- [.github/workflows/ci.yml:38-66](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L38-L66)

## Pre-commit and CI Quality Workflow
The continuous integration pipeline defines four quality gates before merging or releasing images:

| Gate | Responsibility | CI Step |
|---|---|---|
| Check | Formatting, clippy, and tests on stable Rust with cached artifacts. | `check` |
| MSRV | Ensures the workspace compiles at the declared minimum Rust version (`1.98`). | `msrv` |
| Audit | Scans the locked dependency graph with `cargo-audit`. | `audit` |
| Images | Builds multi-platform containers without publishing them. | `images` |

All four jobs are combined by the `gate` job, which requires `check`, `MSRV`, and `AUDIT` to succeed and treats skipped image builds specially.

```mermaid
flowchart TD
    Push["Push or PR"]
    Check["Check<br/>cargo fmt --check<br/>cargo clippy<br/>cargo test"]
    Msrv["MSRV<br/>cargo check --locked"]
    Audit["Audit<br/>cargo-audit"]
    Images["Images<br/>build multi-arch, no push"]
    Gate["Gate<br/>require success/skip"]

    Push --> Check
    Push --> Msrv
    Push --> Audit
    Push --> Images
    Check --> Gate
    Msrv --> Gate
    Audit --> Gate
    Images --> Gate
```

**Diagram sources**
- [.github/workflows/ci.yml:1-153](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L1-L153)

**Section sources**
- [.github/workflows/ci.yml:1-153](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L1-L153)
- [Cargo.toml:4-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L4-L10)

## Naming and Module Organization
### Public library surface
`fumox-core` exposes itself as a clean shared surface for both binaries. Root-level modules are declared in `lib.rs`, and selected top-level types are re-exported for ergonomic use by consumers.

| Re-exported type | Meaning |
|---|---|
| `AppConfig` | Application configuration. |
| `tempdir_lite` | Test-only temporary-directory helper. |
| `Error` | Workspace-wide error enum. |
| `Result<T>` | Alias returning `std::result::Result<T, Error>`. |
| `ProxyEntry` | Parsed proxy data model. |
| `Scheme` | Proxy protocol scheme enum. |

Module organization follows feature-oriented layering:

| Module path | Responsibility |
|---|---|
| `config`, `config_writer` | Configuration loading, TOML editing, and environment override behavior. |
| `db`, `sqlite_guard` | Connection pool creation, migrations, and safe SQLite handles. |
| `models` | Database-agnostic domain structures and shared enums. |
| `parsers/*`, `formats/*` | Wire-format parsers and output serializers. |
| `repo/*` | Sqlx-backed persistence operations. |
| `fingerprint`, `geo`, `ssrf`, `tls`, `token` | Utility domains used across layers. |
| `bootstrap` | Startup flow for configuration and environment reporting. |
| `logging` | Tracing initialization and log filtering. |
| `params`, `probe_backlog`, `ingest` | Domain logic connecting repository and application layers. |

### Naming conventions
Follow the established patterns:

- **Structs**: `PascalCase`, singular for entities (`ProxyRow`, `FetchLogRow`, `SourceRow`) and plural collections only where they represent an operation’s result set or statistics object (`ReconciliationStats`, `ReconciliationStats`).
- **Enums**: PascalCase variants describing closed sets of states or categories (`ProxyStatus::Unknown`, `Alive`, `Ready`, `Quarantine`, `Removed`; `Scheme::*`; `Error::*`).
- **Modules**: snake_case (`proxy_status` would be appropriate if splitting `ProxyStatus`; existing files use names like `proxies.rs`, `sources.rs`, `fetch_log.rs` for repository tables).
- **Repository functions**: descriptive verbs prefixed by scope: `reconcile_source`, `create`, `recent_for_source`, `recent_global`, `count_filtered`, `list_page`.
- **Configuration values**: kebab-case keys in TOML and snake-case fields in Rust, mapped through serde/figment.
- **Constants**: UPPER_SNAKE_CASE for literals with meaningful business thresholds or chunk sizes, such as `UPSERT_CHUNK`, `MEOW_ABORT_THRESHOLD`, `SHUTDOWN_DRAIN_TIMEOUT`.

**Section sources**
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-core/src/repo/proxies.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L70)
- [crates/fumox-core/src/repo/sources.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L80)
- [crates/fumox-core/src/repo/fetch_log.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L60)
- [crates/fumox-server/src/main.rs:24-73](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L24-L73)
- [crates/fumox-probe/src/main.rs:15-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L15-L78)

## Error Handling Pattern
The canonical error type for `fumox-core` is a small, purposeful enum built with `thiserror`. It separates user-facing failures from implementation details:

| Variant | Use |
|---|---|
| `Config(String)` | Configuration loading, parsing, and invalid configuration. |
| `Parse(String)` | Input, serialization, or schema parsing failure. |
| `Database(String)` | Logical database failure (e.g., missing prerequisite row). |
| `Sqlx(sqlx::Error)` | Driver-level error propagated via `From`. |
| `NotFound(String)` | Requested resource absent even though the database was accessible. |
| `Migration(MigrateError)` | Migration failure, also propagated via `From`. |

The public alias `pub type Result<T> = std::result::Result<T, Error>` is exported from `lib.rs`, encouraging callers to return `crate::Result<_>` instead of unwrapping internal errors.

### Transient vs permanent failures
A key design choice is explicit handling of transient database contention. The `Error::is_busy()` method inspects driver and migration errors, including extended SQLite result codes and pool timeout cases, rather than comparing localized error messages. Callers can implement retry backoff only for busy conditions instead of treating all database failures uniformly.

### Secret-safe configuration error summaries
The `From<figment::Error>` implementation intentionally avoids leaking raw configuration values:

- For parse errors, it takes only the first line of the source message, limiting secret exposure.
- For typed mismatch errors, it emits human-friendly category text such as `invalid type` or `unknown variant`.
- For unknown/missing/duplicate field errors, it includes the key path but not the value.
- A `to_string()` test guarantees that a sample secret is not printed in the final config error.

```mermaid
classDiagram
    class Error {
        +is_busy() bool
        +to_string() String
    }

    class Config
    class Parse
    class Database
    class NotFound
    class Migration
    class Sqlx

    Error <|-- Config
    Error <|-- Parse
    Error <|-- Database
    Error <|-- NotFound
    Error <|-- Migration
    Error <|-- Sqlx
```

**Diagram sources**
- [crates/fumox-core/src/error.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/error.rs#L1-L30)
- [crates/fumox-core/src/lib.rs:20-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L20-L27)

**Section sources**
- [crates/fumox-core/src/error.rs:1-85](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/error.rs#L1-L85)
- [crates/fumox-core/src/lib.rs:20-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L20-L27)
- [crates/fumox-core/src/error.rs:86-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/error.rs#L86-L165)
- [crates/fumox-core/src/error.rs:167-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/error.rs#L167-L200)

## Data Model and Repository Conventions
### Domain model structure
Domain models live in `models.rs` and are intentionally database-agnostic. Persistence mapping belongs in repository modules. Representative examples include:

- `Scheme`: protocol variants such as `Vless`, `Vmess`, `Trojan`, `Ss`, `Hysteria2`, `Tuic`, `Mieru`, `Socks5`, `Naive`, `Snell`, and `AnyTls`.
- `ProxyStatus`: lifecycle states `Unknown`, `Alive`, `Ready`, `Quarantine`, `Removed`.

Both enums provide:

- Canonical string conversion.
- Closed variant lists for consistent serialization, parsing, UI options, and filters.
- Behavior derived from variants (e.g., whether a scheme is probeable, whether it is alive or ready).
- `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, and `Hash` where appropriate to support deduplication and testing.

### Repository-layer structs
Each major table has a matching read struct annotated with `FromRow`, plus optional higher-level view models:

| Struct | Purpose |
|---|---|
| `ProxyRow` | Full stored proxy row, including status, timing, speed trace, and geodata columns. |
| `GeoStamp` | Lightweight geo fact carrier, with `None` meaning “unknown” rather than “erase”. |
| `ReconciliationStats` | Outcome counters for a reconciliation pass. |
| `FetchLogRow` | Journal entry read from `fetch_log`. |
| `FetchLogListRow` | Admin journal list view joined with the source display name. |
| `FetchLogFilter` | Filter parameters for paged global journal queries. |
| `FetchLogCursor` | Keyset cursor for deterministic paging. |

### Repository method patterns
Repository functions are asynchronous and return `crate::Result<_>`. They generally follow these rules:

- **Parameters and return values do not leak secrets.** `ProxyRow::Debug` elides credentials and reduces `raw_line` to length.
- **SQL statements use prepared bindings.** Literal column names come from compile-time constants; variable values go through `.bind()` or a helper such as `bind_where_filter`.
- **Dynamic SQL is limited to whitelisted fragments.** Comment-driven query construction qualifies columns with aliases to avoid ambiguity across joins.
- **Large writes are batched.** Proxy upserts use multi-row statements bounded by SQLite constraints to keep transaction WAL locks short enough for concurrent probe writes.
- **Time is stored as Unix seconds**, documented alongside the timestamp-writing methods.
- **Errors carry enough metadata for callers** (for example, malformed JSON fields explain the corrupt column, id, and cause without swallowing sqlx errors).

```mermaid
flowchart TD
    Source["Successful source fetch"] --> Reconcile["reconcile_source"]
    Reconcile --> Upsert["Multi-row upsert<br/>by fingerprint"]
    Reconcile --> StampLinks["Stamp proxy_source_links.seen_at"]
    Reconcile --> Unlink["Delete stale links"]
    Unlink --> ReviewOrphans{"Left without link?"}
    ReviewOrphans -->|"Yes"| Removed["Mark removed<br/>(policy-dependent)"]
    ReviewOrphans -->|"No"| Stats["ReconciliationStats"]
    Removed --> Stats
    Stats --> Log["Tracing stats<br/>and duration"]
```

**Diagram sources**
- [crates/fumox-core/src/repo/proxies.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L70)
- [crates/fumox-core/src/repo/proxies.rs:190-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L190-L300)

**Section sources**
- [crates/fumox-core/src/models.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L140)
- [crates/fumox-core/src/repo/proxies.rs:1-130](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L130)
- [crates/fumox-core/src/repo/sources.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L140)
- [crates/fumox-core/src/repo/fetch_log.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L120)

## Logging and Observability
### Initialization
Both server and probe initialize tracing through `fumox_core::logging::init_tracing(level)`. It installs a global `tracing-subscriber` `EnvFilter`:

- A configured `[log]` level (binary-specific key: `server` or `probe`) is the fallback.
- An explicit `RUST_LOG` environment variable wins verbatim and is applied directly.
- Parse failures for `RUST_LOG` fall back to the configured level after printing a warning to stderr.
- In the fallback path, `sqlx::query` is silenced at debug level to reduce noisy slow-query logs without replacing operator-configured directives.

### Usage pattern
Production logging uses structured tracing events:

- Server logs startup posture, listener binding, scheduler configuration, and runtime warnings.
- Background workers record elapsed time, inserted/updated/unlinked/removed counts, and per-step durations around expensive repository calls.
- Error paths return errors through the standard `Result` chain and let callers decide whether to log or propagate them.

```mermaid
sequenceDiagram
    participant Binary as "Binary"
    participant Bootstrap as "Bootstrap"
    participant Log as "Logging"
    participant DB as "SQLite Pool"

    Binary->>Bootstrap: load_or_print(config)
    Binary->>Log: init_tracing(level)
    Binary->>DB: connect_pool(database)
    Binary->>DB: migrate_with(pool, repair_policy)
    DB-->>Binary: connected and migrated
    Binary->>Binary: build listeners and background tasks
```

**Diagram sources**
- [crates/fumox-core/src/logging.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L1-L35)
- [crates/fumox-server/src/main.rs:61-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L61-L120)

**Section sources**
- [crates/fumox-core/src/logging.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L1-L50)
- [crates/fumox-core/src/logging.rs:51-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L51-L200)
- [crates/fumox-server/src/main.rs:61-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L61-L120)

## Async and I/O Guidelines
The server and probe run on Tokio. Their lifecycle patterns illustrate safe async practices:

### Server main function
- CLI arguments are parsed synchronously.
- Configuration is loaded before tracing initializes side effects like the database pool.
- The health-check mode exits early after validating the schema, so a 200 health response guarantees readiness.
- Background work is spawned as Tokio tasks; the entry point owns the channel, task handle, and state needed for orderly shutdown.
- Shutdown drains listeners with a fixed deadline because some connections (SSE streams, large exports) do not close immediately.

### Probe main function
- Each cycle is bounded by a wall-clock budget calculated as 75% of the probe period.
- Lanes share quotas to prevent multiple phases from each taking the full sample size.
- Engine-outage signaling uses atomics and mutexes protected by recovery logic that replaces poisoned locks with empty state, keeping critical batches resolvable rather than crashing the process.
- Results and schedules persist in SQLite so the probe is restart-safe.

### Recommended async patterns
Apply these rules when writing new handlers and workers:

| Rule | Guidance |
|---|---|
| No blocking I/O in handlers | Never call synchronous filesystem APIs, blocking network libraries, or heavy CPU computation inside axum request handlers; wrap long work in `tokio::task::spawn_blocking` when unavoidable. |
| Prefer async I/O | Use Tokio-native HTTP clients, file systems, and timers in request paths. |
| Use timeouts | Bound external HTTP calls, DB transactions, and background loops; unbounded waits become hanging requests or stalled probe cycles. |
| Drain on shutdown | Always close channels and join tasks with a timeout during graceful shutdown. |
| Backpressure where possible | Bounded channels and semaphores protect producers from out-of-control input; the server already uses a bounded refresh channel. |
| Avoid unwrap() in production | Return `crate::Result<_>` and propagate errors with `?`. Reserve `unwrap()` for test helpers and values constructed entirely within the binary, never for runtime inputs or external responses. |
| Compose lightweight futures | Pass references or clones of shared state into handlers instead of recreating pools or resolvers per request. |

```mermaid
flowchart TD
    Start(["Request or worker"]) --> HasTimeout{"Timeout or abort available?"}
    HasTimeout -->|"No"| AddTimeout["Add timeout/budget"]
    HasTimeout -->|"Yes"| AwaitAsync["Await async I/O"]
    AddTimeout --> AwaitAsync
    AwaitAsync --> Success{"Success?"}
    Success -->|"Yes"| MapResult["Map inner error to crate::Result"]
    Success -->|"No"| HandleError["Return or log Error"]
    MapResult --> Finish(["Complete"])
    HandleError --> Finish
```

[No sources needed since this diagram shows conceptual async guidance, not a specific code flow]

**Section sources**
- [crates/fumox-server/src/main.rs:61-155](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L61-L155)
- [crates/fumox-server/src/main.rs:156-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L156-L190)
- [crates/fumox-probe/src/main.rs:120-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L120-L210)
- [Cargo.toml:12-23](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L12-L23)

## Third-party Dependency Auditing
Security scanning is performed by `cargo-audit` against the committed `Cargo.lock`. The project’s `.cargo/audit.toml` documents the current policy:

- No active ignores.
- Warning-class advisories are denied, meaning a warning fails CI by default.
- The historical RSA/Marvin advisory ignore was removed once sqlx changed features so that dependency no longer enters `Cargo.lock`.
- New ignores require clear justification and should not cover crates that are actually built.

CI installs `cargo-audit 0.22.2` pinned in the workflow and runs `cargo audit`.

```mermaid
flowchart TD
    Lock["Cargo.lock"]
    AuditCfg[".cargo/audit.toml"]
    Runner["cargo-audit"]
    DenyPolicy["Warnings fail audit"]
    Result{"Vulnerabilities found?"}

    Lock --> Runner
    AuditCfg --> Runner
    Runner --> DenyPolicy
    DenyPolicy --> Result
    Result -->|"No"| Pass["Pass"]
    Result -->|"Yes"| Fail["Fail"]
```

**Diagram sources**
- [.cargo/audit.toml:1-23](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml#L1-L23)
- [.github/workflows/ci.yml:97-119](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L97-L119)

**Section sources**
- [.cargo/audit.toml:1-23](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml#L1-L23)
- [.github/workflows/ci.yml:97-119](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L97-L119)

## Troubleshooting Guide

### `cargo fmt --check` fails
Run `cargo fmt` locally first. If it changes many lines, confirm you are on the same Rust edition and formatter setup as the workspace, which declares `edition = "2024"` and `rust-version = "1.98"`.

### Clippy rejects warnings
Treat clippy warnings as errors in development by passing `-D warnings`, exactly as CI does. Fix the diagnostic rather than adding `#[allow(...)]` without documenting the reason.

### `cargo test` or `cargo clippy` fail only on CI
- Ensure `Cargo.lock` is committed and kept in sync; CI pins the workspace lockfile.
- Check whether optional features enable additional dependencies that may introduce different clippy warnings or compilation bounds.

### `cargo audit` reports a warning
Review `.cargo/audit.toml` comments: only ignore advisories for dependencies that are genuinely never compiled and not part of the actual build. Justify why ignoring a warning is safer than upgrading or removing the dependency.

### Logging shows nothing or unexpected levels
Remember that `RUST_LOG` completely overrides the fallback filter. If your directive contains a typo, the logger falls back to the configured level and prints an error to stderr. Confirm your target name matches the expected Rust path, for example `fumox_core::config`.

### Slow or locking SQLite operations
Review repository methods for unnecessary per-row transactions and ensure bindings, not interpolated strings, are used. Large reconciliations already batch writes to 250 rows; changing this chunk size should account for SQLite’s variable limit and compound-select ceiling.

**Section sources**
- [rustfmt.toml:1-2](https://github.com/viktor45/fumox/blob/main/rustfmt.toml#L1-L2)
- [Cargo.toml:4-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L4-L10)
- [.github/workflows/ci.yml:38-119](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L38-L119)
- [crates/fumox-core/src/logging.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L1-L35)
- [crates/fumox-core/src/repo/proxies.rs:240-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L240-L300)

## Conclusion
Fumox’s code-quality approach centers on a single formatter configuration, strict workspace-wide clippy rules, tests, MSRV validation, and security auditing. New code should:

- Follow the existing naming conventions for structs, enums, and repository functions.
- Place domain shapes in models and persistence mapping in repository modules.
- Express state and status as closed enum variants rather than ad-hoc strings.
- Propagate errors through `crate::Result` instead of panicking in production paths.
- Keep handler and probe code non-blocking, timed, and gracefully shut downable.
- Write readable, documented repository methods and avoid interpolating user data into SQL.
- Treat CI as the final arbiter: format, lint, test, check MSRV, and audit before proposing changes.