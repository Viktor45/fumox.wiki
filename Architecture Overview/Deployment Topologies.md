# Deployment Topologies

<cite>
**Referenced Files in This Document**
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/quadlet/fumox.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod)
- [docker/quadlet/fumox-worker.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod)
- [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume)
- [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)
- [docker/quadlet/fumox-meow.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume)
- [docker/kube/fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml)
- [docker/kube/fumox.kube](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube)
- [docker/nginx/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile)
- [docker/nginx/templates/default.conf.template](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template)
- [docker/nginx/resolver-compose.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf)
</cite>

## Table of Contents
1. Introduction
2. Project Structure and Published Artifacts
3. Core Data Sharing Model
4. Supported Deployment Topologies
   1. Minimal Single-Container Image
   2. Docker Compose Composition
   3. Podman Quadlet Pods
   4. Kubernetes Pod Manifests
5. Networking and Port Map
6. Shared Volumes and Persistence
7. Health, Startup Order, and Probe Behavior
8. Scaling Notes
9. Backup Strategy
10. Topology Selection Checklist
11. Troubleshooting Guide
12. Conclusion

## Introduction
This document describes Fumox's supported deployment topologies and explains how each one wires the published server image, the fumox-probe process, the meow-rs proxy kernel, optional Nginx, and persistent volumes. It is aimed at operators who must choose between a zero-dependency single container, local composition or quadlet pods, and cluster-managed deployments.

Fumox has two main runtime responsibilities:
- The server exposes subscription endpoints and an admin panel while maintaining the SQLite database.
- The probe writes tunnel verdicts back into that same SQLite database and generates configuration for the meow-rs proxy kernel over its REST API.

The most important architectural constraint is the shared SQLite file: all mutating work (ingestion, health checks, profile/source updates, verdict writes) targets one database, so read-write capacity is not horizontally scalable.

## Project Structure and Published Artifacts
The repository ships three deployment families under `docker/`:
- A default `docker-compose.yml` describing server, probe, meow-rs, optional Nginx, and four volumes.
- A Quadlet section under `docker/quadlet/`, separating the server pod from the worker pod.
- Kubernetes manifests under `docker/kube/` designed for `podman kube play`.

The optional Nginx front lives under `docker/nginx/`. It is built as a separate image and is not pushed to GHCR; the Dockerfile explicitly documents local build usage behind published Fumox images.

```mermaid
graph TB
    Client["Client"] --> Nginx["Optional Nginx TLS Front"]
    Client --> Server["fumox-server<br/>Public + Admin"]
    Nginx --> Server
    Server["SQLite /app/data"] -- "shared volume" --> Probe["fumox-probe"]
    Probe["REST API :9090"] --> Meow["meow-rs kernel"]
    Probe["Config exchange<br/>/shared/meow"] -- "shared volume" --> Meow
    Server["GeoLite2<br/>/shared/geo"] -- "volume" --> GeoDB["mmdb files"]
```

**Diagram sources**
- [docker-compose.yml:15-88](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L15-L88)
- [docker/quadlet/fumox.pod:5-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L5-L26)
- [docker/quadlet/fumox-worker.pod:5-23](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L5-L23)
- [docker/kube/fumox-pod.yaml:7-17](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L7-L17)
- [docker/nginx/Dockerfile:9-27](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L9-L27)

**Section sources**
- [docker-compose.yml:1-30](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L30)
- [docker/nginx/Dockerfile:1-27](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L1-L27)

## Core Data Sharing Model
Fumox does not expose the SQLite database over TCP to consumers. Instead, the components interact with it through their own bindings inside the orchestrator network.

| Consumer | Purpose | Access target |
|---|---|---|
| fumox-server | Read and write ingestion results, health checks, profiles, sources, logs, migration state | `/app/data` mounted by both processes |
| fumox-probe | Read proxy lists and write probe verdicts, timestamps, speed traces | `/app/data`, same SQLite instance as the server |
| meow-rs | Reads generated config only | `/shared/meow` rendered by the probe |
| Optional Nginx | Reverse proxy and TLS termination | Public and admin HTTP(S) listeners on the server container |

