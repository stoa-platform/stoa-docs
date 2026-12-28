---
sidebar_position: 1
title: Sovereign Deployment
description: Reference topology for a fully on-site STOA deployment — network zones, access control from an external network, and tenant and component isolation. Generic names only, every statement sourced.
keywords: [deployment, sovereign, on-premises, air-gapped, network, access control, isolation, multi-tenant, Envoy, xDS]
---

# Sovereign Deployment

In sovereign mode the control plane and the data plane both run inside the operator's own perimeter ([ADR-037](../architecture/adr/adr-037-deployment-modes-sovereign-first.md)). The hosted service was shut down on 2026-05-23; STOA is deployed on site. This page is a generic reference pattern: names are placeholders, no real infrastructure is described, and every statement points to a published ADR or a file of the `stoa` repository. Sizing, ports and DNS live in [Deployment Prerequisites](./prerequisites.md).

:::info Data plane status
The data plane deployed by default is the STOA Gateway, in Rust. Since 2026-12-28, Envoy is no longer the target; it remains an opt-in integration ([ADR-073](../architecture/adr/adr-073-adopt-envoy-data-plane.md)). In the repository, STOA Link can serve xDS to Envoy (`STOA_GATEWAY_TYPE=envoy`) and the Rust gateway can authorize Envoy requests (`STOA_EXT_AUTHZ_GRPC_ADDR`, `STOA_EXT_AUTHZ_AUDIENCE` and, in `prod`, non-empty `STOA_EXT_AUTHZ_REQUIRED_SCOPES`). A manual offline harness exercises Link and Envoy with an independent gRPC witness, not with the Rust authorization service. The integration does not cover every policy ([Data Plane Architecture](../architecture/data-plane.md)).
:::

## 1. Network topology

The topology and the access-control and isolation flows below describe the design with the Envoy option, as ADR-073 planned it. They do not describe the default deployment, which runs the Rust gateway: see the [architecture overview](../architecture/architecture-overview.md).

```mermaid
flowchart TB
    subgraph EXT["External network (untrusted)"]
        C["API consumers"]
        A["AI agents (MCP clients)"]
        O["Operators (browser, CLI)"]
    end
    subgraph SITE["Operator site (sovereign perimeter)"]
        subgraph EDGE["Edge zone"]
            RP["Reverse proxy / TLS terminator<br/>(operator-owned)"]
        end
        subgraph DP["Data plane zone"]
            ENV["Envoy (upstream, unmodified)<br/>listeners, TLS, jwt_authn, rbac, local_ratelimit"]
            AZ["Authorization service<br/>(ext_authz)"]
            PS["Processing service<br/>(ext_proc)"]
            MCP["MCP module"]
            LINK["STOA Link<br/>(xDS server, SSE client)"]
        end
        subgraph CPZ["Control plane zone"]
            UI["Console / Portal"]
            API["Control Plane API"]
            KC["Keycloak<br/>(single 'stoa' realm, tenant groups — ADR-074)"]
            PG["PostgreSQL"]
            SEC["Secret store (OpenBao — ADR-075)"]
            GIT["Git repository<br/>(desired-state archive)"]
        end
        subgraph OPS["Operator systems zone"]
            B1["Backend systems"]
            TG["Third-party gateway<br/>(optional)"]
            IDP["Enterprise IdP"]
        end
        REG["On-site image registry<br/>(mirrored, signed images)"]
    end
    C & A & O -->|"HTTPS"| RP
    RP --> ENV
    RP --> UI & API & KC
    ENV -->|"gRPC"| AZ & PS
    ENV --> MCP & B1
    MCP --> B1
    ENV -.->|"xDS stream opened by Envoy"| LINK
    LINK -->|"SSE, outbound from Link"| API
    LINK -->|"admin API"| TG
    AZ -->|"signed policy, quotas"| API & PG
    API --> KC & PG & SEC & GIT
    KC -.->|"OIDC / SAML / LDAP brokering"| IDP
```

