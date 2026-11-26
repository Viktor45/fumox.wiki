# Single Binary Runtime

<cite>
**Referenced Files in This Document**   
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-core/src/bootstrap.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs)
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/src/logging.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-server/src/scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
</cite>

## Table of Contents

1. [Introduction](#introduction)
2. [Build Requirements](#build-requirements)
3. [Project Layout for a Static Linux Binary](#project-layout-for-a-static-linux-binary)
4. [Invocation and Configuration Precedence](#invocation-and-configuration-precedence)
5. [Startup Sequence](#startup-sequence)
6. [Database, WAL, and Crash Recovery](#database-wal-and-crash-recovery)
7. [Background Scheduler](#background-scheduler)
8. [Logging](#logging)
9. [Production Hardening](#production-hardening)
10. [Operational Procedures](#operational-procedures)
11. [Troubleshooting](#troubleshooting)
12. [Conclusion](#conclusion)

## Introduction

Fumox is a Rust workspace that produces two standalone binaries:

| Component | Role |
|---|---|
| `fumox-server` | Subscription server plus admin panel; fetches sources, runs the processing pipeline, and serves HTTP endpoints on port 8080 by default. |
| `fumox-probe` | Background health-check daemon; updates proxy lifecycle state in the same SQLite database. |

The intended deployment outside containers is two running processes sharing one read-only application tree and one writable data partition. The server owns subscription content; the probe owns proxy health status. Neither binary manages its companion process or meow-rs, which is an external component invoked by the probe.

```mermaid
flowchart LR
    APP["Read-only app tree<br/>executable + config/app.toml + mmdb"] --> SRV["fumox-server"]
    APP --> PROBE["fumox-probe"]
    DATA["Writable data partition<br/>data/*.db, *.db-wal, *.db-shm<br/>mmdb/GeoLite2-*.mmdb"] <---> SRV
    DATA <---> PROBE
    EXT["External system services<br/>sources · DNS · TLS peers<br/>meow-rs (optional)"] -.-> SRV
    EXT -.-> PROBE
```

**Diagram sources**  
- [crates/fumox-server/src/main.rs:24-76](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L24-L76)
- [crates/fumox-probe/src/main.rs:1-44](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L44)
- [crates/fumox-core/src/db.rs:24-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L24-L43)

**Section sources**  
- [README.md:1-42](https://github.com/viktor45/fumox/blob/main/README.md#L1-L42)
- [USERGUIDE.md:118-197](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L118-L197)

## Build Requirements

### Toolchain

The workspace declares:

| Setting | Value | Why it matters |
|---|---|---|
| Edition | `2024` | A Rust toolchain capable of building this edition is required. |
| `rust-version` | `1.98` | Declared floor of the supported compiler version. |
| Resolver | `2` | Cargo workspace resolver used by the multi-crate project. |
| Profile release | LTO thin + strip enabled | Optimized size for a production static artifact. |

Use a stable Rust toolchain at or above version `1.98`. Run the workspace build from the repository root so Cargo finds the workspace manifest:

```bash
cargo build --release -p fumox-server
cargo build --release -p fumox-probe
```

Both binaries are single executables. Do not look for shared `.so` files inside a target directory. The goal of a static Linux runtime is to carry every dependency into the binary itself.

### Cross-compilation on Linux

A cross-toolchain such as `x86_64-unknown-linux-musl-gcc`, a musl SDK, or a cross-compile Docker image may be necessary because the development host is unlikely to provide a Linux musl linker. Ensure the target triple matches the deployment architecture:

- `x86_64-unknown-linux-musl` for amd64 Linux.
- `aarch64-unknown-linux-musl` for arm64 Linux.

Validate after building:

```bash
file target/release/fumox-server
file target/release/fumox-probe
```

A truly static build should be reported as ELF with no interpreter and no dynamic libraries. If `ldd target/release/fumox-server` reports a missing dynamic loader or glibc-backed dependencies, link against musl rather than glibc or adjust the Cargo target.

### Build-time library choice

sqlx links `libsqlite3-sys`, which by default compiles the bundled SQLite amalgamation when cargo's sqlite feature is active. The commented explanation in the top-level manifest states that the dependency builds the vendored library, not the system SQLite, even though `pkg-config` is enabled. Therefore, successful compilation depends on the Rust toolchain having a C/C++ toolchain available, not on `libsqlite3-dev` being installed on the build machine.

If you see a native SQLite header or library error during compilation, add or update the musl target toolchain before retrying. A working system package manager install varies by distribution; verify with your package manager whether a musl-targeted compiler suite is present rather than assuming `apt-get install libsqlite3-dev` alone solves the problem.

For reference, the key dependency declarations live in the workspace manifest.

**Section sources**  
- [Cargo.toml:1-17](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L17)
- [Cargo.toml:61-91](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L61-L91)
- [Cargo.toml:131-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L131-L141)
- [README.md:20-42](https://github.com/viktor45/fumox/blob/main/README.md#L20-L42)

## Project Layout for a Static Linux Binary

After a successful `cargo build --release`, copy only the needed artifacts to the deployment host:

| Location | Purpose | Writable? | Back up? |
|---|---|---|---|
| `/opt/fumox/bin/fumox-server` | Server executable | No | Not directly; rebuild and replace atomically |
| `/opt/fumox/bin/fumox-probe` | Probe executable | No | Not directly; rebuild and replace atomically |
| `/etc/fumox/config/app.toml` | TOML configuration | No | Yes: changes to service behavior |
| `/var/lib/fumox/data/fumox.db` | SQLite primary database | Yes | Yes: every `.db` file plus sidecars |
| `/var/lib/fumox/data/fumox.db-wal` | Write-ahead log file | Yes | Must be backed up together with the `.db` file |
| `/var/lib/fumox/data/fumox.db-shm` | Shared memory file | Yes | Must be backed up together with the `.db` file |
| `/var/lib/fumox/mmdb/GeoLite2-City.mmdb` | Country/city enrichment | Read-mostly | Yes if provided manually; auto-downloaded otherwise |
| `/var/lib/fumox/mmdb/GeoLite2-ASN.mmdb` | ASN enrichment | Read-mostly | Yes if provided manually |

The schema and migrations live inside the compiled binary, so migration SQL files do not need to be deployed alongside the executable. Only user-owned configuration and SQLite data files need long-term persistence.

The GeoIP databases are handled automatically by the server at startup: it downloads missing or outdated MaxMind GeoLite2 files into `[geo].db_dir`. When left at the default, that path resolves relative to the process working directory as `config/`; in production override it to the immutable part of the app tree (for example `/etc/fumox/mmdb`) and keep it mounted read-only. If the directory does not exist, the server expects a separate writeable location such as `/var/lib/fumox/mmdb`.

The database directory must exist before startup or be created at startup by a service manager that writes only into the designated path. Fumox’s SQLite code creates parent directories as needed and tightens permissions: newly created Unix directories receive mode `0o700`, and existing ones whose mode is too permissive generate a warning. On Unix the database file itself is opened with `O_NOFOLLOW` to avoid symlink redirection, and the file is given mode `0o600` before SQLite opens it.

```mermaid
graph TB
    BIN["Executable(s)<br/>/opt/fumox/bin"]
    CFG["Configuration<br/>/etc/fumox/config/app.toml"]
    DATA["Writable data partition<br/>/var/lib/fumox"]
    DBFILE["SQLite primary<br/>data/*.db"]
    WAL["WAL sidecar<br/>data/*.db-wal"]
    SHM["Shared-memory sidecar<br/>data/*.db-shm"]
    MMDB["MaxMind databases<br/>mmdb/GeoLite2-*.mmdb"]

    BIN --> CFG
    DATA --> DBFILE
    DATA --> WAL
    DATA --> SHM
    DATA --> MMDB
```

**Diagram sources**  
- [crates/fumox-core/src/config.rs:23-41](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L23-L41)
- [crates/fumox-core/src/db.rs:45-82](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L45-L82)

Ownership recommendations:

| Path group | Owner | Mode |
|---|---|---|
| Executables and shipped assets | `root` | `755` / `644` |
| Configuration | `root` | `644`; sensitive values via process environment where possible |
| Data directory | Dedicated non-root service account | `700` |
| SQLite primary files | Service account | `600` |
| GeoLite2 `.mmdb` files | Root-owned or service-readable | `644` or `640` |

This separation keeps secrets out of unprivileged backups and limits damage if the web-facing listener is compromised.

**Section sources**  
- [crates/fumox-core/src/config.rs:23-41](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L23-L41)
- [crates/fumox-core/src/db.rs:63-114](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L63-L114)
- [README.md:43-65](https://github.com/viktor45/fumox/blob/main/README.md#L43-L65)

## Invocation and Configuration Precedence

### Command line

Both binaries are self-describing. Use these flags to inspect what is actually loaded:

| Flag | `fumox-server` | Meaning |
|---|---:|---|
| `--config <path>` | Yes | Override TOML location. An explicit value must point at an existing file. |
| `--print-config` | Yes | Print the merged configuration as TOML and exit without starting the service. Credentials are redacted. |
| `--health-check` | Yes | Connect to `/healthz` using the configured bind address and exit `0` only when the response is `200`. Used by the container health probe. |
| `--help` | Yes | Shows accepted arguments. |

The server’s default TOML path is `config/app.toml`, resolved against the current working directory of the process unless overridden.

### Environment variables

Environment variable overrides use a strict prefix and double-underscore section separator:

```text
FUMOX_<SECTION>__<KEY>=<value>
```

Examples:

```text
FUMOX_SERVER__BIND=0.0.0.0:8080
FUMOX_ADMIN__TOKEN=<secret>
FUMOX_DATABASE__PATH=/var/lib/fumox/data/fumox.db
FUMOX_GEO__DB_DIR=/var/lib/fumox/mmdb
```

All `FUMOX_*` names are validated. Any name that does not map to a known configuration key aborts startup with a message that lists unknown names and suggests similar keys. Values that parse into multiple leaves, such as list-valued fields, are passed through as JSON strings rather than comma-separated tokens.

Configuration precedence is one-directional:

1. Built-in defaults.
2. TOML file found by the resolver.
3. `FUMOX_*` environment variables.

An environment variable always wins over the TOML file. The `--config` flag takes precedence over the `FUMOX_CONFIG` environment variable for finding the file.

| Name | Scope |
|---|---|
| `--config` | Resolves TOML file location. |
| `FUMOX_CONFIG` | Environment alias for TOML file path. |
| `FUMOX_...` | Configuration field override. |
| `RUST_LOG` | Tracing filter, overriding the file’s log level. |

The server also prints startup information showing which config file was loaded (or that built-in defaults were used), and how many `FUMOX_*` variables were layered onto the file.

```mermaid
flowchart TD
    Defaults["Built-in defaults"] --> Toml["TOML file"]
    Env["FUMOX_* environment variables"] --> Config["Resolved AppConfig"]
    Toml --> Config
    Flags["--config flag"] --> File["Resolve TOML path"]
    FConfig["FUMOX_CONFIG"] --> File
    Print["--print-config"] --> Dump["Print effective TOML and exit"]
```

**Diagram sources**  
- [crates/fumox-core/src/config.rs:580-669](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L580-L669)
- [crates/fumox-core/src/config.rs:689-726](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L689-L726)
- [crates/fumox-core/src/bootstrap.rs:27-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L27-L66)

**Section sources**  
- [crates/fumox-server/src/main.rs:47-75](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L47-L75)
- [crates/fumox-core/src/config.rs:23-41](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L23-L41)
- [crates/fumox-core/src/config.rs:689-762](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L689-L762)
- [crates/fumox-core/src/config.rs:580-669](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L580-L669)
- [crates/fumox-core/src/bootstrap.rs:27-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L27-L66)

## Startup Sequence

`fumox-server` follows a deliberate order designed so diagnostics are available before any resource-intensive work begins.

```mermaid
sequenceDiagram
    participant OS as "Service manager"
    participant Main as "Server main()"
    participant Bootstrap as "Bootstrap/loader"
    participant Logging as "Tracing subscriber"
    participant Database as "SQLite pool"
    participant Migrations as "Schema migrator"
    participant Scheduler as "Background scheduler"
    participant Listeners as "HTTP listeners"

    OS->>Main: Start process
    Main->>Bootstrap: Parse CLI and load config
    Bootstrap-->>Main: Effective AppConfig
    Main->>Logging: Initialize tracing
    Logging-->>Main: Structured logs ready
    Main->>Database: connect_pool()
    Database->>Database: Create/precreate path, O_NOFOLLOW, 0600
    Main->>Migrations: migrate_with(checksum repair policy)
    Migrations-->>Main: Schema verified or repaired
    Main->>Scheduler: Spawn background source refresh loop
    Main->>Listeners: Bind public/admin sockets
    Listeners-->>OS: Process is serving
```

**Diagram sources**  
- [crates/fumox-server/src/main.rs:76-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L76-L146)
- [crates/fumox-core/src/bootstrap.rs:27-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L27-L66)
- [crates/fumox-core/src/db.rs:63-114](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L63-L114)

Key behaviors:

1. **TLS provider installation.** Before any HTTP client is created, the bootstrap routine installs `ring` as the reqwest crypto provider. This avoids a runtime panic later in probes or geo download.
2. **Configuration load.** The file or defaults are merged with environment variables. With `--print-config`, the process prints effective settings and exits; normal invocation continues.
3. **Logging init.** Tracing is initialized at the configured level, with `RUST_LOG` permitted to take explicit precedence. Unknown targets are kept silent except for `sqlx::query`, which defaults to `warn`.
4. **Database connection.** The pool is opened only after logging is ready, but before migrations complete.
5. **Automatic migrations.** sqlx applies all bundled migrations. If a stored migration checksum disagrees with the on-disk file, the server stops unless `[database].allow_checksum_repair` is explicitly enabled.
6. **Scheduler spawn.** The background source-refresh loop starts before listener binding, so it can begin work while initialization continues around it.
7. **Geo availability gate.** GeoLite2 download starts in the background, bounded by `[geo].startup_download_budget_secs`. Profiles filtering by country require the City database; absence at startup failure is treated seriously.
8. **Listener binding.** Public and admin listeners are started concurrently. A failed bind drains connections and shuts down gracefully.

The health-check flag does not start tracing, open the full database, or run migrations solely to answer the check: it validates networking readiness after the minimal required setup.

**Section sources**  
- [crates/fumox-server/src/main.rs:76-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L76-L146)
- [crates/fumox-server/src/main.rs:201-227](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L201-L227)
- [crates/fumox-server/src/main.rs:574-641](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L574-L641)
- [crates/fumox-core/src/bootstrap.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L1-L24)
- [crates/fumox-core/src/bootstrap.rs:27-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L27-L66)

## Database, WAL, and Crash Recovery

The database is SQLite in WAL (write-ahead log) mode. This is essential when both `fumox-server` and `fumox-probe` touch the same files concurrently.

### WAL side effects

When SQLite opens the database, it may create sidecar files next to the primary database file:

| File | Content | Backup with `.db`? |
|---|---|---|
| `fumox.db` | Primary data page store. | Yes |
| `fumox.db-wal` | Uncommitted or checkpointed writes awaiting commit. | Yes |
| `fumox.db-shm` | Shared-memory state used by clients. | Recommended |
| `fumox.db-idx` | Optional index file. | Recommended |

A snapshot taken at a single instant is safest. If you stop both processes before backing up, SQLite checkpoints pending writes and removes the WAL, leaving a consistent `.db`. If you back up while either process is alive, include `-wal` and `-shm` so no in-flight transaction is lost.

### Durability levels

[database.synchronous] controls SQLite’s synchronous mode:

| Mode | Behavior | Risk |
|---|---|---|
| `normal` (default) | Survives process crash under WAL. | Possible loss if power fails between fsync and page cache flush. |
| `full` | fsync on every commit. | Slower writes but survives OS crash or power loss better. |

Choose `full` when data integrity matters more than throughput and the filesystem is fully reliable. Choose `normal` for conventional crash recovery where losing the last committed milliseconds is acceptable.

### Multi-process concurrency

Every connection enables:

- Foreign keys.
- Journal mode `wal`.
- `busy_timeout`, derived from `[database.busy_timeout_ms]`.

If `busy_timeout` is missing, concurrent writers fail immediately instead of waiting for each other, producing `SQLITE_BUSY` errors. For a single-host deployment, set a positive timeout large enough to absorb brief contention between server and probe.

### Migration collision protection

If the probe starts before the server, it retries schema migration up to ten times because the server may be migrating the same file. Transient `SQLITE_BUSY` errors are retried; real checksum or schema failures terminate the probe early.

### Permissions and symlink safety

On Unix:

- Parent directories are created with mode `0o700`.
- Existing directories retain their current mode; overly permissive directories produce a warning.
- The database file is opened with `O_NOFOLLOW`, blocking symlink redirection.
- The file is forced to mode `0o600` before SQLite opens it.
- Sidecar files are tightened to match afterward.

These rules protect the credentials and row data even if another process races for the same filename.

**Section sources**  
- [crates/fumox-core/src/db.rs:24-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L24-L43)
- [crates/fumox-core/src/db.rs:63-114](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L63-L114)
- [crates/fumox-core/src/db.rs:131-155](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L131-L155)
- [crates/fumox-core/src/config.rs:915-941](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L915-L941)

## Background Scheduler

`fumox-server` owns a source-refresh loop independent of incoming requests.

### Scheduling logic

- Every sweep (`30 seconds` in implementation), the scheduler selects enabled sources whose TTL has elapsed since the last successful fetch.
- A source whose most recent attempts failed receives a doubling backoff up to `3600 seconds`.
- Admin-driven immediate refresh uses the same loop but deduplicates concurrent fetches and bypasses normal backoff.
- Retention cleanup (fetch logs and probe results) runs on the cadence controlled by `[probe.retention_interval_secs]`, so a server-only deployment remains bounded.

```mermaid
flowchart TD
    Tick["Sweep timer<br/>every ~30s"] --> Scan["Scan enabled sources"]
    Scan --> Due{"TTL due?"}
    Due -->|No| Wait["Wait for next sweep"]
    Due -->|Yes| History["Read recent fetch journal"]
    History --> Failed{"Consecutive failures?"}
    Failed -->|No| Fetch["Fetch, parse, reconcile, journal"]
    Failed -->|Yes| Backoff{"Backoff elapsed?"}
    Backoff -->|No| Wait
    Backoff -->|Yes| Fetch
    Fetch --> Update["Update proxies and caches"]
    Update --> Cleanup["Retention sweep on schedule"]
    Cleanup --> Wait
```

**Diagram sources**  
- [crates/fumox-server/src/scheduler.rs:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L32)
- [crates/fumox-server/src/scheduler.rs:38-44](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L38-L44)
- [crates/fumox-server/src/scheduler.rs:47-145](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L47-L145)

### Shutdown semantics

During shutdown:

1. The process stops accepting new connections.
2. Active connections are drained for up to `10 seconds`.
3. The scheduler channel is closed.
4. The scheduler task is awaited for up to `5 seconds`.
5. In-flight fetches abandoned by shutdown are logged by source identifier.

An orchestrator should use SIGINT or SIGTERM, wait for termination, and set its own hard deadline shorter than infinity. The default drain is bounded, but very slow operations still produce warnings once the deadline elapses.

**Section sources**  
- [crates/fumox-server/src/main.rs:201-227](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L201-L227)
- [crates/fumox-server/src/main.rs:366-466](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L366-L466)
- [crates/fumox-server/src/main.rs:773-812](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L773-L812)
- [crates/fumox-server/src/scheduler.rs:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L32)

## Logging

### Log format

The process installs a `tracing-subscriber` formatter with targets enabled. Logs are emitted to standard output by default; redirect stdout/stderr as appropriate for your process supervisor.

### Level selection

Effective log level comes from:

1. Explicit `RUST_LOG=` value.
2. Fall-back to the configured `[log.server]` or `[log.probe]` level.
3. Quiet suppression of `sqlx::query` debug events by default.

`RUST_LOG` is accepted verbatim; an invalid value falls back to the configuration level, and the fallback is printed to stderr rather than silently disabling logging.

### Where to send logs

In systemd, configure `StandardOutput` and `StandardError` consistently, or use journald and route logs with systemd’s structured log parser. For external collectors (Promtail, Vector, Fluent Bit), follow the collector’s JSON or key/value log ingestion guidance; Fumox currently emits plain structured text, not application-layer JSON payloads.

### What matters operationally

Expect lines covering:

- Crypto provider installation.
- Configuration loading or built-in defaults.
- Database path, connection count, busy timeout, journal mode, and synchronous mode.
- Listener bindings.
- Geo availability and download budget behavior.
- Scheduler activity.
- Source fetch success or failure.
- Shutdown signals, draining, and completion.

**Section sources**  
- [crates/fumox-core/src/logging.rs:1-29](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L1-L29)
- [crates/fumox-core/src/logging.rs:31-75](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L31-L75)
- [crates/fumox-core/src/db.rs:131-155](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L131-L155)
- [crates/fumox-server/src/main.rs:105-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L105-L116)

## Production Hardening

Systemd unit templates

These units follow the single-binary operating model and assume:

- Executables under `/opt/fumox/bin`.
- Configuration under `/etc/fumox`.
- Data under `/var/lib/fumox`.
- A dedicated non-root user `fumox`.
- Separate read-only and writable mount points.

`/etc/systemd/system/fumox-server.service`:

```ini
[Unit]
Description=Fumox subscription server
After=network.target local-fs.target
ConditionPathExists=/opt/fumox/bin/fumox-server
Documentation=https://github.com/Viktor45/fumox

[Service]
Type=simple
User=fumox
Group=fumox
Restart=on-failure
RestartSec=3
StartLimitBurst=3
StartLimitInterval=60s

CapabilityBoundingSet=
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/fumox
ReadOnlyBindPaths=/opt/fumox/bin,/etc/fumox
ProtectHome=yes
TmpfsSize=0
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
MemoryDenyWriteExecute=true
PrivateTmp=yes

ExecStart=/opt/fumox/bin/fumox-server --config /etc/fumox/config/app.toml
ExecReload=/bin/kill -HUP $MAINPID
TimeoutStopSec=15
KillMode=mixed
KillSignal=SIGTERM

StandardOutput=journal
StandardError=journal

Environment=FUMOX_CONFIG=/etc/fumox/config/app.toml
Environment=RUST_LOG=info

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/fumox-probe.service`:

```ini
[Unit]
Description=Fumox proxy health probe
After=fumox-server.service local-fs.target
Requires=fumox-server.service

[Service]
Type=simple
User=fumox
Group=fumox
Restart=on-failure
RestartSec=3

CapabilityBoundingSet=
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/fumox
ReadOnlyBindPaths=/opt/fumox/bin,/etc/fumox
ProtectHome=yes
TmpfsSize=0
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
MemoryDenyWriteExecute=true
PrivateTmp=yes

ExecStart=/opt/fumox/bin/fumox-probe --config /etc/fumox/config/app.toml
ExecReload=/bin/kill -HUP $MAINPID
TimeoutStopSec=15

StandardOutput=journal
StandardError=journal

Environment=FUMOX_CONFIG=/etc/fumox/config/app.toml
Environment=RUST_LOG=info

[Install]
WantedBy=multi-user.target
```

Notes about hardening:

- `ProtectSystem=strict` makes `/`, `/boot`, `/dev`, `/etc`, `/home`, `/media`, `/opt`, `/root`, `/run`, `/srv`, and `/usr` read-only at the kernel mount level. Use `ReadOnlyBindPaths` for paths that must remain readable by the process.
- `ReadWritePaths` is the least privileged alternative when an absolute data root is known.
- `CapabilityBoundingSet=` and `NoNewPrivileges=true` drop nearly all privileges. Add only `CAP_NET_BIND_SERVICE` when the listener listens below port 1024.
- `Memfd`-style sandbox helpers are optional in newer systemd versions and can tighten access further.
- The units do not grant filesystem write capability. A properly isolated systemd scope is generally preferred to traditional chroot.

Chroot alternative

If an older or non-systemd environment requires chroot:

1. Populate the chroot with the exact executable path, `/lib`, `/lib64`, and `/usr/libexec` entries resolved by `ldd`.
2. Mount only `/proc` read-only or omit it entirely if unused.
3. Copy `/etc/resolv.conf`, `/etc/nsswitch.conf`, time zone data, and locale archives explicitly.
4. `chown` the data directory to `fumox`.
5. `chmod 0700` the data directory.
6. `exec su -s /bin/sh fumox -c "/opt/fumox/bin/fumox-server ..."` so signal delivery reaches the child.

Read-only root strategy

Keep the application tree immutable:

```text
/opt/fumox/bin   # replaced atomically during update
/opt/fumox/lib   # optional extra binaries, e.g. mimalloc preload
/etc/fumox       # config and mmdb
/var/lib/fumox   # persistent data
```

Use `systemd-tmpfiles` or an init script to create the writable directories at first boot, then remount read-only. Never give write access to the executable path from the service account.

Filesystem options

For `/var/lib/fumox`:

- Prefer `noatime`.
- Use the filesystem’s default durability guarantees.
- Avoid compress-on-write or encryption strategies that increase write amplification unless benchmarks justify them; SQLite WAL performance is highly IO-bound.

Timezone and locale requirements

Global time is UTC everywhere in the database, exports, and logs. Administrative UI dates displayed by the browser use the client timezone, while server-side timestamps remain UTC. However, if the platform’s libc timezone or locale cannot be determined, date rendering and scheduling assumptions may become inconsistent. Install the usual time zone archive and locale packs before deploying outside containers.

**Section sources**  
- [USERGUIDE.md:750-757](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L750-L757)
- [crates/fumox-server/src/main.rs:773-812](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L773-L812)
- [crates/fumox-probe/src/main.rs:3330-3358](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L3330-L3358)

## Operational Procedures

### Initial deployment

1. Verify the binary is static and architecture-matched.
2. Create users and groups.
3. Create `/etc/fumox/config` and `/var/lib/fumox/{data,mmdb}`.
4. Place `app.toml` with only required settings.
5. Download or place GeoLite2 `.mmdb` files under `[geo].db_dir`.
6. Start with journaling enabled and watch `sudo journalctl -u fumox-server -f`.
7. Confirm `/healthz` returns `200`.
8. Verify the subscription endpoint renders expected profiles.
9. Harden filesystem mounts and service capabilities.

### Updating the binary

Do not overwrite the running executable in place.

Preferred sequence:

1. Build and publish a new artifact hash.
2. Atomically replace `/opt/fumox/bin/fumox-server` with a temporary file followed by `mv` or overlay filesystem swap.
3. Reload:
   - `systemctl reload fumox-server` sends SIGHUP if the unit defines `ExecReload`.
   - Or restart it if reload semantics differ in your environment.
4. Wait for graceful shutdown and new listener binding.
5. Re-validate the health endpoint.
6. Remove old binaries after confirming the deployment is healthy.

Note on reload behavior: the documented shutdown handling installs handlers for SIGINT and SIGTERM and drains connections; there is no explicit SIGHUP handler shown in the analyzed entry point. Treat reload as a graceful restart in systemd unless your operator wrapper handles SIGHUP explicitly. Always prefer `systemctl restart` over manual `kill` so the service manager records state.

### Backup procedure

At minimum, back up everything in `/var/lib/fumox/data`:

```bash
BACKUP="/mnt/backup/fumox-$(date +%Y-%m-%dT%H:%M:%SZ)"
mkdir -p "$BACKUP"

# Best-effort stop to minimize WAL activity
systemctl try-reload-or-stop fumox-probe
systemctl try-reload-or-stop fumox-server

tar caf "$BACKUP.tar.zst" \
    --exclude='*.git' \
    /etc/fumox \
    /var/lib/fumox/data \
    /var/lib/fumox/mmdb

# Restart in reverse order
systemctl start fumox-server
systemctl start fumox-probe
```

The `.db`, `.db-wal`, and `.db-shm` files must be treated as a single transaction. A backup containing only the primary file while the WAL exists can lose recent writes.

To restore:

1. Stop both processes.
2. Replace the old data directory with a verified backup.
3. Start `fumox-server` first, then `fumox-probe`, so migrations run while the probe can safely retry schema creation.
4. Validate `/healthz` and a fresh probe cycle.

### Monitoring

Recommended checks:

| Check | Frequency | Failure condition |
|---|---|---|
| HTTP `/healthz` | 10–30s | Non-200 or timeout. |
| Admin authentication | Per-request audit | Brute-force threshold, malformed session, placeholder token warning. |
| Source fetch success rate | Per-fetch | Recent consecutive failures. |
| Geo database freshness | Once per day or on start | Missing City database when profiles require country filtering. |
| Disk space on data partition | 1–5 minutes | Approaching capacity. |
| Process uptime and restart count | 1 minute | Unexpected restart loop. |
| Scheduled retention progress | Per retention sweep | Retention failing repeatedly. |

Structured monitoring can rely on systemd journal filters:

```bash
journalctl -u fumox-server --since=-1h -t fumox_server
```

Or route journal entries through a log shipper that preserves fields such as `config`, `bind`, `path`, `env_overrides`, `error`, and `shutdown`.

### Timezone, locale, and scheduling assumptions

Scheduling, timeouts, TTL checks, and retention are based on monotonic and wall-clock timing derived from system time and UTC epoch values. They are not affected by a user’s browser timezone. Still, install correct time zone data on the host if the system relies on libc time conversions for logging formatting or scheduled jobs. Misconfigured timezone data should not be confused with incorrect UTC values, since UTC is preserved globally.

**Section sources**  
- [USERGUIDE.md:1727-1740](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1727-L1740)
- [crates/fumox-server/src/main.rs:366-466](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L366-L466)
- [crates/fumox-server/src/main.rs:773-812](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L773-L812)

## Troubleshooting

### Problem: Missing SQLite dependencies at runtime

**Symptoms:** binary refuses to start or the build fails when expecting a native SQLite dependency.

**Cause:** the binary was linked dynamically or against the wrong C standard library.

**Resolution:**

1. Verify static linkage with `file` and `ldd`.
2. Rebuild targeting the Linux musl toolchain.
3. Ensure the Rust toolchain can invoke a C linker.
4. Redeploy the rebuilt artifact instead of relying on system `libsqlite3`.

**Section sources**  
- [README.md:198-206](https://github.com/viktor45/fumox/blob/main/README.md#L198-L206)
- [Cargo.toml:61-91](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L61-L91)

### Problem: Insufficient permissions on the data directory

**Symptoms:** startup fails or reports a permission-related database preparation error; SQLite cannot create `.db-wal` or `.db-shm`.

**Cause:** the service user lacks write access to the configured database path.

**Resolution:**

```bash
chown -R fumox:fumox /var/lib/fumox/data
chmod 0700 /var/lib/fumox/data
chmod 0600 /var/lib/fumox/data/fumox.db
```

Existing directories are not automatically hardened by Fumox, but a too-permissive directory logs a warning. Fix ownership and modes owned by the filesystem or service manager.

**Section sources**  
- [crates/fumox-core/src/db.rs:82-114](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L82-L114)
- [crates/fumox-core/src/db.rs:157-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L157-L210)

### Problem: “Config file not found” or wrong config path

**Symptoms:** startup refuses with a missing config file, or the service seems to ignore `config/app.toml`.

**Cause:** the process was started with a different working directory than expected. The default config path is relative to CWD.

**Resolution:**

- Set `FUMOX_CONFIG=/etc/fumox/config/app.toml` in the service unit.
- Or pass `--config /etc/fumox/config/app.toml` to the executable.
- Avoid relying on `config/app.toml` relative to a process working directory unless the caller explicitly sets `WorkingDirectory`.

**Section sources**  
- [crates/fumox-core/src/config.rs:31-41](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L31-L41)
- [crates/fumox-core/src/config.rs:119-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L119-L167)
- [crates/fumox-core/src/bootstrap.rs:38-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L38-L66)

### Problem: Environment variable does not take effect

**Symptoms:** a setting remains at TOML value despite an exported environment variable.

**Cause:** one of three common issues:

1. Wrong environment variable name; double-underscore separator must separate section and key.
2. Variable names a key not exposed by the built-in default, so it is rejected.
3. The variable legitimately overrides the TOML value, making it impossible to edit through the admin panel’s file editor.

**Resolution:**

```bash
./target/release/fumox-server --print-config
```

Compare the printed TOML with the environment and file. Correct typos using `FUMOX_SECTION__KEY`. Remove variables from the process environment when testing TOML-only edits.

**Section sources**  
- [crates/fumox-core/src/config.rs:689-762](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L689-L762)
- [crates/fumox-core/src/config.rs:580-669](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L580-L669)

### Problem: Database locks or `SQLITE_BUSY`

**Symptoms:** probe or server logs report lock contention, especially at startup when both processes initialize concurrently.

**Cause:** missing or insufficient `busy_timeout_ms`, or a process reading/writing SQLite sidecars without acknowledging WAL semantics.

**Resolution:**

- Set `[database].busy_timeout_ms` to a value adequate for your workload.
- Stop both processes before copying data files.
- Never merge `.db` files from different snapshots.
- Allow retries on transient lock contention until WAL is settled.

**Section sources**  
- [crates/fumox-core/src/db.rs:24-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L24-L43)
- [crates/fumox-core/src/db.rs:108-114](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L108-L114)
- [crates/fumox-core/src/config.rs:921-941](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L921-L941)

### Problem: Geo enrichment disabled or empty country filters

**Symptoms:** server warns that GeoIP is unavailable; profiles filtered by country render nothing.

**Cause:** missing GeoLite2 database under `[geo].db_dir`, a failed automated download, or the server being started before the background download completes within its budget.

**Resolution:**

1. Check `[geo].auto_download` and `[geo].db_dir`.
2. Confirm `GeoLite2-City.mmdb` exists and is valid.
3. Ensure the process has read access to the mmdb directory.
4. Watch startup logs for download budget warnings.
5. Consider mounting predownloaded files from a read-only path and disabling automatic downloads.

**Section sources**  
- [README.md:43-65](https://github.com/viktor45/fumox/blob/main/README.md#L43-L65)
- [crates/fumox-server/src/main.rs:574-641](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L574-L641)
- [USERGUIDE.md:1622-1628](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1622-L1628)

### Problem: Health endpoint unreachable behind systemd or systemd socket activation

**Symptoms:** `/healthz` fails even though the process appears started.

**Cause:** the process started successfully but had not yet bound its public listener, or systemd waited before declaring success.

**Resolution:**

- Use `--health-check` for container-like liveness behavior.
- For systemd, combine `Type=simple` with `ExecStartPost` or a watchdog checking `/healthz` through `sd_notify`.
- Ensure port exposure is not blocked by firewall, SELinux, or AppArmor before debugging service-level problems.

**Section sources**  
- [crates/fumox-server/src/main.rs:47-67](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L47-L67)
- [crates/fumox-server/src/main.rs:201-227](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L201-L227)

### Problem: Timezone or scheduling anomalies

**Symptoms:** scheduled actions occur at odd times, retention miscounts, or logging looks unexpected.

**Cause:** missing host timezone data, incorrect host clock, or confusion between browser-rendered timezone and UTC backend timestamps.

**Resolution:**

1. Confirm the system clock is correct.
2. Install timezone and locale packages expected by the host libc.
3. Treat UTC timestamps as authoritative in logs and database exports.
4. Adjust frontend display expectations rather than changing backend UTC behavior.

**Section sources**  
- [USERGUIDE.md:750-757](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L750-L757)
- [USERGUIDE.md:1739-1740](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1739-L1740)

## Conclusion

Running Fumox outside containers means treating the compiled workspace as two cooperating services over a shared filesystem contract:

- One read-only application path provides executables, configuration, and immutable assets.
- One writable data path holds SQLite files, including WAL and shared-memory sidecars.
- The server owns source content and subscriptions; the probe owns proxy health.
- SQLite WAL, explicit `busy_timeout`, and coordinated process shutdown preserve consistency across restarts.
- Systemd hardening, read-only roots, restricted capabilities, and atomic binary replacement form the foundation of safe production operations.
- Observability comes from tracing-based console logs and the service manager’s log aggregator.

Following the layout, precedence rules, backup procedures, and troubleshooting sections above reduces common operational risks such as broken deployments caused by symlinked data paths, accidental TOML edits shadowed by environment variables, partial SQLite backups, or foreign shared-library dependencies introduced by a dynamic build.

**Section sources**  
- [Cargo.toml:1-17](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L17)
- [crates/fumox-core/src/config.rs:23-41](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L23-L41)
- [crates/fumox-core/src/db.rs:24-114](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L24-L114)
- [crates/fumox-server/src/main.rs:76-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L76-L146)
- [USERGUIDE.md:118-197](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L118-L197)