This design means the probe never calls the server’s HTTP API for its core data path. Its HTTP contact is reserved exclusively for the meow-rs controller:
- `FUMOX_MEOW__API_ADDR` defaults to `meow:9090` in Docker Compose.
- In the Kubernetes manifest, it becomes `127.0.0.1:9090` because both containers run in the same pod.
- The probe renders `FUMOX_MEOW__CONFIG_PATH` (default `/shared/meow/meow.yaml`) and then tells meow-rs to reload it.

```mermaid
sequenceDiagram
    participant Probe as "fumox-probe"
    participant DB as "SQLite (/app/data)"
    participant Meow as "meow-rs (:9090)"
    participant Server as "fumox-server"
    
    Probe->>DB: Read proxy list
    Probe->>Meow: PUT /configs(meow.yaml)
    Meow-->>Probe: Success
    Probe->>DB: Write verdicts and timestamps
    Server->>DB: Read/write during ingestion and management
```

**Diagram sources**
- [docker-compose.yml:13-27](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L13-L27)
- [docker-compose.yml:109-175](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L109-L175)
- [docker/kube/fumox-pod.yaml:128-144](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L128-L144)

**Section sources**
- [docker-compose.yml:13-27](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L13-L27)
- [docker-compose.yml:109-175](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L109-L175)
- [docker/kube/fumox-pod.yaml:109-144](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L109-L144)

## Supported Deployment Topologies

### 1. Minimal Single-Container Setup
The published server image runs `fumox-server` directly. For a minimal deployment:
- Run the image without an orchestrator.
- Mount a host directory as `/app/data`; this holds the WAL-mode SQLite database.
- Mount the GeoLite2 databases separately if desired, using `FUMOX_GEO__DB_DIR=/shared/geo`.
- Expose port `8080` for subscription endpoints and optionally `8081` for the admin panel.
- Provide `FUMOX_ADMIN__TOKEN`; the admin endpoint refuses to start on non-loopback bindings with the placeholder token.

This topology is best when you need a zero-dependency single binary inside your environment and are willing to handle DNS, TLS, log rotation, backup, and security yourself.

Port behavior in this mode:
| Path | Default purpose |
|---|---|
| `8080` | Public subscription and source endpoints |
| `8081` | Admin panel |

Persistence paths:
| Container path | Content |
|---|---|
| `/app/data` | SQLite database |
| `/shared/geo` | MaxMind GeoLite2 `.mmdb` files |
| `/app/config` | `app.toml` configuration (writable by admin editor unless forced read-only) |

**Section sources**
- [docker-compose.yml:33-95](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L33-L95)
- [docker-compose.yml:27-39](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L27-L39)

### 2. Docker Compose Composition
The default `docker-compose.yml` coordinates:
- `server`: publishes public and admin ports.
- `probe`: reads and writes the shared database.
- `meow`: proxies T2 traffic and receives configuration updates.
- Optional Nginx: TLS front with ACME support.

Services and exposed ports:
| Service | Ports | Role |
|---|---|---|
| fumox-server | `8080`, `8081` (loopback-admin by default) | Subscription endpoints and admin panel |
| fumox-probe | None | Writes verdicts into the shared SQLite database |
| meow-rs | `9090` internal only | Controller used exclusively by the probe |
| Nginx | `80`, `443` (when enabled) | Reverse proxy and HTTPS front |

Startup ordering:
- The probe depends on server and meow being healthy.
- The compose file uses the server’s `fumox-server --health-check` endpoint, which waits until schema migrations have run before listening; this avoids the probe racing the server for index creation.

Nginx integration:
- The compose comment includes a frontend service template using `docker build -f docker/nginx/Dockerfile docker/nginx`.
- TLS certificates must be mounted read-only under `/certs` containing `fullchain.pem` and `privkey.pem`.
- With Nginx in front, the server’s public and admin ports can remain unpublished to the host because Nginx reaches them over the Compose network.

Database access rule repeated:
- Both `server` and `probe` mount `fumox-data:/app/data`.
- The probe never connects to the server’s HTTP API to persist probes; it opens the shared SQLite file.

**Section sources**
- [docker-compose.yml:1-39](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L39)
- [docker-compose.yml:33-95](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L33-L95)
- [docker-compose.yml:97-175](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L97-L175)
- [docker/nginx/Dockerfile:9-27](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L9-L27)

