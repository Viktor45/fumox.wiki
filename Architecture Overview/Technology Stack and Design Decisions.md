# Technology Stack and Design Decisions

<cite>
**Referenced Files in This Document **
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [audit.toml](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml)
- [rustfmt.toml](https://github.com/viktor45/fumox/blob/main/rustfmt.toml)
- [Cargo.lock](https://github.com/viktor45/fumox/blob/main/Cargo.lock)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml)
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
Fumox is a Rust-based proxy subscription service that fetches, filters, refines, and serves proxy lists through HTTP endpoints while providing an administrative dashboard. The technology stack is intentionally cohesive: a single-process web server (plus a lightweight probe binary) avoids the friction of multiple compiled languages, an ORM abstraction layer, or separate application servers. Instead, it layers Axum for routing, SQLx for database access, Askama for server-side rendered HTML, and deterministic TLS through rustls and ring. SQLite replaces Postgres for deployment simplicity, and Moka provides fast in-memory caches without another backend.

The workspace shares one language edition, minimum toolchain, dependency versions, and style rules across three crates: `fumox-core` (shared models, parsers, configuration, database access, geo, fingerprinting), `fumox-server` (HTTP server and admin panel), and `fumox-probe` (T1/T2 health checks and quarantine logic).

## Project Structure
At the top level, Fumox uses a Cargo workspace with `resolver = "2"` and pinned `edition = "2024"` plus `rust-version = "1.98"`. All runtime dependencies are declared once under `[workspace.dependencies]` and re-exported by each crate, which keeps feature flags, version pins, and optional-feature comments consistent across the project.

```mermaid
graph TB
    Workspace["Workspace Cargo.toml"] --> Core["fumox-core<br/>models, config, parsers, DB, geo"]
    Workspace --> Server["fumox-server<br/>Axum routes, admin UI, scheduler"]
    Workspace --> Probe["fumox-probe<br/>T1/T2 probes, lifecycle"]
    Server --> Core
    Probe --> Core
```

**Diagram sources**
- [Cargo.toml:1-10](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L10)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)

This structure supports the primary design goal: contributors extend existing capability (parsing formats, adding pipeline stages, changing admin pages) rather than integrate disparate frameworks into separate binaries.

**Section sources**
- [Cargo.toml:1-11](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L11)
- [README.md:9-28](https://github.com/viktor45/fumox/blob/main/README.md#L9-L28)

## Core Components
| Area | Choice | Purpose | Key constraint |
|---|---|---|---|
| Language edition | Rust 2024, rustc 1.98+ | Latest idiomatic syntax and lint behavior; matches the workspace-wide minimum toolchain | Contributors must use at least rustc 1.98 and cargo from the same release family |
| Async runtime | Tokio 1 with all features | Drives both the HTTP server and the probe daemon asynchronously | Requires `tokio::test`/`time` features in test code |
| Web framework | Axum 0.8 | Declarative HTTP routing with tower middleware integration | Aligns with `tower 0.5` utilities needed by tests |
| TLS client | reqwest 0.13 + rustls/ring | Deterministic cryptography without pulling AWS-LC | `rustls-no-provider` is required so only ring becomes the process crypto provider |
| TLS handshake | tokio-rustls 0.26 | T1/T2 probe handshakes over rustls + ring | Built with `default-features = false` to avoid unintentionally enabling aws-lc-rs |
| Database | SQLx 0.9.1 + SQLite | Compile-time checked queries, migrations, zero external database service | Uses WAL-like write model; requires libsqlite3-sys 0.40 to bundle a patched SQLite version |
| YAML serialization | serde_norway 0.9 | Maintained replacement for deprecated serde_yaml (RUSTSEC-2025-0068) | API-compatible with serde_yaml 0.9 for Clash input/output |
| Admin templates | Askama 0.16 | Type-safe server-side rendered HTML admin interface | Built with only `derive`, `std`, `urlencode`; default feature removed to avoid unmaintained basic-toml (RUSTSEC-2026-0374) |
| In-memory cache | Moka 0.12 with future feature | Concurrent async-aware caches for profiles and derived data | Feature flag visible in both core and server dependency graphs |
| CLI framework | clap 4 with derive | Shared command-line parsing for server and probe binaries | Derive API used in both programs |
| Geo enrichment | maxminddb 0.33 | Client-side lookup against `.mmdb` files | Downloaded or mounted at startup; skipped if missing, not fatal |

These choices are not independent. For example, disabling default features on reqwest removes `h2` and aws-lc-rs unless explicitly enabled, sqlx 0.9 guarantees `sqlx-sqlite` accepts a libsqlite3-sys version that bundles a fixed SQLite, and askama's minimal feature set avoids the TOML-based parser security issue entirely.

**Section sources**
- [Cargo.toml:12-112](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L12-L112)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)
- [README.md:15-28](https://github.com/viktor45/fumox/blob/main/README.md#L15-L28)
- [README.md:29-60](https://github.com/viktor45/fumox/blob/main/README.md#L29-L60)

## Architecture Overview
The runtime consists primarily of two binaries:

| Binary | Main responsibilities | Primary dependencies |
|---|---|---|
| `fumox-server` | Source fetching, ingestion, pipeline execution, subscription endpoints, admin panel, scheduler, geo downloads, caching | Axum, SQLx, reqwest, askama, moka, figment/toml |
| `fumox-probe` | T1 TCP/TLS connectivity tests, T2 speed checks, quarantine, retry/backoff lifecycle | SQLx, reqwest, tokio-rustls, rustls |

Both depend on `fumox-core`, which owns shared types, SQLx migrations and repositories, MaxMind client glue, config serialization, and crypto/provider setup.

```mermaid
graph TB
    subgraph "Binary Layer"
        ServerBin["fumox-server binary"]
        ProbeBin["fumox-probe binary"]
    end

    subgraph "Shared Library"
        CoreLib["fumox-core library<br/>models, config, DB, parsers, geo, tls"]
    end

    subgraph "External Systems"
        Sources["Proxy sources"]
        Subscriptions["Subscribers"]
        AdminUI["Admin browser"]
        SQLiteDB["SQLite database"]
        MMDB["MaxMind .mmdb files"]
    end

    ServerBin --> CoreLib
    ProbeBin --> CoreLib
    ServerBin --> Subscriptions
    ServerBin --> AdminUI
    ServerBin --> SQLiteDB
    ProbeBin --> SQLiteDB
    CoreLib --> SQLiteDB
    CoreLib --> MMDB
    ServerBin --> Sources
    ProbeBin --> Sources
```

[No sources needed since this diagram shows conceptual architecture, not a direct source-file class map]

## Detailed Component Analysis

### Rust Edition and Minimum Toolchain
- The workspace sets `edition = "2024"` and `rust-version = "1.98"` at the workspace root. All three crates inherit these values instead of declaring them per-package.
- This raises the contribution floor: building from source requires a toolchain compatible with Rust 2024 and at least rustc 1.98.

**Section sources**
- [Cargo.toml:6-9](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L6-L9)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L11)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L12)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L10)

