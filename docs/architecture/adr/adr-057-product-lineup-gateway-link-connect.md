---
title: "ADR-057: Product Lineup — STOA Gateway, STOA Link, STOA Connect"
description: "Records the STOA product lineup of March 2026 and its amendments: STOA Gateway is the Envoy-based data plane, STOA Link is the client-side agent (binary stoa-connect), a sidecar is an Envoy deployment mode, and STOA Connect is retired as a product name."
keywords: [ADR, product lineup, STOA Gateway, STOA Link, stoa-connect, sidecar, Envoy, xDS, architecture decision]
---

# ADR-057: Product Lineup — STOA Gateway, STOA Link, STOA Connect

- **Status**: Accepted — Amended by ADR-073 (2026-10-23); amended on 2026-12-20 (Link / Connect naming)
- **Date**: 2026-03-14
- **Decision Makers**: Christophe Aboulicam
- **Related**: ADR-024 (Gateway Modes), ADR-059 (single deployment path, Link naming), ADR-073 (Envoy data plane — amends this record)

> **Amendment — 2026-11-05 (ADR-073 §7, decision of 2026-10-23):** [ADR-073](./adr-073-adopt-envoy-data-plane.md) moves the STOA data plane to upstream Envoy and settles the meaning of "STOA Link". The lineup below is kept as the record of the decision of 2026-03-14; the following points apply from 2026-10-23:
>
> - **STOA Link is the agent installed on the customer site** — the `stoa-connect` binary (Go). It keeps the outbound SSE connection to the Control Plane, applies the desired state to third-party gateways, reports `SYNCED` / `FAILED`, and serves the local xDS configuration to Envoy. The "STOA Link" (Rust sidecar runtime) and "STOA Connect" (Go agent) entries of this record merge into this single product; there is no separate Connect product.
> - **A sidecar is only one way to deploy Envoy, not a product.** "STOA Gateway" designates the Envoy-based data plane with its STOA external services, whether deployed standalone or as a sidecar next to a third-party gateway or workload. The Rust sidecar runtime described below is no longer a target; the Rust gateway enters maintenance (ADR-073 §9).
> - **The `/api/v1/links/…` endpoints of ADR-059 and the registration protocol below do not change.** The `gateway_mode` value used by Envoy instances is set by the ADR-024 revision; any new value still requires an ADR.
> - The product table, the diagram, the decision matrix and the criteria table (including its latency, size and install-time figures) describe the three-runtime lineup as decided in March 2026 and must be read as historical context, not current state. The "Shared Code (Go monorepo)" section remains accurate: `cmd/stoa-connect/` is the Link agent.
> - *Implementation status.* Link serves local mTLS ADS in opt-in Envoy mode. Third-party gateway synchronisation continues through the dedicated adapters. See [ADR-073 §7](./adr-073-adopt-envoy-data-plane.md) for the implementation and rollout status.

