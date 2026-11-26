# Reverse Proxy

<cite>
**Referenced Files in This Document **
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)
- [docker/nginx/Dockerfile](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile)
- [docker/nginx/nginx.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf)
- [docker/nginx/templates/default.conf.template](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template)
- [docker/nginx/resolver-compose.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf)
- [docker/nginx/resolver-podman.conf](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [When to Use Each Option](#when-to-use-each-option)
4. [Nginx Container Architecture](#nginx-container-architecture)
5. [Default Nginx Configuration](#default-nginx-configuration)
6. [Resolver and DNS Behavior](#resolver-and-dns-behavior)
7. [TLS and Certificate Termination](#tls-and-certificate-termination)
8. [General Reverse Proxy Integration Patterns](#general-reverse-proxy-integration-patterns)
9. [Client IP Preservation and Security Headers](#client-ip-preservation-and-security-headers)
10. [Performance, Timeouts, and Buffering](#performance-timeouts-and-buffering)
11. [Validation Procedures](#validation-procedures)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction
Fumox exposes two HTTP frontiers:

- A public listener for proxy subscriptions, source lists, exports, and health checks.
- An admin panel for configuration management, logs, profiles, proxies, sources, and pipeline editing.

By default, the public subscription ports are reachable from the container host or external network, while the admin panel binds only to loopback unless a reverse proxy is placed in front. The included Nginx image is an optional TLS front that terminates HTTPS and forwards requests to both listeners. It is not required; Fumox can also be integrated behind any existing reverse proxy, API gateway, or cloud ingress controller.

This document explains how the Nginx container option works, when you should choose it versus integrating Fumox into your own gateway, and what headers, timeouts, DNS resolution, rate limiting, authentication, and security settings must be configured regardless of deployment.

**Section sources**
- [README.md:1-40](https://github.com/viktor45/fumox/blob/main/README.md#L1-L40)
- [docker-compose.yml:69-103](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L69-L103)

## Project Structure
The reverse proxy material lives under `docker/nginx`. Its key files form three layers:

| File | Responsibility |
|---|---|
| `docker/nginx/Dockerfile` | Builds one of two Nginx flavours (`compose`, `podman`), copies the resolver file and templates, sets upstream environment variables, and exposes port 80 (ACME + redirect) and 443 (HTTPS). |
| `docker/nginx/nginx.conf` | Global HTTP server block: MIME types, access log format, body size limits, keep-alive timeout, and inclusion of the flavour-specific resolver. |
| `docker/nginx/templates/default.conf.template` | Two HTTPS/TLS server blocks: the ACME challenge, the HTTP-to-HTTPS redirect, the `/admin/events` SSE stream, general `/admin` routing, and the public subscription routing. |
| `docker/nginx/resolver-compose.conf` | Configures Docker's embedded resolver `127.0.0.11` for service-name discovery in Docker Compose. |
| `docker/nginx/resolver-podman.conf` | Starts empty because the podman/kube variant resolves literal loopback addresses inside the same pod. |

```mermaid
graph TB
    Client["Client<br/>HTTP/S"] --> Nginx80["Nginx port 80"]
    Nginx80 --> Certbot["ACME challenge<br/>/.well-known/acme-challenge/"]
    Nginx80 --> Redirect["HTTP → HTTPS redirect"]
    Client --> Nginx443["Nginx port 443<br/>TLS termination"]
    Nginx443 --> AdminSSE["/admin/events<br/>SSE stream"]
    Nginx443 --> AdminPages["/admin<br/>Admin panel pages"]
    Nginx443 --> PublicSub["Public listener<br/>/sub, /src, /export, /healthz"]
    AdminSSE --> UpstreamAdmin["Upstream admin<br/>FUMOX_UPSTREAM_ADMIN"]
    AdminPages --> UpstreamAdmin
    PublicSub --> UpstreamPublic["Upstream public<br/>FUMOX_UPSTREAM_PUBLIC"]
```

**Diagram sources**
- [docker/nginx/Dockerfile:35-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L35-L74)
- [docker/nginx/nginx.conf:43-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L43-L106)
- [docker/nginx/templates/default.conf.template:24-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L24-L147)

**Section sources**
- [docker/nginx/Dockerfile:1-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L1-L74)
- [docker/nginx/nginx.conf:1-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L1-L106)
- [docker/nginx/templates/default.conf.template:1-23](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L1-L23)

## When to Use Each Option

### Use the provided Nginx container when:
- You need a ready HTTPS front without writing custom gateway configurations.
- You want HTTP-to-HTTPS redirection and support for Let’s Encrypt via `certbot`'s webroot challenge.
- You deploy with Docker Compose and prefer the `compose` build flavour that resolves the `server` service through Docker's internal DNS.
- You use Podman quadlet or Kubernetes and prefer the `podman` flavour where Nginx runs alongside Fumox in the same pod and connects over loopback.
- You want consistent logging, header forwarding, timeouts, and buffering tuned for Fumox’s admin SSE, subscription responses, and import payloads.

### Integrate Fumox into an existing proxy when:
- Your organization already operates Nginx, Traefik, HAProxy, Envoy, APISIX, Kong, Istio, Linkerd, NGINX Plus, AWS ALB/NGINX Ingress, GKE Ingress, AKS Ingress, Azure Application Gateway, Cloudflare Tunnel, or another boundary gateway.
- Centralized certificate management, mTLS, mutual auth, advanced ACLs, request transformation, observability, or compliance policies live at the existing edge.
- You do not want additional public-facing containers just for TLS termination.
- You need multi-domain virtual hosts, per-route rate limits, authorization plugins, or custom middleware before traffic reaches Fumox.

In every case, the integration contract is the same: expose HTTP or HTTPS at your gateway, route `/sub`, `/src`, `/export`, `/healthz`, and `/admin` to Fumox, forward trusted client identity, enable Host validation on Fumox, and honor its streaming endpoints and body-size requirements.

**Section sources**
- [docker/README.md:1-21](https://github.com/viktor45/fumox/blob/main/docker/README.md#L1-L21)
- [docker/README.md:152-170](https://github.com/viktor45/fumox/blob/main/docker/README.md#L152-L170)
- [docker-compose.yml:69-103](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L69-L103)

## Nginx Container Architecture

### Container role
The Nginx image is a *front*, not Fumox. It does not fetch proxies, evaluate probe results, render templates, or manage the database. It terminates inbound connections, selects the correct location, preserves identity headers, and forwards them to either:

| Route | Forwarded to | Purpose |
|---|---|---|
| `/admin/events` | Admin panel listener | Live Server-Sent Events dashboard stream |
| `/admin`, `/admin/*` | Admin panel listener | Admin UI, forms, logs, settings, profile/proxy/source editors |
| `/sub/{id}` | Public listener | Proxy subscription endpoint |
| `/src/{slug}` | Public listener | Source-list endpoint |
| `/export/alive/{token}` | Public listener | Persistent connection export endpoint |
| `/export/ready/{token}` | Public listener | Conditional export endpoint |
| `/healthz` | Public listener | Health check endpoint |
| `GET /.well-known/acme-challenge/...` | Filesystem inside Nginx container | Let’s Encrypt ACME verification |
| Other `:`80 requests | Internal redirect to HTTPS | Mandatory HTTPS flow |

### Runtime variables
The template renders these environment variables into Nginx configuration:

| Variable | Default | Meaning |
|---|---:|---|
| `FUMOX_UPSTREAM_PUBLIC` | `server:8080` | Public subscription/admin listener host and port |
| `FUMOX_UPSTREAM_ADMIN` | `server:8081` | Admin-only listener host and port |
| `FUMOX_SERVER_NAME` | `fumox.example.com` | Canonical domain used for redirects and normalised Host forwarding |

```mermaid
sequenceDiagram
    participant Client as "Browser"
    participant Nginx as "Nginx TLS Front"
    participant FumoxPub as "Fumox Public Listener"
    participant FumoxAdmin as "Fumox Admin Listener"

    Client->>Nginx: "HTTPS GET /sub/<id>"
    Nginx->>Nginx: "Normalize Host via map"
    Nginx->>FumoxPub: "proxy_pass with X-Forwarded-* headers"
    FumoxPub-->>Nginx: "Subscription response"
    Nginx-->>Client: "Subscription response"

    Client->>Nginx: "HTTPS GET /admin"
    Nginx->>FumoxAdmin: "proxy_pass with X-Forwarded-* headers"
    FumoxAdmin-->>Nginx: "Admin page"
    Nginx-->>Client: "HTML + assets"

    Note over Client,Nginx: "Certificate termination happens before proxying."
```

**Diagram sources**
- [docker/nginx/templates/default.conf.template:41-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L41-L147)

**Section sources**
- [docker/nginx/Dockerfile:64-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L64-L74)
- [docker/nginx/templates/default.conf.template:1-23](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L1-L23)

## Default Nginx Configuration

### Global behavior
`docker/nginx/nginx.conf` configures shared HTTP-level behavior:

- Includes MIME types.
- Defines a logging format that replaces export URIs carrying bearer tokens with a masked form, protecting subscription links in access logs.
- Sets `sendfile on`.
- Sets `keepalive_timeout 65s`.
- Limits request bodies to 8 MB so the admin panel can submit imports and pipeline definitions.
- Leaves Gzip commented out because some clients may not advertise support and would break negotiation.
- Includes the flavour-specific resolver.
- Serves rendered `conf.d/*.conf` blocks.

```mermaid
flowchart TD
    Start["Nginx startup"] --> InitMime["Load MIME types"]
    InitMime --> DefineLog["Define protected access log format"]
    DefineLog --> SetSendfile["Enable sendfile"]
    SetSendfile --> KeepAlive["Set keepalive timeout"]
    KeepAlive --> BodyLimit["Set client_max_body_size = 8m"]
    BodyLimit --> Resolver["Include resolver.conf"]
    Resolver --> ConfD["Include conf.d/*.conf"]
    ConfD --> Ready["Serve ACME, redirect, HTTPS locations"]
```

**Diagram sources**
- [docker/nginx/nginx.conf:16-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L16-L106)

**Section sources**
- [docker/nginx/nginx.conf:1-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L1-L106)

### Path routing table
The template defines the effective path routes:

| Pattern | Handler | Key behaviour |
|---|---|---|
| `/.well-known/acme-challenge/` | Static filesystem root | Used by certbot in webroot mode |
| `/` on port 80 | Permanent redirect to HTTPS | Uses normalised Host |
| `= /admin/events` | Admin panel SSE stream | Buffering disabled, long read/send timeouts |
| `/admin` prefix | Admin panel and static assets | Buffered, shorter timeouts |
| `/` on port 443 | Public subscription/export endpoints | Buffered, 120-second read/send timeouts |

The exact match for `/admin/events` is intentional: it must bypass buffering so dashboard updates appear promptly rather than waiting for proxy buffers to fill.

```mermaid
flowchart TD
    Request["Incoming HTTPS request"] --> IsACME{"ACME challenge?"}
    IsACME -->|Yes| ServeACME["Serve static challenge file"]
    IsACME -->|No| IsEvents{"Path = /admin/events"}
    IsEvents -->|Yes| SSE["SSE to admin listener<br/>no buffering, long timeout"]
    IsEvents -->|No| IsAdmin{"Path starts with /admin"}
    IsAdmin -->|Yes| Admin["Admin to admin listener<br/>buffered, short timeout"]
    IsAdmin -->|No| Public["Public listener<br/>/sub, /src, /export, /healthz"]
```

**Diagram sources**
- [docker/nginx/templates/default.conf.template:41-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L41-L147)

**Section sources**
- [docker/nginx/templates/default.conf.template:41-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L41-L147)

## Resolver and DNS Behavior

### Two flavours
The Nginx image supports two build flavours selected by `ARG NGINX_FLAVOUR`:

| Flavour | Upstream target | DNS method | Suitable environment |
|---|---|---|---|
| `compose` | `server:8080` and `server:8081` | Docker embedded DNS at `127.0:11` | Docker Compose networks |
| `podman` | Loopback address such as `127.0.0.1:8080` | None needed | Podman quadlet pod, Kubernetes, or any setup where Nginx shares the same pod/network namespace as Fumox |

### Compose resolver
`resolver-compose.conf` points Nginx at Docker's embedded resolver and disables AAAA fallback:

- `resolver 127.0.0.11 valid=10s ipv6=off;`
- Resolution occurs per request because `proxy_pass` uses a variable instead of a literal upstream name.
- This allows Nginx to start before the `server` container has registered its service name.
- It also survives container restarts because each proxy pass re-resolves against the current name registration.
- The comment documents why IPv6 resolution is disabled: some environments return slow AAAA answers, increasing latency during DNS lookups.

### Podman/Kubernetes resolver
`resolver-podman.conf` contains no active resolver directive. When Nginx runs inside the same pod as Fumox, the upstream addresses are literal loopback addresses, so DNS is not part of the path.

```mermaid
flowchart TD
    BuildStart["Build Nginx image"] --> ChooseFlavour{"NGINX_FLAVOUR"}
    ChooseFlavour -->|compose| CopyCompose["Copy resolver-compose.conf"]
    ChooseFlavour -->|podman| CopyPodman["Copy resolver-podman.conf"]
    CopyCompose --> RenameCompose["Rename to resolver.conf"]
    CopyPodman --> RenamePodman["Rename to resolver.conf"]
    RenameCompose --> Runtime["Container runtime"]
    RenamePodman --> Runtime
    Runtime --> ComposeDNS["Compose: resolve 'server' via Docker DNS"]
    Runtime --> PodDNS["Podman/K8s: use loopback, no resolver"]
```

**Diagram sources**
- [docker/nginx/Dockerfile:48-63](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L48-L63)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)

**Section sources**
- [docker/nginx/Dockerfile:48-63](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L48-L63)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)

## TLS and Certificate Termination

### Certificate layout
The Nginx container expects the following files mounted read-only under `/certs`:

| Mount path | Required file | Typical origin |
|---|---|---|
| `/certs/fullchain.pem` | Full certificate chain | Let’s Encrypt / certbot |
| `/certs/privkey.pem` | Private key | Issuer’s generated key |

The container does not bake certificates into the image. After renewal, reload Nginx so it picks up the new chain without restarting the process.

### HTTP and HTTPS behavior
- Port 80 serves the ACME challenge directory and redirects other requests to HTTPS.
- Port 443 enables HTTP/2, loads certificates, restricts protocols to TLS 1.2 and TLS 1.3, selects explicit cipher suites, enables session caching with disabled session tickets, adds an HSTS header, and applies normalised redirects.
- `absolute_redirect off` keeps redirect targets aligned with the browser's connected scheme, host, and port.

### Managed load balancers
When terminating TLS at a cloud provider or external load balancer:

- Send the frontend's original scheme to Fumox through a trusted header (commonly `X-Forwarded-Proto` or a platform-equivalent like `X-Forwarded-Proto: https`).
- Forward the original `Host` value only if the gateway validates the Host before reaching Fumox.
- Forward the original client IP using a trusted proxy header, typically `X-Forwarded-For`, depending on whether the gateway inserts its own hop.
- On Fumox, enable trust for the load balancer's CIDR or service subnet, set the matching trusted proxy header, and add the canonical public hostname to both allowed-hosts lists.
- Disable `Strict-Transport-Security` in the application if the load balancer already sends it; otherwise you risk duplicate headers. Do not disable it merely because the frontend still talks plain HTTP to Fumox behind a trusted proxy; instead, configure proper TLS termination and forwarded-scheme handling.

**Section sources**
- [docker/nginx/Dockerfile:8-33](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L8-L33)
- [docker/nginx/templates/default.conf.template:63-88](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L63-L88)
- [README.md:40-76](https://github.com/viktor45/fumox/blob/main/README.md#L40-L76)

## General Reverse Proxy Integration Patterns

### Mapping Fumox paths
All major gateways should follow this mapping:

| Frontend route | Backend | Important notes |
|---|---|---|
| `/sub/{id}` | Fumox public listener | Subscription download |
| `/src/{slug}` | Fumox public listener | Source list output |
| `/export/alive/{token}` | Fumox public listener | Long-lived connection; avoid aggressive timeouts |
| `/export/ready/{token}` | Fumox public listener | Long-lived conditional export |
| `/healthz` | Fumox public listener | Readiness/liveness probe |
| `/admin/events` | Fumox admin listener | Server-Sent Events; do not buffer |
| `/admin*` | Fumox admin listener | Pages, assets, and POST bodies up to 8 MB recommended |
| `/.well-known/acme-challenge/` | Optional ACME static root | Only needed if the proxy handles renewals |

### Proxy protocol headers
Minimum set for reliable operation behind a trusted reverse proxy:

| Header | Direction | Meaning |
|---|---|---|
| `Host` | Frontend → Backend | Normalised hostname for link generation and allowlist checks |
| `X-Real-IP` | Frontend → Backend | Direct client IP when the gateway does not modify `X-Forwarded-For` |
| `X-Forwarded-For` | Frontend → Backend | Chain of IPs seen by trusted proxies |
| `X-Forwarded-Proto` | Frontend → Backend | Whether the client originally used HTTP or HTTPS |

Some platforms require protocol-version awareness: the public paths should handle HTTP/1.1 properly, and long-lived streams should tolerate keep-alive semantics from the proxy.

### WebSocket considerations
Fumox does not expose WebSockets in the examined configuration; its streaming behavior uses Server-Sent Events. However, future extensions or custom integrations should preserve:

- Upgrade-capable proxying.
- `Connection: upgrade` passthrough when required.
- Per-upgrade time budgeting so a stuck upgrade does not consume fixed worker capacity indefinitely.
- Correct header forwarding so authenticated and proxied flows remain consistent with the HTTP handlers.

### Example patterns by product
The exact syntax varies, but the logical rules are:

- Nginx/Apache: add `location` or `RewriteRule` mappings with proxy headers.
- Traefik: define dynamic backends per path group and enable `forwardHeaders`/trusted IP lists.
- HAProxy: define `http-request set-header` directives with `X-Forwarded-For` and `X-Forwarded-Proto`.
- Envoy: configure cluster and route tables with typed downstream headers.
- Kubernetes Ingress controllers: map `/admin` and public paths to services exposing port 8081 and 8080 respectively, then configure trusted proxies and Host allowlists.
- Cloud managed load balancer: forward `X-Forwarded-For`, `X-Forwarded-Proto`, and `Host` from trusted frontend pools, and enforce TLS at the edge.

**Section sources**
- [docker/nginx/templates/default.conf.template:89-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L89-L147)
- [docker/nginx/nginx.conf:67-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L67-L106)

## Client IP Preservation and Security Headers

### Trusted proxy configuration
When a reverse proxy sits in front of Fumox, configure the following in Fumox:

| Setting | Purpose | Required value example |
|---|---|---|
| `[server].trust_proxy_ips` | Allow the proxy/subnet to be trusted | Compose network CIDR, pod CIDR, or load balancer subnet |
| `[admin].trust_proxy_ips` | Apply the same trust to admin operations | Same proxy subnet |
| `[server].trust_proxy_header` | Identify which header contains the real client IP | Usually `xff` |
| `[admin].trust_proxy_header` | Match the admin listener's expected header | Usually `xff` |
| `[server].allowed_hosts` | Public listener Host allowlist | Canonical hostname such as `fumox.example.com` |
| `[admin].allowed_hosts` | Admin panel Host allowlist | Canonical hostname |

Without these settings:

- Every request can appear to come from the proxy, collapsing per-IP rate limiting to one shared budget.
- Rendered links can point at incorrect schemes or hosts behind HTTPS termination.
- A poisoned `Host` header can influence exported URLs.
- The allowed-hosts protections around subscription export links will fail or behave unexpectedly.

### Cookie security
Keep `[admin].secure_cookies` false when the admin panel is served directly over plain HTTP. Set it true only when TLS is terminated before the admin listener, including when using the Nginx container or another HTTPS front.

### Security headers
The Nginx container adds:

- `Strict-Transport-Security` with a max age of one year.
- HSTS protection after enabling SSL.
- Protected access logging that masks token-bearing export paths.
- Elevated error-log levels for public endpoints to avoid leaking raw requests containing bearer tokens into non-critical error lines.

It does not add generic security headers such as Content-Security-Policy, Referrer-Policy, Permissions-Policy, X-Frame-Options, or Cache-Control by default. Add those at the gateway if they are required by organizational policy.

```mermaid
flowchart LR
    Client["Client IP"] --> Gateway["Reverse Proxy"]
    Gateway -->|X-Real-IP / X-Forwarded-For| Fumox["Fumox listeners"]
    Fumox --> Rate["Per-IP rate limiter"]
    Fumox --> Host["Host allowlist"]
    Fumox --> Links["Generated URLs and redirects"]
```

**Diagram sources**
- [README.md:40-76](https://github.com/viktor45/fumox/blob/main/README.md#L40-L76)
- [docker-compose.yml:93-121](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L93-L121)
- [docker/nginx/templates/default.conf.template:10-23](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L10-L23)

**Section sources**
- [README.md:40-76](https://github.com/viktor45/fumox/blob/main/README.md#L40-L76)
- [docker-compose.yml:93-121](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L93-L121)
- [docker/nginx/nginx.conf:16-35](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L16-L35)
- [docker/nginx/templates/default.conf.template:63-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L63-L147)

## Performance, Timeouts, and Buffering

### Keep-alive behavior
At the global HTTP level, Nginx sets `keepalive_timeout 65s`. Inside each `location`, Nginx explicitly sets `proxy_http_version 1.1` and passes an empty `Connection` header, allowing reuse of upstream HTTP/1.1 connections to Fumox. This matters because Fumox's public subscription endpoints and export endpoints can be long-lived or frequently polled.

### Per-location timeouts
The defaults serve different workload characteristics:

| Route group | Read/send timeout | Buffering | Rationale |
|---|---:|---:|---|
| `/admin/events` | 3600 seconds | Off | SSE stream remains open until the browser disconnects; buffering would delay dashboard updates |
| `/admin` pages | 60 seconds | On | Pages and small static assets respond quickly |
| Public `/sub`, `/src`, `/export`, `/healthz` | 120 seconds | On | Subscriptions are relatively small but fetched periodically; buffered responses reduce backend pressure |
| Global Nginx worker keep-alive | 65 seconds | N/A | Controls idle upstream/downstream sockets |

### Request body size
`client_max_body_size 8m` permits the admin panel to submit large JSON payloads such as source imports and pipeline definitions. If your deployment already enforces stricter global limits, ensure `/admin` routes override them to at least this size.

### Logging trade-offs
Access logs deliberately mask `/export/alive` and `/export/ready` URLs because they contain bearer-like tokens. Error logs for public routes are raised to critical level to prevent sensitive request lines from appearing in lower-priority diagnostics.

```mermaid
flowchart TD
    RequestIn["Request received"] --> DetermineRoute["Determine route"]
    DetermineRoute --> AdminSSE{"/admin/events?"}
    AdminSSE -->|Yes| NoBuffer["Disable buffering"]
    NoBuffer --> LongTimeout["Long read/send timeout"]
    AdminSSE -->|No| PublicOrAdmin{"Public vs admin?"}
    PublicOrAdmin --> Public["Public endpoints"]
    Public --> MediumTimeout["Medium timeout"]
    Public --> Buffered["Buffer response"]
    PublicOrAdmin --> AdminUI["Admin pages"]
    AdminUI --> ShortTimeout["Short timeout"]
    ShortTimeout --> Buffered
```

**Diagram sources**
- [docker/nginx/nginx.conf:55-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L55-L74)
- [docker/nginx/templates/default.conf.template:100-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L100-L147)

**Section sources**
- [docker/nginx/nginx.conf:48-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L48-L106)
- [docker/nginx/templates/default.conf.template:100-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L100-L147)

## Validation Procedures

Run these checks after configuring either the Nginx container or your own reverse proxy.

### Basic connectivity
1. Verify HTTPS terminates:
   - `curl --fail -I https://your-fumox-host/` should redirect to the HTTPS endpoint.
   - For plain HTTP-only tests, verify `/healthz` returns an appropriate status on the public listener.
2. Test the health endpoint:
   - `curl -s http://localhost:8080/healthz` against the public listener directly, if it is accessible locally.
3. Confirm the public subscription route:
   - Fetch a test subscription ID: `curl -s -o- https://your-fumox-host/sub/test-id`.
4. Confirm the admin panel is reachable:
   - Visit `https://your-fumox-host/admin` and authenticate with the configured admin token.

### Header forwarding verification
Use a temporary request inspector or the admin logs to confirm:

- `X-Forwarded-Proto` matches the original HTTP or HTTPS scheme.
- `X-Forwarded-For` contains the real client IP, followed by upstream hops.
- `X-Real-IP` is set when the gateway provides it.
- `Host` contains the canonical production domain, not a loopback address or untrusted hostname.
- Generated URLs in the admin panel and subscription exports point at the intended HTTPS hostname.

### Admin rate limit verification
If rate limiting is enabled:

1. Trigger repeated admin actions (for example, view logs or toggle settings).
2. Confirm that throttling behaves independently per client IP rather than collapsing to the proxy's IP.
3. Repeat from different clients and confirm separate budgets.

### Export and streaming verification
1. Open the admin dashboard and watch `/admin/events` updates. There should be no visible lag caused by proxy buffering.
2. Exercise a long-lived export path such as `/export/alive/{token}` to confirm it is not closed prematurely by short timeouts.
3. Generate a large import or pipeline payload and submit it through the admin editor; verify it succeeds up to the configured maximum body size.

### Certificate validation
1. Check the full certificate chain:
   - `curl -v https://your-fumox-host/ 2>&1 | grep "SSL certificate"`
2. Verify the issuer and expiration:
   - Compare the presented chain with the expected Let's Encrypt hierarchy.
3. Renew with certbot or a companion container and reload Nginx to prove hot reloading works without service interruption.

### Proxy compatibility checks
- Ensure `Upgrade` and `Connection` passthrough exists if you later add WebSocket endpoints.
- Confirm HTTP/2 works on the frontend even though upstream Nginx uses HTTP/1.1 to Fumox.
- If using Kubernetes Ingress, verify that annotations for `X-Forwarded-For`, `X-Forwarded-Proto`, and `Host` are correctly applied to the backend service.

**Section sources**
- [docker/nginx/templates/default.conf.template:63-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L63-L147)
- [docker/nginx/nginx.conf:48-106](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L48-L106)
- [README.md:11-39](https://github.com/viktor45/fumox/blob/main/README.md#L11-L39)

## Troubleshooting Guide

### Upstream connection refused
**Symptoms:**
- Nginx returns errors connecting to the public or admin upstream.
- The admin panel cannot reach Fumox on port 8081.
- Public subscriptions cannot connect on port 8080.

**Likely causes:**
- Fumox is not running or has failed to bind.
- The upstream hostname/port is wrong for the chosen Nginx flavour.
- In Compose, the `server` service is down or unreachable on the default network.
- In Podman/Kubernetes, the Nginx container is not colocated with Fumox but still expects loopback upstreams.

**Resolution steps:**
1. Confirm Fumox responds locally: `/healthz` on the public listener and admin login on the admin listener.
2. In the compose setup, verify `FUMOX_UPSTREAM_PUBLIC` and `FUMOX_UPSTREAM_ADMIN` resolve to `server:8080` and `server:8081`.
3. In the podman/Kubernetes setup, verify the nginx flavour is `podman` and loopback addresses are used.
4. Review Nginx and Fumox logs for immediate “connection refused” entries.
5. Ensure health/readiness probes indicate the service is running before routing traffic.

**Section sources**
- [docker-compose.yml:69-103](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L69-L103)
- [docker/nginx/Dockerfile:64-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L64-L74)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)

### DNS resolution failures
**Symptoms:**
- `name resolution failed` for the compose `server` service.
- Nginx fails to start because the resolver cannot resolve the upstream.
- Service discovery works intermittently during startup.

**Likely causes:**
- Using the `compose` flavour outside Docker Compose without Docker's embedded DNS.
- Running Nginx in a different network namespace from the `server` container.
- Missing `resolver 127.0.0.11` for Compose deployments.
- Trying to resolve loopback addresses with an unnecessary resolver directive.

**Resolution steps:**
1. Confirm the Nginx flavour matches the deployment:
   - `compose`: include `/etc/nginx/resolver-compose.conf`.
   - `podman`/Kubernetes: use the empty resolver file.
2. Validate that Compose names `server` exist and the resolver port is reachable.
3. Restart Nginx after the `server` service becomes available; the variable-based `proxy_pass` retries resolution per request.
4. Avoid adding a second conflicting resolver.

**Section sources**
- [docker/nginx/Dockerfile:48-63](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L48-L63)
- [docker/nginx/resolver-compose.conf:1-7](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-compose.conf#L1-L7)
- [docker/nginx/resolver-podman.conf:1-5](https://github.com/viktor45/fumox/blob/main/docker/nginx/resolver-podman.conf#L1-L5)

### 502 Bad Gateway
**Symptoms:**
- Nginx reports a 502 response to the client.
- The error indicates a bad gateway or upstream failure.

**Likely causes:**
- Fumox returned a malformed HTTP response.
- An upstream connection was reset before the response completed.
- Excessive request body size beyond `client_max_body_size`.
- Invalid proxy configuration such as mismatched host/IP/port.
- SSL handshake failure on the public or admin listener.

**Resolution steps:**
1. Inspect Nginx error logs first; they often contain the specific upstream reason.
2. Check whether the request exceeds 8 MB.
3. Access Fumox directly (if safe and local) to determine whether the problem is Nginx or Fumox.
4. Verify that Fumox trusts the proxy IP, the proxy header, and the Host header.
5. Reload Nginx only after confirming certificates and TLS configuration.

**Section sources**
- [docker/nginx/nginx.conf:67-74](https://github.com/viktor45/fumox/blob/main/docker/nginx/nginx.conf#L67-L74)
- [docker/nginx/templates/default.conf.template:100-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L100-L147)
- [README.md:40-76](https://github.com/viktor45/fumox/blob/main/README.md#L40-L76)

### Certificate chain issues
**Symptoms:**
- Browsers warn about an incomplete or invalid certificate chain.
- ACME challenges are rejected by the CA.
- Renewal appears successful but browsers still see old or missing intermediate certificates.

**Likely causes:**
- Wrong files mounted under `/certs`.
- The chain omits intermediates.
- `fullchain.pem` does not end with the root.
- The old certificate files remain cached by the container.
- The load balancer terminates TLS differently than Nginx expects.

**Resolution steps:**
1. Verify `/certs/fullchain.pem` contains the complete chain from leaf through intermediates.
2. Verify `/certs/privkey.pem` matches the leaf certificate.
3. Ensure certbot or the issuing CA wrote the files atomically or mount a volatile ACME directory and reload Nginx after renewal.
4. Test the chain with standard tooling rather than relying solely on a single browser.
5. Confirm there is no second HSTS header from a prior load balancer.

**Section sources**
- [docker/nginx/Dockerfile:8-33](https://github.com/viktor45/fumox/blob/main/docker/nginx/Dockerfile#L8-L33)
- [docker/nginx/templates/default.conf.template:63-88](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L63-L88)

### Excessive buffering delays subscription responses
**Symptoms:**
- Subscription or dashboard updates feel delayed.
- `/admin/events` seems sluggish.
- Responses wait before being sent even though Fumox is ready.

**Likely causes:**
- Accidentally disabling Nginx's normal buffering where it should stay on.
- Replacing the bundled configuration with a custom setup that does not distinguish `/admin/events` from the rest of `/admin`.
- Expecting Nginx to forward a WebSocket upgrade when Fumox is using SSE.

**Resolution steps:**
1. Leave buffering enabled for normal `/admin` pages and public subscription endpoints.
2. Keep buffering disabled specifically for `/admin/events`.
3. Do not impose a uniform proxy-read-timeout rule that truncates SSE or long-lived export connections.
4. Test with a direct connection to Fumox first, then compare with the gateway enabled.
5. Monitor Nginx and Fumox logs for delayed responses and stalled streams.

**Section sources**
- [docker/nginx/templates/default.conf.template:89-147](https://github.com/viktor45/fumox/blob/main/docker/nginx/templates/default.conf.template#L89-L147)

### Rate limiting appears collapsed
**Symptoms:**
- One client effectively throttles everyone else.
- Admin actions trigger per-IP limits unexpectedly.

**Likely causes:**
- `[server].trust_proxy_ips` or `[admin].trust_proxy_ips` is missing or uses the wrong subnet.
- `[server].trust_proxy_header` does not match the header actually forwarded by the proxy.
- The proxy drops `X-Forwarded-For`.
- Requests arrive directly from the proxy IP because the actual client network is not allowed as trusted.

**Resolution steps:**
1. Add the proxy network CIDR to both `[server].trust_proxy_ips` and `[admin].trust_proxy_ips`.
2. Set the matching `trust_proxy_header`.
3. Log and inspect forwarded headers to confirm the real client IP appears in `X-Forwarded-For`.
4. Repeat tests from multiple client subnets to confirm separate budgets.

**Section sources**
- [README.md:40-76](https://github.com/viktor45/fumox/blob/main/README.md#L40-L76)
- [docker-compose.yml:93-121](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L93-L121)

## Conclusion
The Nginx container is a convenient, pre-tuned TLS front for Fumox, particularly in Compose or Podman/Kubernetes deployments where you want a single image to handle HTTPS, ACME challenges, redirects, header forwarding, and path-specific timeouts. It solves a common operational problem without requiring you to write Nginx or gateway code yourself.

However, it is intentionally a front end, not a replacement for an enterprise gateway. Where your organisation already controls TLS, routing, rate limiting, authorization, logging, and compliance, integrate Fumox directly into that system. Always honour the contract exposed by both the Nginx template and Fumox: trust the proxy subnet, forward `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Real-IP`, validate Host headers, protect subscription export tokens in logs, and tune buffering and timeouts so SSE and long-lived export endpoints remain responsive.