### Async Runtime and Web Framework
Tokio 1 (`features = ["full"]`) powers event loops and blocking offloaders, while Axum 0.8 handles route definitions and integrates with tower middleware such as the utility features required by server tests.

```mermaid
flowchart TD
    Entry["HTTP request"] --> Router["Axum router<br/>fumox-server routes"]
    Router --> Middleware["Tower middleware<br/>logging, rate limiting, auth"]
    Middleware --> Handler["Route handler"]
    Handler --> Repo["fumox-core repository<br/>SQLx query"]
    Repo --> DB["SQLite"]
```

This choice deliberately omits an ORM between handlers and SQLx. Repository functions return domain models instead of abstracted query builders, reducing indirection and making migration-driven changes easier to locate in `fumox-core/migrations`.

**Diagram sources**
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L12-L34)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L35-L57)

**Section sources**
- [Cargo.toml:12-16](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L12-L16)
- [README.md:20-28](https://github.com/viktor45/fumox/blob/main/README.md#L20-L28)

### TLS Dependencies: reqwest, rustls, and ring
The stack pins reqwest 0.13 with `default-features = false` and enables only `rustls-no-provider`, `gzip`, `brotli`, `json`, `query`, and `stream`. This makes rustls mandatory but leaves the cryptographic backend uninstalled at compile time. At runtime, `fumox_core::tls::install_crypto_provider` installs ring explicitly. This matters because enabling the generic `rustls` feature would also pull aws-lc-rs, introducing a second competing provider.

The probe uses tokio-rustls 0.26 for its own TLS handshakes during T1 checks, also with default features disabled and the `ring`, `tls12`, and `logging` features enabled. The comment in the workspace configuration notes that this is a health-check trust boundary, not a full web-facing listener, but deterministic providers are still preferred.

Why this matters:
- Dependency audits become more predictable because only ring implements symmetric algorithms across the graph.
- Build output is reproducible for the same Cargo.lock, without accidentally switching to aws-lc-rs.
- Audit ignores remain empty except for documented historical guidance.

**Section sources**
- [Cargo.toml:17-48](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L17-L48)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L48-L57)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L17-L23)