### 3. Podman Quadlet Pods
Quadlet separates Fumox into two systemd user units with explicit isolation.

#### `fumox.pod`: Server pod
Published ports:
| Host binding | Container port | Exposure |
|---|---:|---|
| `8080` | `8080` | Public listener |
| `127.0.0.1:8081` | `8081` | Loopback-only admin panel |

Security model:
- Nothing except the public and loopback admin ports is published.
- The comment explicitly states that no other networking is needed: server and probe communicate through SQLite, while probe and kernel communicate through the meow exchange volume.

#### `fumox-worker.pod`: Worker pod
Contains:
- `fumox-probe`
- `meow-rs`

Communication rules:
- `probe → meow` via `127.0.0.1:9090`.
- Config exchange via `/shared/meow`.
- Database sharing via `/app/data`.
- No direct network connection to the server pod is required.

Shared volumes are defined in Quadlet volume files:
| Volume | Purpose | Owner |
|---|---|---:|
| `fumox-data` | SQLite database | UID/GID `999` |
| `fumox-geo` | GeoLite2 `.mmdb` files, written by server only | UID/GID `999` |
| `fumox-meow` | Generated meow configuration | UID/GID `999` |

```mermaid
graph LR
    SubA["Pod `fumox`"]
    SubB["Pod `fumox-worker`"]
    Server["server :8080/:8081"]
    Probe["probe"]
    Meow["meow :9090"]
    Data["Volume `/app/data`"]
    Geo["Volume `/shared/geo`"]
    MeowVol["Volume `/shared/meow`"]
    
    SubA --> Server
    Server -.-> Data
    Server -.-> Geo
    SubB --> Probe
    Probe -.-> Data
    Probe --- Meow
    Probe -.-> MeowVol
    Meow -.-> MeowVol
```

**Diagram sources**
- [docker/quadlet/fumox.pod:5-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L5-L26)
- [docker/quadlet/fumox-worker.pod:5-23](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L5-L23)
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)

**Section sources**
- [docker/quadlet/fumox.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L1-L26)
- [docker/quadlet/fumox-worker.pod:1-23](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L23)
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)

### 4. Kubernetes Pod Manifests
The `fumox-pod.yaml` manifest follows the same split:
- `Pod fumox`: server with public and admin listeners.
- `Pod fumox-worker`: probe and meow-rs together.

Ports and readiness:
| Container | Port | Type |
|---|---:|---|
| server | `8080` | Public listener |
| server | `8081` bound to `127.0.0.1` | Loopback-only admin panel |
| meow-rs | `9090` | Internal controller only |

Liveness and readiness probe the `/healthz` endpoint on `8080`. Resource quotas mirror the compose settings: approximately `512 MiB` memory and `1` CPU for the server, and `256 MiB` memory with `0.5` CPU for the probe.

PVC-backed shares:
| Claim name | Mount path | Mutating side |
|---|---|---|
| `fumox-data` | `/app/data` | Server and probe |
| `fumox-geo` | `/shared/geo` | Server downloads and owns the mmdb files |
| `fumox-meow` | `/shared/meow` | Probe writes, meow reads |
| `config` | `/app/config` | Server writes `app.toml`; probe mounts read-only |

The manifest includes these important notes:
- Secrets should carry the admin token separately from the controller secret.
- The admin panel is intended for plain loopback access (`SECURE_COOKIES=false` when not terminated over TLS).
- Both containers apply the schema at startup; SQLite serializes concurrent writers and retries on lock contention rather than requiring an external initialization job.

Quadlet’s `.kube` unit delegates lifecycle to `systemd --user` and mirrors compose-style restart semantics:
- `Restart=always`
- `RestartSec=5`
- `KubeDownForce=true` removes created pods on stop, like `docker compose down` followed by `up`.

**Section sources**
- [docker/kube/fumox-pod.yaml:1-110](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L110)
- [docker/kube/fumox-pod.yaml:111-200](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L111-L200)
- [docker/kube/fumox.kube:1-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L1-L33)

## Networking and Port Map

### Container Port Matrix
| Component | Default port | Reachable from where? |
|---|---:|---|
| fumox-server public listener | `8080` | External clients; behind Nginx or via direct publish |
| fumox-server admin panel | `8081` | Loopback by default; restrict behind reverse proxy or SSH tunnel |
| fumox-probe | none | Does not publish ports |
| meow-rs | `9090` | Internal only; compose links probe to the `meow` network; Kubernetes keeps it in the pod |
| Optional Nginx | `80`, `443` | Internet-facing front |

