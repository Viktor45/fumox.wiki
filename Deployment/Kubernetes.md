# Kubernetes

<cite>
**Referenced Files in This Document**
- [fumox.kube](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube)
- [fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [docker README](https://github.com/viktor45/fumox/blob/main/docker/README.md)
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
This document explains how Fumox is deployed on Kubernetes using the included manifests under `docker/kube`. It focuses on:

- How `fumox.kube` and `fumox-pod.yaml` define a multi-container, single-host orchestration layout intended for Podman’s kube-compatible runtime.
- How the server, probe, and optional meow-rs kernel share volumes while keeping sensitive interfaces isolated.
- PersistentVolumeClaim usage for SQLite data (`/app/data`), GeoLite2 databases (`/shared/geo`), and meow-rs exchange volume (`/shared/meow`).
- The full apply workflow: namespaces, secrets, persistent storage, images, service exposure, rolling updates, backup, and cluster upgrades.
- Operational characteristics such as resource requests, liveness/readiness probes, replicas, and why only one Fumox pod should run at a time.

The repository includes a Podman-specific `.kube` unit plus a YAML manifest; Kubernetes users can treat those manifests as reference material for equivalent resources.

**Section sources**
- [fumox.kube:1-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L1-L33)
- [README.md:1-30](https://github.com/viktor45/fumox/blob/main/README.md#L1-L30)
- [docker README:1-28](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L28)

## Project Structure
The deployment assets relevant to Kubernetes-style workloads are located under `docker/kube`:

```mermaid
graph TB
  Repo["Repository Root"]
  DockerDir["docker/"]
  KubeDir["docker/kube/"]
  PodmanUnit["fumox.kube"]
  PodManifest["fumox-pod.yaml"]
  AppData["Fumox application code<br/>crates/fumox-server,<br/>crates/fumox-probe,<br/>crates/fumox-core"]
  NginxNinja["docker/nginx/"]

  Repo --> DockerDir
  DockerDir --> KubeDir
  KubeDir --> PodmanUnit
  KubeDir --> PodManifest
  Repo --> AppData
  Repo --> NginxNinja
```

### What Each File Provides
| Asset | Purpose |
|---|---|
| `docker/kube/fumox.kube` | A Podman systemd quadlet-style `.kube` unit that delegates workload creation to a `yamls` directive pointing at `fumox-pod.yaml`. It configures startup ordering and restart behavior matching the container-based quadlet units. |
| `docker/kube/fumox-pod.yaml` | Kubernetes-shaped `Pod` manifests that describe the server and worker containers, shared volumes, environment variables from Secrets, ports, health checks, security context, resource requests/limits, and an optional meow-rs sidecar. |
| `docker/README.md` | Operational guidance for creating secrets, preparing images, configuring app configuration and Geo directories, cookie security, and explaining what runs where. |
| `README.md` | General project overview, quick start, configuration defaults, geo enrichment behavior, and reverse proxy/security notes used throughout the stack. |

**Diagram sources**
- [fumox.kube:1-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L1-L33)
- [fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)
- [docker README:1-28](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L28)

**Section sources**
- [fumox.kube:1-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L1-L33)
- [fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)
- [README.md:1-40](https://github.com/viktor45/fumox/blob/main/README.md#L1-L40)
- [docker README:1-40](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L40)

## Core Components
### Manifest-Level View
`fumox-pod.yaml` defines two Kubernetes-shaped Pod objects:

1. `fumox`: contains the subscription/admin server with its read/write storage, Geo database directory, and loopback-admin port.
2. `fumox-worker`: contains the probe process and the optional meow-rs kernel sharing a network namespace across the two containers inside that Worker Pod.

```mermaid
flowchart TD
  Client["External Client or Reverse Proxy"] --> HTTP["Server Container /sub + /src :8080"]
  AdminClient["Local Admin Browser"] --> AdminPort["Server Container /admin :8081 (loopback hostIP)"]
  AdminPort -.-> FireWall["Host-level firewall or loopback binding"]
  Server["Server container"] --> DB["PersistentVolumeClaim fumox-data<br/>SQLite at /app/data"]
  Server --> Geo["PersistentVolumeClaim fumox-geo<br/>GeoLite2 at /shared/geo"]
  Server --> Config["hostPath /opt/fumox/config<br/>read-write app.toml"]
  WorkerPod["Worker Pod"] --> Probe["Probe container<br/>fumox-probe"]
  WorkerPod --> Kernel["meow-rs container<br/>optional external controller"]
  Kernel --> MeowConfig["PersistentVolumeClaim fumox-meow<br/>/shared/meow"]
```

**Diagram sources**
- [fumox-pod.yaml:41-133](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L133)
- [fumox-pod.yaml:134-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L260)

### Multi-Container Pod Design
The manifests intentionally split responsibilities:

- **Server**: exposes `/sub` and `/src` endpoints and provides the admin panel. It owns the SQLite volume and reads the configuration and Geo databases.
- **Probe**: periodically reads proxies from SQLite, evaluates them through the kernel, and writes results back.
- **meow-rs (optional)**: provides an external-controller API that the probe uses. In this manifest it runs as a container within the same pod as the probe, reachable via loopback `127.0.0.1:9090`.

There is no direct network path from the server to the kernel. All state coordination between server and probe goes through the shared SQLite volume; all probe-to-kernel communication goes through the shared meow configuration volume and local loopback.

**Section sources**
- [fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)
- [docker README:49-100](https://github.com/viktor45/fumox/blob/main/docker/README.md#L49-L100)

## Architecture Overview
The intended runtime is Podman’s kube-compatible mode rather than a general-purpose Kubernetes control plane. Nevertheless, the manifests use standard Kubernetes kinds, making them useful as a blueprint for equivalent deployments.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant Unit as "podman kube unit"
    participant Runtime as "podman kube-compatible runtime"
    participant Pod as "fumox & fumox-worker Pods"
    participant DataVol as "PVC fumox-data"
    participant GeoVol as "PVC fumox-geo"
    participant MeowVol as "PVC fumox-meow"

    Operator->>Runtime: Install manifests
    Unit->>Runtime: Yaml=fumox-pod.yaml
    Runtime->>Pod: Create fumox Pod
    Runtime->>Pod: Create fumox-worker Pod
    Pod->>DataVol: Mount SQLite volume
    Pod->>GeoVol: Mount Geo volume
    Pod->>MeowVol: Mount meow exchange volume
    Runtime-->>Operator: Services/pods available
```

**Diagram sources**
- [fumox.kube:8-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L8-L33)
- [fumox-pod.yaml:41-60](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L60)
- [fumox-pod.yaml:134-168](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L168)

Because SQLite is the backend, the manifests do not support concurrent writers safely. Only one active Fumox server should write the database. This affects replica count, migration strategy, and load distribution.

**Section sources**
- [fumox.kube:8-33](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox.kube#L8-L33)
- [fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)

## Detailed Component Analysis
### Server Container
- **Image name**: Uses a localhost development tag in the example manifest; production deployments should pin to immutable image digests.
- **Environment**: Reads shared variables from the `fumox-env` Secret and admin-only variables from the `fumox-admin` Secret.
- **Ports**:
  - `8080`: Public subscription and source endpoints.
  - `8081`: Admin panel bound to the node’s loopback address.
- **Health checks**: Both liveness and readiness probe the `/healthz` HTTP endpoint on port `8080`, with initialization delay and periodic failure thresholds.
- **Security context**: Non-root user `999`, read-only root filesystem, all Linux capabilities dropped, `RuntimeDefault` seccomp profile, privilege escalation disabled.
- **Resource requests and limits**: `cpu=1`, `memory=512Mi`, both equalized as explicit requests and limits.
- **Volumes**:
  - `config`: hostPath mounted at `/app/config`. This must contain `app.toml`; edits go here when the admin editor is enabled.
  - `data`: PVC named `fumox-data`, mounted at `/app/data`.
  - `geo`: PVC named `fumox-geo`, mounted at `/shared/geo`.
  - `tmp`: emptyDir scratch for SQLite ephemeral files.

```mermaid
flowchart TD
  Start["Pod starts"] --> HealthCheck["HTTP healthz check every 15 seconds<br/>after 10 seconds initial delay"]
  HealthCheck --> Healthy{"Healthy?"}
  Healthy -->|No| Restart["Liveness probe fails after threshold"]
  Healthy -->|Yes| Ready["Readiness marks pod ready"]
  Restart --> Stop["Restart policy handled by runtime or operator"]
```

**Diagram sources**
- [fumox-pod.yaml:53-124](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L53-L124)

**Section sources**
- [fumox-pod.yaml:41-133](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L133)
- [README.md:31-108](https://github.com/viktor45/fumox/blob/main/README.md#L31-L108)

### Worker Pod: Probe Container
- **Command**: Runs `fumox-probe` through the container entrypoint rather than replacing it.
- **Environment**:
  - `FUMOX_MEOW__API_ADDR=127.0.0.1:9090`
  - `FUMOX_MEOW__CONFIG_PATH=/shared/meow/meow.yaml`
  - Shared `fumox-env` Secret containing the controller token and other probe/kernel variables.
- **Volumes**:
  - `config` mounted read-only at `/app/config`.
  - `data` mounted at `/app/data` so the probe can read and write SQLite verdicts.
  - `meow` mounted at `/shared/meow` for kernel configuration exchange.
  - `tmp` emptyDir for scratch space.
- **Resources**: CPU request/limit `0.5`, memory request/limit `256Mi`.
- **Security context**: Same non-root posture as the server but running as user `999`, group `999`.

**Section sources**
- [fumox-pod.yaml:134-199](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L199)

### Optional meow-rs Kernel Sidecar
The manifest includes a third container, `meow`, sharing the worker pod’s network namespace:

- **Network isolation**: Binds its controller API to loopback `127.0.0.1:9090`; nothing is exposed to the node or other pods.
- **Shared configuration**: Reads and receives updates from the `fumox-meow` PVC at `/shared/meow`.
- **Ephemeral state**: Uses an emptyDir backed by memory at `/run/meow` for rendered config, kernel runtime data, and discovery artifacts.
- **Resources**: CPU request/limit `0.75`, memory request/limit `256Mi`.
- **Security context**: User `998`, group `999`, read-only root filesystem, capability drop, no privilege escalation, default seccomp profile.

```mermaid
classDiagram
    class Server {
        "+/sub/:subscription"
        "+/src/:source_id"
        "+/admin/* :8081"
        "+/healthz :8080"
    }
    class Probe {
        "+SQLite reads/writes"
        "+Kernel config writer"
    }
    class MeowKernel {
        "+External controller API on 127.0.0.1:9090"
        "+Generated meow.yaml"
    }
    class SQLiteStorage {
        "+/app/data"
        "+Shared by server and probe"
    }
    class MeowConfig {
        "+/shared/meow"
        "+Shared by probe and kernel"
    }
    Server --> SQLiteStorage : "reads/writes"
    Probe --> SQLiteStorage : "reads/writes"
    Probe --> MeowKernel : "local loopback"
    Probe --> MeowConfig : "writes"
    MeowKernel --> MeowConfig : "reads/rendered"
```

**Diagram sources**
- [fumox-pod.yaml:53-124](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L53-L124)
- [fumox-pod.yaml:134-199](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L199)
- [fumox-pod.yaml:201-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L201-L260)

**Section sources**
- [fumox-pod.yaml:201-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L201-L260)

### Namespaces, Secrets, and Storage
#### Namespace
The manifest does not create a Namespace; it creates Pods directly in the current applied context. Recommended practice is to apply into an application namespace.

#### Required Secrets
Two Secrets are explicitly referenced:

| Secret Name | Referenced By | Typical Contents | Security Note |
|---|---|---|---|
| `fumox-env` | Server, probe, optional kernel | Controller secret such as `FUMOX_MEOW__API_TOKEN`; may include probe/test options like `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS`. | Shared among components that need kernel integration. |
| `fumox-admin` | Server only | Admin token such as `FUMOX_ADMIN__TOKEN`; optionally `FUMOX_ADMIN__SECURE_COOKIES=false` when accessed over plain loopback HTTP. | Must never be mounted into the probe or kernel. |

#### Volumes and Claims
| Volume Mount Path | Manifest Source | Kubernetes Type in Manifest | Runtime Notes |
|---|---|---|---|
| `/app/config` | Server | `hostPath:/opt/fumox/config` | Must contain `app.toml`. Not portable without host access. |
| `/app/data` | Server and probe | PersistentVolumeClaim `fumox-data` | Holds SQLite database. Shared logical backend. |
| `/shared/geo` | Server | PersistentVolumeClaim `fumox-geo` | Holds GeoLite2 `.mmdb` files. Populated by server or preloaded manually. |
| `/shared/meow` | Probe and kernel | PersistentVolumeClaim `fumox-meow` | Contains `meow.yaml` generated by the probe and read by the kernel. |
| `/tmp` | All containers | `emptyDir` | Ephemeral SQLite scratch space. |
| `/run/meow` | Kernel only | `emptyDir{medium: Memory}` | RAM-backed runtime for rendered config and runtime discovery. |

**Important note about Persistence in this Repository**
Although the Kubernetes-shaped manifest uses PersistentVolumeClaims, several comments and configuration paths in the repository refer to Podman semantics:

- `fumox-pod.yaml` comments describe Podman-created named volumes for `fumox-data`, `fumox-geo`, and `fumox-meow`.
- The `.kube` unit describes deletion semantics mirroring `podman compose down`.
- The docker README refers to `podman volume mount <volume>` as a host-access pattern for inspecting or backing up content.

For pure Kubernetes without custom Podman compatibility layers, operators should replace or translate the Pod and related volume assumptions with actual PersistentVolumeClaim definitions and their supporting PersistentVolumes or Dynamic Provisioner claims.

**Section sources**
- [fumox-pod.yaml:41-199](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L199)
- [docker README:61-120](https://github.com/viktor45/fumox/blob/main/docker/README.md#L61-L120)

## Dependency Analysis
### Component Dependencies
```mermaid
graph LR
  AppCode["Application Containers"] --> ImageRegistry["Container Images"]
  Server["fumox-server"] --> DB["SQLite file"]
  Probe["fumox-probe"] --> DB
  Probe --> Kernel["meow-rs external controller"]
  Server --> Config["App configuration"]
  Probe --> KernelConfig["meow configuration"]
  Kernel --> KernelConfig
  Server --> Geo["GeoLite2 databases"]
```

**Diagram sources**
- [fumox-pod.yaml:53-124](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L53-L124)
- [fumox-pod.yaml:134-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L260)
- [README.md:41-93](https://github.com/viktor45/fumox/blob/main/README.md#L41-L93)

### Manifest Dependencies
| Resource | Depends On | Reason |
|---|---|---|
| `Pod: fumox` | `Secret: fumox-env` | Shared runtime/env variables. |
| `Pod: fumox` | `Secret: fumox-admin` | Admin-only credentials. |
| `Pod: fumox` | PVC `fumox-data` | SQLite persistence. |
| `Pod: fumox` | PVC `fumox-geo` | Geo enrichment database files. |
| `Pod: fumox` | `hostPath:/opt/fumox/config` | Read-write application TOML. |
| `Pod: fumox-worker` | `Secret: fumox-env` | Controller token and kernel integration env. |
| `Pod: fumox-worker` | PVC `fumox-meow` | Probe-to-kernel configuration exchange. |
| `Pod: fumox-worker` | PVC `fumox-data` | SQLite database used by the probe. |
| `Pod: fumox-worker` | `hostPath:/opt/fumox/config` | Read-only view of app configuration. |

**Section sources**
- [fumox-pod.yaml:53-124](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L53-L124)
- [fumox-pod.yaml:134-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L260)

## Performance Considerations
### Resource Budget
| Component | CPU Request/Limit | Memory Request/Limit |
|---|---:|---:|
| Server | `1` | `512Mi` |
| Probe | `0.5` | `256Mi` |
| meow-rs | `0.75` | `256Mi` |

The server has the largest budget because it serves subscriptions, renders templates, performs fetches, applies migrations, handles admin API, and manages background tasks. The kernel is computationally bounded by sampling/proxy evaluation, while the probe primarily orchestrates probes and database writes.

### Liveness and Readiness
Both server probes are identical: an HTTP GET against `/healthz` on port `8080` with:
- Initial delay: 10 seconds
- Period: 15 seconds
- Failure threshold: 3

The probe and kernel have no liveness/readiness probes defined in the manifest. For production workloads, consider adding HTTP or gRPC readiness probes if supported by those binaries.

### Replicas and Single-Writer Constraint
Only one active Fumox server should write the SQLite database. The manifest describes `kind: Pod`, not `Deployment`, so it naturally encourages a single instance. Operators must enforce uniqueness by:
- Using labels, topological constraints, or anti-affinity rules.
- Avoiding multiple Deployments pointing at the same PVC for writable database access.
- Keeping only one active job applying schema migrations.

Horizontal scaling should therefore be limited to client request multiplexing behind the reverse proxy, not multiple servers mutating the same SQLite volume concurrently.

### I/O Characteristics
- SQLite file locking occurs when both server and probe write concurrently within the same logical database instance. The design relies on serialization rather than distributed transactions.
- The meow runtime configuration is rendered to a RAM-backed directory, reducing disk pressure during hot reload cycles.
- Geo databases are read from a persistent volume, typically loaded once and cached.

### Optimization Recommendations
- Pin images to SHA256 digests instead of mutable tags for reproducible upgrades.
- Preload GeoLite2 databases into the `fumox-geo` PVC to shorten cold-start downloads.
- Tune probe intervals and backoff based on the number of proxies.
- Place PVCs on storage classes optimized for small, frequent writes since SQLite prefers low-latency block storage.

**Section sources**
- [fumox-pod.yaml:53-124](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L53-L124)
- [fumox-pod.yaml:134-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L134-L260)

## Troubleshooting Guide
### Pending or Bound PVCs
**Symptoms**
- Server or worker containers remain `Pending` or repeatedly crash-restart because `/app/data` is missing.
- Migration errors indicate no writable database.
- Geo enrichment shows missing database files even though volumes appear mounted.

**Actions**
1. Check PersistentVolumeClaim status:
   ```bash
   kubectl get pvc fumox-data fumox-geo fumox-meow --namespace=<application-namespace>
   kubectl describe pvc fumox-data
   ```
2. Inspect PersistentVolume bindings and reclaim policies.
3. If dynamic provisioning is unavailable, create static PersistentVolumes matching the expected access modes, storage capacity, node selectors, and mount points.
4. Confirm storageClassName allows suitable latency and inode counts for SQLite workloads.
5. Do not manually edit files under a SQLite volume while a server is writing.

### Node Storage Constraints
**Symptoms**
- PVC cannot provision due to insufficient node storage, capacity, or StorageClass restrictions.
- Only some nodes can schedule PVC-backed pods.

**Actions**
- Inspect node storage capacity and taints.
- Adjust StorageClass settings such as `allowedTopologies`, zone topology, performance profiles, or quota.
- Use node affinity or anti-affinity to constrain placement when storage is locally attached.
- Validate that the underlying storage supports file locking and concurrent reads with a single writer.

### Image Pull Failures
**Symptoms**
- Container state is `ImagePullBackOff` or `ErrImagePull`.
- The registry returns unauthorized, rate-limited, or not-found errors.

**Actions**
1. Verify image names match the target registry location.
2. For private registries, configure an `imagePullSecrets` entry at the namespace or ServiceAccount level.
3. Test pulling the exact digest outside Kubernetes to rule out transient registry issues.
4. Replace mutable tags with immutable digests once verified.

### DNS Resolution Problems
**Sympects**
- The server cannot reach external source URLs or MaxMind services.
- DNS resolution works on the host but not inside the pod.
- ClusterDNS is misconfigured or blocked by a policy.

**Actions**
- Verify CoreDNS/CoreDNS-like service availability.
- Check node firewalls and egress allowlists for DNS (UDP/TCP 53).
- Add Debugging DNS pods and test `nslookup`/`dig`.
- Ensure outbound HTTPS traffic is allowed for upstream sources and Geo downloads.

### Network Policies Blocking Outbound Connections
**Symptoms**
- Probes succeed internally but fail against upstream proxy lists.
- Geo download fails until manual upload of `.mmdb` files.
- Admin panel functions that call external APIs fail.

**Actions**
- Audit `NetworkPolicy` objects allowing egress to destination CIDRs and TCP 443.
- Avoid overly restrictive default deny policies unless carefully whitelisted.
- Remember the kernel binds only to loopback, so ingress from other pods is not expected.

### Admin Panel Cookie Redirection
**Symptoms**
- Login appears successful in logs but redirects repeatedly to `/admin/login`.
- This happens when the admin panel is served over plain HTTP but secure cookies are required.

**Actions**
- Set `FUMOX_ADMIN__SECURE_COOKIES=false` when accessing the loopback admin interface over HTTP.
- Set it to `true` only when TLS termination is performed by a reverse proxy reaching the application over HTTP.
- Rotate admin tokens cautiously because changes invalidate active sessions.

**Section sources**
- [README.md:77-108](https://github.com/viktor45/fumox/blob/main/README.md#L77-L108)
- [docker README:101-159](https://github.com/viktor45/fumox/blob/main/docker/README.md#L101-L159)
- [fumox-pod.yaml:53-89](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L53-L89)

## Apply Workflow
### 1. Prepare Infrastructure
Create the application namespace first:
```bash
kubectl apply -f namespace.yaml
kubectl config set-context --current --namespace=<application-namespace>
```

Verify the storage subsystem:
```bash
kubectl get storageclass
kubectl describe storageclass
kubectl get sc -o yaml
```

Choose between:
- **Dynamic provisioning**: Let a StorageClass provision PVs automatically when the PVC is created.
- **Static provisioning**: Create PersistentVolumes and bind them to the PVCs beforehand.

### 2. Create Required Secrets
Create `fumox-admin` and `fumox-env` in the same namespace:
```bash
kubectl create secret generic fumox-admin \
  --from-literal=FUMOX_ADMIN__TOKEN="<generated-token>" \
  --from-literal=FUMOX_ADMIN__SECURE_COOKIES="false" \
  --namespace=<application-namespace>

kubectl create secret generic fumox-env \
  --from-literal=FUMOX_MEOW__API_TOKEN="<generated-api-token>" \
  --namespace=<application-namespace>
```

Replace placeholders with cryptographically random values. Keep these values out of version control.

### 3. Create PersistentVolumeClaims
Translate the Pod’s claim references into real cluster storage:

| Claim Name | Suggested Use | Access Mode | Size Guidance |
|---|---|---:|---:|
| `fumox-data` | SQLite database | Usually `ReadWriteOnce` | Based on proxy list size and history retention. |
| `fumox-geo` | GeoLite2 city/ASN databases | Usually `ReadOnlyMany` or `ReadWriteOnce` | Small, fixed size for `.mmdb` files. |
| `fumox-meow` | Probe-to-kernel configuration | Usually `ReadWriteMany` or multiple `ReadWriteOnce` mounts | Small; stores rendered `meow.yaml`. |

Adjust access mode per storage provider. Many SQLite-compatible setups use `ReadWriteOnce`. If the design requires multiple readers, confirm the cluster does not permit concurrent writers.

### 4. Deploy the Application
Apply the manifests:
```bash
kubectl apply -f docker/kube/fumox-pod.yaml
```

Verify:
```bash
kubectl get pods -l app=fumox
kubectl logs -f deployment-or-pod-name -c server
kubectl logs -f deployment-or-pod-name -c probe
kubectl logs -f deployment-or-pod-name -c meow
```

### 5. Update Images
Update the image references in the manifest and reapply:
```bash
kubectl apply -f docker/kube/fumox-pod.yaml
```

Or patch individual resources when using higher-level controllers:
```bash
kubectl rollout restart deployment/fumox --record
```

Best practice for upgrades:
- Build or pull new images.
- Tag them with version and digest metadata.
- Update the manifest.
- Verify migration and health.
- Roll back by reverting the manifest if rollback is supported by your controller.

### 6. Expose the Service
The current Pod publishes ports directly via `hostPort`. That pattern is Podman-oriented and generally undesirable in Kubernetes.

Preferred approaches:

| Exposure Method | When to Use | Behavior |
|---|---|---|
| ClusterIP Service | Internal access within the cluster | Stable in-cluster endpoint, no direct node port. |
| NodePort Service | Development clusters without an Ingress controller | Exposes each node on a fixed high port. |
| LoadBalancer Service | Managed cloud providers | Assigns an external IP from the provider. |
| Ingress | Production front door | Terminates TLS, enables host/path routing, adds auth/metrics/load balancing. |

Example conceptual flow through a ClusterIP and Ingress:
```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant Ingress as "Ingress Controller"
    participant SVC as "ClusterIP Service"
    participant Server as "fumox Pod"

    Browser->>Ingress: HTTPS /sub or /admin
    Ingress->>SVC: HTTP/HTTPS forward
    SVC->>Server: Subscription or admin request
    Server-->>SVC: Response
    SVC-->>Ingress: Response
    Ingress-->>Browser: Encrypted response
```

Do not publish the loopback admin port directly. Instead route `/admin` through an authenticated Ingress path protected by external authentication or bearer token validation.

### 7. Backup the SQLite Volume
**Kubernetes approach**:
- Back up PVC contents using CSI snapshot and restore features if supported.
- Or copy data from a snapshot object or volume snapshot before changing volumes.
- Alternatively, temporarily shut down writers, create a volume snapshot, or copy database contents if the underlying storage allows consistent snapshots.

**Podman/Podman-Kube reference approach**:
- The documentation describes Podman named volumes and suggests using `podman volume mount <volume>` to discover host paths for inspection and copying.
- Treat the SQLite volume as the single authoritative database. Before destructive operations, stop writers and perform a consistent snapshot.

Recommended backup checklist:
- Snapshot `fumox-data`.
- Snapshot or copy `fumox-geo` if manually uploaded Geo files are needed.
- Optionally back up `fumox-meow` if kernel configurations are customized.
- Back up the Secrets and the `app.toml` template separately from the database.

### 8. Rolling Upgrade Migration Behavior
- The server applies the schema on startup and expects ownership over SQLite writes.
- During an upgrade, avoid running two writable server versions simultaneously.
- Prefer a controlled sequence:
  1. Cull pending pods or drain workload.
  2. Update the image in a single pod instance.
  3. Verify migrations succeeded.
  4. Restore read replicas only if the database layer supports safe concurrent reads.
- Monitor the server logs for migration output and any lock contention errors.
- If migration fails, retain the old image and snapshot so rollback remains possible.

```mermaid
stateDiagram-v2
    [*] --> OldVersion
    OldVersion --> ApplyingMigration : "Upgrade started"
    ApplyingMigration --> RunningNewVersion : "Migration succeeds"
    ApplyingMigration --> Rollback : "Migration fails"
    Rollback --> OldVersion : "Restore previous image and state"
    RunningNewVersion --> [*]
```

**Diagram sources**
- [fumox-pod.yaml:41-124](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L124)

**Section sources**
- [docker README:29-159](https://github.com/viktor45/fumox/blob/main/docker/README.md#L29-L159)
- [fumox-pod.yaml:41-260](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L41-L260)
- [README.md:41-108](https://github.com/viktor45/fumox/blob/main/README.md#L41-L108)

## Conclusion
The provided Kubernetes-shaped manifests describe a security-conscious Fumox deployment that separates the public-facing server from the probe and optional proxy kernel. They rely on shared volumes and a SQLite backend, which imposes strong operational constraints: keep the server to a single active writer, manage storage explicitly, isolate secrets carefully, and expose the application through a proper Kubernetes Service and Ingress rather than raw host ports.

When moving from Podman-based kube play into a production Kubernetes cluster, operators should:
- Translate pod semantics into appropriate Deployment or StatefulSet resources with single-writer guarantees.
- Define PersistentVolumeClaims and verify storage class capabilities.
- Inject Secrets securely.
- Introduce readiness and liveness probes for worker components.
- Route traffic through a ClusterIP Service, Ingress controller, and external load balancer.
- Establish backups, snapshots, and rollback procedures around the SQLite volume.