### Database: SQLx 0.9.1, SQLite, and libsqlite3-sys
SQLx 0.9.1 is selected specifically for several compatibility reasons stated in its workspace dependency comment:
- Query helpers accept safe literal strings without extra conversion.
- Dynamic SQL must be wrapped in `sqlx::AssertSqlSafe`.
- It accepts `libsqlite3-sys >= 0.30.1, < 0.41.0`, and the lockfile resolves to 0.40.
- Older sqlx releases bundle a libsqlite3-sys capped below the fix for CVE-2026-119375 / RUSTSEC-2026-0459.
- sqlite-sqlite 0.40.0 bundles SQLite 3.54.1, past the 3.54.0 remediation.
- sqlx’s `sqlite` feature enables bundled compilation, so the build links the vendored amalgamation rather than the system SQLite.

The project runs SQLite in write-ahead mode conceptually by avoiding heavyweight RDBMS setup. Deployment uses a file-backed database inside the Compose volumes, dramatically simplifying backups, image size, and operator mental model compared to running a separate Postgres instance.

```mermaid
flowchart TD
    Config["config/app.toml + environment"] --> Figment["figment"]
    Schema["SQLx migrations<br/>fumox-core/migrations/*"] --> Driver["sqlx runtime + sqlite"]
    Driver --> Vendor["bundled SQLite 3.54.x via libsqlite3-sys 0.40"]
    App["fumox-server / fumox-probe"] --> Driver
```

This is intentionally not a generic SQL driver wrapper. `fumox-core::db` and repository modules are responsible for ensuring schema evolution, prepared queries, and database locking constraints match SQLite semantics.

**Diagram sources**
- [Cargo.toml:61-89](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L61-L89)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L35-L43)