### What Each Port Handles
| Port | Route | Operator concern |
|---|---|---|
| `8080` | `/sub/{id}`, `/src/{slug}`, `/export/...`, `/healthz` | Must protect export tokens |
| `8081` | Admin login, settings, pipeline, probes, proxies, sources, logs | Loopback by default; do not open to untrusted networks |
| `9090` | meow-rs REST controller | Never publish externally |
| `80` | ACME challenge and redirect to HTTPS | Only in front-end layer when using Nginx cert renewal |
| `443` | TLS termination and reverse proxy | Certificate and HSTS management |

**Section sources**
- [docker-compose.yml:63-93](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L63-L93)
- [docker/quadlet/fumox.pod:20-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L20-L26)
- [docker/kube/fumox-pod.yaml:57-82](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L57-L82)
- [docker/nginx/Dockerfile:67-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L67-L74)

## Shared Volumes and Persistence

### Volume Responsibilities
| Volume | Mounted as | Wrote-by | Consumed-by | Security note |
|---|---|---|---|---|
| `fumox-data` | `/app/data` | Server and probe | SQLite reader/writer pair | WAL-mode DB shared between processes |
| `fumox-geo` | `/shared/geo` | Server download | Geo provider layer | Not part of `./config`; environment variable outranks config |
| `fumox-meow` | `/shared/meow` | Probe config renderer | meow-rs kernel | Controller secrets stay out of this layout |
| `config` | `/app/config/app.toml` | Server admin editor | All containers read config | Server writable by default; probe always read-only |

### Why GeoLite2 Databases Are Separate
The documentation and manifests set `FUMOX_GEO__DB_DIR=/shared/geo`. This placement is deliberate: when the variable is set, the loader outranks `[geo].db_dir` in `app.toml`, meaning the `./config` directory is no longer scanned for databases. Operators supply `.mmdb` files directly to the geo volume rather than mixing them into application configuration.

```mermaid
flowchart TD
    Start["Application starts"] --> CheckEnv["Is FUMOX_GEO__DB_DIR set?"]
    CheckEnv -->|Yes| UseDir["Use /shared/geo"]
    CheckEnv -->|No| UseConfig["Use [geo].db_dir from app.toml"]
    UseDir --> Scan["Scan database directory"]
    UseConfig --> Scan
    Scan --> Loaded["Geo provider loaded"]
```

**Diagram sources**
- [docker-compose.yml:20-32](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L20-L32)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)

**Section sources**
- [docker-compose.yml:20-32](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L20-L32)
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)

## Health, Startup Order, and Probe Behavior

### Compose Health Gates
Compose waits for:
- The server to return success from `fumox-server --health-check`.
- The meow-rs controller to be reachable.
Only after both are healthy does the probe start its first batch workload. This prevents the probe from racing the server on large migration operations such as adding indexes.

### Kubernetes Liveness and Readiness
Both the server and worker contain probes against `/healthz`:
- Liveness controls whether the runtime considers the container alive.
- Readiness controls whether the pod receives traffic; the kube manifest applies them to the server container on port `8080`.

The Kubernetes manifest also notes that init containers cannot replace the compose health gate here: init containers run before application containers, so they would deadlock waiting for the server. Instead, SQLite serializes concurrent writers and retries when the lock is busy.

### Probe Communication Path
The probe:
1. Connects to the shared `/app/data` SQLite database.
2. Renders `FUMOX_MEOW__CONFIG_PATH`.
3. Calls the meow-rs REST controller configured by `FUMOX_MEOW__API_ADDR` with `FUMOX_MEOW__API_TOKEN`.
4. Persists probe verdicts and profiling fields directly back to SQLite.

It does **not** use the server’s `/admin`, `/sub`, or `/src` endpoints for this loop.

**Section sources**
- [docker-compose.yml:88-95](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L88-L95)
- [docker-compose.yml:109-148](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L109-L148)
- [docker/kube/fumox-pod.yaml:70-89](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L70-L89)
- [docker/kube/fumox-pod.yaml:1-17](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L17)