| Flow | Direction and protocol | Source |
|------|------------------------|--------|
| Consumers, agents and operators → edge | HTTPS, initiated by the client; the only inbound entry to the site | [Prerequisites §2](./prerequisites.md#2-network-flow-matrix) |
| Edge → Envoy, Console, Portal, API, Keycloak | TLS terminated at the edge; client-certificate data forwarded as headers from a trusted proxy only | [ADR-027](../architecture/adr/adr-027-x509-header-authentication.md), [ADR-039](../architecture/adr/adr-039-mtls-cert-bound-tokens.md) |
| Envoy → authorization and processing services | gRPC `ext_authz` and `ext_proc`; services co-located with Envoy | ADR-073 §4, Mitigations |
| Envoy ↔ STOA Link | Envoy opens the xDS stream to the local Link; Link serves versioned snapshots generated from UAC contracts | ADR-073 §2 |
| STOA Link → Control Plane API | Outbound SSE from Link plus HTTPS callback; the control plane never opens a connection towards the data plane | [ADR-059](../architecture/adr/adr-059-simplified-deployment-sse.md), ADR-073 §2 |
| Enforcement point → Control Plane API | Periodic fetch of the signed policy artifact, initiated by the enforcement point | [ADR-070 A7](../architecture/adr/adr-070-gateway-fail-closed-posture.md) |
| Site → Internet | None required: sovereign mode never requires outbound connectivity; images are mirrored to an on-site registry | ADR-037, [Prerequisites §5](./prerequisites.md#air-gapped--private-registry), ADR-073 Mitigations |

Every Envoy instance keeps its admin interface on loopback and is never configured by hand or through an administration API (ADR-073 §2 and Mitigations). Kafka, when deployed, stays internal to the site and only carries side-effect events (ADR-059).

## 2. Access control from an external network

```mermaid
sequenceDiagram
    participant X as Client or AI agent (external network)
    participant E as Edge (TLS termination)
    participant V as Envoy
    participant Z as Authorization service (ext_authz)
    participant M as MCP module or backend
    X->>E: TLS (optional mTLS) + bearer token
    E->>V: forward + client-certificate headers
    V->>V: jwt_authn (JWKS over xDS), rbac, local_ratelimit
    V->>Z: ext_authz check (tenant, subscription, quota, OPA)
    Z-->>V: allow, or deny (fails closed: 503, neutral body)
    alt Authorized
        V->>M: forward API call or tool call
        M-->>X: response
    else Denied or authorization service unavailable
        V-->>X: deny (no backend call)
    end
```

| Step | Control | Source |
|------|---------|--------|
| Identity | [ADR-074](../architecture/adr/adr-074-tenant-model.md) retires the earlier realm-per-tenant draft ([ADR-026](../architecture/adr/adr-026-multi-iam-federation.md)) and standardizes on a single shared `stoa` Keycloak realm with one top-level group per tenant (`/<tenant_id>`), verified `tenant_id` JWT claims, and shared PostgreSQL schema scoped by `tenant_id`. External IdP brokering (OIDC, SAML, LDAP) is demonstrated only in separate federation demo realms and is not attested in the production `stoa` realm import. | [ADR-074](../architecture/adr/adr-074-tenant-model.md) |
| AI agents | MCP clients use OAuth 2.1 with PKCE; the gateway serves the discovery metadata and proxies dynamic client registration to Keycloak. | [ADR-044](../architecture/adr/adr-044-mcp-oauth-gateway-proxy.md) |
| Transport | TLS at the edge; optional mTLS with certificate-bound tokens (`cnf.x5t#S256`), checked by Envoy's JWT filter or by the authorization service. Sender-constrained tokens (DPoP, mTLS) are designed to support the FAPI 2.0 profile for clients that require it; no conformance certification is claimed. | ADR-039, ADR-073 §5, [ADR-056](../architecture/adr/adr-056-fapi-2-architecture.md) |
| Token validation | Envoy option, as planned: Envoy `jwt_authn` validates signature and claims against a JWKS delivered over xDS (ADR-073 §10). Current on `main`: `ExtAuthzService` validates RS256 JWKS, audience, `tenant_id` and scopes directly before routing. | ADR-073 §10, [Data plane](../architecture/data-plane.md) |
| Authorization | The authorization service checks tenant, active subscription, API key, OPA policy and consumer quotas. On failure Envoy denies with 503 (403 in the current reference snapshot), a neutral body, and no automatic retry of non-idempotent requests. | ADR-073 §4, §10 |
| Tool permissions | Deny by default. A tool is allowed only if a Control-Plane-signed artifact (Ed25519 JWS, scoped to one tenant, time-bounded) lists it; revocation overrides the cache; tools flagged `requires_human_approval` need an approval token. | ADR-070 §1, Annex |
| Operators | Console, Portal and CLI go through Keycloak OIDC. Roles `cpi-admin`, `tenant-admin`, `devops` and `viewer` map to scopes `stoa:admin`, `stoa:write`, `stoa:read`. Production configuration changes go through a Git pull request, not a UI write. | [ADR-054](../architecture/adr/adr-054-rbac-taxonomy-v2.md), [ADR-040](../architecture/adr/adr-040-born-gitops-multi-environment.md) |

In the `prod` and `staging` profiles the Rust gateway refuses to start if its policy engine cannot load ([`state.rs`: `resolve_policy_engine`](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/stoa-gateway/src/state.rs#L795-L843)), and readiness fails when no verified policy artifact is available (ADR-070 §4).

## 3. Tenant and component isolation

```mermaid
flowchart LR
    subgraph TNA["Tenant A"]
        direction TB
        RA["Keycloak group A (stoa realm)"] --- UA["UAC file A"] --- PA["Signed policy artifact A"] --- NA["Namespace A + NetworkPolicy"]
    end
    subgraph TNB["Tenant B"]
        direction TB
        RB["Keycloak group B (stoa realm)"] --- UB["UAC file B"] --- PB["Signed policy artifact B"] --- NB["Namespace B + NetworkPolicy"]
    end
    subgraph SH["Shared, tenant-aware components"]
        direction TB
        APIX["Control Plane API<br/>require_tenant_access"]
        AZX["Authorization service<br/>enforce_tenant_isolation"]
    end
    TNA --> SH
    TNB --> SH
```

| Layer | Mechanism | Source |
|-------|-----------|--------|
| Identity | Single shared `stoa` Keycloak realm with one Keycloak group per tenant (`setup_tenant_group`) and verified `tenant_id` JWT claims; signing keys and OIDC clients belong to the shared realm rather than separate realms per tenant. | [ADR-074](../architecture/adr/adr-074-tenant-model.md); [tenant creation](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/control-plane-api/src/routers/tenants.py#L373-L379); [provisioning](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/control-plane-api/src/services/tenant_provisioning_service.py#L100-L126); [configured realm](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/control-plane-api/src/services/keycloak_service.py#L57-L66); [setup_tenant_group](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/control-plane-api/src/services/keycloak_service.py#L945-L972) |
| Authorization | The Control Plane API rejects access to another tenant unless the caller is `cpi-admin` (`require_tenant_access`); the gateway applies the same rule with `enforce_tenant_isolation`, on by default. | [Control Plane RBAC](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/control-plane-api/src/auth/rbac.py#L25-L41); [require_tenant_access](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/control-plane-api/src/auth/rbac.py#L258-L263); [gateway default](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/stoa-gateway/src/auth/rbac.rs#L134-L142); [gateway tenant check](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/stoa-gateway/src/auth/rbac.rs#L210-L257) |
| Contract | One complete, self-contained UAC file per tenant, no inheritance; environment overlays live in Git. | [ADR-022](../architecture/adr/adr-022-uac-tenant-architecture.md), ADR-040 |
| Policy | Each signed policy artifact carries a single `tenant_id`; a missing artifact for one tenant denies that tenant only, never the others. | ADR-070 §4, Annex A2 |
| Network | For the reference pattern, the operator must isolate tenant workloads with namespaces and NetworkPolicy objects. The chart includes conditional bootstrap and first-admin egress policies, but these do not provide general tenant workload isolation. Examples: [Security Hardening](../admin/security-hardening.md#network-policies). | [Helm templates](https://github.com/stoa-platform/stoa/tree/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/charts/stoa-platform/templates); [bootstrap policy](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/charts/stoa-platform/templates/bootstrap-networkpolicy.yaml#L1-L57); [first-admin policy](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/charts/stoa-platform/templates/first-admin-networkpolicy.yaml#L1-L48) |
| Components | Control plane and data plane are separate processes with a single deployment path; Envoy loads no extension and STOA logic runs in separate services; the policy signing key is mounted read-only and readable only by the Control Plane API; gateway containers run as non-root with a read-only filesystem and all capabilities dropped. | ADR-073 §1, §4; ADR-070 A5; [gateway security context](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/charts/stoa-platform/templates/stoa-gateway-deployment.yaml#L183-L195) |
| Supply chain | Images are signed with Cosign, with SLSA provenance and an SPDX SBOM attached at publication; verify them before mirroring to the on-site registry. | [image publication workflow](https://github.com/stoa-platform/stoa/blob/639e8b9a2217695cfc2f590e246ed9d4ce4d4913/.github/workflows/docker-publish.yml#L157-L188) |

## Related

- [Deployment Prerequisites](./prerequisites.md) — ports, DNS, sizing, private registry
- [Hybrid Deployment](./hybrid.md) — hybrid and multi-cloud models
- [Multi-Tenant Isolation](../concepts/multi-tenant.md) — tenant lifecycle and RBAC scoping
- [Security Hardening](../admin/security-hardening.md) — NetworkPolicy and container hardening examples
- [ADR-073](../architecture/adr/adr-073-adopt-envoy-data-plane.md), [ADR-074](../architecture/adr/adr-074-tenant-model.md), [ADR-075](../architecture/adr/adr-075-secrets-backend-openbao.md), [ADR-070](../architecture/adr/adr-070-gateway-fail-closed-posture.md), [ADR-037](../architecture/adr/adr-037-deployment-modes-sovereign-first.md) — decisions behind this page
