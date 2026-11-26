# Testing Strategy

<cite>
**Referenced Files in This Document **
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [Cargo.lock](https://github.com/viktor45/fumox/blob/main/Cargo.lock)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [crates/fumox-core/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [crates/fumox-server/Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [crates/fumox-core/tests/migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)
- [crates/fumox-core/tests/probe_write_guard.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs)
- [crates/fumox-core/tests/fixtures/singbox-config.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-config.json)
- [crates/fumox-core/tests/fixtures/singbox-share.json](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-share.json)
- [crates/fumox-probe/src/main_tests.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main_tests.rs)
- [crates/fumox-server/src/test_support.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/test_support.rs)
- [scripts/container-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh)
- [scripts/smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
- [scripts/smoke-down.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh)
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
10. [Appendices](#appendices)

## Introduction
Fumox uses a layered testing strategy that matches the operational shape of the system: unit tests inside crates verify parsing, database access rules, and configuration behavior; integration tests exercise SQLx migrations and the probe’s write guard against real SQLite databases; and end-to-end smoke scripts validate the Docker Compose deployment by running containerized instances and asserting endpoints, ports, file mounts, and startup failures.

The repository also provides shell-based verification scripts under `scripts/`, including a dedicated suite under `scripts/tests/` for non-container checks such as port publishing, image release logic, and generated changelog content. These scripts are separate from Rust tests and should be executed explicitly through their shells or CI pipelines rather than with `cargo test`.

This document explains how to run the tests, where the evidence lives, and which patterns keep asynchronous handlers, migration repair, and IO-bound work deterministic across platforms.

**Section sources**
- [README.md:14-39](https://github.com/viktor45/fumox/blob/main/README.md#L14-L39)

## Project Structure
Testing is organized by layer rather than by feature boundary:

| Layer | Location | Purpose | Typical runtime |
|---|---|---|---|
| Fast unit tests | Source files under `crates/*/src/*_tests.rs`, or modules tagged with test code inside source trees | Single-function or module behavior without external services | In-process Tokio |
| Crate integration tests | `crates/*/tests/*.rs` | Multi-file crate behavior, migrations, SQLite authorizer rules | In-process Tokio with SQLite on disk |
| Probe daemon tests | `crates/fumox-probe/src/main_tests.rs` | Behavior driven by the probe’s async lifecycle | In-process Tokio |
| Server test support | `crates/fumox-server/src/test_support.rs` | Local HTTP mock upstreams, tracing capture helpers | In-process Tokio |
| End-to-end smoke scripts | `scripts/*.sh`, `scripts/tests/*.sh` | Containerized server/probe/meow validation via Docker/Podman | Host OS + container engine |

```mermaid
flowchart TD
    Cargo["Cargo workspace"] --> CoreTests["Crate tests<br/>migrations, probes, parsers"]
    Cargo --> ProbeTests["Probe unit tests"]
    Cargo --> ServerSupport["Server test support"]
    Cargo --> SmokeShells["Smoke scripts"]
    CoreTests --> SQLite["Real SQLite pool"]
    ServerSupport --> MockUpstream["Local TCP/HTTP mock"]
    SmokeShells --> Docker["Docker or Podman"]
    SmokeShells --> Compose["Compose stack"]
```

**Diagram sources**
- [Cargo.toml:1-6](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L6)
- [crates/fumox-core/Cargo.toml:15-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L15-L31)
- [crates/fumox-server/Cargo.toml:30-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L30-L45)
- [crates/fumox-server/src/test_support.rs:39-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/test_support.rs#L39-L53)
- [scripts/container-smoke.sh:11-22](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L11-L22)

**Section sources**
- [Cargo.toml:1-6](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L6)
- [crates/fumox-core/Cargo.toml:15-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L15-L31)
- [crates/fumox-server/Cargo.toml:30-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L30-L45)

## Core Components
The testing surface is split across four major pieces:

1. **Crate-level tests**: The `migration_repair` and `probe_write_guard` tests are independent integration targets that compile after the optional `repair_migration_checksums` binary has been built. They use `db::connect_pool` for server-side ownership and `db::connect_probe_pool` to validate the SQLite authorizer.
2. **Parser/format round-trip tests**: Singbox fixtures live under `crates/fumox-core/tests/fixtures/`. The fixture files represent share and config formats used by parser/formatter suites.
3. **Async handler and background task tests**: Fumox uses Tokio throughout. Tests use `#[tokio::test]` and Tokio utilities to drive futures deterministically.
4. **Smoke scripts**: A shell-based layer that verifies Docker/Podman images, bind mounts, health endpoints, log output, and graceful failure when a data mount is read-only.

Key runner guidance:

- Run all project-wide tests with `cargo test` from the workspace root.
- Run a single test target with `cargo test -p <package> --test <target>`.
- Run a single test function with `cargo test --package fumox-core --test migration_repair migrate_refuses_a_checksum_mismatch_by_default`.
- Enable the `test-util` feature when building packages that depend on it only during development.
- For smoke tests outside Rust, invoke them directly from `scripts/`.

**Section sources**
- [crates/fumox-core/Cargo.toml:10-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L10-L23)
- [crates/fumox-core/tests/migration_repair.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L1-L40)
- [crates/fumox-core/tests/probe_write_guard.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L1-L30)
- [README.md:27-39](https://github.com/viktor45/fumox/blob/main/README.md#L27-L39)

## Architecture Overview
At test time, Fumox follows the same ownership boundaries as production:

```mermaid
graph TB
    subgraph "CI / Developer Machine"
        CargoTest["cargo test"]
        ShellScripts["Shell smoke scripts"]
    end

    subgraph "In-Process Runtime"
        AsyncRuntime["Tokio runtime"]
        SqliteAuth["SQLite authorizer"]
        Pools["Database pools"]
        MockHttp["Local mock HTTP (server tests)"]
    end

    subgraph "Container Runtime"
        DockerEngine["Docker or Podman"]
        ComposeStack["docker compose stack"]
        ServerProc["fumox-server process"]
        ProbeProc["fumox-probe process"]
        DataVolume["/app/data volume"]
        ConfigMount["/app/config mount"]
    end

    CargoTest --> AsyncRuntime
    ShellScripts --> DockerEngine
    ShellScripts --> ComposeStack
    AsyncRuntime --> Pools
    Pools --> SqliteAuth
    ServerProc --> Pools
    ComposeStack --> ServerProc
    ComposeStack --> ProbeProc
    DockerEngine --> DataVolume
    DockerEngine --> ConfigMount
```

**Diagram sources**
- [crates/fumox-core/tests/migration_repair.rs:15-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L15-L23)
- [crates/fumox-core/tests/probe_write_guard.rs:14-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L14-L30)
- [crates/fumox-server/src/test_support.rs:39-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/test_support.rs#L39-L53)
- [scripts/container-smoke.sh:24-31](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L24-L31)
- [docker-compose.yml:76-165](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L76-L165)

## Detailed Component Analysis

### Migration Repair Testing
The migration-repair test targets verify that schema updates remain safe and auditable. They cover three scenarios:

- Default boot refuses checksum mismatches and produces an actionable message.
- Opt-in repair recalculates stored checksums without changing the actual schema.
- The `allow_checksum_repair` configuration flag selects the repair policy.

```mermaid
sequenceDiagram
    participant Test as "Migration test"
    participant Pool as "SQLx SQLitePool"
    participant DB as "SQLite file"
    participant Migrator as "Migrations"

    Test->>Pool: create temporary database
    Test->>DB: connect and seed base state
    Test->>Migrator: apply initial migrations
    Test->>DB: corrupt _sqlx_migrations checksums
    Test->>Migrator: attempt default migrate
    Migrator-->>Test: VersionMismatch error
    Test->>Migrator: call migrate_with Allow
    Migrator-->>DB: rewrite checksum bookkeeping
    Test->>Migrator: verify clean migrate afterward
```

**Diagram sources**
- [crates/fumox-core/tests/migration_repair.rs:43-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L43-L97)
- [crates/fumox-core/tests/migration_repair.rs:100-147](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L100-L147)

Important properties validated by these tests:

- Corrupted checksums do not mutate application data when migration is refused.
- Refusal messages reference the required next step, including the tool name.
- Re-stamping is opt-in and does not claim a repair was attempted.
- Repeated migration after repair succeeds.
- Running repair against a clean database returns no re-stamped rows.

**Section sources**
- [crates/fumox-core/tests/migration_repair.rs:43-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L43-L97)
- [crates/fumox-core/tests/migration_repair.rs:100-147](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L100-L147)
- [crates/fumox-core/tests/migration_repair.rs:150-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs#L150-L200)

### Probe Write Guard Testing
The probe must be able to update proxy health results and its own journal without being able to rewrite subscription payload, credentials, geo fields, source URLs, or arbitrary rows. The test validates this with a real SQLite authorizer, not by mocking the database connection.

```mermaid
sequenceDiagram
    participant Test as "Write-guard test"
    participant ServerPool as "Server DB pool"
    participant ProbePool as "Probe DB pool"
    participant Authorizer as "SQLite authorizer"
    participant Schema as "Proxies / Sources tables"

    Test->>ServerPool: initialize shared database and apply migrations
    ServerPool->>Schema: insert source and proxy row
    Test->>ProbePool: open restricted pool
    Test->>ProbePool: read proxy host
    Note over ProbePool,Authorizer: Read path allowed
    Test->>ProbePool: update status and last_checked_at
    Authorizer-->>ProbePool: allow health-related writes
    Test->>ProbePool: attempt dangerous UPDATE/INSERT/DELETE
    Authorizer-->>Test: SQLITE_AUTH "not authorized"
    Test->>ServerPool: confirm server still owns content
```

**Diagram sources**
- [crates/fumox-core/tests/probe_write_guard.rs:9-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L9-L17)
- [crates/fumox-core/tests/probe_write_guard.rs:19-73](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L19-L73)
- [crates/fumox-core/tests/probe_write_guard.rs:75-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L75-L146)

Validation categories in this test include:

- Allowed probe writes: health status, T2 recency, probe result journal, service heartbeat, request queue drainage.
- Denied payload mutations: host, credential, geo country, protocol parameters.
- Denied structural mutation: adding/removing proxies or sources.
- Unchanged server ownership: server-side writes remain permitted.

**Section sources**
- [crates/fumox-core/tests/probe_write_guard.rs:9-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L9-L17)
- [crates/fumox-core/tests/probe_write_guard.rs:19-73](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L19-L73)
- [crates/fumox-core/tests/probe_write_guard.rs:75-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/probe_write_guard.rs#L75-L146)

### Parser and Format Round-Trip Testing
The JSON fixtures under `crates/fumox-core/tests/fixtures/` provide deterministic input for parsing and format transformation tests. They contain share-style and config-style entries with representative protocols, hosts, ports, TLS settings, and identifiers.

Recommended testing patterns:

1. Load the fixture from the file tree instead of embedding large payloads inline.
2. Parse into internal models.
3. Serialize back through the current formatter.
4. Compare the resulting structure or canonical key order rather than raw string equality unless exact formatting fidelity is intentional.
5. Use serde’s preserved-order capability when round-trip identity is part of the contract.
6. Add regression fixtures for previously failing edge cases and assert both parsing success and stable serialization.

Because the workspace enables `preserve_order` for JSON, formatter tests can check key stability where relevant. Fixture paths should stay small enough to inspect quickly in failed test output; larger inputs should be reduced to minimal failing examples.

**Section sources**
- [crates/fumox-core/tests/fixtures/singbox-share.json:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-share.json#L1-L40)
- [crates/fumox-core/tests/fixtures/singbox-config.json:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/fixtures/singbox-config.json#L1-L40)
- [Cargo.toml:44-57](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L44-L57)

### Asynchronous Handlers and Background Tasks
Fumox tests avoid flaky network behavior by using one of three isolation strategies:

- Temporary filesystem-backed SQLite pools for database tests.
- Local TCP listeners bound to loopback for HTTP fetch tests.
- Tokio test-runners with paused-time utilities when timeout or scheduling logic matters.

```mermaid
sequenceDiagram
    participant Unit as "Unit/integration test"
    participant Tokio as "tokio::TestRunner"
    participant MockSvc as "Mock HTTP server"
    participant Sut as "System under test"

    Unit->>Tokio: spawn test runtime
    Unit->>MockSvc: create loopback listener and route responses
    Unit->>Sut: trigger async handler or scheduler
    Note over MockSvc,Sut: No external network calls
    MockSvc-->>Sut: deterministic response body
    Sut-->>Unit: observable result or assertion
```

**Diagram sources**
- [crates/fumox-server/src/test_support.rs:39-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/test_support.rs#L39-L53)

Best practices visible in the codebase:

- Use `#[tokio::test]` for any function that awaits an `async` API.
- Bind local servers to loopback (`127.0.0.1`) to prevent CI port leakage.
- Use explicit deadlines in smoke scripts instead of unbounded sleeps.
- Join spawned tasks at test completion so errors surface on the main test task.
- Replace random timing with a paused clock when latency-dependent assertions exist; the server package pulls Tokio’s `test-util` feature for this purpose.
- Do not assert absolute timestamps or host-dependent values in snapshot-like assertions; assert normalized shapes or computed properties instead.

**Section sources**
- [crates/fumox-server/Cargo.toml:38-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L38-L45)
- [crates/fumox-server/src/test_support.rs:1-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/test_support.rs#L1-L53)

### Subscription Body Validation
Subscription responses should be validated structurally rather than relying only on HTTP status codes. Suggested assertions:

- Content type corresponds to the expected export or feed format.
- The body parses according to the selected subscription schema.
- Each entry contains required fields such as provider identifier, address, port, scheme, and presence/absence of encryption details depending on the format.
- Proxies produced from different sources converge on the same fingerprint or canonical representation if identity preservation is part of the spec.
- Sorting, filtering, pagination, and cursor semantics match documented contracts.

These checks should use the same models exposed to the public routes. If subscription bodies include sensitive metadata, redact before logging failures. Prefer small, self-contained fixture-driven assertions over hitting live upstreams.

### Log and Metrics Assertions
The server’s test support documents a tracing-capture pattern intended for log-capturing modules such as admin and scheduler tests, plus helpers around a local mock upstream. When validating logs:

- Initialize a per-test tracing subscriber that records lines.
- Set the filter level to include all events you expect to assert.
- Trigger the action exactly once and await its completion.
- Convert recorded entries into searchable text or structured fields.
- Assert event types, message substrings, component names, or metrics counters rather than line counts alone.
- Clean up tracing subscribers between tests because the registry may persist state across the test process.
- Include test identifiers and serialized inputs in failure messages so repeated CI failures are actionable.

**Section sources**
- [crates/fumox-server/src/test_support.rs:1-19](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/test_support.rs#L1-L19)

### Shell-Based and Container Smoke Tests
Smoke tests are written in Bash and exercised independently from Rust tests. They validate the runnable image or locally built Compose stack.

#### Single-Image Container Smoke
`scripts/container-smoke.sh` runs a container with the deployment’s bind-mount layout, waits for `/healthz`, verifies the SQLite database appears in `/app/data`, and then starts a second instance with a read-only data directory to ensure startup fails fast rather than hiding misconfiguration.

It supports Docker and Podman, prints container logs on failure, and cleans up named containers and its temporary work directory.

```mermaid
flowchart TD
    Start(["Start image smoke"]) --> Detect["Detect docker or podman"]
    Detect --> Setup["Create writable data dir and read-only config mount"]
    Setup --> HealthyRun["Start container with writable data"]
    HealthyRun --> Healthz["Poll /healthz until 200"]
    Healthz --> DbFile["Assert fumox.db exists in data mount"]
    DbFile --> ReadOnlyRun["Start container with read-only data"]
    ReadOnlyRun --> FailedExit{"Exited non-zero?"}
    FailedExit -->|Yes| Pass(["Smoke passed"])
    FailedExit -->|No| FailFail(["Fail loudly with logs"])
```

**Diagram sources**
- [scripts/container-smoke.sh:11-42](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L11-L42)
- [scripts/container-smoke.sh:56-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L56-L128)

#### Full Stand Smoke
`scripts/smoke-up.sh` brings up a disposable stand containing the server, probe, and meow components under an isolated Compose project. It:

- Chooses `docker compose`, `podman compose`, or `podman-compose`.
- Binds the stand to `SMOKE_BIND:SMOKE_PUBLIC_PORT` and the admin panel to `SMOKE_BIND:SMOKE_ADMIN_PORT`.
- Generates secure tokens unless they are provided via `FUMOX_ADMIN__TOKEN` and `FUMOX_MEOW__API_TOKEN`.
- Validates required ports are free.
- Starts containers, polls `/healthz` and `/admin/login`, asserts known error endpoints return the correct code, and waits for containers to settle.
- Prints the composed stand’s URL, token location, project name, and teardown instructions.

`scripts/smoke-down.sh` tears the same stand down with guarded timeouts, tries multiple container engines, and only accepts smoke-project names to avoid accidental cleanup of user volumes.

**Section sources**
- [scripts/container-smoke.sh:11-42](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L11-L42)
- [scripts/container-smoke.sh:56-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L56-L128)
- [scripts/smoke-up.sh:6-36](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L6-L36)
- [scripts/smoke-up.sh:41-122](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L41-L122)
- [scripts/smoke-up.sh:155-174](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L155-L174)
- [scripts/smoke-up.sh:200-257](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L200-L257)
- [scripts/smoke-up.sh:259-339](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L259-L339)
- [scripts/smoke-down.sh:6-44](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L6-L44)
- [scripts/smoke-down.sh:46-134](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L46-L134)

## Dependency Analysis
The testing dependencies reflect separation between build-time tooling and test-only behavior:

```mermaid
flowchart LR
    Workspace["Workspace Cargo.toml"] --> Tokio["tokio full"]
    Workspace --> Axum["axum"]
    Workspace --> Sqlx["sqlx with tokio+sqlite+migrate"]
    Workspace --> Reqwest["reqwest with rustls-no-provider,gzip,brotli,json,stream"]

    Core["fumox-core"] --> Sqlx
    Core --> Libsqlite3Sys["libsqlite3-sys (authorizer)"]
    Core --> Tracing["tracing"]
    Core --> Features["test-util feature"]

    Server["fumox-server"] --> FumoxCore["fumox-core"]
    Server --> DevDepCore["fumox-core[test-util]"]
    Server --> TokioTest["tokio[test-util]"]

    Scripts["Shell scripts"] --> DockerCmd["docker/podman"]
    Scripts --> ComposeCmd["compose front-end"]
```

**Diagram sources**
- [Cargo.toml:7-26](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L7-L26)
- [crates/fumox-core/Cargo.toml:31-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L31-L57)
- [crates/fumox-server/Cargo.toml:12-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L12-L35)
- [scripts/container-smoke.sh:24-31](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L24-L31)
- [scripts/smoke-up.sh:70-108](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L70-L108)

Key coupling points worth noting:

- `fumox-server` depends on `fumox-core`’s `test-util` feature only in dev dependencies, keeping fixtures available to sibling crates without affecting release builds.
- `toml_edit` is intentionally limited to configuration writing; tests editing settings should preserve comments through the editor rather than rewriting the whole file.
- SQLite integration requires the compiled `repair_migration_checksums` binary before some integration tests can operate. The crate marks the example as a bin target so cargo’s ordering handles this implicitly.

**Section sources**
- [crates/fumox-core/Cargo.toml:10-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L10-L23)
- [crates/fumox-core/Cargo.toml:31-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L31-L57)
- [crates/fumox-server/Cargo.toml:12-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L12-L35)
- [Cargo.toml:71-86](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L71-L86)

## Performance Considerations
- Prefer in-memory or temporary-directory SQLite tests wherever possible. The existing migration and write-guard tests already create temporary directories, avoiding shared-state races.
- Avoid calling external proxy providers, MaxMind download endpoints, or live subscription sources from unit tests. Use the local mock HTTP server in `test_support.rs` when networked ingestion is involved.
- Bound every wait loop with a deadline. The smoke scripts demonstrate this with `--connect-timeout`/`--max-time` in curl and time-limited container inspection loops.
- Keep fixture sizes small. Large JSON documents slow both parsing and terminal output; extract reusable fixtures but add minimal regression variants.
- When measuring latency-sensitive behavior, prefer a paused-clock runtime over sleeping real time. This avoids CI jitter caused by CPU contention.

## Troubleshooting Guide

### Common Failure Modes

| Symptom | Likely cause | What to check or change |
|---|---|---|
| `cargo test --test migration_repair` cannot find the example binary | Example auto-discovery disabled and bin target built separately | Ensure Cargo has built the workspace target; re-run `cargo test` from the workspace root |
| SQLite authorizer denies reads in addition to writes | Using the wrong pool or misconfigured probe pool | Confirm tests use `db::connect_pool` vs `db::connect_probe_pool` as intended |
| Flakey test due to timing | Real sleep or background task not joined | Switch to a paused clock, await spawned tasks, or increase scoped timeouts deterministically |
| Port conflict in smoke script | Another Compose project or unrelated service binds `SMOKE_PUBLIC_PORT` or `SMOKE_ADMIN_PORT` | Pick new ports through `SMOKE_PUBLIC_PORT`/`SMOKE_ADMIN_PORT` and a different `SMOKE_PROJECT` |
| Smoke script cannot find container CLI | Missing Docker/Podman or compose front-end | Install docker or podman with the compose plugin, or install `podman-compose` |
| Read-only data mount keeps running silently | Expected in CI, but indicates startup did not fail as designed | Inspect container logs from the script; assert exit code is nonzero and the process does not serve |
| Log assertions miss lines | Tracing subscriber not initialized or event filter too narrow | Initialize a per-test recorder covering the relevant components and event levels |

### Recommended Assertion Style
When a test fails, include:

- Database version state if migrations are involved.
- Input fixture identity (file path, fixture id, or compact diff).
- The exact HTTP status, content type, and redacted body fragment.
- Log lines near the failure point.
- Whether the environment was an in-memory/temporary-pool test or an integrated container smoke run.

Avoid claiming “something went wrong” without printing what value was observed versus what was expected.

### Running Tests

| Command | Description |
|---|---|
| `cargo test` | Build and run the entire workspace suite |
| `cargo test -p fumox-core` | Run tests in `fumox-core` |
| `cargo test -p fumox-server` | Run tests in `fumox-server` |
| `cargo test -p fumox-probe` | Run tests in `fumox-probe` |
| `cargo test --test migration_repair` | Run the migration-repair integration target |
| `cargo test --test probe_write_guard` | Run the SQLite authorizer probe-write-guard test |
| `cargo test --package fumox-core --test migration_repair migrate_recovers_from_a_checksum_mismatch_when_the_operator_opts_in` | Run a single migration test |
| `FUMOX_IMAGE=localhost/fumox:local scripts/container-smoke.sh` | Run the single-image container smoke test |
| `scripts/smoke-up.sh` | Bring up the disposable multi-service stand |
| `scripts/smoke-up.sh --show-token` | Print generated admin and controller tokens |
| `scripts/smoke-down.sh` | Tear down the smoke stand while preserving volumes |
| `scripts/smoke-down.sh --purge-volumes` | Remove the smoke stand and its disposable volumes |

Note: `cargo test` is for Rust tests. Shell smoke tests live outside Cargo and must be invoked by their shells, usually from the repository root.

**Section sources**
- [crates/fumox-core/Cargo.toml:10-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L10-L23)
- [crates/fumox-server/Cargo.toml:38-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L38-L45)
- [scripts/container-smoke.sh:24-42](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L24-L42)
- [scripts/smoke-up.sh:6-36](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L6-L36)
- [scripts/smoke-up.sh:155-174](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L155-L174)
- [scripts/smoke-up.sh:259-339](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L259-L339)
- [scripts/smoke-down.sh:15-29](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L15-L29)
- [scripts/smoke-down.sh:46-134](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L46-L134)

## Conclusion
Fumox’s testing approach mirrors its production architecture: synchronous unit checks, asynchronous runtime-aware tests, real-SQLite integration guards, and explicit container-level smoke checks. Migrations are protected behind opt-in repair, the probe is constrained at the SQLite authorizer level, and IO-bound code is exercised with temporary state and mock services rather than unstable live networks.

To keep this strategy reliable:

- Keep fast tests under the Rust harness.
- Put infrastructure-dependent checks in scripts.
- Seed temporary state in each test and drop pools deliberately.
- Use fixtures for parser/formatter identity.
- Bound long-running waits with explicit timeouts.
- Report failures with enough context to distinguish configuration, data, network, runtime, and deployment issues.

## Appendices

### Compose Integration Notes Relevant to Tests
The Compose file defines the readiness relationship among services, health checks, read-only containers, security capabilities, resource limits, and volume wiring. Tests that emulate deployment should respect these constraints:

- Server exposes `/healthz` on the public port.
- Admin panel listens separately and defaults to loopback binding.
- Probe waits for server and meow to be healthy.
- Data, geo, and meow exchange volumes are distinct.
- Containers run as uid `999:999` with a read-only filesystem except for mounted paths and tmpfs.
- Geo database downloads are performed by the server at startup when missing.

**Section sources**
- [docker-compose.yml:1-42](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L42)
- [docker-compose.yml:76-165](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L76-L165)
- [docker-compose.yml:165-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L165-L272)
- [README.md:31-39](https://github.com/viktor45/fumox/blob/main/README.md#L31-L39)