## Scaling Notes

### Horizontal Scaling Is Unsupported for the Primary Node
The server and probe mutate the same SQLite database. All significant update paths go through that file:
- Proxy ingestion
- Health checks
- Profile updates
- Source updates
- Probe verdicts and timestamps
- Fetch logs and retention operations

As a result:
- Multiple writer replicas of fumox-server are unsafe.
- A horizontal fleet of readers is not implemented because ordinary clients rely on the admin-controlled, updated dataset produced by those mutations.

### Vertical Scaling Recommendations
Current resource settings in reference compositions suggest starting capacities:
- Server: approximately `512 MiB` memory and `1` CPU, plus a PID limit.
- Probe: approximately `256 MiB` memory and `0.5` CPU.
- meow-rs: included in the worker pod without a separate Kubernetes quota in the manifest; it is still bounded by pod resources.

Recommendations based on observed constraints:
| Workload | Recommendation |
|---|---|
| Small personal proxy collection | Keep the defaults; monitor RSS growth during ingestion |
| Large feed count or many proxies | Increase server memory and CPU limits; ensure the SQLite backend uses fast block or SSD storage |
| High rate of health checks | Monitor probe CPU and avoid placing multiple workers on the same database file |
| Heavy GeoIP use | Ensure the PVC backing `/shared/geo` supports random `.mmdb` reads; consider preloading GeoLite2 files |

The compose server also pins:
- Memory limit: `512m`
- CPU: `1.0`
- PIDs: `256`

These limits provide an upper bound for a typical standalone deployment and are mirrored by the Kubernetes server resource requests and limits.

**Section sources**
- [docker-compose.yml:148-175](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L148-L175)
- [docker/kube/fumox-pod.yaml:70-98](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L70-L98)
- [docker/kube/fumox-pod.yaml:146-179](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L146-L179)

## Backup Strategy
Because mutation occurs through a single WAL-mode SQLite database, backups must capture a consistent snapshot.

Recommended practices:
1. Stop the server or disable ingestion while taking the backup if the orchestrator allows a controlled drain. If graceful shutdown is not possible, rely on SQLite WAL recovery but minimize concurrent writers during backup.
2. Back up the persistent volume holding `/app/data`.
3. Back up the GeoLite2 directory (`/shared/geo`). These are large auxiliary files and can be re-downloaded, but keeping them reduces cold-start time and bandwidth.
4. Optionally back up `/app/config/app.toml`, especially if the administrator edits settings through the panel.
5. Keep a recent but separated copy to test database integrity and repairability.

Reference concerns for backup planning:
- The database is owned by UID/GID `999`.
- The GeoLite2 volume is written by the server only.
- The meow configuration volume is ephemeral and regenerated by the probe.

**Section sources**
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)

## Topology Selection Checklist

Answer the following questions to choose a topology.

### Do I need container orchestration beyond a single container?
| Answer | Choose |
|---|---|
| No | Minimal single-container image |
| Yes | Continue |

### Do I prefer local composition tools (`docker compose` / `podman-compose`) over individual systemd unit files?
| Answer | Choose |
|---|---|
| Yes | Docker Compose |
| No | Continue |

### Do I want isolated pods managed by systemd under Podman Quadlet?
| Answer | Choose |
|---|---|
| Yes | Quadlet pods |
| No | Continue |

### Do I need native Kubernetes or cluster-wide scheduling?
| Answer | Choose |
|---|---|
| Yes | Kubernetes Pod manifests |
| No | Reconsider Quadlet or Compose |

### Do I need custom HTTPS termination or an existing Ingress controller?
| Required? | Guidance |
|---|---|
| Yes | Use the optional Nginx image as a front end, or put Fumox behind your platform’s ingress/TLS edge |
| No | Expose the server directly; keep the admin panel loopback-only |

### Do I need zero dependencies and manual operational responsibility?
| Answer | Choose |
|---|---|
| Yes | Minimal single-binary image, manage logs, TLS, backup, and upgrades manually |
| No | Use a composed or orchestrated topology |

### My final choice guide
| Need | Topology |
|---|---|
| Test, sandbox, single-machine, minimum moving parts | Minimal single container |
| Local development with server, probe, meow, and optional Nginx | Docker Compose |
| Local system service with pod separation and systemd | Podman Quadlet |
| Cluster automation, PVs, Secrets, liveness/readiness | Kubernetes manifests |
| Managed HTTPS with certbot-style workflows | Optional Nginx front behind any of the above |

