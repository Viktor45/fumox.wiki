# Smoke Tests and Startup Validation

<cite>
**Referenced Files in This Document**
- [smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
- [smoke-down.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh)
- [container-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh)
- [nginx-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh)
- [meow-controller-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh)
- [kube-coldstart-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker-compose.build.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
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
9. [Extending Smoke Checks](#extending-smoke-checks)
10. [Conclusion](#conclusion)

## Introduction

This document explains the operational smoke tests located under `scripts/`. These scripts are lightweight, end-to-end validations rather than unit tests. They run the actual images or local builds against a real container runtime, compose environment, Podman/Kubernetes layout, or reverse proxy, whichever surface needs to be validated for that particular change.

The five main smoke checks cover:

| Script | Purpose | Typical Duration | Environment Boundary |
|---|---|---:|---:|
| `scripts/smoke-up.sh` | Brings up the full three-service stack and verifies health, admin login, token export guards, and stable container lifecycles. | 1–3 minutes | Docker/podman Compose; may download source images; requires network access during image pull and optional GeoLite2 startup download. |
| `scripts/container-smoke.sh` | Validates the server/runtime image mounts, `/healthz`, SQLite creation, and predictable failure with a read-only data mount. | 5–90 seconds per case | Local container runtime only. No external network required after the image exists. |
| `scripts/nginx-smoke.sh` | Validates the nginx TLS front configuration, ACME port-80 behavior, redirect policy, certificate reload via SIGHUP, and log masking. | 15–45 seconds | Local container runtime; uses `openssl`; does not require internet access because it generates a self-signed certificate. |
| `scripts/meow-controller-smoke.sh` | Verifies that meow-rs rejects operation without a controller secret and authenticates only requests carrying the correct token. | 10–60 seconds | Local container runtime; no external proxy probing is performed. |
| `scripts/kube-coldstart-smoke.sh` | Proves a fresh Podman Kube deployment starts the server and probe without restarts and creates its database coldly from an empty volume. | Up to the configured timeout (default 5 minutes), usually less. | Podman kube play on Linux-like environments with rootless storage; uses only locally available images unless pulled beforehand. |

All smoke scripts use exit code 0 for success and nonzero for failure. A successful run ends by printing a clear summary such as:

- `container smoke test: all checks passed`
- `nginx smoke test: all checks passed`
- `meow controller smoke test: all checks passed`
- `kube cold-start smoke test: all checks passed`
- The smoke-up script prints “Smoke stand is up”, followed by public/admin endpoints and generated token locations.

## Project Structure

```mermaid
flowchart TD
    Dev["Developer"] --> Script["Smoke script selected<br/>by reviewer or CI job"]
    Script --> Runtime{"Container/runtime"}
    Runtime --> Compose["Compose project<br/>server + probe + meow"]
    Compose --> Server["fumox-server"]
    Compose --> Probe["fumox-probe"]
    Compose --> Meow["fumox-meow"]
    Script --> ImageCheck["Image-level smoke test"]
    Script --> NginxCheck["Reverse-proxy smoke test"]
    Script --> KubeCheck["Kubernetes-style smoke test"]
    ImageCheck --> Container["Single server container"]
    NginxCheck --> Front["Nginx TLS front with temp cert"]
    KubeCheck --> Pods["Podman kube pods<br/>+ temporary PVC volumes"]
```

**Diagram sources**
- [smoke-up.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L20)
- [container-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L18)
- [nginx-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L1-L18)
- [meow-controller-smoke.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L20)
- [kube-coldstart-smoke.sh:1-25](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L25)

The repository keeps smoke logic together with build helpers, while production manifests live under `docker/`. Scripts operate relative to their parent directory and navigate back into the repository root before reading config files or building images.

### Supported Environments

| Requirement | Details | Failure signal |
|---|---|---|
| Container runtime | Either `docker`, `podman`, or `podman-compose`. Some scripts also detect compose plugins (`docker compose`, `podman compose`). | `error: neither 'docker' nor 'podman' found` or similar toolchain message. |
| Bash compatibility | Uses `set -euo pipefail`, POSIX-compatible path navigation, lsof or `/proc/net/tcp` for port detection, and safe empty-array expansion for macOS bash 3.2. | Missing ports detected through process listing fallbacks. |
| `curl` | Required by `smoke-up.sh`, `container-smoke.sh`, and many HTTP checks elsewhere in the stack. `smoke-up.sh` reports a missing curl early. | `error: curl is required by the smoke checks`. |
| `openssl` | Used by `smoke-up.sh` for admin/controller secrets when available, and by `nginx-smoke.sh`/`meow-controller-smoke.sh` to generate keys or tokens. | Certificate generation or secret creation fails. |
| Root/network permissions | Starting containers, inspecting state, writing to `target/smoke-*` directories, and creating Podman/Pod volumes may require elevated privileges depending on the engine’s security model. | Port bind failure, permission error, or daemon unreachable message. |
| External network access | Only needed when pulling prebuilt images or when the probe actually performs T2 verification; the individual image and controller scripts do not inherently need outbound access. | Missing compose plugin, failed image pull, or outbound firewall blocks the probe’s T2 endpoint. |

The compose definition pins published images by digest, ensuring reproducible builds across runs. The local build overlay swaps those pinned images for `localhost/fumox:local` / `localhost/fumox-meow:local`, enabling review of unpushed changes.

**Section sources**
- [smoke-up.sh:24-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L24-L79)
- [smoke-up.sh:81-156](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L81-L156)
- [container-smoke.sh:12-36](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L12-L36)
- [nginx-smoke.sh:12-34](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L12-L34)
- [meow-controller-smoke.sh:12-30](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L12-L30)
- [docker-compose.yml:1-82](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L82)
- [docker-compose.build.yml:1-39](https://github.com/viktor45/fumox/blob/main/docker-compose.build.yml#L1-L39)
- [README.md:6-41](https://github.com/viktor45/fumox/blob/main/README.md#L6-L41)

## Core Components

Each smoke script focuses on one validation boundary:

| Script | Primary Assertions | Important Ports or Resources |
|---|---|---|
| `smoke-up.sh` | Public listener, admin login page, protected export endpoints, and three settled containers with no restarts. | Host ports default to `18080` (public) and `18081` (admin); both configurable via environment variables. |
| `container-smoke.sh` | `/healthz` responds, SQLite database appears at `/app/data`, and read-only `/app/data` produces a failing start with nonzero exit code. | Random host port mapped to container port 8080. |
| `nginx-smoke.sh` | Configuration syntax check, ACME challenge on port 80, HTTPS redirect everywhere else, TLS handshake, masked logs, and new certificate served after SIGHUP. | Random host ports mapped to container ports 80 and 443. |
| `meow-controller-smoke.sh` | Kernel refuses to start without a controller API secret, rejects unauthenticated and wrong-token requests, accepts a valid Authorization header. | Random host port mapped to controller port 9090. |
| `kube-coldstart-smoke.sh` | Both pods start over Podman Kube, server answers `/healthz`, probe reaches running state, and neither container restarts during schema initialization. | Local loopback port `8080`; Podman volumes named with the process ID suffix. |

**Section sources**
- [smoke-up.sh:24-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L24-L79)
- [smoke-up.sh:232-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L232-L287)
- [container-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L18)
- [container-smoke.sh:38-76](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L38-L76)
- [container-smoke.sh:78-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L78-L128)
- [nginx-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L1-L18)
- [nginx-smoke.sh:40-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L40-L149)
- [meow-controller-smoke.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L20)
- [meow-controller-smoke.sh:32-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L32-L120)
- [kube-coldstart-smoke.sh:1-25](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L25)
- [kube-coldstart-smoke.sh:27-82](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L27-L82)
- [kube-coldstart-smoke.sh:84-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L84-L136)

## Architecture Overview

The smoke tests map to the deployment’s runtime architecture:

```mermaid
graph TB
    subgraph "Local or CI Node"
        SU["smoke-up.sh"]
        CS["container-smoke.sh"]
        NS["nginx-smoke.sh"]
        MC["meow-controller-smoke.sh"]
        KC["kube-coldstart-smoke.sh"]
    end

    subgraph "Runtime Engines"
        DC["docker/podman compose"]
        DR["docker/podman run"]
        PK["podman kube play"]
    end

    subgraph "Fumox Stack"
        Srv["fumox-server<br/>port 8080 / 8081"]
        Prb["fumox-probe"]
        Mew["fumox-meow<br/>controller 9090"]
    end

    subgraph "External Services"
        Ext["Optional network fetches:<br/>images, MaxMind geo DB,<br/>T2 probe targets"]
    end

    subgraph "Reverse Proxy"
        Ng["nginx TLS front<br/>ports 80/443"]
    end

    SU --> DC --> Srv
    SU --> DC --> Prb
    SU --> DC --> Mew
    CS --> DR --> Srv
    NS --> DR --> Ng
    MC --> DR --> Mew
    KC --> PK --> Srv
    KC --> PK --> Prb

    Srv -.-> Ext
    Prb -.-> Ext
```

The smoke stand is deliberately isolated:

- It uses its own Compose project name (`SMOKE_PROJECT`, default `fumox-smoke`).
- Default host ports are shifted to `18080`/`18081` so the primary stack on `8080`/`8081` is untouched.
- Generated credentials are written to private files with restrictive permissions, or printed once via `--show-token`.
- Tear-down is automatic on failure, but volumes are preserved by default so repeated investigations can still inspect the database or exchanged configuration.

**Diagram sources**
- [smoke-up.sh:24-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L24-L79)
- [docker-compose.yml:84-200](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L84-L200)
- [docker-compose.yml:201-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L272)

## Detailed Component Analysis

### Standalone Full-Stack Smoke Test

`scripts/smoke-up.sh` validates the complete Fumox stack as a user would experience it after deployment.

#### What It Does

1. Parses arguments: `--no-build` disables rebuild, `--show-token` prints generated tokens, `-h`/`--help` prints usage stripped from the file header.
2. Restricts the Compose project name to `fumox-smoke` or `fumox-smoke-<suffix>` for safety.
3. Selects a supported compose frontend, then identifies the underlying container CLI for state inspection.
4. Verifies `curl` is present before starting the stack.
5. Detects whether `18080` and `18081` are occupied, using `lsof` when available and falling back to `/proc/net/tcp*`.
6. Generates random admin and meow controller tokens if not provided in the environment.
7. Starts the stack with the local build overlay and waits for core endpoints.
8. Checks that the server, probe, and meow services settle into a running state with zero restarts.
9. Logs a warning if the probe shows a meow-rs backoff.
10. Prints endpoints and generated tokens; clears the failure trap once verified.

#### Expected Results

| Check | Expected Outcome | Interpretation |
|---|---|---|
| Public `/healthz` | HTTP 200 within ~120 seconds | Server listener is reachable. |
| Admin login page | HTTP 200 within ~60 seconds | Admin panel is reachable and rendered. |
| Wrong export token | HTTP 404 within ~30 seconds | Protected export endpoints reject invalid identifiers. |
| Containers settling | Running and no restarts within ~60 seconds | Health checks, migrations, and service wiring stabilized. |
| Meow probe logging | May show a soft warning | Backoff is non-fatal; indicates T2 verification may be unavailable. |

#### Key Risks

- Outbound firewall rules prevent image pulls.
- Network latency delays image download or GeoLite2 startup downloads.
- Port conflicts with the primary stack or another smoke stand.
- Temporary upstream errors causing meow-rs backoff in the probe logs.
- The first run may appear slow because images must be downloaded or built locally.

#### Success Message

On success, the script prints:

```
Smoke stand is up:
  public http://127.0.0.1:18080 (/healthz, /sub/{id}, /src/{id})
  admin http://127.0.0.1:18081/admin
```

It also prints either a file path to each generated token or its value when `--show-token` is used.

**Section sources**
- [smoke-up.sh:1-19](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L19)
- [smoke-up.sh:24-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L24-L79)
- [smoke-up.sh:81-156](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L81-L156)
- [smoke-up.sh:158-200](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L158-L200)
- [smoke-up.sh:201-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L201-L287)
- [docker-compose.yml:84-200](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L84-L200)

### Container-Readiness Smoke Test

`scripts/container-smoke.sh` exercises the server runtime image itself rather than the composed stack. It simulates the essential Kubernetes/compose mounts used by deployments:

- Writable data mount at `/app/data`, owned by UID 999.
- Read-only config mount at `/app/config`.
- Database creation inside the data mount.
- Predictable non-zero failure when the data mount is accidentally made read-only.

#### Validation Flow

```mermaid
flowchart TD
    Start(["Start container-smoke.sh"]) --> Prepare["Create work dirs,<br/>copy app.toml,<br/>chown data to UID 999"]
    Prepare --> RunNormal["Run container with writable /app/data"]
    RunNormal --> WaitHealthz["Poll /healthz for 120 seconds"]
    WaitHealthz --> Healthy{"Service healthy?"}
    Healthy -->|"No"| FailExit["Fail: exited or timed out"]
    Healthy -->|"Yes"| CheckDB["Check fumox.db exists"]
    CheckDB --> Exists{"Database exists?"}
    Exists -->|"No"| FailMissingDB["Fail: database not created"]
    Exists -->|"Yes"| CleanupNormal["Remove normal container"]
    CleanupNormal --> RoRun["Run container with read-only /app/data"]
    RoRun --> WaitForExit["Wait up to 60 seconds for failure"]
    WaitForExit --> Failed{"Exited with nonzero code?"}
    Failed -->|"No"| FailRoCase["Fail: container still running"]
    Failed -->|"Code zero"| FailZeroCode["Fail: exited zero"]
    FailExit --> End([Failure])
    FailMissingDB --> End
    FailRoCase --> End
    FailZeroCode --> End
    Passed["All cases passed"] --> End
```

**Diagram sources**
- [container-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L18)
- [container-smoke.sh:38-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L38-L128)

#### Expected Response Codes and Artifacts

- `/healthz` returns HTTP 200 normally.
- `fumox.db` must appear in the mounted data directory.
- Read-only `/app/data` must cause the container to exit with a nonzero exit code rather than remain alive silently.

#### Typical Duration

- Normal lifecycle: about 5–40 seconds depending on image availability and startup performance.
- Read-only failure case: about 10–60 seconds, because the script polls until the container exits.

#### Troubleshooting Notes

- If ownership cannot be assigned (rootless engines or macOS), the script continues but may hit a permission error instead of a meaningful application-level failure.
- The work directory is cleaned up automatically via a trap.
- Diagnostic output includes the failed container’s logs.

**Section sources**
- [container-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L18)
- [container-smoke.sh:19-36](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L19-L36)
- [container-smoke.sh:38-76](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L38-L76)
- [container-smoke.sh:78-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L78-L128)

### Nginx Reverse-Proxy Smoke Test

`scripts/nginx-smoke.sh` validates the nginx front used in the default deployment flavor. Its assertions are security-oriented:

1. Configuration passes `nginx -t`.
2. `.well-known/acme-challenge/` on port 80 serves a plain response rather than redirecting to HTTPS.
3. All other HTTP paths, including `/sub?x=1`, return a 301 redirect to HTTPS.
4. TLS handshake succeeds on port 443 even when the upstream is absent; the expected HTTP result from the upstream request is intentionally irrelevant, since the TLS layer itself must pass.
5. Raw export tokens never appear in the nginx access log.
6. Replacing the certificate and sending SIGHUP reloads the new certificate.

#### Validation Flow

```mermaid
sequenceDiagram
    participant Script as "nginx-smoke.sh"
    participant Engine as "docker/podman"
    participant Front as "nginx front"
    participant OpenSSL as "openssl"

    Script->>Engine: Start nginx with temp certs and env vars
    Engine-->>Front: Publish ports 80 and 443
    Script->>OpenSSL: Generate self-signed certificate pair
    Script->>Front: Request /.well-known/acme-challenge/
    Front-->>Script: 404 (must NOT redirect)
    Script->>Front: Request /sub on HTTP
    Front-->>Script: 301 https://...
    Script->>OpenSSL: Verify TLS fingerprint on 443
    Script->>Front: Hit /export endpoints
    Script->>Engine: Inspect access logs
    Engine-->>Script: Token masked
    Script->>Engine: Replace certificates and send SIGHUP
    Script->>OpenSSL: Confirm new certificate fingerprint
```

**Diagram sources**
- [nginx-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L1-L18)
- [nginx-smoke.sh:40-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L40-L149)

#### Supported Behavior

- The upstream addresses in the environment variables point to `127.0.0.1:8080` and `:8081`, which are deliberately unbound in the test so failures cannot be mistaken for successful proxy routing.
- The script asserts `404` for the ACME webroot location and `301` for redirects.
- It validates both raw token leakage and the absence of the expected masked URI pattern in logs.
- Certificate reload is exercised by generating a second certificate, replacing the mounted files, and reloading with HUP.

#### Expected Duration

Typically 15–45 seconds after the image exists, dominated by container startup and two certificate generations plus an SIGHUP wait.

#### Common Failure Signals

- Port discovery fails if the engine cannot resolve the mapped port.
- ACME webroot returning a redirect would break HTTP-01 challenges.
- TLS handshake returns empty output.
- Raw tokens appear in logs.
- The refreshed certificate has the same SHA-256 fingerprint as the original, meaning the reload did not take effect.

**Section sources**
- [nginx-smoke.sh:1-18](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L1-L18)
- [nginx-smoke.sh:36-47](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L36-L47)
- [nginx-smoke.sh:49-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L49-L149)

### Meow Controller Smoke Test

`scripts/meow-controller-smoke.sh` protects a critical security contract: the external controller must not start without authentication, and unauthenticated or unauthorized requests must not be accepted.

#### Security Assertions

| Scenario | Required Outcome |
|---|---|
| Meow starts without `FUMOX_MEOW__API_TOKEN` | Process exits with a nonzero code; the kernel refuses to start insecurely. |
| Unauthenticated `GET /version` | Non-successful response; any 2xx acceptance is treated as failure. |
| Incorrect bearer token | Non-successful response; any 2xx acceptance is treated as failure. |
| Correct bearer token | Successful response in the 2xx range. |

#### Validation Flow

```mermaid
flowchart TD
    Start(["Start meow-controller-smoke.sh"]) --> Secret["Generate controller secret"]
    Secret --> NoAuth["Run kernel without FUMOX_MEOW__API_TOKEN"]
    NoAuth --> ExitCheck{"Exited with nonzero code?"}
    ExitCheck -->|"No"| FailStart["Fail: started without secret"]
    ExitCheck -->|"Yes"| Authed["Start kernel with secret and bound controller port"]
    Authed --> SocketReady["Wait for TCP listener"]
    SocketReady --> Request["Send /version without Authorization"]
    Request --> Reject1{"Non-2xx?"}
    Reject1 -->|"No"| FailUnauth["Fail: accepted without authorization"]
    Reject1 -->|"Yes"| WrongToken["Send /version with wrong secret"]
    WrongToken --> Reject2{"Non-2xx?"}
    Reject2 -->|"No"| FailWrongToken["Fail: accepted wrong secret"]
    Reject2 -->|"Yes"| ValidToken["Send /version with correct secret"]
    ValidToken --> Accept{"2xx response?"}
    Accept -->|"No"| FailValidToken["Fail: rejected valid secret"]
    Accept --> Pass(["Controller security checks passed"])
```

**Diagram sources**
- [meow-controller-smoke.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L20)
- [meow-controller-smoke.sh:32-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L32-L120)

#### Typical Duration

The worst case is around 60 seconds because the controller comes up asynchronously. During startup the socket may open before the authentication handler fully rejects anonymous requests, so the script waits for connection readiness before validating response codes.

#### Diagnostic Output

If the unauthenticated case succeeds, the script immediately reports it as a security failure. On delay-related problems, the script inspects whether the container remained alive or died unexpectedly.

**Section sources**
- [meow-controller-smoke.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L20)
- [meow-controller-smoke.sh:32-67](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L32-L67)
- [meow-controller-smoke.sh:69-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L69-L120)

### Kubernetes Cold-Start Smoke Test

`scripts/kube-coldstart-smoke.sh` is designed to validate the Podman-based Kubernetes layout with truly fresh volumes. A normal second run would hide broken cold-start behavior, so the script creates uniquely named volumes and a temporary manifest derived from `docker/kube/fumox-pod.yaml`.

#### What It Validates

1. Podman is available.
2. The shipped Kubernetes manifest exists.
3. Temporary namespaced volumes are created for data, geolocation data, and meow exchange.
4. Volume ownership matches the containers’ effective user/group IDs:
   - Data and geo volumes owned by UID 999, GID 999.
   - Meow exchange group-writable for GID 999 so the probe writes and the kernel reads.
5. The modified temporary manifest substitutes the image names, config path, and volume claim names.
6. Both the server and probe reach a stable state without restarting.
7. The server’s `/healthz` returns successfully within a bounded timeout.

#### Cold-Start Sequence

```mermaid
flowchart TD
    Setup["Prepare temp dir,<br/>create named volumes,<br/>fix ownership"] --> Manifest["Derive custom kube manifest"]
    Manifest --> Secrets["Create podman secrets<br/>for admin token and controller secret"]
    Secrets --> Play["podman kube play"]
    Play --> Healthz["Wait for /healthz on 8080"]
    Healthz --> ProbeFind["Locate probe pod"]
    ProbeFind --> Restarts{"Both containers restarted?"}
    Restarts -->|"Yes"| FailRestart["Fail: cold start is race-prone"]
    Restarts -->|"No"| Success(["Cold start OK"])
```

**Diagram sources**
- [kube-coldstart-smoke.sh:1-25](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L25)
- [kube-coldstart-smoke.sh:27-82](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L27-L82)
- [kube-coldstart-smoke.sh:84-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L84-L136)

#### Important Precondition

Podman is required. The script reports explicitly that Podman is needed and rejects execution if it is missing. Docker is not sufficient for this script because it depends on `podman kube play`.

#### Timing

The whole run can take up to `FUMOX_TIMEOUT` seconds (default 300). Two separate deadlines exist: one for `/healthz` and one for finding the probe pod. Neither container may restart during a clean cold start.

#### Diagnostics on Failure

A failure prints:

- Podman container list.
- Last lines of the server logs.
- Last lines of the probe logs.

This makes startup failures easier to diagnose than a bare timeout.

**Section sources**
- [kube-coldstart-smoke.sh:1-25](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L1-L25)
- [kube-coldstart-smoke.sh:27-82](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L27-L82)
- [kube-coldstart-smoke.sh:84-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L84-L136)

## Dependency Analysis

```mermaid
graph LR
    SMU["smoke-up.sh"] --> DC["docker-compose.yml"]
    SMU --> DCOB["docker-compose.build.yml"]
    SMU --> CURI["curl"]
    SMU --> DOCKER["docker/podman"]

    CSC["container-smoke.sh"] --> DOCKER
    CSC --> IMAGE["localhost/fumox:local"]

    NSC["nginx-smoke.sh"] --> DOCKER
    NSC --> NGINX["localhost/fumox-nginx:local"]
    NSC --> OPENSSL["openssl"]

    MCS["meow-controller-smoke.sh"] --> DOCKER
    MCS --> MEOW["localhost/fumox-meow:local"]
    MCS --> OPENSSL

    KCS["kube-coldstart-smoke.sh"] --> PODMAN["podman"]
    KCS --> MANIFEST["docker/kube/fumox-pod.yaml"]
```

**Diagram sources**
- [smoke-up.sh:24-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L24-L79)
- [container-smoke.sh:12-36](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L12-L36)
- [nginx-smoke.sh:12-34](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L12-L34)
- [meow-controller-smoke.sh:12-30](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L12-L30)
- [kube-coldstart-smoke.sh:27-44](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L27-L44)

### Composed Stack Relationships

```mermaid
flowchart LR
    Sub["Public subscription listeners<br/>port 8080"] --> Srv["fumox-server"]
    Admin["Admin panel<br/>port 8081"] --> Srv
    Srv --> DB["SQLite database<br/>fumox-data"]
    Srv --> Geo["Geo databases<br/>fumox-geo"]
    Prb["fumox-probe"] --> Srv
    Prb --> MeowCtrl["meow controller<br/>port 9090 (compose network only)"]
    Prb --> Exchange["meow YAML exchange<br/>fumox-meow"]
```

**Diagram sources**
- [docker-compose.yml:84-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L84-L272)

The key observation for smoke testing is that the controller is intentionally internal to the compose network and secured by a bearer token. The smoke test validates this contract by directly starting meow alone for its own security-focused check, while the full-stack smoke stands verify the broader service interactions indirectly through health, logs, and restart stability.

**Section sources**
- [docker-compose.yml:1-82](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L82)
- [docker-compose.yml:84-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L84-L272)

## Performance Considerations

| Operation | Main Cost | Mitigation |
|---|---|---|
| `smoke-up.sh` with `--build` | Building server and meow images locally. | Prefer cached images; avoid unnecessary rebuilds. |
| First-time image pulls | Network bandwidth and registry latency. | Pull images ahead of CI or repeat runs. |
| Geo enrichment download | Startup waits briefly for MaxMind databases. | Supply `.mmdb` files in the geo volume for offline runs. |
| Nginx smoke test | Cert generation, container startup, SIGHUP reload. | Runs quickly after the image exists. |
| Meow controller smoke test | Waiting for asynchronous controller startup. | Increase deadline only if the host is throttling CPU or I/O. |
| Kubernetes cold start | Volume provisioning, schema migration, initial probes. | Use SSD-backed storage and pre-warmed images. |

The compose healthcheck and smoke timeouts are intentionally generous to tolerate slow disks, virtualized filesystems, and cold caches. However, long-running hangs are still guarded by explicit deadlines and per-request curl connect/transfer timeouts.

**Section sources**
- [docker-compose.yml:128-168](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L128-L168)
- [smoke-up.sh:201-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L201-L287)
- [README.md:43-68](https://github.com/viktor45/fumox/blob/main/README.md#L43-L68)

## Troubleshooting Guide

### False-Negative: Outbound Firewall Blocks Image Pulls or Geo Downloads

**Symptoms:**

- `smoke-up.sh` stalls or fails shortly after bringing up containers.
- The server starts but later shows geo-disabled warnings.
- Repeated runs fail differently when a transient registry download pauses.

**Likely Causes:**

- Corporate outbound firewall rules block GHCR or MaxMind.
- DNS resolution is slow or intermittently blocked.
- The proxy chain in use restricts destination domains.
- Temporarily unavailable upstream feeds or T2 probe targets.

**Diagnostics:**

- Verify that `docker info` or `podman info` works from the same shell.
- Confirm DNS resolution for `ghcr.io` and, when needed, MaxMind and Google endpoints.
- Check compose logs for image pull errors or background geo download activity.
- For probe-specific issues, search for backoff or upstream connectivity messages.

**Fixes:**

- Provide images manually in advance.
- Supply static `.mmdb` files under the configured geo directory.
- Relax outbound restrictions for known registry endpoints.
- Set a custom `FUMOX_MEOW__TEST_URL` if the default GCP probe target is blocked locally or regionally.

**Section sources**
- [README.md:43-68](https://github.com/viktor45/fumox/blob/main/README.md#L43-L68)
- [docker-compose.yml:201-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L272)
- [smoke-up.sh:267-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L267-L287)

### False-Negative: Slow Upstreams During Health Checking

**Symptoms:**

- The script reports a deadline exceeded even though the container eventually comes up.
- A transient 502 or timeout causes a false failure.

**Relevant Design Detail:**

Health checks in `smoke-up.sh` use short connect and transfer timeouts, retry with sleeps, and stop polling after a fixed deadline. This avoids infinite hangs but can miss genuinely flaky networks on slow infrastructure.

**Mitigation:**

- Rerun after clearing temporary network issues.
- Avoid running smoke checks under heavy disk or CPU pressure.
- Do not increase sleep intervals blindly; first determine whether the failure is network or service startup.
- For Kubernetes cold-start checks, adjust `FUMOX_TIMEOUT` only when you understand that a longer startup is expected on your platform.

**Section sources**
- [smoke-up.sh:232-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L232-L287)
- [container-smoke.sh:54-76](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L54-L76)
- [kube-coldstart-smoke.sh:96-120](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L96-L120)

### False-Negative: DNS Latency

**Symptoms:**

- Container startup succeeds but `/healthz` does not answer within the expected time.
- Nginx or reverse proxy setup resolves slowly.
- Images load very late in the bring-up sequence.

**Diagnostics:**

- Test `curl`, DNS resolution, and the container runtime separately.
- Run the failing script with verbose output to see where the first wall-clock delay occurs.
- Confirm whether the delay happens before or after `up` completes.

**Section sources**
- [smoke-up.sh:69-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L69-L79)
- [container-smoke.sh:43-76](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L43-L76)
- [nginx-smoke.sh:75-98](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L75-L98)

### False-Negative: Port Conflicts

**Symptoms:**

- `smoke-up.sh` aborts with a port-in-use message.
- A previous smoke stand or the primary stack owns `18080` or `18081`.

**Likely Cause:**

Multiple smoke runs were left behind, or the default ports overlap with another service.

**Fixes:**

```bash
SMOKE_PUBLIC_PORT=18090 \
SMOKE_ADMIN_PORT=18091 \
scripts/smoke-up.sh
```

If stale containers remain, tear them down first:

```bash
SMOKE_PROJECT=fumox-smoke \
scripts/smoke-down.sh
```

Use `SMOKE_PROJECT=fumox-smoke-run2` when isolating parallel runs. Volumes and projects are matched by name, so mistyped values are rejected for dangerous teardown operations.

**Section sources**
- [smoke-up.sh:47-79](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L47-L79)
- [smoke-up.sh:117-156](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L117-L156)
- [smoke-down.sh:15-47](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L15-L47)

### False-Negative: Temporary Network Errors During Health Checking

**Symptoms:**

- One attempt returns an unexpected or empty HTTP code.
- The script prints “did not answer…within the deadline.”
- The last line mentions that `curl` produced no answer.

**Interpretation:**

Empty output means no response was returned at all, possibly a missing tool, unreachable URL, or dead host. A numeric HTTP code means a response was received but not the expected status.

**Recommended Action:**

Re-run after confirming network connectivity. For transient issues, retries are safer than permanently raising global timeouts.

**Section sources**
- [smoke-up.sh:232-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L232-L287)
- [container-smoke.sh:54-76](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L54-L76)

### False-Negative: Flaky Probe Samples

**Symptoms:**

- The full-stack smoke test prints a warning that the probe logged a meow-rs backoff.
- T2 tunnel checks are unavailable even though server and admin panels work.
- A reviewer sees the smoke test succeed but observes that proxy verification is degraded.

**Important Note:**

The meow-rs backoff warning is intentionally soft. It does not fail the smoke test because the tunnel depends on external reachability. This is different from the controller smoke test, which validates authentication independently of outbound proxy probing.

**Remediation:**

- Ensure outbound access to `FUMOX_MEOW__TEST_URL`, which defaults to a Google HTTP/2 probe endpoint.
- Change the variable for restricted environments.
- Investigate compose networking or firewall policies if the probe cannot reach the controller internally.

**Section sources**
- [docker-compose.yml:228-247](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L228-L247)
- [smoke-up.sh:267-287](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L267-L287)
- [meow-controller-smoke.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L1-L20)

## Extending Smoke Checks

### Adding Checks Against Custom Profiles

Smoke tests should follow the existing separation between infrastructure assertions and profile-driven behavior:

1. Keep protocol and mount assertions in a container-level smoke script.
2. Profile-specific endpoints belong in a dedicated smoke or integration test that runs after the service is healthy.
3. Derive the expected HTTP status, body shape, or token-guarded export behavior from the actual client-facing contract defined in the server and admin interfaces.
4. Protect sensitive profile data by generating randomized identifiers, just as the smoke scripts generate randomized tokens.
5. Do not hardcode shared development assets unless they are part of the default fixture.

### Adapting Pipeline Inputs

When extending smoke checks to custom profiles, pipelines, or third-party proxy feeds:

- Parameterize the input through environment variables rather than editing the script.
- Pin external inputs by digest or exact reference when security matters.
- Add timeouts proportional to the size of the input and network conditions.
- Separate fast-path failures (missing tools, bad image tags) from slow-path failures (network, ingestion, or probe results).
- Keep diagnostic output deterministic enough to reproduce locally.

### Integrating With CI

A pipeline should execute smoke checks in increasing scope:

| Stage | Script | Reason |
|---|---|---|
| Fast path | `container-smoke.sh` | Validates image behavior without waiting for the full composed ecosystem. |
| Reverse-proxy path | `nginx-smoke.sh` | Validates TLS front behavior. |
| Controller path | `meow-controller-smoke.sh` | Validates security contract. |
| Full stack | `smoke-up.sh --no-build` | Runs the assembled runtime when images are already available. |
| Optional cluster-like path | `kube-coldstart-smoke.sh` | Requires Podman Kube support and may need more time. |

Avoid running the full-stack smoke check against a prebuilt image if a regression could lie in compose behavior. Conversely, avoid rebuilding images before every check unless source changed.

### Guardrails for Third-Party Proxy Feeds

Do not treat inbound feeds as trusted:

- Respect SSRF guard settings and probe flags intended for isolated test setups.
- Never enable private or loopback-target probing outside a controlled environment.
- Cache or pin feed inputs during automated testing to avoid flakes from changing third-party content.
- Separate feed content verification from network reachability verification.
- Report feed retrieval failures distinctly from application startup failures.

**Section sources**
- [docker-compose.yml:128-168](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L128-L168)
- [docker-compose.yml:201-247](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L247)
- [README.md:70-101](https://github.com/viktor45/fumox/blob/main/README.md#L70-L101)

## How to Run Locally

### Bring Up and Verify the Full Stack

```bash
./scripts/smoke-up.sh
```

After success:

- Public endpoints: `http://127.0.0.1:18080`
- Admin panel: `http://127.0.0.1:18081/admin`

If the build takes too long or is unnecessary:

```bash
./scripts/smoke-up.sh --no-build
```

If tokens cannot be saved privately:

```bash
./scripts/smoke-up.sh --show-token
```

To isolate multiple concurrent smoke stands:

```bash
SMOKE_PROJECT=fumox-smoke-test1 \
SMOKE_PUBLIC_PORT=18090 \
SMOKE_ADMIN_PORT=18091 \
./scripts/smoke-up.sh
```

To remove a previously started stand:

```bash
./scripts/smoke-down.sh
```

To also delete disposable volumes:

```bash
./scripts/smoke-down.sh --purge-volumes
```

**Section sources**
- [smoke-up.sh:4-19](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L4-L19)
- [smoke-up.sh:288-339](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L288-L339)
- [smoke-down.sh:1-36](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L1-L36)
- [smoke-down.sh:38-134](https://github.com/viktor45/fumox/blob/main/scripts/smoke-down.sh#L38-L134)

### Validate the Server Runtime Image

```bash
./scripts/container-smoke.sh
```

Override the image under test:

```bash
FUMOX_IMAGE=myregistry.example.local/fumox:sha256:abc123 \
./scripts/container-smoke.sh
```

Or pass the image as a positional argument:

```bash
./scripts/container-smoke.sh localhost/fumox:local
```

**Section sources**
- [container-smoke.sh:6-28](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L6-L28)

### Validate the Nginx TLS Front

```bash
./scripts/nginx-smoke.sh
```

Override the image:

```bash
FUMOX_NGINX_IMAGE=myregistry.example.local/fumox-nginx:local \
./scripts/nginx-smoke.sh
```

**Section sources**
- [nginx-smoke.sh:6-34](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L6-L34)

### Validate the Meow Controller Security Model

```bash
./scripts/meow-controller-smoke.sh
```

Override the image:

```bash
FUMOX_MEOW_IMAGE=myregistry.example.local/fumox-meow:local \
./scripts/meow-controller-smoke.sh
```

**Section sources**
- [meow-controller-smoke.sh:6-30](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L6-L30)

### Validate Podman-Kubernetes Cold Start

```bash
./scripts/kube-coldstart-smoke.sh
```

Adjust images or overall timeout:

```bash
FUMOX_IMAGE=localhost/fumox:local \
FUMOX_MEOW_IMAGE=localhost/fumox-meow:local \
FUMOX_TIMEOUT=600 \
./scripts/kube-coldstart-smoke.sh
```

**Section sources**
- [kube-coldstart-smoke.sh:6-25](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L6-L25)

## Interpreting Output

### Success

Every smoke script ends with a human-readable success statement after completing all checkpoints. Examples include:

- `container smoke test: all checks passed`
- `nginx smoke test: all checks passed`
- `meow controller smoke test: all checks passed`
- `kube cold-start smoke test: all checks passed`
- `Smoke stand is up:` followed by endpoints and token information.

Success means only the assertions covered by that script are valid. Passing the container smoke test does not prove that external proxies, reverse proxies, Kubernetes, or remote proxy sources are working.

### Partial Warnings

The full-stack smoke test may print a warning about a meow-rs backoff while still succeeding. Treat this as:

- Infrastructure passed its basic expectations.
- Tunnel verification against external targets is potentially impaired.
- Review the probe logs for upstream failures or connectivity issues.

### Failure

Failures are printed to stderr and terminate with a nonzero exit code. They also typically include:

- The failing assertion.
- Whether the failure was caused by an HTTP status mismatch, missing tool, unreachable URL, port conflict, or unexpected container lifecycle.
- Relevant recent logs where applicable.

When diagnosing, look for:

- The first error message rather than later cleanup output.
- Whether the failure happened before `docker compose up`.
- Whether the container stopped during health polling.
- Whether a transient 502 or timeout was interpreted as a legitimate protocol failure.

**Section sources**
- [smoke-up.sh:288-339](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L288-L339)
- [container-smoke.sh:78-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L78-L128)
- [nginx-smoke.sh:49-149](https://github.com/viktor45/fumox/blob/main/scripts/nginx-smoke.sh#L49-L149)
- [meow-controller-smoke.sh:32-120](https://github.com/viktor45/fumox/blob/main/scripts/meow-controller-smoke.sh#L32-L120)
- [kube-coldstart-smoke.sh:84-136](https://github.com/viktor45/fumox/blob/main/scripts/kube-coldstart-smoke.sh#L84-L136)

## Conclusion

The smoke scripts form a layered validation suite. Each script has a narrow purpose:

- `smoke-up.sh` validates the assembled stack.
- `container-smoke.sh` validates runtime-image volume and health behavior.
- `nginx-smoke.sh` validates TLS front behavior and log masking.
- `meow-controller-smoke.sh` validates the kernel’s security contract without requiring external proxies.
- `kube-coldstart-smoke.sh` validates a Podman-Kube cold start with fresh volumes and no restarts.

For reliable reviews, prefer running the smallest relevant check first. Use the full-stack smoke test when compose wiring, credential isolation, or multi-container startup behavior might be affected. Keep external dependencies out of fast failure paths where possible, and always distinguish genuine service defects from transient network or infrastructure delays.