> **Amendment — 2026-12-20 (Link / Connect naming, option O2: Link is the client agent):** This amendment resolves the naming conflict between this record and [ADR-059](./adr-059-simplified-deployment-sse.md) in favour of the ADR-059 meaning, and confirms the amendment of 2026-11-05:
>
> - **STOA Link is the client-side agent.** It is installed on the customer site, ships as the Go binary `stoa-connect` and runs the local xDS server that configures Envoy. It also opens the outbound SSE connection to the Control Plane, applies the desired state to third-party gateways and reports `SYNCED` / `FAILED`.
> - **A sidecar is a deployment mode of Envoy, not a product tier.** Envoy deployed next to a third-party gateway or workload is part of STOA Gateway and is configured by Link over xDS ([ADR-073 §8](./adr-073-adopt-envoy-data-plane.md)).
> - **"STOA Connect" is retired as a product name.** `stoa-connect` remains the binary name; the source paths and the `stoactl connect` commands keep their names. In this record and in ADR-059, read "Connect" or "STOA Connect" as STOA Link.
> - **No API change.** API paths, including the `/api/v1/links/…` endpoints recorded in ADR-059, the registration protocol and the `gateway_mode` values stay as they are. `sidecar` and `connect` are wire values, not product names; adding or renaming a value still requires an ADR.
> - **Quickstart route.** The [`stoa-connect` quickstart](../../guides/stoa-connect-quickstart.md) is the STOA Link quickstart and keeps its route, `/docs/guides/stoa-connect-quickstart`. If a Link-named route is added later, the existing route must redirect to it.
>
> The current products, terms and topology are in [Current lineup (amendment of 2026-12-20)](#current-lineup-2026-12-20). The Product Lineup, Architectural Boundaries and Decision Matrix subsections below remain the record of 2026-03-14.

## Context

STOA Platform connects APIs to the MCP ecosystem following the "Define Once, Expose Everywhere" principle. As adoption grows across different infrastructure profiles (cloud-native K8s, hybrid, bare-metal on-prem), a single deployment model cannot serve all customers.

We now have three distinct runtime products, each targeting a different deployment context. This ADR formalizes the product lineup, their boundaries, and the decision criteria for choosing between them.

## Decision

*Historical (2026-03-14).* The Product Lineup, Architectural Boundaries and Decision Matrix subsections describe the three-runtime lineup decided on 2026-03-14. The current lineup is in [Current lineup (amendment of 2026-12-20)](#current-lineup-2026-12-20).

### Product Lineup

| Product | Runtime | Tech | Distribution | Primary Use Case |
|---------|---------|------|-------------|-----------------|
| **STOA Gateway** | Full MCP gateway | Rust (Tokio, axum) | Helm chart, K8s | Standalone AI-native gateway — MCP serving, tool discovery, auth chain, policies |
| **STOA Link** | Sidecar | Rust (same binary, sidecar mode) | K8s sidecar pod (ArgoCD) | Policy enforcement alongside third-party gateways in K8s (Kong, Gravitee, webMethods, agentGateway) |
| **STOA Connect** | Lightweight agent | Go | `brew install` / apt / binary | Connect third-party gateways to STOA Control Plane without Docker or K8s |

### Architectural Boundaries

```
                    ┌─────────────────────────────────────────┐
                    │          STOA Control Plane              │
                    │   (API, Console, Auth, Portal)           │
                    └────┬──────────┬──────────┬──────────────┘
                         │          │          │
              Registration + Heartbeat Protocol (shared)
                         │          │          │
                ┌────────┴───┐ ┌────┴────┐ ┌───┴──────────┐
                │   Gateway  │ │  Link   │ │   Connect    │
                │   (Rust)   │ │ (Rust)  │ │   (Go)       │
                │            │ │         │ │              │
                │ MCP Serve  │ │ MCP Srv │ │ NO MCP       │
                │ Tool Disc  │ │ Tool Ds │ │ GW Discovery │
                │ Auth Chain │ │ Policy  │ │ Policy Sync  │
                │ Rate Limit │ │ Enforce │ │ Health Mon   │
                │ Metering   │ │ Meter   │ │              │
                └────────────┘ └─────────┘ └──────────────┘
                   K8s only      K8s only    Anywhere
                  (Helm/Argo)  (sidecar pod) (brew/apt/bin)
```

**Critical boundary**: STOA Connect does **NOT** serve MCP protocol. It is a management agent that syncs configuration and policies between the Control Plane and a third-party gateway's admin API. MCP serving remains exclusive to the Rust runtime (Gateway and Link).

### Decision Matrix — When to Choose What

```
Has K8s cluster?
├── YES
│   ├── Want full MCP gateway (replace existing)?
│   │   └── YES → STOA Gateway
│   │   └── NO → Keep existing gateway
│   │       ├── Want MCP + full policy enforcement?
│   │       │   └── YES → STOA Link (sidecar)
│   │       └── Want lightweight policy sync only?
│   │           └── YES → STOA Connect (can run in K8s too)
│   │           └── NO → STOA Link (sidecar)
└── NO (VPS, bare metal, VM)
    └── STOA Connect (only option without K8s)
```

| Criterion | Gateway | Link | Connect |
|-----------|---------|------|---------|
| **K8s required** | Yes | Yes | No |
| **Docker required** | Yes | Yes | No |
| **MCP protocol serving** | Yes | Yes | **No** |
| **Tool discovery** | Yes | Yes | No |
| **Policy enforcement** | Full (inline) | Full (sidecar) | Sync (push to GW admin API) |
| **Auth chain (mTLS, OIDC)** | Yes | Yes | Delegated to GW |
| **Metering/telemetry** | Yes | Yes | Health reporting only |
| **Latency overhead** | ~1-3ms (inline) | ~2-5ms (sidecar hop) | 0ms (out-of-band sync) |
| **Binary size** | ~15MB | ~15MB (same binary) | ~8MB |
| **Install time** | Helm deploy (~2min) | ArgoCD sync (~1min) | `brew install` (~10s) |
| **Gateway support** | Standalone (no GW) | Kong, Gravitee, wM, agentGW | Kong, Gravitee, wM |

### CP Registration Protocol (Stable Contract)

All three products share the same registration protocol with the Control Plane:

```
POST /v1/internal/gateways/register
{
  "instance_name": "kong-prod-01",
  "gateway_mode": "edge_mcp" | "sidecar" | "connect",
  "version": "0.12.0",
  "features": ["mcp", "policies", "metering"],
  "environment": "production"
}
→ 200 { "gateway_id": "uuid", "heartbeat_interval_s": 30 }

POST /v1/internal/gateways/{gateway_id}/heartbeat
{
  "status": "healthy",
  "uptime_s": 3600,
  "metrics": { "requests_total": 1234 }
}
→ 200 OK
```

**Contract guarantees**:
- Endpoint paths are stable (no breaking changes without ADR)
- `gateway_mode` enum: `edge_mcp`, `sidecar`, `connect` (new modes require ADR)
- Heartbeat interval: server-defined (currently 30s), client must respect
- All instances appear on Console `/gateways/modes` page with their mode

*Amendment of 2026-12-20.* The protocol, its paths and its `gateway_mode` values are unchanged. These values are wire identifiers, not product names: `connect` does not designate a product, and `sidecar` designates a deployment mode.

### Shared Code (Go monorepo)

STOA Link (binary `stoa-connect`) and stoactl share code via `github.com/stoa-platform/stoa-go`:

```
stoa-go/
├── cmd/stoactl/          # CLI tool
├── cmd/stoa-connect/     # STOA Link agent (binary name kept)
├── pkg/auth/             # OIDC/PKCE + keyring (shared)
├── pkg/config/           # Multi-context YAML config (shared)
├── pkg/client/           # CP API HTTP client (shared)
└── internal/connect/     # STOA Link agent runtime
```

## Consequences

*Historical (2026-03-14).* The consequences below assess the three-runtime lineup. Since the amendment of 2026-12-20, the lineup has two products, STOA Gateway and STOA Link, and no separate Connect product.

### Positive
- Clear product-market fit for each segment (cloud-native, hybrid, on-prem)
- "Define Once, Expose Everywhere" becomes concrete with 3 deployment paths
- Shared registration protocol ensures consistent Console experience
- Go agent lowers barrier to entry (no K8s/Docker dependency)
- Shared Go packages reduce maintenance (stoactl + Connect)

### Negative
- Three runtimes to maintain (Rust x2 modes + Go)
- Risk of protocol divergence between Rust and Go implementations
- Connect cannot offer MCP serving — customers wanting MCP must use Gateway or Link
- Go agent feature parity will lag behind Rust runtime

### Mitigations
- CP registration protocol is the integration contract — tested by both runtimes
- Connect scope is deliberately limited (no MCP) — prevents feature creep
- Shared Go packages ensure auth/config consistency with stoactl
- Arena L2 platform verification covers all three products

## Alternatives Considered

1. **Single Rust binary for all modes** — Rejected: Rust binary requires Docker/K8s toolchain. Customers without K8s cannot use it. Go provides native install via `brew`/`apt`.

2. **Python agent (reuse CP API codebase)** — Rejected: Python requires runtime. Go produces static binaries. Also, stoactl is already Go — sharing code is natural.

3. **No lightweight agent (Link-only)** — Rejected: Excludes the on-prem VPS market entirely. Many European enterprises run gateways on bare metal.

*Note (2026-12-20).* In alternative 3, "Link" has its 2026-03-14 meaning, the Rust sidecar runtime. Since the amendment of 2026-12-20, STOA Link is the lightweight agent itself.

## Current lineup (amendment of 2026-12-20) {#current-lineup-2026-12-20}

This section is the current reference for the product names used in this record and in [ADR-003](./adr-003-monorepo-architecture.md), [ADR-059](./adr-059-simplified-deployment-sse.md), [ADR-064](./adr-064-controller-framework.md) and [ADR-073](./adr-073-adopt-envoy-data-plane.md). The rollout status of the Envoy data plane is tracked in [ADR-073 §7](./adr-073-adopt-envoy-data-plane.md).

### Products

| Product | Role | Ships as | Topology |
|---------|------|----------|----------|
| **STOA Gateway** | Data plane. Target: upstream Envoy with the STOA external services and the MCP module behind Envoy (ADR-073). The Rust gateway is in maintenance (ADR-073 §9) | Upstream Envoy and STOA services | Standalone, or as a sidecar next to a third-party gateway or workload |
| **STOA Link** | Client-side agent. Opens the outbound SSE connection to the Control Plane, runs the local xDS server for Envoy, applies the desired state to third-party gateways, reports `SYNCED` / `FAILED` | Go binary `stoa-connect` | Customer site, with or without Kubernetes |

### Terms

| Term | Meaning |
|------|---------|
| STOA Link | The client-side agent |
| `stoa-connect` | The binary of STOA Link. The name is kept, as are the source paths (`stoa-go/cmd/stoa-connect/`, `stoa-go/internal/connect/`) and the `stoactl connect` commands |
| Sidecar | A deployment mode of Envoy ([ADR-073 §8](./adr-073-adopt-envoy-data-plane.md)), not a product tier. The Rust sidecar runtime of 2026-03-14 is no longer a target |
| STOA Connect | Retired as a product name. Read STOA Link |
| `/api/v1/links/…` | Link endpoints recorded in ADR-059. Unchanged |
| `gateway_mode` values | Wire values of the registration protocol, unchanged. `sidecar` and `connect` are not product names. A new or renamed value requires an ADR |
| `/docs/guides/stoa-connect-quickstart` | The STOA Link quickstart. The route is kept; if a Link-named route is added, this route redirects to it |

### Topology

The deployment path is the single path of ADR-059 for every target. Link opens the connection to the Control Plane; the Control Plane never opens a connection towards the customer site.

```mermaid
flowchart TB
    CP["STOA Control Plane<br/>API, Console, Auth, Portal"]
    subgraph SITE["Customer site"]
        LINK["STOA Link<br/>client-side agent<br/>binary stoa-connect"]
        GW["STOA Gateway<br/>Envoy + STOA services<br/>standalone or sidecar"]
        TP["Third-party gateway<br/>Kong, Gravitee, webMethods"]
    end
    LINK -- "outbound HTTPS / SSE<br/>SYNCED / FAILED callbacks" --> CP
    LINK -- "local xDS" --> GW
    LINK -- "gateway interface" --> TP
```