[No sources needed since this checklist synthesizes earlier sections]

## Troubleshooting Guide

### Admin Panel Cookie Redirects on Plain HTTP
When the admin panel is accessed over plain HTTP behind loopback exposure:
- Set `FUMOX_ADMIN__SECURE_COOKIES=false`.
- Browsers reject cookies marked `Secure` on unencrypted connections.

For cluster deployments using the Kubernetes manifest’s loopback admin endpoint, the manifest comments explicitly recommend disabling secure cookies unless TLS terminates in front of the panel.

**Section sources**
- [docker-compose.yml:50-63](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L50-L63)
- [docker/kube/fumox-pod.yaml:15-27](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L15-L27)

### Nginx Cannot Resolve the Upstream
When Nginx fails to resolve the upstream address:
- Use the compose resolver when serving service names.
- The resolver file points to Docker’s embedded DNS `127.0.0.11` and disables IPv6 resolution for stability.
- The pod flavor instead uses literal pod loopback addresses and copies a different resolver configuration.

The Nginx Dockerfile selects the resolver file according to `NGINX_FLAVOUR=compose|podman` and replaces `/etc/nginx/resolver.conf` at build time.

**Section sources**
- [docker/nginx/Dockerfile:41-65](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L41-L65)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)

### Admin Panel Links Point at HTTP Behind a TLS Front
If links render as HTTP when Nginx terminates HTTPS:
- Configure `trust_proxy_ips` to include the Nginx container subnet.
- Set `trust_proxy_header = "xff"`.
- Add the canonical hostname to both `[server].allowed_hosts` and `[admin].allowed_hosts`.
- Set `FUMOX_SERVER_NAME` in the Nginx template and configure proxy headers as shown in the template.

Without these, rate limiting aggregates across the proxy IP, generated links stay HTTP, and the Host header may not match allowed hosts.

**Section sources**
- [docker-compose.yml:96-133](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L96-L133)
- [docker/nginx/templates/default.conf.template:10-18](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L10-L18)
- [docker/nginx/templates/default.conf.template:37-49](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L37-L49)
- [docker/nginx/templates/default.conf.template:59-68](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L59-L68)

### Probe Starts Before Migrations Finish
In Compose, this is avoided by marking the probe dependency on `service_healthy`, which waits for the server’s health check command. In the pod-based layouts described by the Kubernetes manifest, the intent is that both containers apply schema migrations and let SQLite serialize writes, retrying when locks are held.

**Section sources**
- [docker-compose.yml:88-95](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L88-L95)
- [docker-compose.yml:121-129](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L121-L129)
- [docker/kube/fumox-pod.yaml:11-17](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L11-L17)

### GeoLite2 Files Do Not Load
Common causes:
- Placing `.mmdb` files inside the `./config` bind mount instead of `/shared/geo`.
- Missing `FUMOX_GEO__DB_DIR=/shared/geo`.
- Permissions preventing the server user (UID/GID `999`) from reading the volume.

GeoLite2 directories are explicitly outside `./config`, and the environment variable overrides the config-based path.

**Section sources**
- [docker-compose.yml:27-32](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L27-L32)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/kube/fumox-pod.yaml:41-47](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L47)

## Conclusion
Fumox’s deployment surface centers around one mutable SQLite database and one generated configuration volume. The server and probe share the database by mounting `/app/data`; the probe communicates with the proxy kernel over `:9090` and never treats the server’s HTTP API as its persistence transport.

Operators should pick:
- Minimal image for zero-dependency single-binary deployments.
- Docker Compose for local stacks with predictable wiring.
- Quadlet pods when systemd-level pod isolation is valuable.
- Kubernetes manifests for cluster deployments.
- Optional Nginx for custom HTTPS, DNS resolver handling, ACME challenges, and a stable ingress entry point.

Scaling should focus on vertical resources and storage performance. Horizontal scaling of writers is unsupported, and any multi-replica design must treat the SQLite data volume as the single primary storage object. Regular backups of `/app/data`, optionally `/shared/geo` and `/app/config`, complete the operational baseline.