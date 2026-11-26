# Deployment

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [Dockerfile](https://github.com/viktor45/fumox/blob/main/Dockerfile)
- [docker/README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)
- [docker/nginx/nginx.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf)
- [docker/nginx/templates/default.conf.template](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template)
- [docker/nginx/resolver-compose.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf)
- [docker/nginx/resolver-podman.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf)
- [docker/meow/config.yaml.template](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template)
- [docker/meow/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile)
- [docker/quadlet/fumox.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod)
- [docker/quadlet/fumox-worker.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod)
- [docker/quadlet/fumox.env.example](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example)
- [docker/quadlet/fumox-admin.env.example](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example)
- [docker/quadlet/fumox-server.container](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container)
- [docker/quadlet/fumox-probe.container](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container)
- [docker/quadlet/fumox-meow.container](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container)
- [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume)
- [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)
- [docker/quadlet/fumox-meow.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume)
- [docker/kube/fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [scripts/smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
- [scripts/container-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh)
- [scripts/nginx-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh)
- [scripts/kube-coldstart-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh)
- [scripts/meow-controller-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Deployment Environments](#deployment-environments)
3. [Docker Compose Orchestration](#docker-compose-orchestration)
4. [Networks and the meow-rs Health Checker](#networks-and-the-meow-rs-health-checker)
5. [Production Hardening with Nginx Reverse Proxy](#production-hardening-with-nginx-reverse-proxy)
6. [Podman systemd Quadlet Units](#podman-systemd-quadlet-units)
7. [Kubernetes-Compatible Manifests](#kubernetes-compatible-manifests)
8. [Single-Binary Runtime](#single-binary-runtime)
9. [Startup Validation Through Smoke Scripts](#startup-validation-through-smoke-scripts)
10. [Troubleshooting](#troubleshooting)
11. [Performance and Scaling Considerations](#performance-and-scaling-considerations)
12. [Conclusion](#conclusion)

## Introduction

Fumox is a subscription aggregation service that fetches proxy lists from many sources, filters them through a configurable pipeline, runs health checks, and serves clean subscriptions over HTTP. A production deployment usually consists of three cooperating processes:

| Process | Role | Default port(s) | Persistence or secret exposure |
|---|---|---:|---|
| `fumox-server` | Fetches sources, applies pipelines, stores data in SQLite, serves public subscriptions and the admin panel. | 8080 (public), 8081 (admin, loopback-only by default) | Writes to `/app/data` and optionally `/app/config`. |
| `fumox-probe` | Background health checker that performs T1 TCP/TLS checks and drives the meow-rs kernel for T2 tunnel checks. | None | Reads app configuration and database; writes probe results and shared meow configuration. |
| `meow-rs` | External mihomo-compatible proxy kernel used only as a measurement engine. The Fumox process does not install it. | 9090 (internal REST API) | Shared configuration under `/shared/meow`; controller discovery data on a tmpfs when configured. |

The repository ships multiple deployment options. Docker Compose is the default. Podman/systemd quadlets, Kubernetes-style manifests for `podman kube play`, an optional Nginx TLS reverse proxy, and direct single-binary execution are all maintained alongside the same runtime contracts.

```mermaid
graph TB
    Client["Proxy clients<br/>HTTP /sub/{id}"] --> Public["fumox-server :8080"]
    AdminBrowser["Admin browser<br/>localhost:8081"] --> AdminListener["fumox-server :8081"]
    Public --> DB["SQLite (WAL)<br/>/app/data"]
    AdminListener --> DB
    Probe["fumox-probe"] <--> DB
    Probe --> MeowAPI["meow-rs REST API :9090"]
    Probe --> MeowConfig["/shared/meow/meow.yaml"]
    MeowKernel["meow-rs kernel"] <--> MeowConfig
```

**Diagram sources**
- [docker-compose.yml:28-61](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L28-L61)
- [docker-compose.yml:201-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L272)
- [crates/fumox-server/src/main.rs:66-172](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L66-L172)

No additional source analysis is required for this overview beyond the files already cited above.

## Deployment Environments

| Environment | Recommended file(s) | Best for |
|---|---|---|
| Docker Compose | [`docker-compose.yml`](https://github.com/viktor45/fumox/blob/main/docker-compose.yml) | Local machines, CI, and straightforward host orchestration. Works with `docker compose`, `podman-compose`, and `podman compose`. |
| Podman systemd | `docker/quadlet/*.container`, `*.volume`, `*.pod` | Native Linux deployments managed by `systemctl --user`. |
| Kubernetes-style | `docker/kube/fumox-pod.yaml` + `docker/kube/fumox.kube` | Operators who prefer Pod manifests or want `podman kube play`. |
| Nginx front | `docker/nginx/*` | HTTPS termination, HSTS, ACME challenges, masked export-token logging. |
| Direct binary | `cargo run -p fumox-server` and `cargo run -p fumox-probe` | Source-only deployments without containers. |
| Smoke verification | `scripts/smoke-up.sh`, `container-smoke.sh`, `nginx-smoke.sh`, `kube-coldstart-smoke.sh`, `meow-controller-smoke.sh` | Validating a build, container, nginx front, pod layout, or kernel authentication. |

The default stack pins images by digest rather than mutable tags. The README’s Quick Start uses the prebuilt GHCR images first, while `docker-compose.build.yml` (not listed here because its location is defined by compose include semantics) replaces them with locally compiled binaries when `--build` is passed.

**Section sources**
- [README.md:9-43](https://github.com/viktor45/fumox/blob/main/README.md#L9-L43)
- [docker/README.md:1-18](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L18)
- [docker-compose.yml:28-53](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L28-L53)

## Docker Compose Orchestration

### Services

Compose starts one server, one probe, and one meow-rs instance:

- **server**: the main Fumox application behind tini. It exposes the public subscription port and loopback-only admin panel. Its built-in healthcheck calls `fumox-server --health-check`, which runs schema migrations before binding listeners so a healthy response means the database schema is current.
- **probe**: starts after both the server and meow services report ready. It connects to meow-rs on the dedicated `meow` network at `meow:9090`, renders `meow.yaml` into `/shared/meow/meow.yaml`, and updates proxy status in the shared SQLite volume.
- **meow**: renders its bootstrap configuration template into a tmpfs, binds an unauthenticated-by-design-but-secret-gated REST API, and keeps the generated config exchange volume group-writable so the probe and kernel can share it regardless of which created it first.

```mermaid
sequenceDiagram
    participant Docker as "Orchestrator"
    participant Server as "fumox-server"
    participant Probe as "fumox-probe"
    participant Meow as "meow-rs"
    
    Docker->>Server: start
    Server->>Server: connect pool and migrate
    Server-->>Docker: healthcheck returns 200
    Docker->>Probe: start after server+meow healthy
    Probe->>Meow: reach external-controller on meow:9090
    Probe->>Probe: render meow.yaml to /shared/meow
    Probe-->>Server: update probes in shared SQLite
```

**Diagram sources**
- [docker-compose.yml:97-180](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L97-L180)
- [docker-compose.yml:201-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L272)
- [crates/fumox-server/src/main.rs:93-113](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L93-L113)

### Required Volumes

| Volume | Container path | Written by | Purpose |
|---|---|---|---|
| `fumox-data` | `/app/data` | server, probe | SQLite database and WAL/SHM scratch files under `/tmp`. |
| `fumox-geo` | `/shared/geo` | server | GeoLite2 `.mmdb` databases downloaded or provided by the operator. |
| `fumox-meow` | `/shared/meow` | probe writes, meow reads | Generated Clash-format probe configuration exchanged at startup and on hot reload. |
| Bind mount `./config` | `/app/config` | server (rw), probe (ro) | Application TOML configuration; optional for editing through the admin UI. |

Named volumes avoid mixing project-scoped data. The smoke script deliberately avoids making the host bind-mounted config writable during testing so the disposable stand cannot overwrite the main deployment's `app.toml`.

**Section sources**
- [docker-compose.yml:28-53](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L28-L53)
- [docker-compose.yml:104-110](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L104-L110)
- [docker-compose.yml:229-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L229-L272)
- [scripts/smoke-up.sh:1-54](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L54)

### Environment Variables

Compose explicitly supplies the following critical variables:

| Variable | Default or override | Meaning for deployment |
|---|---|---|
| `FUMOX_CONFIG` | `/app/config/app.toml` | Path inside the container for the TOML file that the orchestrator must have already mounted. |
| `FUMOX_ADMIN__TOKEN` | Required from `.env` | Disables the panel without a real value; placeholder values are rejected when bound outside localhost. |
| `FUMOX_ADMIN__SECURE_COOKIES` | `true` unless the variable exists and is empty | Enables `Secure` cookies for HTTPS frontends; set to `false` for plain HTTP loopback access. |
| `FUMOX_GEO__DB_DIR` | `/shared/geo` | Forces GeoLite2 databases out of the config directory and into the geo volume. |
| `FUMOX_MEOW__API_TOKEN` | Required from `.env` | Bearer token presented by the probe to the meow controller. |
| `FUMOX_MEOW__API_ADDR` | `meow:9090` | DNS name resolved on the internal `meow` network. |
| `FUMOX_MEOW__CONFIG_PATH` | `/shared/meow/meow.yaml` | Exact path rendered by the probe and read by the kernel. |
| `FUMOX_PUBLIC_PORT` | `8080` | Published subscription endpoint port. |
| `FUMOX_ADMIN_BIND` | `127.0.0.1` | Keeps the admin panel off the host by default. |
| `FUMOX_ADMIN_PORT` | `8081` | Published admin panel port; still gated by bind address. |
| `FUMOX_ADMIN__ALLOW_PRIVATE_URLS` | `false` | SSRF guard; enable only for trusted local test setups. |
| `FUMOX_MEOW__TEST_URL` | `https://www.gstatic.com/generate_204` | T2 tunnel test endpoint; change if blocked. |
| `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS` | `false` | Disable probe-side SSRF guards only for isolated test networks. |

Do not add MaxMind databases to `./config`. Because the image defaults `FUMOX_DATABASE__PATH=/app/data/fumox.db` and sets `FUMOX_ADMIN__BIND=0.0.0.0:8081`, the important runtime paths are already covered by the volumes. The environment overrides anything `[geo].db_dir` in `app.toml` would otherwise provide.

**Section sources**
- [docker-compose.yml:75-110](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L75-L110)
- [docker-compose.yml:136-179](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L136-L179)
- [docker-compose.yml:229-255](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L229-L255)
- [Dockerfile:201-239](https://github.com/viktor45/fumox/blob/main/Dockerfile#L201-L239)

## Networks and the meow-rs Health Checker

The compose stack intentionally splits visibility:

| Network | Purpose | Reachable components |
|---|---|---|
| `default` | Public inbound traffic and outbound internet access for fetching sources and downloading GeoLite2 databases. | server, probe, meow. |
| `meow` | Internal communication between the probe and the kernel's REST API. | probe → meow:9090 only. |

The `meow` network exists specifically so the server cannot reach the controller, even though the server also mounts the same application configuration and data directories. The meow container itself needs the default outbound network because it dials proxies under test and the configured test URL.

The controller secret has two sides:

1. The meow entrypoint refuses to start without `FUMOX_MEOW__API_TOKEN`.
2. The kernel rejects every controller request whose `Authorization` header does not present the expected bearer token.

This means an unauthenticated attacker with network access to the listener cannot rewrite the proxy configuration, and the compose stack never publishes port 9090 to the host.

```mermaid
flowchart TD
    Default["Default network"] --> Server["server"]
    Default --> Meow["meow-rs"]
    MeowNet["meow network"] --> Probe["probe"]
    Probe --> MeowNet
    MeowNet --> Meow
    Default -.->|"unpublished :9090"| Meow
```

**Diagram sources**
- [docker-compose.yml:201-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L272)
- [docker/meow/Dockerfile:119-143](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile#L119-L143)
- [docker/meow/config.yaml.template:1-43](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template#L1-L43)

**Section sources**
- [docker-compose.yml:136-179](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L136-L179)
- [docker-compose.yml:237-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L237-L272)
- [scripts/meow-controller-smoke.sh:34-66](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L34-L66)
- [docker/meow/config.yaml.template:35-47](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template#L35-L47)

## Production Hardening with Nginx Reverse Proxy

### When to Use It

Use the optional Nginx container when you need:

- HTTPS termination for public subscriptions and the admin panel.
- Strict Transport Security headers.
- Port 80 handling for ACME webroot mode while keeping everything else redirected to HTTPS.
- Host-header normalization.
- Masked access logs that do not write raw `/export/alive` and `/export/ready` tokens.
- Separate buffering and timeout behavior for the admin event stream versus ordinary requests.

The Fumox admin panel should still be considered sensitive. Behind nginx it remains reachable at `https://<host>/admin`, but TLS termination alone does not remove the login token requirement.

### Image Variants and Resolver Configuration

Two nginx images exist, selected at build time:

| Variant | Upstream addressing | Resolver |
|---|---|---|
| `compose` | Service names such as `server:8080` | Uses Docker embedded DNS `127.0.0.11` with `ipv6=off`. |
| `podman` | Literal loopback addresses such as `127.0.0.1:8080` | Empty resolver; no dynamic resolution needed. |

For the compose flavor, the resolver prevents nginx from failing during startup races when the upstream container is not yet registered, and re-resolves per request because `proxy_pass` is assigned to a variable.

```mermaid
sequenceDiagram
    participant Browser as "Client"
    participant Nginx as "Nginx TLS front"
    participant Server as "fumox-server"
    
    Browser->>Nginx: GET /sub/id
    Nginx->>Nginx: normalize Host via $fumox_host
    Nginx->>Server: proxy Pass with X-Forwarded-*
    Server-->>Nginx: 200 + subscription
    Nginx-->>Browser: 200 + subscription
    
    Note over Nginx: Access log uses masked URI,<br/>error_log elevated to crit for export endpoints
```

**Diagram sources**
- [docker/nginx/nginx.conf:1-47](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L1-L47)
- [docker/nginx/templates/default.conf.template:1-45](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L1-L45)

**Section sources**
- [docker/nginx/nginx.conf:1-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L1-L106)
- [docker/nginx/templates/default.conf.template:1-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L1-L147)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)

### SSL Termination Guidance

Mount certificates to `/certs/fullchain.pem` and `/certs/privkey.pem` using the standard Let's Encrypt layout. Important defaults:

- Only `TLSv1.2` and `TLSv1.3`.
- ECDHE-based ciphers, server-preference disabled, session cache enabled, session tickets off.
- HSTS enabled.
- ACME challenge served on port 80 without redirect.
- All other HTTP requests return `301 https://`.
- Certificate renewal is supported by replacing the files and sending `SIGHUP` to the container.

The smoke test verifies certificate replacement and reloading by checking that the served SHA-256 fingerprint changes after signal delivery.

When behind this frontend, configure Fumox to trust the proxy IP range and the `X-Forwarded-*` family. Otherwise, per-IP rate limiting counts the nginx container's own IP once for all clients, generated links may remain `http`, and the deployed hostname allowlist cannot protect against crafted hosts.

Required host-side settings:

| Setting section | Keys | Why |
|---|---|---|
| `[server]` | `trust_proxy_ips`, `trust_proxy_header`, `allowed_hosts` | Correct remote IP rate limiting and subscription link generation. |
| `[admin]` | Same three keys | Correct admin panel behavior and `/export` URLs produced from the panel. |

The canonical domain must appear on both `[server].allowed_hosts` and `[admin].allowed_hosts`.

**Section sources**
- [README.md:45-97](https://github.com/viktor45/fumox/blob/main/README.md#L45-L97)
- [docker/nginx/templates/default.conf.template:36-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L36-L147)
- [docker/README.md:272-341](https://github.com/viktor45/fumox/blob/main/docker/README.md#L272-L341)
- [scripts/nginx-smoke.sh:60-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L60-L149)

## Podman systemd Quadlet Units

Quadlet units replace docker-compose semantics with explicit systemd unit definitions. The recommended setup splits processes across two pods so the untrusted kernel and its writable configuration can never reach the admin panel.

| Unit | Role |
|---|---|
| `fumox.pod` | Holds the server; publishes port 8080 publicly and 8081 on loopback. |
| `fumox-worker.pod` | Holds the probe and meow kernel; nothing is published to the host. |
| `fumox-server.container` | Runs `fumox-server`. |
| `fumox-probe.container` | Runs `fumox-probe` against loopback `127.0.0.1:9090`. |
| `fumox-meow.container` | Runs the meow-rs kernel with its controller bound inside the worker pod. |
| `fumox-data.volume`, `fumox-geo.volume`, `fumox-meow.volume` | Named volumes owned by uid/gid 999. |

The quadlet approach reads secrets from per-user systemd environment files rather than a shared `.env`:

| File | Audience | Secrets contained |
|---|---|---|
| `~/.config/fumox/fumox.env` | server, probe, meow | Controller secret, optional config path, test URL, probe SSRF flag. |
| `~/.config/fumox/fumox-admin.env` | server only | Admin token, secure-cookies flag, admin SSRF flag. |

Both files should be mode `0600`. The admin file is intentionally separated so probe defects cannot expose the admin token.

### Startup Semantics

| Aspect | Compose equivalent | Quadlet equivalent |
|---|---|---|
| Restart policy | `restart: unless-stopped` | `Restart=always`, `RestartSec=5` |
| Resource limits | `mem_limit`, `cpus`, `pids_limit` | `MemoryMax`, `CPUQuota`, `TasksMax` |
| Health check | `healthcheck` block | `HealthCmd` + interval/timeouts/retries |
| Config editability | Writable `./config` bind mount | `Volume=%h/fumox/config:/app/config:rw,z` |
| Read-only edits | Set `FUMOX_CONFIG_ACCESS=ro` | Remove `:rw` from the server volume |

Systemd waits for `network-online.target`, which on a rootless user session may be weak; daemons tolerate early start through backoff retries. For stricter ordering, pin the unit to the specific user-level network service your system provides.

```mermaid
graph TB
    Systemd["systemd user manager"] --> PodA["fumox-pod.service"]
    Systemd --> PodB["fumox-worker-pod.service"]
    PodA --> Server["fumox-server.container"]
    PodB --> ProbeC["fumox-probe.container"]
    PodB --> Kernel["fumox-meow.container"]
    Server --- DataVol["fumox-data.volume"]
    Server --- GeoVol["fumox-geo.volume"]
    ProbeC --- DataVol
    ProbeC --- MeowVol["fumox-meow.volume"]
    Kernel --- MeowVol
```

**Diagram sources**
- [docker/quadlet/fumox.pod:1-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L1-L35)
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)
- [docker/quadlet/fumox-server.container:1-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L1-L101)
- [docker/quadlet/fumox-probe.container:1-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L76)
- [docker/quadlet/fumox-meow.container:1-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L69)
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)

**Section sources**
- [docker/README.md:1-193](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L193)
- [docker/quadlet/fumox.pod:1-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L1-L35)
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)
- [docker/quadlet/fumox-admin.env.example:1-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example#L1-L35)
- [docker/quadlet/fumox.env.example:1-52](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example#L1-L52)
- [docker/quadlet/fumox-server.container:1-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L1-L101)
- [docker/quadlet/fumox-probe.container:1-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L76)
- [docker/quadlet/fumox-meow.container:1-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L69)
- [docker/README.md:455-461](https://github.com/viktor45/fumox/blob/main/docker/README.md#L455-L461)

## Kubernetes-Compatible Manifests

The repository ships a dual-Pod YAML suitable for `podman kube play`. It mirrors the compose and quadlet security posture rather than representing a scalable Kubernetes StatefulSet:

- The `fumox` Pod runs the server with readiness and liveness probes against `/healthz`.
- The `fumox-worker` Pod runs the probe next to the meow kernel on loopback `127.0.0.1:9090`.
- Both Pods drop capabilities, disable privilege escalation, run non-root as uid/gid 999, use a read-only root filesystem, apply the runtime default seccomp profile, and mount temporary storage for scratch data.
- SQLite persistence is backed by PersistentVolumeClaims; config is provided by a hostPath.
- Secrets are split: `fumox-env` contains the shared controller secret and optional probe flags; `fumox-admin` contains the admin token exclusively for the server.

Cold-start validation requires the PVCs to be owned by uid/gid 999 before the app containers start, because `podman kube play` does not apply the Pod `runAsUser` attribute to created volume roots. The coldstart smoke script creates named volumes, chowns them appropriately, applies minimal permissions to the host config directory, and asserts that neither container restarts during the initial migration window.

```mermaid
stateDiagram-v2
    [*] --> CreatingVolumes
    CreatingVolumes --> ChownData : "chown 999:999 /data"
    ChownData --> ChownGeo : "chown 999:999 /geo"
    ChownGeo --> ChownMeow : "chown 999:999 + chmod 0770 /meow"
    ChownMeow --> ApplyManifest
    ApplyManifest --> WaitingHealthz
    WaitingHealthz --> Running : "/healthz answered"
    Running --> [*]
```

**Diagram sources**
- [docker/kube/fumox-pod.yaml:1-136](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L136)
- [scripts/kube-coldstart-smoke.sh:77-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L77-L136)

**Section sources**
- [docker/kube/fumox-pod.yaml:1-200](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L200)
- [docker/README.md:201-266](https://github.com/viktor45/fumox/blob/main/docker/README.md#L201-L266)
- [scripts/kube-coldstart-smoke.sh:1-66](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L66)

## Single-Binary Runtime

When you skip containers entirely, there are two Rust binaries:

| Binary | Command pattern | Behavior |
|---|---|---|
| `fumox-server` | `cargo run -p fumox-server` | Default entrypoint. Serves subscriptions, background source refresh, scheduler, and admin panel. |
| `fumox-probe` | `cargo run -p fumox-probe` | Standalone health checker. Needs the same TOML configuration and database location. |

The image metadata confirms both binaries ship under `/usr/local/bin`, while the default command is `fumox-server`. In source builds, the quick start example compiles and runs them directly with Cargo.

A bare-machine deployment still needs:

- A writable SQLite directory (`/app/data` by image convention).
- A configuration file (`FUMOX_CONFIG` or the default `/app/config/app.toml`).
- An administrative token.
- If GeoLite2 enrichment is desired, either let the server download the databases into `FUMOX_GEO__DB_DIR` or place `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb` there.
- A separately deployed mechanism for HTTPS and host-header hardening, since the server defaults are tuned for a reverse-proxy-friendly environment.

The user guide notes that most successful subscription responses come from in-memory caches, so single-binary instances should size memory for cached profiles and query state rather than assuming every response touches disk.

**Section sources**
- [README.md:27-43](https://github.com/viktor45/fumox/blob/main/README.md#L27-L43)
- [Dockerfile:201-239](https://github.com/viktor45/fumox/blob/main/Dockerfile#L201-L239)
- [USERGUIDE.md:266-341](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L266-L341)
- [crates/fumox-server/src/main.rs:66-172](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L66-L172)

## Startup Validation Through Smoke Scripts

The repository includes five smoke scripts, each scoped to a deployment aspect. All fail fast when prerequisites are missing rather than silently succeeding.

### Full Smoke Stack

[`scripts/smoke-up.sh`](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh) brings up an isolated compose project (`fumox-smoke`) using:

- One generated random `FUMOX_ADMIN__TOKEN`.
- One generated random `FUMOX_MEOW__API_TOKEN`.
- Shifted host ports under `SMOKE_PUBLIC_PORT` and `SMOKE_ADMIN_PORT`.
- `SMOKE_BIND` for `127.0.0.1` by default.
- Local build images unless `--no-build` is passed.
- A read-only admin configuration mount to protect the host copy of `app.toml`.

It detects `docker`, `podman`, and `podman-compose`, validates port availability before starting, saves generated credentials with restrictive ownership, and prints container IDs plus restart counts so operators can distinguish “new healthy” from “crash-looping.”

### Container Image Sanity Check

[`scripts/container-smoke.sh`](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh) boots a standalone `fumox-server` container and verifies:

1. The data directory exists and is owned by uid 999.
2. `/healthz` answers within the timeout.
3. The SQLite database file is created inside the data mount.
4. Running against a read-only data mount fails predictably rather than hanging.

This fourth case protects against misconfigured deployments where the container appears alive but silently discards writes.

### Nginx Frontend Check

[`scripts/nginx-smoke.sh`](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh) runs the nginx image with self-signed certificates and verifies:

- `nginx -t` passes.
- Port 80 accepts requests.
- `/well-known/acme-challenge` does not redirect to HTTPS (webroot mode).
- Other HTTP requests redirect to HTTPS.
- TLS handshake succeeds on port 443.
- Raw export tokens never leak into access logs.
- Replacing certificates and sending `SIGHUP` causes the new certificate to be served.

### Kubernetes Cold Start Check

[`scripts/kube-coldstart-smoke.sh`](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh) validates the manifest flow end-to-end:

- Creates fresh isolated volumes for data, geo, and meow configuration.
- Prepares owner/group permissions.
- Applies modified Pod manifests with unique claims.
- Waits for `/healthz`.
- Confirms the probe is running.
- Asserts zero restarts for both containers during cold start.

### meow Controller Authentication Check

[`scripts/meow-controller-smoke.sh`](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh) validates the kernel’s security contract:

- Refuses to start without `FUMOX_MEOW__API_TOKEN`.
- Rejects requests without Authorization.
- Rejects requests with an incorrect bearer token.
- Accepts the correct secret.

```mermaid
flowchart TD
    Begin["Deploy target"] --> ImageSmoke{"Image smoke?"}
    ImageSmoke -->|Yes| RunContainer["Run server container with mounts"]
    RunContainer --> Healthz["Wait for /healthz"]
    Healthz --> DatabaseCheck["Verify fumox.db created"]
    ReadOnlyTest["Retry with read-only data mount"] --> FailsFast{"Container exits non-zero?"}
    FailsFast --> ImagePass["Image test passed"]
    
    ImageSmoke -->|No| NginxSmoke{"Nginx smoke?"}
    NginxSmoke -->|Yes| TestNginx["Validate config + TLS + ACME + log masking + reload"]
    TestNginx --> NginxPass["Nginx test passed"]
    
    ImageSmoke -->|No| KubeSmoke{"Kube smoke?"}
    KubeSmoke -->|Yes| PlayPod["Create volumes + apply manifest"]
    PlayPod --> ColdStart["No restarts during migration"]
    ColdStart --> KubePass["Coldstart test passed"]
    
    ImageSmoke -->|No| MeowSmoke{"meow smoke?"}
    MeowSmoke -->|Yes| AuthTest["Check secret enforcement"]
    AuthTest --> MeowPass["Authentication test passed"]
```

**Diagram sources**
- [scripts/smoke-up.sh:1-110](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L110)
- [scripts/container-smoke.sh:1-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L128)
- [scripts/nginx-smoke.sh:1-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L1-L149)
- [scripts/kube-coldstart-smoke.sh:1-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L136)
- [scripts/meow-controller-smoke.sh:1-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L120)

**Section sources**
- [scripts/smoke-up.sh:1-200](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L200)
- [scripts/container-smoke.sh:1-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L128)
- [scripts/nginx-smoke.sh:1-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L1-L149)
- [scripts/kube-coldstart-smoke.sh:1-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L136)
- [scripts/meow-controller-smoke.sh:1-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L120)

## Troubleshooting

### Container Will Not Start: Permission Issues

**Symptoms:** Crash on startup; `/app/data` or `/shared/meow` reported unwritable; SQLite errors; meow cannot read the generated config.

**Cause:** Containers run as non-root users, and named volumes receive their ownership from the volume creation path. The server/probe use uid 999 and gid 999; meow uses uid 998 and gid 999.

**Resolution:**

- In Docker Compose, ensure the named volumes are created by the same user account.
- For `podman kube play`, create PVCs manually first and run:
  - `chown 999:999 /data`
  - `chown 999:999 /geo`
  - `chmod 0770 /meow`
- For quadlet, rely on the shipped `*.volume` units that declare `User=999` and `Group=999`.
- Ensure the host bind mount containing `app.toml` is readable by uid 999.
- Keep the SQLite scratch directory writable; the stack mounts a tmpfs there instead of relying on a host `/tmp`.

Re-run the container image smoke script to verify whether the data mount behaves as intended.

**Section sources**
- [Dockerfile:151-181](https://github.com/viktor45/fumox/blob/main/Dockerfile#L151-L181)
- [Dockerfile:201-220](https://github.com/viktor45/fumox/blob/main/Dockerfile#L201-L220)
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)
- [scripts/container-smoke.sh:17-50](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L17-L50)
- [scripts/kube-coldstart-smoke.sh:48-76](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L48-L76)

### Missing or Expired GeoLite2 Databases

**Symptoms:** Warning about geo enrichment being disabled; queries succeed, but country information is absent.

**Behavior:** At startup, the server checks `[geo].db_dir`, downloads any missing `.mmdb` file newer than the stale threshold within the startup download budget, then begins serving. Older or corrupted files trigger download logic, while absence causes auto-disable with a warning.

**Resolution:**

- Verify `FUMOX_GEO__DB_DIR=/shared/geo`.
- Copy `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb` into the geo volume, not `./config`.
- Do not rely on `GeoLite2-Country.mmdb`; the server does not read it.
- If placing custom MaxMind files, keep canonical filenames and ensure they are readable by uid 999.
- To stop automatic downloads and supply your own license path instead, override `[geo].db_dir` in TOML and avoid the environment override.

**Section sources**
- [README.md:45-65](https://github.com/viktor45/fumox/blob/main/README.md#L45-L65)
- [docker-compose.yml:75-110](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L75-L110)
- [docker/quadlet/fumox-server.container:44-53](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L44-L53)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)

### DNS Resolution Failures After Reverse Proxy Change

**Symptoms:** Nginx starts but upstreams are unreachable; DNS lookup timeouts for compose service names; works locally but not in the container front.

**Resolution:**

- Compose flavor must include the resolver file pointing at `127.0.0.11`.
- Podman flavor must leave the resolver file empty, because upstreams are literal loopback addresses.
- Verify `FUMOX_UPSTREAM_PUBLIC` and `FUMOX_UPSTREAM_ADMIN` match the deployment variant.
- Confirm the chosen nginx build variant matches your orchestrator (`compose` vs `podman`).
- Check `/etc/nginx/conf.d/default.conf` after container startup if rendering issues are suspected.

```mermaid
flowchart TD
    BadUpstream["Upstream unreachable"] --> Flavor{"nginx built with compose or podman?"}
    Flavor -->|compose| CheckResolver["resolver points at 127.0.0.11"]
    Flavor -->|podman| CheckLoopback["upstreams are 127.0.0.1:8080/8081"]
    CheckResolver --> UpstreamFixed["Service name resolves"]
    CheckLoopback --> UpstreamFixed
```

**Diagram sources**
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)
- [docker/nginx/nginx.conf:69-91](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L69-L91)

**Section sources**
- [docker/nginx/nginx.conf:69-91](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L69-L91)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)
- [docker/README.md:299-341](https://github.com/viktor45/fumox/blob/main/docker/README.md#L299-L341)

### Port Conflicts

**Symptoms:** Compose fails to bind 8080 or 8081; smoke script reports an occupied port.

**Resolution:**

- Change `FUMOX_PUBLIC_PORT` and `FUMOX_ADMIN_PORT`.
- Use `SMOKE_PUBLIC_PORT` and `SMOKE_ADMIN_PORT` for smoke stands.
- Keep `FUMOX_ADMIN_BIND=127.0.0.1` unless you deliberately publish the admin listener through SSH or another secure channel.
- The smoke script scans `lsof` and `/proc/net/tcp{,6}` and refuses unsafe project names to avoid destroying unrelated compose data.

**Section sources**
- [scripts/smoke-up.sh:93-140](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L93-L140)
- [docker-compose.yml:108-110](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L108-L110)

### Unauthenticated meow Controller

**Symptoms:** meow container exits immediately, or controller endpoints reject unauthorized requests.

**Analysis:** This is expected and intentional. The meow entrypoint requires `FUMOX_MEOW__API_TOKEN`, and the controller enforces it per request. It must never be published to the host.

**Resolution:**

- Set `FUMOX_MEOW__API_TOKEN` to a secure random value.
- In compose, confirm `FUMOX_MEOW__API_ADDR=meow:9090` and that port 9090 is unpublishable.
- In quadlet/pod layouts, confirm `FUMOX_MEOW_API_BIND=127.0.0.1:9090`.
- Validate through the controller smoke script.

**Section sources**
- [docker/meow/config.yaml.template:35-47](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template#L35-L47)
- [docker/meow/Dockerfile:91-106](https://github.com/viktor45/fumox/blob/main/docker/meow/Dockerfile#L91-L106)
- [scripts/meow-controller-smoke.sh:34-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L34-L120)
- [docker-compose.yml:136-179](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L136-L179)

### Admin Panel Redirect Loop Over Plain HTTP

**Symptoms:** Logs show `admin logged in`, followed by permanent redirects to `/admin/login`.

**Cause:** `Secure` cookies cannot be delivered over plain HTTP. Compose defaults `FUMOX_ADMIN__SECURE_COOKIES=true`, which is appropriate only behind a TLS frontend.

**Resolution:**

- For `http://127.0.0.1:8081`, set `FUMOX_ADMIN__SECURE_COOKIES=false`.
- For HTTPS via nginx, keep it `true`.
- Remember that rotating the admin token flips the cookie security setting and invalidates active sessions.

**Section sources**
- [README.md:81-96](https://github.com/viktor45/fumox/blob/main/README.md#L81-L96)
- [docker-compose.yml:88-94](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L88-L94)
- [docker/README.md:139-167](https://github.com/viktor45/fumox/blob/main/docker/README.md#L139-L167)

### Migration Race or Locked Database

**Symptoms:** Slow startup; transient SQLite lock warnings; cold-start retries.

**Expected behavior:** Both server and probe apply the schema on startup. SQLite serializes writers; the loser backs off until the lock is free. Compose gates the probe on server healthiness to reduce the window; quadlet and pod variants do not need that gate because the probe tolerates database readiness through retries.

**Resolution:**

- Wait for `service_healthy` (compose) or liveness probes (quadlet/kube).
- Avoid killing both containers simultaneously during upgrades.
- Back up the database before upgrading versions because migrations run inline with the running process.

**Section sources**
- [docker-compose.yml:111-179](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L111-L179)
- [docker/README.md:209-239](https://github.com/viktor45/fumox/blob/main/docker/README.md#L209-L239)
- [docker/README.md:401-432](https://github.com/viktor45/fumox/blob/main/docker/README.md#L401-L432)

## Performance and Scaling Considerations

### CPU Allocation

| Component | Compose limit | Quadlet limit | Rationale |
|---|---:|---:|---|
| Server | `cpus=1.0` | `CPUQuota=100%` | Serves subscriptions, admin UI, scheduler, and background fetch reconciliation. |
| Probe | `cpus=0.5` | `CPUQuota=50%` | Samples proxy health and generates kernel configurations. |
| meow | `cpus=0.75` | `CPUQuota=75%` | Performs T2 tunnel measurements against untrusted proxy destinations. |

These limits correspond to the resource requests/limits declared in the kubectl-style manifests.

### Memory Allocation

| Component | Limit | Notes |
|---|---:|---|
| Server | 512 MiB | Subscription caching, admin state, scheduler, fetch backlog, and Geo resolver. |
| Probe | 256 MiB | Health queue, batch state, and probe result history. |
| meow | 256 MiB | Measurement lanes and ephemeral proxy connections. |
| nginx | Not pinned by default | Tune `worker_connections` if scaling independently. |

The meow kernel uses 16 ephemeral measurement listeners with `port: 0`, giving the probe enough concurrency slots to exercise a realistic subset of proxies without exposing fixed ports.

### Connection Pools and Caching

- All components share one SQLite database in WAL mode. Writers serialize at the database layer; the probe backs off on locks rather than aborting.
- Fumox maintains in-memory caches so most subscription requests are served without reading the database per request. Cached data refreshes lazily when stale.
- The nginx front builds a new connection per proxied request when using variable `proxy_pass`; upstream connection pooling is therefore not enabled. This is harmless for periodic client pulls but matters at scale.
- Query-level connection pools exist internally; the server health check runs migrations before binding listeners, minimizing race pressure.

```mermaid
flowchart TD
    Request["GET /sub/{id}"] --> CacheHit{"Cache hit?"}
    CacheHit -->|Yes| ServeCached["Return cached payload"]
    CacheHit -->|No| BuildSubscription["Build profile pipeline"]
    BuildSubscription --> MaybeCache["Serve stale while rebuilding cache"]
    MaybeCache --> Done["Response served"]
```

**Diagram sources**
- [USERGUIDE.md:156-210](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L156-L210)
- [crates/fumox-server/src/main.rs:140-172](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L140-L172)

**Section sources**
- [docker-compose.yml:186-198](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L186-L198)
- [docker-compose.yml:257-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L257-L272)
- [docker/quadlet/fumox-server.container:85-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L85-L101)
- [docker/quadlet/fumox-probe.container:61-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L61-L76)
- [docker/quadlet/fumox-meow.container:60-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L60-L69)
- [docker/kube/fumox-pod.yaml:83-136](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L83-L136)
- [USERGUIDE.md:156-210](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L156-L210)
- [docker/nginx/nginx.conf:74-91](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L74-L91)
- [docker/meow/config.yaml.template:49-118](https://github.com/viktor45/fumox/blob/main/docker/meow/config.yaml.template#L49-L118)

### Scaling Guidance

- Scale nginx horizontally behind an external load balancer. Each instance terminates TLS and forwards to the same backend.
- Scale Fumox servers vertically rather than sharing the same SQLite volume, because SQLite is the authoritative store and is optimized for single-primary usage.
- Place workers and nginx closer to the backend to minimize cross-region latency for proxy dialers and GeoLite2 operations.
- Tune nginx `worker_processes` and `worker_connections` if it becomes the bottleneck; monitor TIME_WAIT on the Fumox listener side because every forwarded request opens a new connection when upstream pooling is disabled.
- Monitor the meow controller's test URL reliability; a globally blocked test endpoint can make all T2 verifications look like engine unavailability.
- Rotate large feeds gradually if outbound bandwidth or rate-limit policies become a concern.
- Enable structured JSON logging and rotate logs through the orchestrator; Docker Compose defaults json-file drivers to 50 MB per file, max 3 rotated files.

[No additional section sources needed because this subsection synthesizes constraints already cited above.]

## Conclusion

Fumox supports Docker Compose as the default deployment path, with native systemd quadlets, Kubernetes-compatible Pod manifests, an optional Nginx TLS front, and direct single-binary execution. Every deployment variant shares the same three-process model: a hardened server, a probe that owns lifecycle state, and a separately constrained meow-rs kernel.

For reliable operation:

1. Pin images by digest or immutable local tags.
2. Store the database in a named volume owned by uid/gid 999.
3. Put GeoLite2 `.mmdb` files under `/shared/geo`, not the config directory.
4. Set `FUMOX_ADMIN__TOKEN` and `FUMOX_MEOW__API_TOKEN`; never leave placeholders.
5. Configure reverse proxy trust headers and allowed hosts before exposing the public interface.
6. Enable HTTPS and set `FUMOX_ADMIN__SECURE_COOKIES=true` only behind TLS termination.
7. Validate with the appropriate smoke script before trusting logs or manual endpoints.
8. Size CPU and memory according to the documented limits, and treat nginx scaling separately from the single-writer SQLite backend.