**Section sources**
- [Cargo.toml:61-89](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L61-L89)
- [README.md:29-60](https://github.com/viktor45/fumox/blob/main/README.md#L29-L60)

### Admin Templates: Askama 0.16
Askama is the rendering engine behind the SSR admin panel referenced in the README quick start. The workspace dependency disables the default `config` feature, which prevents importing the unmaintained `basic-toml` crate and its associated advisory (RUSTSEC-2026-0374). Only `derive`, `std`, and `urlencode` are enabled, so template authors can still use the `|urlencode` filter without increasing audit surface.

Contributors extending admin panels should:
- Add new Askama template files under `crates/fumox-server/templates`.
- Use type-safe structs from `fumox-core` passed through handler presentation helpers.
- Avoid adding new template-language or TOMAL-dependent extension crates without re-evaluating maintenance status.

**Section sources**
- [Cargo.toml:100-112](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L100-L112)
- [README.md:16-22](https://github.com/viktor45/fumox/blob/main/README.md#L16-L22)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L26-L34)

### Configuration and YAML Handling
Configuration flows from `config/app.toml` and environment variables using figment, while YAML (notably Clash format) uses `serde_norway`. The workspace comment explains that the original `serde_yaml` crate is deprecated and `serde_yml` is unmaintained; `serde_norway` is the maintained fork recommended by RustSec and remains compatible with the existing serde_yaml 0.9 API.

For TOML editing, `toml_edit` preserves comments when the admin panel writes a single field back to `config/app.toml`, supporting non-destructive configuration updates.

```mermaid
sequenceDiagram
    participant Admin as "Admin user"
    participant Server as "fumox-server"
    participant Config as "figment + toml_edit"
    participant DB as "SQLite"
    participant IO as "config/app.toml"

    Admin->>Server: Submit changed setting
    Server->>Config: Parse current TOML tree
    Config-->>Server: Typed value validated
    Server->>DB: Persist derived state
    Server->>IO: Write changed fields while preserving comments
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [Cargo.toml:50-60](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L50-L60)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L20-L25)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L21-L28)
- [README.md:24-27](https://github.com/viktor45/fumox/blob/main/README.md#L24-L27)

### Caching and Geo Enrichment
Moka 0.12 with the `future` feature provides concurrent async caches used by the server and core layers. It complements SQLx by reducing repeated lookups for frequently accessed results such as profile metadata or derived aggregations.

MaxMind DB support comes from `maxminddb 0.33`. The README documents that the server automatically downloads missing `.mmdb` files at startup (City and ASN), validates age/damage, waits up to a configurable startup budget, and falls back gracefully when a database is absent. This removes manual download steps for typical deployments while allowing custom databases to be mounted through Docker volumes.

```mermaid
flowchart TD
    Start["Server startup"] --> Check["Check [geo].db_dir"]
    Check --> Missing{"Database missing/broken/old?"}
    Missing -->|Yes| Download["Download MaxMind database<br/>(up to startup_budget_secs)"]
    Missing -->|No| Ready["Use existing .mmdb"]
    Download --> Loaded{"Download succeeded?"}
    Loaded -->|Yes| Ready
    Loaded -->|No| Warn["Log warning and continue"]
    Ready --> Lookup["maxminddb lookup<br/>during enrichment"]
    Warn --> Lookup
```

**Diagram sources**
- [Cargo.toml:97-100](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L97-L100)
- [README.md:29-58](https://github.com/viktor45/fumox/blob/main/README.md#L29-L58)

**Section sources**
- [Cargo.toml:92-100](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L92-L100)
- [README.md:29-58](https://github.com/viktor45/fumox/blob/main/README.md#L29-L58)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L44-L50)

### CLI Interface
Both `fumox-server` and `fumox-probe` use clap 4 with the derive API for flags and positional arguments. Since both binaries depend on `fumox-core`, they share typed configuration and logging setup while remaining independent processes: the server exposes HTTP endpoints and admin UI, while the probe focuses solely on probing health and managing probe lifecycle.

**Section sources**
- [Cargo.toml:91-91](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L91-L91)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L17-L20)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L14-L19)
- [README.md:20-28](https://github.com/viktor45/fumox/blob/main/README.md#L20-L28)

## Dependency Analysis
The workspace centralizes every dependency declaration. Each crate depends on a subset:

| Crate | Notable external runtime | Internal relationship |
|---|---|---|
| `fumox-core` | SQLx, figment, toml_edit, Moka, maxminddb, rustls, libsqlite3-sys, tracing | Owned by both binaries; defines models, DB access, geo, config, parsers |
| `fumox-server` | Axum, reqwest, askama, moka, tower, http-body-util | Depends on `fumox-core`; exposes HTTP API and admin panel |
| `fumox-probe` | reqwest, tokio-rustls, SQLx | Depends on `fumox-core`; does not depend on Axum or Askama |

There is no circular dependency among crates: edges flow from binaries into `fumox-core`. External libraries have straightforward vertical relationships: for example, Axum consumes tower middleware, reqwest consumes rustls, and SQLx consumes SQLite.

```mermaid
graph LR
    A["fumox-server"] --> C["fumox-core"]
    B["fumox-probe"] --> C
    A -. "optional dev dep" .- X["axum"]
    B --> D["reqwest"]
    B --> E["tokio-rustls"]
    A --> D
    C --> F["sqlx"]
    C --> G["moka"]
    C --> H["maxminddb"]
```

**Diagram sources**
- [Cargo.toml:12-112](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L12-L112)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L12-L45)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L28-L57)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L12-L27)

Because `Cargo.lock` is committed, contributor workflows must respect lockfile stability: new dependency upgrades should go through explicit dependency updates, audit scans, and builds rather than ad-hoc modifications.

**Section sources**
- [Cargo.toml:1-112](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L112)
- [Crate: fumox-server Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/Cargo.toml#L1-L45)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L1-L57)
- [Crate: fumox-probe Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/Cargo.toml#L1-L33)
- [Cargo.lock](https://github.com/viktor45/fumox/blob/main/Cargo.lock)

## Performance Considerations
Two explicit release-profile choices are present in the workspace `Cargo.toml`: LTO is set to `thin` and binaries are stripped in release builds. This targets smaller images and faster cold starts at the cost of longer incremental release builds, which is appropriate for containerized deployments.

Operational performance derives largely from:
- Using SQLite directly through SQLx with prepared queries instead of an interpreted ORM layer.
- Using Moka caches to reduce repeated database and network lookups.
- Streaming response bodies where applicable (reqwest `stream` feature for probe payloads).
- Compiling SQLite statically through libsqlite3-sys to avoid runtime library mismatch.
- Running a dedicated probe binary rather than sharing a process-wide executor with the web server.

Build and runtime implications:
- `thin` LTO keeps cross-crate optimization feasible without full-linker overhead.
- Stripped release binaries reduce container images.
- Default `-Os` optimizations are not forced here; contributors should rely on Cargo defaults unless profiling indicates otherwise.

**Section sources**
- [Cargo.toml:112-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L112-L141)
- [Crate: fumox-core Cargo.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/Cargo.toml#L35-L43)
- [Cargo.toml:37-48](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L37-L48)

## Troubleshooting Guide
When extending the stack, common failure points include toolchain mismatches, TLS provider conflicts, unsupported YAML libraries, and locked-down audit policy.

| Symptom | Likely cause | What to check |
|---|---|---|
| `cargo build` rejects the source tree | rustc version below 1.98 or wrong edition | `rustc --version`; workspace `rust-version` and `edition` |
| New dependency is unexpectedly excluded | Not added to `[workspace.dependencies]` or feature flag not propagated | Workspace `[dependencies]` vs per-crate `dev-dependencies` |
| Build fails after adding SQL-related code | Missing migration or unsafe dynamic SQL | Ensure query is migrated and dynamic parts use `sqlx::AssertSqlSafe` |
| TLS error mentions unexpected provider | Both ring and aws-lc-rs were pulled into the process | Verify reqwest is built with `rustls-no-provider` and `rustls` |
| YAML load breaks on deprecation | Accidentally imported `serde_yaml` instead of `serde_norway` | Use workspace `serde_norway` |
| Admin page throws a TOML parse error in templates | askama default feature inadvertently re-enables basic-toml | Ensure askama keeps only `derive`, `std`, `urlencode` |
| `cargo audit` fails CI | Advisory treated as a warning but configured to deny warnings | Review `.cargo/audit.toml` |
| `cargo fmt` reformats files differently | Style edition drift from rustc 2024 edition | Run formatter with rustfmt 2024 style |

Audit posture:
- `.cargo/audit.toml` contains an empty active ignore list.
- Warnings fail the audit job because `output.deny = ["warnings"]`.
- The file explicitly documents why the historic RSA/Marvin advisory ignore is unnecessary with sqlx 0.9: `rsa` is an optional MySQL-specific dependency that never reaches the lockfile when only `runtime-tokio`, `sqlite`, and `migrate` are enabled.

Formatting rules:
- `rustfmt.toml` sets `edition = "2024"` and `style_edition = "2024"`, matching the workspace. Formatting consistency therefore depends on the same edition being used locally and in CI.

**Section sources**
- [Cargo.toml:6-9](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L6-L9)
- [Cargo.toml:37-48](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L37-L48)
- [Cargo.toml:100-112](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L100-L112)
- [.cargo/audit.toml:1-23](https://github.com/viktor45/fumox/blob/main/.cargo/audit.toml#L1-L23)
- [rustfmt.toml:1-2](https://github.com/viktor45/fumox/blob/main/rustfmt.toml#L1-L2)

## Conclusion
Fumox's technology stack is a deliberate convergence toward a small, auditable Rust surface area:

- Rust 2024 with rustc 1.98+ gives modern syntax while keeping a clear minimum toolchain barrier.
- Tokio and Axum provide async HTTP without embedding an application framework on top of the web layer.
- Direct SQLx usage over SQLite avoids an ORM abstraction, simplifies deployment, and ties schema evolution to explicit migrations.
- reqwest 0.13 pinned to rustls with the ring crypto provider ensures deterministic cryptography and cleaner dependency graphs.
- serde_norway maintains YAML compatibility without inheriting deprecated or unmaintained YAML libraries.
- Askama fits naturally with the existing server-side rendered admin panel.
- Moka supplies concurrency-friendly in-memory caching, and maxminddb brings out-of-process-free geo enrichment.
- clap unifies CLI patterns across binaries.

Contributors should treat the workspace configuration as the contract: add shared dependencies centrally, keep Askama minimal, preserve the TLS provider policy, update migrations before code paths, and expect strict audit and formatting behavior from the toolchain and configuration files.