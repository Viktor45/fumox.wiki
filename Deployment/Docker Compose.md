# Docker Compose

<cite>
**Referenced Files in This Document **
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker-compose.build.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)
- [Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [config.yaml.template](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template)
- [entrypoint.sh](https://github.com/viktor45/fumox/blob/main/docker/meow/entrypoint.sh)
- [resolver-compose.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf)
- [smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
- [smoke-down.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh)
- [geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Compose Services Overview](#compose-services-overview)
4. [Volumes and Persistent Data](#volumes-and-persistent-data)
5. [GeoLite2 Database Handling](#geolite2-database-handling)
6. [Environment Variables](#environment-variables)
7. [Networking and DNS Resolution](#networking-and-dns-resolution)
8. [Step-by-Step Deployment Guide](#step-by-step-deployment-guide)
9. [Dependency and Startup Order](#dependency-and-startup-order)
10. [Performance Guidance](#performance-guidance)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Conclusion](#conclusion)

## Introduction

This document explains how to deploy Fumox with `docker compose`. The stack runs three container services:

| Service | Purpose | Exposed Port(s) | Optional? |
|---|---|---:|---|
| `fumox-server` (defined as `server`) | Web server, admin panel, source ingestion, SQLite-backed proxy registry, subscription endpoints | 8080 (public), 8081 (admin) | Required |
| `fumox-probe` (defined as `probe`) | Checks proxy reachability and performance, writes results back into the shared database, generates meow-rs configuration | None to host | Strongly recommended when using T2 tunnels |
| `meow-rs` (defined as `meow`) | Minimal mihomo-compatible proxy kernel used by the probe to perform T2 tunnel tests | None to host; 9090 inside the dedicated `meow` network | Optional if no T2 checks are needed; still part of this compose file |

All images use pinned digests so that an identical deployed image is reproduced on later restarts. The build overlay composes over those definitions to produce local images but must be combined with the base file rather than used alone.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker-compose.build.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml)

## Project Structure

The deployment consists of two compose files plus supporting artifacts:

```mermaid
graph TB
    Root["Repository root"]
    Base["docker-compose.yml<br/>Published images, services, volumes, networks"]
    BuildOverlay["docker-compose.build.yml<br/>Local build overrides"]
    MeowDockerfile["docker/meow/Dockerfile<br/>Meow-rs container build"]
    MeowTemplate["docker/meow/config.yaml.template<br/>Controller bootstrap template"]
    Entry["docker/meow/entrypoint.sh<br/>Bootstrap entrypoint"]
    NginxResolver["docker/nginx/resolver-compose.conf<br/>Reverse-proxy DNS resolver"]
    ReferenceConfig["crates/fumox-core/reference/app.toml<br/>Application config reference"]
    GeoDownloader["crates/fumox-server/src/geo_download.rs<br/>MMDB download logic"]
    HealthEndpoint["crates/fumox-server/src/serve.rs<br>/healthz implementation"]

    Root --> Base
    Root --> BuildOverlay
    Base --> MeowDockerfile
    Base --> MeowTemplate
    Base --> Entry
    Base --> NginxResolver
    Root --> ReferenceConfig
    Root --> GeoDownloader
    Root --> HealthEndpoint
```

**Diagram sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker-compose.build.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [docker/meow/config.yaml.template](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template)
- [docker/meow/entrypoint.sh](https://github.com/viktor45/fumox/blob/main/docker/meow/entrypoint.sh)
- [docker/nginx/resolver-compose.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf)
- [crates/fumox-core/reference/app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)
- [crates/fumox-server/src/geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker-compose.build.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

## Compose Services Overview

### `fumox-server` (`server`)

The server exposes the public subscription API, the health endpoint, and the admin panel. It runs as a non-root user under uid/gid `999`, with all Linux capabilities dropped and a read-only root filesystem. Writable paths are limited to mounted volumes or tmpfs.

| Category | Setting | Default / Notes |
|---|---|---|
| Image | `${FUMOX_IMAGE}` | Defaults to the pinned digest of `ghcr.io/viktor45/fumox` |
| Command | `fumox-server` | Runs the server binary directly |
| User | `999:999` | Non-root; kept explicit in the compose file to survive image changes |
| Security | Read-only root, drop `ALL` capabilities, `no-new-privileges` | Defense-in-depth for process isolation |
| Private memory | `/tmp` tmpfs, size 64 MB | Used for SQLite scratch work; no exec, no suid, no device nodes |
| Environment | See Environment Variables section | Requires at least `FUMOX_ADMIN__TOKEN`; geo DB dir points at `/shared/geo` |
| Volumes | Config directory, `fumox-data`, `fumox-geo` | Config may be read-write or read-only; data and geo are always attached |
| Ports | 8080 → public, 8081 → admin | Admin binds to `127.0.0.1` by default |
| Health check | `fumox-server --health-check` every 5 seconds | Migrations must finish before listeners bind |
| Restart policy | `unless-stopped` | |
| Resource limits | 512 MB memory, 1 CPU, 256 processes | Quotas match quadlet and Kubernetes units in the repository |
| Logging | Rotating JSON file, max 50 MB, 3 files | Protects the host disk from unbounded logs |

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)

### `fumox-probe` (`probe`)

The probe reads the proxy list from the same SQLite volume as the server, performs connectivity and throughput tests, writes results back to the database, and renders the meow-rs configuration file that drives T2 tunnel tests.

| Category | Setting | Default / Notes |
|---|---|---|
| Image | `${FUMOX_IMAGE}` | Same pinned digest as the server |
| Command | `fumox-probe` | Probe binary |
| User | `999:999` | Non-root |
| Security | Read-only root, capability drop, `no-new-privileges` | |
| Private memory | `/tmp` tmpfs, size 64 MB | |
| Depends on | `server` and `meow`, both `service_healthy` | Waits for migrations and kernel controller readiness |
| Environment | See Environment Variables section | Controller address, secret, test URL, SSRF guard |
| Volumes | Config read-only, `fumox-data`, `fumox-meow` | Never writes `app.toml` |
| Logging | Rotating JSON file, max 50 MB | No host port mapping |

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

### `meow-rs` (`meow`)

Meow-rs is a minimal proxy kernel configured exclusively through REST calls by the probe. Its external controller is deliberately not published to the host.

| Category | Setting | Default / Notes |
|---|---|---|
| Image | `${FUMOX_MEOW_IMAGE}` | Defaults to pinned digest of `ghcr.io/viktor45/fumox-meow` |
| User | `998:999` | Shared group gid `999` with fumox; different uid prevents accidental access to the SQLite owner |
| Security | Read-only root, drop `ALL` capabilities, `no-new-privileges` | |
| Private memory | `/run/meow` tmpfs, size 16 MB | Holds the rendered controller config and kernel runtime state |
| Environment | See Environment Variables section | Controller bind address and mandatory API token |
| Volumes | `fumox-meow` | Mount point `/shared/meow` for generated configuration exchange |
| Ports | None to host | Internal port 9090 reachable only via the `meow` network |
| Health check | TCP connect to `127.0.0.1:9090` using busybox `nc` | Validates controller socket existence |
| Network assignment | `default` + `meow` | Needs outbound access and the internal probe network |

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [docker/meow/entrypoint.sh](https://github.com/viktor45/fumox/blob/main/docker/meow/entrypoint.sh)

## Volumes and Persistent Data

### Named Volumes

| Volume Name | Container Paths | Contents | Persistence Rule |
|---|---|---|---|
| `fumox-data` | Server `/app/data`, Probe `/app/data` | SQLite database files and write-ahead log | Shared between server and probe |
| `fumox-geo` | Server `/shared/geo` | MaxMind GeoLite2 MMDB files downloaded at startup | Server-only volume |
| `fumox-meow` | Server does not mount it; Probe `/shared/meow`; Meow `/shared/meow` | Generated `meow.yaml` configuration file | Shared between probe and meow-rs |

Each named volume is declared at the bottom of the compose file with default driver options. They are created automatically on first run under the active Docker/Podman project namespace.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)

### Bind-Mounted Configuration Directory

The path `./config` on the host is mounted into the containers at `/app/config`.

- The server mounts the config directory with write permission by default because its admin panel can save changes through `toml_edit`.
- If you prefer editing `app.toml` externally, pass `FUMOX_CONFIG_ACCESS=ro` in `.env`; the admin editor page then renders as disabled with an explanatory banner.
- The probe mounts the same directory read-only, so even a misbehaving probe cannot alter `app.toml`.

This is the location for `app.toml`. It should contain the application settings documented in the reference configuration.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)

## GeoLite2 Database Handling

The GeoLite2 MMDB files are not shipped inside the image and do not live in `./config`. Instead:

1. The server sets `FUMOX_GEO__DB_DIR=/shared/geo`, which overrides `[geo].db_dir` from `app.toml`.
2. On startup, the server checks whether the required City and ASN databases exist under `/shared/geo`.
3. Missing, truncated, malformed, wrongly typed, or too-old databases are downloaded atomically from the configured mirror URLs.
4. Downloads are written to a temporary file and renamed into place so readers never observe a half-written file.
5. Each database has an upper byte-size limit and metadata validation to protect against broken or hostile mirrors.
6. A start-time budget bounds total download waiting; once the budget expires, the server proceeds with background downloads.
7. The `fumox-geo` named volume preserves MMDB files across container restarts, so they are only downloaded again when older than one month or missing.

```mermaid
flowchart TD
    Start["Server starts"] --> CheckDir["Check /shared/geo is writable"]
    CheckDir --> CheckFiles["Check required MMDB files"]
    CheckFiles --> FileExists{"File present and valid?"}
    FileExists -->|Yes| SkipDownload["Skip download"]
    FileExists -->|No| Download["Start background download"]
    Download --> WriteTmp["Write atomic temp file"]
    WriteTmp --> Rename["Rename into /shared/geo"]
    Rename --> Cache["Next restart uses cached file"]
    SkipDownload --> Continue["Continue startup"]
    Cache --> Continue
```

**Diagram sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [crates/fumox-server/src/geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)

### First-Run Manual Placement

You may copy your own MaxMind databases into the volume:

```sh
docker compose cp GeoLite2-City.mmdb server:/shared/geo/
docker compose cp GeoLite2-ASN.mmdb server:/shared/geo/
```

After adding them, restart the stack. Because the compose-level variable outranks `app.toml`, the files must go under `/shared/geo`; placing them in `./config` has no effect.

If you need custom placement, remove `FUMOX_GEO__DB_DIR` from the environment and set `[geo].db_dir` in `app.toml` instead.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [crates/fumox-server/src/geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

## Environment Variables

The following variables apply to the Fumox stack. Values from a dotenv file such as `.env` or shell exports take precedence over compose defaults.

| Variable | Services | Required | Meaning |
|---|---|---|---|
| `FUMOX_IMAGE` | All Fumox services | No | Image prefix; defaults to pinned GHCR digest |
| `FUMOX_MEOW_IMAGE` | Meow service | No | Meow-rs image prefix; defaults to pinned GHCR digest |
| `FUMOX_CONFIG` | Server, probe | No | Path to `app.toml` inside the container (default `/app/config/app.toml`) |
| `FUMOX_ADMIN__TOKEN` | Server | Yes | Login token for `/admin` |
| `FUMOX_ADMIN__SECURE_COOKIES` | Server | No | Set `false` for plain HTTP without HTTPS termination; keep `true` behind HTTPS |
| `FUMOX_ADMIN__ALLOW_PRIVATE_URLS` | Server | No | Enable for trusted local test setups; blocks private/loopback source fetching by default |
| `FUMOX_GEO__DB_DIR` | Server | No | Location of MMDB files; overrides `[geo].db_dir` in `app.toml` |
| `FUMOX_PUBLIC_PORT` | Server | No | Host port mapped to public listener 8080 |
| `FUMOX_ADMIN_BIND` | Server | No | Host bind address for admin listener; loopback by default |
| `FUMOX_ADMIN_PORT` | Server | No | Host port mapped to admin listener 8081 |
| `FUMOX_CONFIG_ACCESS` | Server | No | `rw` (default) or `ro` to disable admin settings editor |
| `FUMOX_MEOW__API_ADDR` | Probe | No | Meow-rs controller address; defaults to `meow:9090` |
| `FUMOX_MEOW__CONFIG_PATH` | Probe | No | Shared path where the probe writes `meow.yaml`; defaults to `/shared/meow/meow.yaml` |
| `FUMOX_MEOW__API_TOKEN` | Probe, meow | Yes | Bearer token for the kernel controller |
| `FUMOX_MEOW__TEST_URL` | Probe | No | Test destination for T2 tunnel checks; HTTPS only by default |
| `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS` | Probe | No | Allow private-range targets only in isolated test infrastructure |
| `MEOW_VERSION` | Meow build only | No | Upstream release tag (build overlay) |
| `MEOW_SHA256_AMD64` | Meow build only | No | Pinned AMD64 release archive checksum |
| `MEOW_SHA256_ARM64` | Meow build only | No | Pinned ARM64 release archive checksum |

### Required Secrets

| Secret | Read by | Purpose | Generation advice |
|---|---|---|---|
| `FUMOX_ADMIN__TOKEN` | Server only | Admin panel authentication | Random value, not a literal placeholder |
| `FUMOX_MEOW__API_TOKEN` | Probe and meow-rs | External-controller authentication | Hex string; the kernel’s bootstrap additionally accepts letters, digits, dot, underscore, and dash |

The `CHANGE ME` placeholder is intentionally rejected on non-loopback bindings. Do not store these secrets in version control.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/entrypoint.sh](https://github.com/viktor45/fumox/blob/main/docker/meow/entrypoint.sh)
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)

## Networking and DNS Resolution

### Compose Networks

```mermaid
graph TB
    Client["Client"]
    Server["fumox-server<br/>8080 + 8081"]
    Probe["fumox-probe"]
    Meow["meow-rs<br/>controller 9090"]
    Dns["Container DNS"]
    Db["SQLite volume"]
    MeowConf["meow.yaml volume"]

    Client --> Dns
    Client --> Server
    Dns --> Server
    Server --> Db
    Probe --> Db
    Probe --> Meow
    Probe --> MeowConf
    Meow --> MeowConf
```

**Diagram sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/config.yaml.template](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template)

| Network | Members | Visibility | Reason |
|---|---|---|---|
| `default` | `server`, `probe`, `meow` | Outbound Internet access | Public endpoints, source downloads, proxy dialing, probe test URL |
| `meow` | `probe`, `meow` | Internal compose resolution | Probe-to-kernel controller traffic only; the server is intentionally excluded |

The `default` network is declared explicitly with an empty definition because some compose implementations do not infer it when additional networks are present.

### Service Discovery

Within the same Compose project, services resolve through Docker’s embedded DNS resolver at `127.0.0.11`:

- The probe reaches the meow controller at `meow:9090`.
- Other internal references are also resolved this way when needed.

### Reverse Proxy DNS Considerations

When deploying behind a reverse proxy, its upstream name must be resolved per request because the target container may start after nginx. The provided nginx configuration uses:

```text
resolver 127.0.0.11 valid=10s ipv6=off;
```

This makes nginx rely on Docker’s embedded DNS rather than resolving service names at nginx startup. IPv6 lookups are disabled to avoid slow AAAA timeouts when only AAAA records are available.

For environments where another DNS forwarder or system resolver is preferred, replace the resolver address and adjust TTL behavior accordingly.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/nginx/resolver-compose.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf)

## Step-by-Step Deployment Guide

### Prerequisites

- Docker with Compose, Podman with a Compose-compatible frontend, or `podman-compose`.
- An editable `config/` directory in the repository root.
- A container engine capable of running containers under non-root users if you follow the provided security model.
- An OpenSSL-capable tool for generating random tokens, though fallback logic exists in the smoke helper.

### 1. Clone the Repository

Clone the repository and enter its root directory. All subsequent commands assume the working tree is checked out at the project root because paths such as `docker-compose.yml`, `docker-compose.build.yml`, and `./config` are relative to it.

### 2. Prepare Configuration

Copy the reference configuration into the compose-scoped configuration directory:

```sh
mkdir -p config
cp crates/fumox-core/reference/app.toml config/app.toml
```

Edit `config/app.toml` to set up:

- Source feeds in `[sources]`
- Profile exports in `[profiles]`
- Ingestion, fetch, and database tuning sections
- Optional GeoLite2 override if you choose not to expose `FUMOX_GEO__DB_DIR`

Do not put `.mmdb` files in this directory; those belong in the `fumox-geo` volume under `/shared/geo`.

### 3. Create the Environment File

Create an `.env` file next to `docker-compose.yml` and provide at least the required tokens and optional overrides:

```sh
FUMOX_ADMIN__TOKEN=$(openssl rand -hex 32)
FUMOX_MEOW__API_TOKEN=$(openssl rand -hex 32)
FUMOX_ADMIN__SECURE_COOKIES=false
```

Leave other values unset to use their compose defaults.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

### 4. Start the Stack

Use the published images:

```sh
docker compose up -d
```

To build locally instead:

```sh
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

The overlay replaces pinned images with locally tagged versions and adds build contexts; it must be passed together with the base compose file.

### 5. Validate the Health Endpoint

Wait until the public listener is responding:

```sh
curl -s http://127.0.0.1:8080/healthz
```

A successful response indicates the server process is running and can acquire a single connection to the SQLite database within its reserved health pool. It includes information about geo status, including whether databases are absent or degraded.

### 6. Access the Admin Panel

Open:

```
http://127.0.0.1:8081/admin
```

Log in with `FUMOX_ADMIN__TOKEN`. The admin panel is bound to loopback by default; expose it securely through SSH tunneling or a TLS-terminating reverse proxy rather than binding it directly to `0.0.0.0`.

If `FUMOX_ADMIN__SECURE_COOKIES=true` while connecting over plain HTTP, browsers drop secure cookies and login redirects repeatedly. Keep it `false` unless HTTPS terminates externally.

### 7. Verify Source Ingestion

Add one or more proxy sources in `config/app.toml` under `[sources]` and reload the configuration through the admin panel. You can verify ingestion by:

1. Opening the Sources page in `/admin/sources`.
2. Checking the latest fetch log entries.
3. Confirming proxies move through the pipeline stages from discovery to verified availability.
4. Validating that the resulting proxy list appears under subscription endpoints such as `/src/{token-or-slug}`.

If source URLs trigger an SSRF guard error, inspect `FUMOX_ADMIN__ALLOW_PRIVATE_URLS` and any per-source IP family settings. These guards should stay off in normal deployments.

### 8. Stop and Tear Down Gracefully

Stop the stack:

```sh
docker compose down
```

The configured restart policy applies to unexpected failures and managed stops. Because both containers are unprivileged and use a standard shutdown flow, `docker stop` sends a signal through `tini` in the meow container and allows normal cleanup. Give the process a few seconds to finish scheduled work before forcing removal with `--timeout`.

If you use the smoke helper instead:

```sh
scripts/smoke-down.sh
```

or purge its disposable volumes:

```sh
scripts/smoke-down.sh --purge-volumes
```

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [scripts/smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
- [scripts/smoke-down.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)

## Dependency and Startup Order

```mermaid
sequenceDiagram
    participant Orchestrator as "Docker/Podman"
    participant Server as "fumox-server"
    participant Probe as "fumox-probe"
    participant Kernel as "meow-rs"
    participant Database as "SQLite volume"
    participant Share as "meow config volume"

    Orchestrator->>Server: Start
    Server->>Database: Connect, run migrations
    Server->>Server: Health check succeeds
    Orchestrator->>Kernel: Start
    Kernel->>Kernel: Render controller config on tmpfs
    Kernel-->>Orchestrator: Health check success
    Orchestrator->>Probe: Start (after server healthy)
    Probe->>Database: Connect to shared SQLite
    Probe->>Kernel: Discover controller on meow:9090
    Probe->>Share: Render /shared/meow/meow.yaml
    Probe->>Kernel: PUT /configs with rendered path
    Probe->>Database: Write probe health results
```

**Diagram sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/config.yaml.template](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template)
- [docker/meow/entrypoint.sh](https://github.com/viktor45/fumox/blob/main/docker/meow/entrypoint.sh)

Key ordering rules:

- The probe waits for `server` to be healthy, so migrations finish before the probe begins writing probes.
- The probe also waits for `meow` to be healthy, ensuring the controller REST API is listening before the first T2 batch is due.
- The server’s health check executes `fumox-server --health-check`, returning a positive status after schema initialization and listener startup.
- Meow’s health check opens a TCP socket to its loopback controller port.
- Both health checks use a 10-second start period and a retry window covering around a minute of startup jitter.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

## Performance Guidance

### Connection Pool Tuning

The SQLite backend supports a configurable connection pool defined in the application configuration. Important considerations:

- The default number of connections is modest because SQLite serializes writes. Increasing the pool does not linearly improve throughput for concurrent writers.
- Two processes share the database: the server and the probe. The `busy_timeout_ms` parameter controls how long each writer waits for the other.
- Raising `max_connections` beyond a small value rarely yields measurable benefit unless many concurrent render/export or ingestion requests occur.
- Tune this based on observed `SQLITE_BUSY` behavior, ingestion load, and admin-panel concurrency.

Recommended starting point: leave defaults unless ingestion latency or query contention is visible. Increase gradually and monitor database busy states.

**Section sources**
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)

### Probe Concurrency and Memory Allocation

The probe’s interaction with meow-rs is constrained by several design choices:

- The meow-rs template defines 16 measurement lanes, matching the maximum supported `[network].speed_concurrency` value.
- Each lane reserves a mixed-listener socket; unused lanes cost an idle socket but not a full connection.
- The probe pinning concurrency holds that many simultaneous kernel listeners during speed measurements.
- With 256 MB memory limits on the meow container, 16 lanes are already generous. Use fewer lanes for smaller proxy lists or tighter memory budgets.
- Adjust `[network].speed_concurrency` downward when expected proxy counts are small, reducing parallel bandwidth tests, kernel listener allocation, and outbound bandwidth pressure.

```mermaid
flowchart TD
    Proxies["Proxy list size"] --> Small["Small list (< ~100)"]
    Proxies --> Medium["Medium list (~100–1,000)"]
    Proxies --> Large["Large list (> ~1,000)"]

    Small --> LowConcurrency["Lower speed_concurrency<br/>e.g., 4–8"]
    Medium --> MediumConcurrency["Default or moderate concurrency<br/>~8–12"]
    Large --> HighConcurrency["Higher concurrency<br/>up to 16"]

    LowConcurrency --> LessBandwidth["Fewer parallel T2 downloads"]
    MediumConcurrency --> Balanced["Balanced throughput vs resource use"]
    HighConcurrency --> MoreBandwidth["Aggressive testing,<br/>higher bandwidth use"]
```

[No diagram sources needed since this workflow is conceptual guidance derived from measured constraints in the repository.]

Adjust related knobs alongside concurrency:

- `network.speed_bytes`: size of each bandwidth payload. Larger payloads increase per-test accuracy but consume more bandwidth.
- `network.speed_time_ceiling_secs`: maximum duration of a speed test. Higher ceilings help slow proxies but reduce probe cycle frequency.
- `network.speed_interval_secs`: minimum interval between global retests. Smaller intervals refresh metrics faster but generate more test traffic.

### Server Resource Limits

The server receives:

| Limit | Default | Suggested Adjustment |
|---|---:|---|
| Memory | 512 MB | Increase if profiles or caches hold large snapshots |
| CPUs | 1 | Increase if many sources ingest concurrently |
| Processes | 256 | Increase if source concurrency or export loads grow |
| PidsLimit | 256 | Reflect actual worker/thread scaling |

These limits are applied at the Compose level for all three services, with slightly lower defaults for the probe and meow service.

### Source Fetch Parallelism

Source fetching uses a per-process concurrency cap. For repositories with dozens of source URLs per feed:

- Avoid blindly raising `fetch.max_concurrency`; feeds often rate-limit at high levels.
- Prefer fewer highly concurrent fetches with appropriate timeouts and retries.
- Keep the agent identity aligned with source policies.

### Disk and Log Rotation

Logging is configured with rotating JSON-file drivers capped at 50 MB and 3 files. This protects the host from accumulating logs indefinitely. Increase the limit only if diagnostic retention requirements justify extra disk usage.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/config.yaml.template](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template)
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)

## Troubleshooting Guide

### Permission Errors on Mounted Volumes

#### Symptoms

- Server or probe reports inability to open SQLite or app.toml.
- Meow fails when creating directories or opening its configuration.
- Errors mention non-root users, uid/gid mismatches, or permission denied on `/app/data`, `/shared/geo`, `/shared/meow`, or `/app/config`.

#### Causes

- The host directory ownership does not align with container uid/gid 999 (fumox) or 998 (meow).
- SELinux, AppArmor, or Podman/rootless permissions block access.
- The volume was created under a different Compose project.
- The admin settings editor is trying to write `./config` but you intended a read-only deployment.

#### Resolution

- Use named volumes (`fumox-data`, `fumox-geo`, `fumox-meow`) when possible; Docker/Podman manages permissions internally.
- If binding host directories, ensure the host user maps to uid 999 for the fumox-related paths or adjust the container user to match your setup consistently.
- For Podman rootless setups, verify that bind mounts preserve write semantics under the rootless user context.
- Use `FUMOX_CONFIG_ACCESS=ro` when you want the admin settings editor permanently disabled.
- Remove stale or cross-project volumes only if you have no existing production SQLite or GeoLite2 data.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)

### Missing or Stale GeoLite2 Databases

#### Symptoms

- Health output shows geo as off, missing, or degraded.
- Logs mention failed or blocked downloads.
- Country enrichment does not populate.

#### Resolution

1. Verify `/shared/geo` is writable by the server user.
2. Check outbound HTTPS access to the configured MMDB mirrors.
3. Confirm `FUMOX_GEO__DB_DIR` is `/shared/geo` or matches `[geo].db_dir`.
4. Copy valid MMDB files manually into `server:/shared/geo/` if mirrors are unavailable.
5. Inspect `app.toml` `[geo]` section for auto-download settings, mirror URLs, and `sha256` pins.
6. Remember the download is best-effort; geo enrichment is an optional enhancement, not a startup blocker.

The implementation enforces download time limits, maximum byte sizes, redirect restrictions, and metadata markers. A partial file is discarded, and the failure retries on the next restart.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [crates/fumox-server/src/geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)

### Firewall Conflicts

#### Symptoms

- The server starts but `/healthz`, `/sub`, or `/src` cannot be reached from outside the host.
- Port conflicts prevent container startup.
- The admin panel is unreachable from other hosts.
- The probe cannot dial source addresses or meow’s controller.

#### Resolution

1. Ensure the firewall allows inbound traffic to the chosen `FUMOX_PUBLIC_PORT` and `FUMOX_ADMIN_PORT`.
2. Keep `FUMOX_ADMIN_BIND` set to `127.0.0.1` unless you intentionally expose the admin interface.
3. Place a reverse proxy in front of 8080/8081 for HTTPS, domain pinning, SSL/TLS, and optional IP allowlists.
4. Do not publish meow’s port 9090 to the host; access should remain inside the `meow` network.
5. For cloud firewalls or container-native networking, also allow outbound traffic from the containers to source hosts, proxy backends, and test endpoints.
6. When configuring a trusted reverse proxy, fill `[server] trust_proxy_ips`, `trust_proxy_header`, and both server/admin `allowed_hosts` as documented in the compose comments and application reference.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [app.toml](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/reference/app.toml)

### Image Pull Failures

#### Symptoms

- `docker compose up` fails with a manifest pull error.
- The message mentions unsupported platform, registry authentication, or digest mismatch.
- Meow build fails with an unknown architecture or missing sha256.

#### Resolution

1. Confirm the container engine supports the target image manifest format.
2. Pull manually for diagnostics:

   ```sh
   docker pull ghcr.io/viktor45/fumox@sha256:<digest>
   docker pull ghcr.io/viktor45/fumox-meow@sha256:<digest>
   ```

3. For multi-architecture builds with the meow wrapper, set `TARGETARCH` or use `docker buildx build --platform linux/amd64` or `linux/arm64`.
4. When building locally, make sure `MEOW_SHA256_AMD64` and `MEOW_SHA256_ARM64` correspond to the selected `MEOW_VERSION`.
5. If CI or offline builders are involved, prepull the images and tags them to local names before running Compose.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker-compose.build.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)

### Service Startup Ordering Issues

#### Symptoms

- The probe connects to the database before migrations finish.
- The probe cannot reach meow’s controller on first T2 batch.
- Meow starts but its controller configuration does not appear.

#### Resolution

- Verify health checks are running: server and meow declare health checks with `interval`, `timeout`, `retries`, and `start_period`.
- Inspect individual service health:

  ```sh
  docker compose ps
  docker inspect <container-id> | grep -i health
  ```

- Check startup logs:

  ```sh
  docker compose logs -f server
  docker compose logs -f probe
  docker compose logs -f meow
  ```

- The compose file explicitly uses `condition: service_healthy`, so restarting all services after a failed boot usually resolves transient startup races.
- If the problem persists, confirm that the shared volumes are not corrupted and that the meow controller is listening on port 9090 internally.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

### Admin Panel Login Problems

#### Symptoms

- Login returns repeatedly to the login page.
- Browser console shows a dropped `Secure` cookie.
- Requests show the admin logged in event followed by a redirect loop.

#### Resolution

1. If accessing over plain `http://127.0.0.1:8081/admin`, set `FUMOX_ADMIN__SECURE_COOKIES=false`.
2. If exposed behind HTTPS, enable `FUMOX_ADMIN__SECURE_COOKIES=true` and terminate TLS at a proxy that presents proper headers.
3. Regenerate `FUMOX_ADMIN__TOKEN` if lost; rotating the token invalidates existing sessions.
4. Confirm the admin port is reachable:

   ```sh
   curl -s http://127.0.0.1:8081/admin/login
   ```

5. Review admin login and redirect logs inside the server container.

**Section sources**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)

### Graceful Shutdown Behavior

Fumox’s containerized services follow standard Unix signals:

- The meow-rs container uses `tini` as PID 1, forwarding signals to the underlying kernel process.
- The main server and probe binaries implement graceful shutdown paths that flush pending work where applicable.
- Compose uses `restart: unless-stopped`, so controlled shutdowns do not trigger infinite restart loops unless the process crashes repeatedly.

When stopping the stack:

```sh
docker compose down
```

The default Docker/Podman stop timeout is generally sufficient. If scheduled ingestion or large probe batches are mid-flight, consider a longer stop timeout:

```sh
docker compose down --timeout 30
```

Avoid repeated `SIGKILL` cycles; rapid forced restarts can cause SQLite lock contention and delayed recovery. Let the health checker validate stability after each restart.

**Section sources**
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [scripts/smoke-down.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh)

## Conclusion

The Fumox Docker Compose stack provides a production-oriented baseline: pinned immutable images, non-root execution, capability drops, read-only roots, explicit resource limits, rotated logging, and separation of duties across server, probe, and meow-rs. The most critical operational concerns are:

- Always set `FUMOX_ADMIN__TOKEN` and `FUMOX_MEOW__API_TOKEN`.
- Keep `FUMOX_ADMIN__SECURE_COOKIES` aligned with the transport used to reach the admin panel.
- Store SQLite data in `fumox-data` and GeoLite2 files in `fumox-geo`; do not put MMDB files in `./config`.
- Keep the meow-rs controller unreachable from the host and the admin panel.
- Tune connection pools, source concurrency, and probe bandwidth concurrency conservatively for your proxy list size.
- Validate deployments with `/healthz`, the admin login page, and the Smoke helper scripts.