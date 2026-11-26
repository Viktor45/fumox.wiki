# Systemd and Podman Quadlet

<cite>
**Referenced Files in This Document**   
- [docker/README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)
- [docker/quadlet/fumox.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod)
- [docker/quadlet/fumox-worker.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod)
- [docker/quadlet/fumox-server.container](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container)
- [docker/quadlet/fumox-probe.container](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container)
- [docker/quadlet/fumox-meow.container](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container)
- [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume)
- [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)
- [docker/quadlet/fumox-meow.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume)
- [docker/quadlet/fumox.env.example](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example)
- [docker/quadlet/fumox-admin.env.example](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example)
- [docker/kube/fumox.kube](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube)
- [docker/kube/fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Pod-based Architecture](#pod-based-architecture)
4. [Shared Volumes and Data Model](#shared-volumes-and-data-model)
5. [Quadlet Unit Reference](#quadlet-unit-reference)
6. [Deployment Procedures](#deployment-procedures)
7. [Environment Variables and Secrets](#environment-variables-and-secrets)
8. [TLS, Reverse Proxy, and Security](#tls-reverse-proxy-and-security)
9. [Runtime Management and Logs](#runtime-management-and-logs)
10. [Images, Rolling Updates, and Schema Migrations](#images-rolling-updates-and-schema-migrations)
11. [Process Priority and systemd Resource Controls](#process-priority-and-systemd-resource-controls)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction

This document explains how to deploy Fumox with systemd through Podman quadlets. It focuses on the native quadlet approach rather than Docker Compose or Kubernetes manifests. The deployment consists of three containers:

| Container | Role | Port | Visibility |
|---|---|---:|---|
| `fumox-server` | Subscription endpoints and admin panel | TCP 8080, 8081 | Public listener and loopback-only admin panel |
| `fumox-probe` | Health-check daemon driving T1 probes and T2 checks | None published | Internal only |
| `meow-rs` | mihomo-compatible proxy kernel driven by the probe | TCP 9090 (internal) | Pod internal only |

There are two quadlet pods:

- `fumox.pod`: public listeners and the admin panel.
- `fumox-worker.pod`: the probe and meow-rs kernel.

The split is intentional. The kernel handles untrusted proxy traffic and its configuration is writable by the probe, so it must not be able to reach the admin panel even if both components ran on the same host network interface. The server and probe do not communicate over the network; they share a SQLite database volume. The probe and kernel communicate over pod loopback plus a shared configuration volume.

Quadlet does not build images. You prepare container images outside of these units, either by pulling and tagging GHCR images locally or by building from source before starting systemd units.

**Section sources**
- [docker/README.md:1-40](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L40)

## Project Structure

The relevant quadlet material lives under `docker/quadlet`. The directory groups four kinds of units:

| Item type | Files | Responsibility |
|---|---|---|
| Pods | `fumox.pod`, `fumox-worker.pod` | Network namespace boundaries and publishable ports |
| Containers | `fumox-server.container`, `fumox-probe.container`, `fumox-meow.container` | Image, security profile, environment files, volumes, health checks, systemd limits |
| Named volumes | `fumox-data.volume`, `fumox-geo.volume`, `fumox-meow.volume` | Persistent data ownership for the database, GeoLite2 databases, and probe-to-kernel config exchange |
| Environment templates | `fumox.env.example`, `fumox-admin.env.example` | Shared runtime variables and admin-panel-only secrets |

```mermaid
flowchart TD
    A["Fumox quadlets<br/>docker/quadlet/"] --> B["Pods"]
    A --> C["Containers"]
    A --> D["Named volumes"]
    A --> E["Environment files"]

    B --> B1["fumox.pod"]
    B --> B2["fumox-worker.pod"]

    C --> C1["fumox-server.container"]
    C --> C2["fumox-probe.container"]
    C --> C3["fumox-meow.container"]

    D --> D1["fumox-data.volume"]
    D --> D2["fumox-geo.volume"]
    D --> D3["fumox-meow.volume"]

    E --> E1["fumox.env.example"]
    E --> E2["fumox-admin.env.example"]
```

For comparison, the repository also contains kube-style quadlet units and Compose definitions. The kube variant is useful when YAML is preferred, but the quadlet directories described above are the canonical native systemd integration.

**Section sources**
- [docker/README.md:1-40](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L40)

## Pod-based Architecture

### Pod Boundaries

| Pod | Members | Purpose | Publishes to host? |
|---|---|---|---|
| `fumox` | `fumox-server` | Exposes `/sub`, `/src`, and the admin panel | Yes: 8080; 8081 on loopback |
| `fumox-worker` | `fumox-probe`, `meow-rs` | Runs worker logic that must talk to each other but must not reach the admin panel | No |

The two pods start independently. Neither waits for the other at the quadlet level because the application handles startup races through database migrations, retry logic, and backoff.

### Communication Model

```mermaid
graph TB
    Client["Client"] --> ServerPort["Server port :8080"]
    AdminBrowser["Admin browser"] --> AdminPort["Admin port :8081<br/>loopback"]

    subgraph "Pod: fumox"
        Server["fumox-server"]
        ServerPort --- Server
        AdminPort --- AdminListener["Admin listener"]
        AdminListener --- Server
    end

    subgraph "Volume: fumox-data"
        DB[(SQLite)]
    end

    subgraph "Pod: fumox-worker"
        Probe["fumox-probe"]
        Meow["meow-rs"]
        ConfigVol["/shared/meow"]
        Loopback["127.0.0.1:9090"]
    end

    Client --> Server
    AdminBrowser --> AdminListener

    Server <--> DB
    Probe <--> DB
    Probe <-.-> ConfigVol
    Probe -- REST API --> Loopback
    Loopback -.-> Meow
```

Important constraints:

- The server and probe share the SQLite database through `fumox-data.volume`, mounted at `/app/data`.
- The GeoLite2 `.mmdb` files live in `fumox-geo.volume`, mounted at `/shared/geo`; they are explicitly kept out of the configuration directory.
- The probe renders T2 batch configuration into `fumox-meow.volume`, mounted at `/shared/meow`.
- The probe reaches the meow controller on pod loopback address `127.0.0.1:9090`. This endpoint is never published to the host.
- There is no DNS name between pods because they have separate network namespaces.

```mermaid
flowchart TD
    Start(["Systemd loads quadlet units"]) --> CreateData["Load named volumes"]
    CreateData --> LoadServer["Load server pod"]
    CreateData --> LoadWorker["Load worker pod"]
    LoadServer --> StartServer["Start fumox-server"]
    LoadWorker --> StartProbe["Start fumox-probe"]
    LoadWorker --> StartMeow["Start meow-rs"]
    StartServer --> ApplyDB["Apply schema/migrations"]
    StartProbe --> ReadDB["Read proxy list from database"]
    StartProbe --> WriteConfig["Render /shared/meow/meow.yaml"]
    WriteConfig --> MeowReload["Hot-reload meow through REST API"]
    StartMeow --> AcceptAPI["Accept controller requests on 127.0.0.1:9090"]
```

**Diagram sources**
- [docker/quadlet/fumox.pod:12-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L12-L35)
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)
- [docker/quadlet/fumox-server.container:1-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L1-L54)
- [docker/quadlet/fumox-probe.container:1-58](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L58)
- [docker/quadlet/fumox-meow.container:1-50](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L50)

**Section sources**
- [docker/README.md:70-110](https://github.com/viktor45/fumox/blob/main/docker/README.md#L70-L110)
- [docker/quadlet/fumox.pod:12-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L12-L35)
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)
- [docker/quadlet/fumox-server.container:21-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L21-L54)
- [docker/quadlet/fumox-probe.container:18-58](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L18-L58)
- [docker/quadlet/fumox-meow.container:17-50](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L17-L50)

## Shared Volumes and Data Model

### Volume Responsibilities

| Volume | Mount path(s) | Owner | Writable by | Notes |
|---|---|---:|---|---|
| `fumox-data` | `/app/data` | UID/GID 999 | `fumox-server`, `fumox-probe` | WAL-mode SQLite database shared by two writers |
| `fumox-geo` | `/shared/geo` | UID/GID 999 | `fumox-server` | MaxMind GeoLite2 `.mmdb` files |
| `fumox-meow` | `/shared/meow` | UID/GID 999 | `fumox-probe` writes; `meow-rs` reads | Probe renders `meow.yaml` and hot-reloads the kernel |

```mermaid
erDiagram
  FUMOX_DATA {
    string mount_path "/app/data"
    uid owner_uid "999"
    gid owner_gid "999"
    enum role "SQLite database"
  }

  FUMOX_GEO {
    string mount_path "/shared/geo"
    uid owner_uid "999"
    gid owner_gid "999"
    enum role "GeoLite2 .mmdb files"
  }

  FUMOX_MEOW {
    string mount_path "/shared/meow"
    uid owner_uid "999"
    gid owner_gid "999"
    enum role "Probe-kernel config exchange"
  }

  FUMOX_SERVER ||--o{ FUMOX_DATA : "reads/writes"
  FUMOX_PROBE ||--o{ FUMOX_DATA : "reads/writes"
  FUMOX_SERVER ||--o{ FUMOX_GEO : "reads/downloads"
  FUMOX_PROBE ||--o{ FUMOX_MEOW : "renders config"
  FUMOX_MEOW_KERNAL ||--o{ FUMOX_MEOW : "reads generated config"
```

**Diagram sources**
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)
- [docker/quadlet/fumox-server.container:40-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L40-L54)
- [docker/quadlet/fumox-probe.container:46-58](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L46-L58)

The design keeps data separate from user configuration:

- `app.toml` lives in the bind-mounted `~/fumox/config` at `/app/config`.
- Geo databases are intentionally **not** inside the config directory. They go into `/shared/geo`.
- Generated kernel configuration goes into `/shared/meow`.
- Application state and migration artifacts go into `/app/data`.

**Section sources**
- [docker/README.md:60-90](https://github.com/viktor45/fumox/blob/main/docker/README.md#L60-L90)
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)
- [docker/quadlet/fumox-server.container:40-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L40-L54)
- [docker/quadlet/fumox-probe.container:46-58](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L46-L58)
- [docker/quadlet/fumox-meow.container:46-50](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L46-L50)

## Quadlet Unit Reference

### Pod Units

#### Server Pod: `fumox.pod`

The server pod is responsible for the public subscription endpoints and the administrative interface. It publishes:

- TCP 8080 for client-facing subscription routes.
- TCP 8081 bound to `127.0.0.1` for the admin panel.

The pod declares itself after `network-online.target`, which is a reasonable general-network readiness point, though user sessions may not provide strong network guarantees behind that target. The application itself tolerates late network availability by retrying retries with backoff.

Key responsibilities:

- Define the public port range.
- Keep the admin listener loopback-only.
- Provide a systemd `Install` target.
- Explicitly exclude the kernel and probe.

```mermaid
flowchart TD
    A["fumox.pod"] --> B["PodName: fumox"]
    A --> C["PublishPort 8080:8080"]
    A --> D["PublishPort 127.0.0.1:8081:8081"]
    A --> E["After=network-online.target"]
```

**Diagram sources**
- [docker/quadlet/fumox.pod:12-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L12-L35)

#### Worker Pod: `fumox-worker.pod`

The worker pod groups everything that requires coordination between the probe and the proxy kernel. It defines no published ports. The only external endpoint is loopback, where the probe connects to the kernel’s controller API.

Security rationale:

- The kernel can mutate configuration.
- The admin panel holds privileged access.
- Isolating them into different pods ensures that compromising or misconfiguring one component does not grant direct network access to the other.

```mermaid
flowchart TD
    A["fumox-worker.pod"] --> B["PodName: fumox-worker"]
    A --> C["No PublishedPorts"]
    A --> D["Container: fumox-probe"]
    A --> E["Container: fumox-meow"]
```

**Diagram sources**
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)

**Section sources**
- [docker/quadlet/fumox.pod:12-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L12-L35)
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)

### Container Units

#### Server Container: `fumox-server.container`

The server unit specifies:

- Image identity.
- Membership in the `fumox.pod` pod.
- User/group `999`.
- Read-only root filesystem with explicit write paths via volumes and tmpfs.
- Two environment files: shared variables and admin-only variables.
- `FUMOX_GEO__DB_DIR=/shared/geo`.
- Bind mount for `~/fumox/config`.
- Named volumes for application data and Geo databases.
- Liveness checking against `/healthz`.
- systemd `[Service]` resource limits.

It deliberately mounts the configuration directory read-write because the admin panel’s edit settings feature can persist `app.toml`. If configuration editing should be disabled, the mount mode can be changed accordingly.

```mermaid
classDiagram
    class FumoxServerUnit {
        +Image
        +ContainerName
        +Pod
        +User
        +Group
        +ReadOnly
        +Tmpfs
        +EnvironmentFile
        +Volume
        +HealthCmd
        +Restart
        +MemoryMax
        +CPUQuota
        +TasksMax
    }
```

**Diagram sources**
- [docker/quadlet/fumox-server.container:1-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L1-L101)

#### Probe Container: `fumox-probe.container`

The probe unit overrides the default image command and targets `fumox-worker.pod`. Its key differences from the server unit are:

- Depends on `fumox-server.service`.
- Does not mount the admin-only environment file.
- Sets `FUMOX_MEOW__API_ADDR=127.0.0.1:9090`.
- Sets `FUMOX_MEOW__CONFIG_PATH=/shared/meow/meow.yaml`.
- Mounts the configuration directory read-only.
- Uses a TCP liveness check against the kernel controller instead of an HTTP health endpoint.
- Has smaller CPU/memory limits.

The probe’s dependency is declared as `Wants=... After=...`, meaning it tries to start after the server but does not hard-fail just because the service unit is absent. In practice, the database race is handled by migrations and SQLite locking.

```mermaid
classDiagram
    class FumoxProbeUnit {
        +Exec
        +Image
        +ContainerName
        +Pod
        +User
        +Group
        +ReadOnly
        +EnvironmentFile
        +Volume
        +HealthCmd
        +Restart
        +MemoryMax
        +CPUQuota
        +TasksMax
    }
```

**Diagram sources**
- [docker/quadlet/fumox-probe.container:1-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L76)

#### Kernel Container: `fumox-meow.container`

The meow-rs unit runs in `fumox-worker.pod` next to the probe. Its important characteristics:

- Default image tag is commented in favor of a locally built digest-based approach in production.
- Runs as a separate user (`uid 998`) within the same group (`gid 999`) as the probe.
- Keeps rendered configuration and runtime data in `/run/meow` on tmpfs.
- Binds the controller to `127.0.0.1:9090`.
- Reads generated configuration from `/shared/meow`.
- Health-checks the loopback controller.

This separation prevents the kernel process from writing directly to the SQLite database while still reading shared configuration through group permissions.

```mermaid
classDiagram
    class FumoxMeowUnit {
        +Image
        +ContainerName
        +Pod
        +User
        +Group
        +ReadOnly
        +Tmpfs
        +EnvironmentFile
        +Volume
        +HealthCmd
        +Restart
        +MemoryMax
        +CPUQuota
        +TasksMax
    }
```

**Diagram sources**
- [docker/quadlet/fumox-meow.container:1-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L69)

**Section sources**
- [docker/quadlet/fumox-server.container:21-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L21-L101)
- [docker/quadlet/fumox-probe.container:1-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L76)
- [docker/quadlet/fumox-meow.container:1-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L69)

## Deployment Procedures

### Prepare Images

Before using systemd quadlets, prepare the images referenced by the units. The examples use local tags, but you may replace them with GHCR digests for immutable deployments.

Recommended workflow:

1. Pull the published images.
2. Tag them locally as development tags if needed.
3. Pin production image references by digest.
4. For local builds:
   - Build the server image at the repository root.
   - Build the meow image under `docker/meow`.

Do not mix mutable image tags with digest pins in the same deployment.

**Section sources**
- [docker/README.md:20-50](https://github.com/viktor45/fumox/blob/main/docker/README.md#L20-L50)
- [docker/kube/fumox-pod.yaml:9-19](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L9-L19)
- [docker/quadlet/fumox-meow.container:1-18](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L18)

### Prepare Configuration

Create the configuration directory containing `app.toml`. The example location is `$HOME/fumox/config`. This directory must be owned by the container user (UID 999).

If you supply your own GeoLite2 databases:

- Copy `.mmdb` files into the `fumox-geo` volume path.
- Do not put them in the configuration directory, because `FUMOX_GEO__DB_DIR=/shared/geo` outranks the `[geo].db_dir` setting in `app.toml`.

You can inspect the real host path for a named volume by running `podman volume mount fumox-geo`.

**Section sources**
- [docker/README.md:35-40](https://github.com/viktor45/fumox/blob/main/docker/README.md#L35-L40)
- [docker/README.md:60-90](https://github.com/viktor45/fumox/blob/main/docker/README.md#L60-L90)

### Install Quadlet Units

Copy all quadlet files into one unit directory:

1. Create `~/.config/containers/systemd`.
2. Copy `fumox.pod`, `fumox-worker.pod`, all `.volume` files, and all `.container` files into that directory.
3. Run a user-level systemd reload.
4. Enable lingering for persistent automatic starts without an active login session.

```mermaid
flowchart TD
    A["Copy quadlet files"] --> B["~/.config/containers/systemd/"]
    B --> C["systemctl --user daemon-reload"]
    C --> D{"Which layout?"}
    D -->|Recommended| E["Start server pod"]
    D -->|Alternative| F["Start kube play unit"]
    E --> G["Start worker pod"]
    H["Enable linger"] --> C
```

**Diagram sources**
- [docker/README.md:90-120](https://github.com/viktor45/fumox/blob/main/docker/README.md#L90-L120)
- [docker/kube/fumox.kube:20-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L20-L33)

### Generate Quadlets from Existing Compose Files

Quadlet can generate units from Compose input. The general steps are:

1. Copy the main Compose file and, optionally, a build overlay to the quadlet unit directory.
2. Generate units with `podman gen --namespace fumox compose ...`.
3. Use an existing `fumox.env` as input so generated units inherit secret-free defaults.
4. Inspect every generated unit.
5. Fix labels, dependencies, ports, and resource limits.
6. Compare generated units against the authoritative `docker/quadlet` files, especially:
   - Pod split.
   - Database, Geo, and kernel config volume ownership.
   - Read-only root filesystem.
   - `fumox-admin.env` isolation.
   - User IDs.
   - `RestartSec` values.
   - `MemoryMax`, `CPUQuota`, and `TasksMax`.

Generated units rarely match this repository’s quadlet files exactly because Compose semantics differ from quadlet semantics. Treat generation as a starting point, not the final deployment specification.

**Section sources**
- [docker-compose.yml:1-40](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L40)
- [docker/quadlet/fumox-server.container:21-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L21-L54)
- [docker/quadlet/fumox-probe.container:1-20](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L20)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)
- [docker/quadlet/fumox-admin.env.example:1-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example#L1-L35)

### Load Volumes and Pods

Systemd can load units and start services after the quadlet units are installed. The volume units create and own named volumes before the container units need them.

Expected startup sequence:

1. `systemctl --user daemon-reload`.
2. Start the server pod unit.
3. Start the worker pod unit.
4. Check health endpoints.
5. Open the admin panel on `http://127.0.0.1:8081/admin`.

```mermaid
flowchart TD
    A["systemctl --user daemon-reload"] --> B["systemctl --user start fumox-pod.service"]
    A --> C["systemctl --user start fumox-worker-pod.service"]
    B --> D["curl http://127.0.0.1:8080/healthz"]
    C --> E["Verify journal logs"]
    D --> F["Admin panel at http://127.0.0.1:8081/admin"]
```

**Diagram sources**
- [docker/README.md:100-130](https://github.com/viktor45/fumox/blob/main/docker/README.md#L100-L130)

**Section sources**
- [docker/README.md:90-130](https://github.com/viktor45/fumox/blob/main/docker/README.md#L90-L130)

## Environment Variables and Secrets

### Environment File Layout

Two environment files provide layered secrets:

| File | Read by | Primary content |
|---|---|---|
| `~/.config/fumox/fumox.env` | Server, probe, kernel | Controller token, optional runtime overrides |
| `~/.config/fumox/fumox-admin.env` | Server only | Admin token, cookie policy, SSRF override for admin source URLs |

Both files:

- Must be created with mode `0600`.
- Are owned by the user.
- Are loaded by systemd’s `EnvironmentFile=` support, so shell expansion such as `$VAR` does not occur.
- Require quoting for values containing spaces or quotes.
- Only permit comments on full lines.

After changing either file, reload units and restart the affected services.

```mermaid
flowchart TD
    A["fumox.env"] --> S["Server container"]
    A --> P["Probe container"]
    A --> K["Kernel container"]

    B["fumox-admin.env"] --> S
    B --> Z["Probe not affected"]
    B --> Y["Kernel not affected"]
```

**Diagram sources**
- [docker/quadlet/fumox.env.example:1-52](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example#L1-L52)
- [docker/quadlet/fumox-admin.env.example:1-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example#L1-L35)
- [docker/quadlet/fumox-server.container:34-50](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L34-L50)
- [docker/quadlet/fumox-probe.container:40-46](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L40-L46)
- [docker/quadlet/fumox-meow.container:42-46](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L42-L46)

### Required and Optional Variables

| Variable | Scope | Meaning |
|---|---|---|
| `FUMOX_MEOW__API_TOKEN` | Shared | Secret for the meow-rs external-controller API |
| `FUMOX_ADMIN__TOKEN` | Server only | Login token for the admin panel |
| `FUMOX_CONFIG` | All | Override TOML configuration path inside the container |
| `FUMOX_MEOW__TEST_URL` | Shared | T2 delay-test URL when the default is blocked |
| `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS` | Shared | Disables probe-side SSRF guard for local testing |
| `FUMOX_ADMIN__SECURE_COOKIES` | Server only | Enables Secure cookie flag for HTTPS front ends |
| `FUMOX_ADMIN__ALLOW_PRIVATE_URLS` | Server only | Disables admin SSRF guard for trusted source URLs |

Generate the two required tokens with random values. Never use placeholder strings in production.

**Section sources**
- [docker/quadlet/fumox.env.example:10-52](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example#L10-L52)
- [docker/quadlet/fumox-admin.env.example:10-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example#L10-L35)
- [docker/README.md:40-70](https://github.com/viktor45/fumox/blob/main/docker/README.md#L40-L70)

## TLS, Reverse Proxy, and Security

### Plain HTTP Defaults

By default:

- Public endpoints are served over plain HTTP.
- Admin panel is available only on loopback.
- Cookies must not be marked secure unless terminated by a reverse proxy.

The admin panel redirect loop occurs when a browser receives a `Secure` cookie over HTTP. The browser drops it, the next request lacks the session cookie, and the panel redirects back to the login route.

### Terminate TLS Outside Fumox

Use a reverse proxy for TLS termination. Key adjustments include:

- Set `FUMOX_ADMIN__SECURE_COOKIES=true`.
- Configure proxy trust headers and allowed hosts according to your frontend’s IP and hostname.
- Consider making the panel inaccessible directly on the host if TLS termination happens remotely or through a firewall.
- Ensure the reverse proxy forwards trusted headers correctly so per-IP rate limiting and Host-header validation work.

```mermaid
flowchart TD
    Browser["Browser"] --> Proxy["Reverse proxy<br/>HTTPS termination"]
    Proxy --> FumoHTTP["Fumox over plain HTTP"]
    FumoHTTP --> SubEndpoints["Public endpoints"]
    FumoHTTP --> AdminPanel["Admin panel"]

    NoteA["Set FUMOX_ADMIN__SECURE_COOKIES=true"] --- Proxy
    NoteB["Configure trust_proxy_ips,<br/>trust_proxy_header,<br/>allowed_hosts"] --- FumoHTTP
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [docker/README.md:40-90](https://github.com/viktor45/fumox/blob/main/docker/README.md#L40-L90)
- [README.md:35-80](https://github.com/viktor45/fumox/blob/main/README.md#L35-L80)
- [docker-compose.yml:80-120](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L80-L120)

## Runtime Management and Logs

### Managing Units

| Operation | Command or action |
|---|---|
| Reload units after installing/editing quadlets | `systemctl --user daemon-reload` |
| Start server pod | `systemctl --user start fumox-pod.service` |
| Start worker pod | `systemctl --user start fumox-worker-pod.service` |
| Stop units | `systemctl --user stop fumox-pod.service fumox-worker-pod.service` |
| Restart server only | `systemctl --user restart fumox-server.service` |
| Enable autostart | `loginctl enable-linger $USER` plus `systemctl --user enable` |
| Check status | `systemctl --user status fumox-*` |
| Show unit properties | `systemctl show --property State,ExecMainPID,SubState,fumox-server.service` |

Units use `Restart=always` and `RestartSec=5`, so systemd automatically restarts stopped processes except when the operator explicitly stops them.

### Viewing Logs

journald is the primary log source:

- Filter by service: `journalctl --user -u fumox-server`.
- Stream live logs: `journalctl --user -f -u fumox-server`.
- View all three services together: include `-u fumox-server -u fumox-probe -u fumox-meow`.

The quadlet health-check outputs appear in journald as part of the corresponding container service.

```mermaid
flowchart TD
    A["User command"] --> B["systemctl/journalctl"]
    B --> C["systemd user manager"]
    C --> D["podman container runtime"]
    D --> E["Application process"]
    E --> F["stderr/stdout"]
    F --> G["journald"]
```

**Section sources**
- [docker/README.md:90-135](https://github.com/viktor45/fumox/blob/main/docker/README.md#L90-L135)
- [docker/quadlet/fumox-server.container:66-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L66-L101)
- [docker/quadlet/fumox-probe.container:60-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L60-L76)
- [docker/quadlet/fumox-meow.container:52-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L52-L69)

## Images, Rolling Updates, and Schema Migrations

### Replacing Images

The recommended approach is to pin images by digest:

1. Pull the new image.
2. Record its manifest digest.
3. Replace the mutable tag in the unit or keep the local tag only for noncritical development.
4. Reload systemd units.
5. Restart the affected services.

The kube-style manifest shows how digest pinning avoids accidentally moving between bytes when a mutable tag changes. Quadlet behaves similarly: the chosen image reference becomes part of the deployed unit identity.

```mermaid
flowchart TD
    A["Detect newer image"] --> B["Pull image and record digest"]
    B --> C["Update Image= line or tag"]
    C --> D["systemctl --user daemon-reload"]
    D --> E["systemctl --user restart affected pods"]
    E --> F["Wait for health checks"]
    F --> G{"Any errors?"}
    G -->|No| H["Completed rolling update"]
    G -->|Yes| I["Inspect journals and roll back image"]
```

**Diagram sources**
- [docker/README.md:20-50](https://github.com/viktor45/fumox/blob/main/docker/README.md#L20-L50)
- [docker/kube/fumox-pod.yaml:45-80](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L45-L80)
- [docker/quadlet/fumox-meow.container:1-18](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L1-L18)

### Automatic Schema Migrations

Migrations run during server startup. Both the server and probe apply the schema:

1. The server migrates before binding listeners.
2. The probe connects and also applies schema migrations.
3. SQLite serializes concurrent writers.
4. If the database is locked, the probe retries until the lock is free.

This means updates do not require manual migration steps; however, during a rolling restart, briefly expect transient database locks under heavy workload.

```mermaid
flowchart TD
    Start(["Server start"]) --> Migrate["Run migrations"]
    Migrate --> Bind["Bind listeners"]
    Start2(["Probe start"]) --> Connect["Connect to SQLite"]
    Connect --> Apply["Apply schema migrations"]
    Lock{"Database locked?"} -->|No| Continue["Continue working"]
    Lock -->|Yes| Backoff["Retry with backoff"]
    Backoff --> Lock
```

**Diagram sources**
- [docker/README.md:110-135](https://github.com/viktor45/fumox/blob/main/docker/README.md#L110-L135)
- [docker/README.md:240-320](https://github.com/viktor45/fumox/blob/main/docker/README.md#L240-L320)

### Operational Workflow

1. Review the new image digest.
2. Pull the image.
3. Edit the quadlet unit or install a new quadlet version.
4. Reload user systemd manager.
5. Restart the pod containing the updated image.
6. Verify health endpoints and the admin panel.
7. Monitor journald logs.
8. If needed, restart only the probe or kernel without touching the server, depending on the change.

**Section sources**
- [docker/README.md:20-50](https://github.com/viktor45/fumox/blob/main/docker/README.md#L20-L50)
- [docker/README.md:110-135](https://github.com/viktor45/fumox/blob/main/docker/README.md#L110-L135)
- [docker/kube/fumox-pod.yaml:80-140](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L80-L140)

## Process Priority and systemd Resource Controls

### Built-in Resource Limits

Each container unit exposes systemd resource control through its `[Service]` section:

| Service | Memory limit | CPU quota | Task limit | Rationale |
|---|---|---|---|---|
| `fumox-server` | `512M` | `100%` | `256` | Handles HTTP listeners and admin panel |
| `fumox-probe` | `256M` | `50%` | `128` | Samples proxies and writes health verdicts |
| `meow-rs` | `256M` | `75%` | `128` | Proxies traffic and responds to controller API |

These settings come from systemd’s native options and are passed through quadlet unchanged. They correspond conceptually to Compose memory/CPU/PID limits and kube resource requests/limits.

### Nice Value and Prioritization

Quadlet does not set `Nice=` or related priority directives in the provided container or pod units. If the deployment needs higher scheduling priority for the server or lower priority for background work, add appropriate systemd service options to the corresponding container unit’s `[Service]` section. Common approaches include:

- Adjusting `Nice=` to move the process up or down in priority.
- Using cgroup-based CPU weighting where supported by the runtime.
- Adding more conservative CPU/memory limits to starve a noisy process rather than granting unconditional priority.

These adjustments should be tested carefully because excessive priority changes can affect system responsiveness or compete unfairly with other services.

```mermaid
flowchart TD
    A["systemd resource controls"] --> B["MemoryMax"]
    A --> C["CPUQuota"]
    A --> D["TasksMax"]
    A --> E["Restart policies"]
    E --> F["Restart=always"]
    E --> G["RestartSec=5"]
    H["Optional scheduler priority"] --> I["Nice"]
    H --> J["Cgroup weight tuning"]
```

**Diagram sources**
- [docker/quadlet/fumox-server.container:80-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L80-L101)
- [docker/quadlet/fumox-probe.container:70-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L70-L76)
- [docker/quadlet/fumox-meow.container:60-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L60-L69)

**Section sources**
- [docker/quadlet/fumox-server.container:80-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L80-L101)
- [docker/quadlet/fumox-probe.container:70-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L70-L76)
- [docker/quadlet/fumox-meow.container:60-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L60-L69)

## Troubleshooting Guide

### Problem: Unowned Directories Under Volumes

**Symptoms:**
- Permission denied when the database cannot be created.
- Permission denied when generating meow configuration.
- Existing volumes created by another process or UID.

**Cause:**
Volumes created by one UID/GID may not be readable or writable by the container user, especially when the first writer was not UID/GID 999.

**Resolution:**
- Delete stale user-owned directories inside the volume host path only when necessary.
- Recreate the volume so the unit creates it with `User=999` and `Group=999`.
- Ensure the host config bind mount points to a directory writable by UID 999.
- Prefer `install -m 600` when creating environment files and verify host directory ownership.

**Section sources**
- [docker/quadlet/fumox-data.volume:8-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L8-L15)
- [docker/quadlet/fumox-meow.volume:10-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L10-L17)
- [docker/quadlet/fumox-geo.volume:8-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L8-L14)

### Problem: systemd Access Denied

**Symptoms:**
- Starting services fails due to permission restrictions.
- User units cannot be managed.
- Errors about the systemd user instance being unavailable or denied.

**Cause:**
User-managed quadlet units run under the calling user’s systemd manager. Root or unexpected context can interfere.

**Resolution:**
- Run commands under the intended user with `--user`.
- Confirm `loginctl enable-linger $USER` is configured if auto-start without login is required.
- Avoid mixing root-owned unit directories with `~/.config/containers/systemd`.

**Section sources**
- [docker/README.md:90-120](https://github.com/viktor45/fumox/blob/main/docker/README.md#L90-L120)

### Problem: Volume Mount Failures

**Symptoms:**
- The unit fails to start because it cannot mount a named volume or host directory.
- The configuration directory exists but is not writable.
- A volume is referenced in a unit but has not been created yet.

**Resolution:**
- Ensure all `.volume` units are loaded; systemd orders unit loading, and the unit comments explain that named volumes belong to those units.
- Check the real volume path using `podman volume mount fumox-data`, `podman volume mount fumox-geo`, and `podman volume mount fumox-meow`.
- Verify SELinux contexts or file contexts if your distribution enforces label-based access. The quadlet definitions include the `,z` mount option, indicating expected relabeling behavior, but failures still indicate missing or incorrect context.

**Section sources**
- [docker/quadlet/fumox-data.volume:1-15](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume#L1-L15)
- [docker/quadlet/fumox-geo.volume:1-14](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume#L1-L14)
- [docker/quadlet/fumox-meow.volume:1-17](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.volume#L1-L17)
- [docker/quadlet/fumox-server.container:40-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L40-L54)
- [docker/quadlet/fumox-probe.container:46-58](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L46-L58)

### Problem: systemd Cgroup Limits Killed Services

**Symptoms:**
- Processes exit unexpectedly.
- Out-of-memory conditions.
- Excess process/thread creation.
- Healthy-looking applications fail to complete work.

**Cause:**
Cgroup memory, CPU, or PID/task limits may be too small for current workloads.

**Resolution:**
- Increase `MemoryMax` and tune `CPUQuota` for the affected unit.
- Adjust `TasksMax` when many connections or workers increase thread/process count.
- Use `journalctl` to search for OOM or cgroup-related rejections.
- Compare against the baseline limits in the three container units before raising them broadly.

**Section sources**
- [docker/quadlet/fumox-server.container:80-101](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L80-L101)
- [docker/quadlet/fumox-probe.container:70-76](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L70-L76)
- [docker/quadlet/fumox-meow.container:60-69](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-meow.container#L60-L69)

### Problem: Quadlet Generation Warnings

**Symptoms:**
- Warnings during `podman gen` from Compose.
- Generated units lack the intended pod split.
- Generated units expose wrong ports or mount volumes with incorrect ownership.

**Resolution:**
- Validate generated units against the authoritative quadlet files.
- Manually enforce:
  - Separate `fumox` and `fumox-worker` pods.
  - Loopback-only admin port.
  - Correct `EnvironmentFile` segregation.
  - Correct volume ownership and SELinux options.
  - Read-only root filesystem.
  - Non-root user/group IDs.
  - Explicit resource limits.
- Do not commit unreviewed generated units as the deployment source.

**Section sources**
- [docker/quadlet/fumox.pod:12-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L12-L35)
- [docker/quadlet/fumox-worker.pod:1-26](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-worker.pod#L1-L26)
- [docker/quadlet/fumox-server.container:21-54](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-server.container#L21-L54)
- [docker/quadlet/fumox-probe.container:1-20](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-probe.container#L1-L20)
- [docker/quadlet/fumox-admin.env.example:1-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example#L1-L35)

### Problem: Admin Panel Redirect Loop Over HTTP

**Symptoms:**
- The server logs show a successful login.
- The browser immediately redirects back to `/admin/login`.
- Cookies are present in developer tools but rejected.

**Cause:**
`FUMOX_ADMIN__SECURE_COOKIES` is true while accessing the panel over plain HTTP.

**Resolution:**
- Keep `FUMOX_ADMIN__SECURE_COOKIES=false` for plain HTTP.
- Set it to `true` only when terminating TLS at a reverse proxy.
- Rotate the admin token during quiet periods because rotation invalidates active sessions.

**Section sources**
- [docker/README.md:60-90](https://github.com/viktor45/fumox/blob/main/docker/README.md#L60-L90)
- [docker/quadlet/fumox-admin.env.example:15-35](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-admin.env.example#L15-L35)

## Conclusion

The quadlet deployment separates the Fumox stack into two systemd-managed pods to isolate untrusted proxy traffic and configuration from the administrative interface. Named volumes carry the database, GeoLite2 databases, and generated proxy configuration with well-defined ownership. Environment files separate shared controller secrets from admin-only secrets.

For production:

- Pin images by digest.
- Keep environment files at mode `0600`.
- Keep Geo databases in `/shared/geo`, not in the application configuration directory.
- Use a reverse proxy for TLS and set secure cookie behavior appropriately.
- Start from `podman gen` when adapting Compose layouts, but validate pod boundaries, ports, volumes, security profiles, and systemd resource controls.
- Treat systemd unit files as the source of truth rather than relying solely on automatic generation.