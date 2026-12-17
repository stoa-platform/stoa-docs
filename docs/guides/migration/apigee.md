---
sidebar_position: 5
title: Apigee to STOA
description: "Migrate Apigee proxy bundles and policies to STOA contracts, gateway controls, and MCP tools with a direct cutover plan."
keywords: [migration, apigee, STOA, API gateway, MCP]
---
# Apigee to STOA

Apigee teams usually migrate two things at once: proxy routing and policy behavior. This guide is for architects and platform engineers who want to convert common Apigee proxy patterns—ProxyEndpoint, TargetEndpoint, OAuth/JWT checks, SpikeArrest, Quota, CORS, and SharedFlow usage—into STOA primitives that are visible in the current STOA code: UAC contracts, gateway configuration, admin endpoints, and MCP tool projection.

This guide stays strict about what STOA supports natively today. Where the current STOA code does not show a native STOA equivalent, you will see a **Not yet supported / workaround** note with the safest practical path.

## Prerequisites

Before you start, have these in place:

- A source inventory of your Apigee proxies, target URLs, policies, and any SharedFlow dependencies.
- A running STOA Gateway reachable at `http://localhost:8081` or `"$GATEWAY_URL"`.
- An admin token exported as `"$STOA_ADMIN_API_TOKEN"` for gateway admin calls. The gateway admin API is mounted under `/admin`, and if `STOA_ADMIN_API_TOKEN` is not set, admin routes return `403`.
- `curl` on your workstation.
- If you are migrating JWT/OAuth2-protected APIs:
  - `STOA_KEYCLOAK_URL`
  - `STOA_KEYCLOAK_REALM`
  - optionally `STOA_KEYCLOAK_INTERNAL_URL`
- If you will expose APIs as MCP tools:
  - `STOA_MCP_AUDIENCE`
  - optionally `STOA_K8S_ENABLED=true` if you want the gateway to watch `Tool` CRDs
- If you want tracing and metrics from day one:
  - `STOA_OTEL_ENABLED`
  - `STOA_OTEL_ENDPOINT`
  - `STOA_PROXY_METRICS_ENABLED`
  - `STOA_PROXY_TRACING_ENABLED`

For the examples below, assume:

```bash
export GATEWAY_URL="${GATEWAY_URL:-http://localhost:8081}"
export STOA_ADMIN_API_TOKEN="${STOA_ADMIN_API_TOKEN:?set STOA_ADMIN_API_TOKEN}"
```

## How STOA maps to Apigee

| Apigee concept | STOA equivalent | Status | Notes |
|---|---|---|---|
| ProxyEndpoint + TargetEndpoint | UAC contract `endpoints[]` declared with `POST /admin/contracts` | Native | STOA generates REST routes from the contract. Generated REST path format is `/apis/{tenant_id}/{contract_name}{endpoint_path}`. |
| Base path + verb routing | UAC endpoint `path` + `methods` | Native | Path and method matching are native. |
| VerifyJWT / OAuthV2 bearer validation | UAC contract `inboundAuth` and `inboundAuthAudience` | Native | `jwt`, `bearer`, `oauth2`, `oidc`, and `client_credentials` all store a `jwt_validation` policy on generated REST routes. |
| VerifyAPIKey | API key auth module exists in the gateway | Partial | The current STOA code shows API key auth support, but it does **not** show a route-level UAC declaration for API-key-only enforcement. Workaround: migrate callers to bearer tokens, or keep API-key checks in the backend during cutover. |
| SpikeArrest | Gateway rate limiter with `STOA_RATE_LIMIT_DEFAULT` and `STOA_RATE_LIMIT_WINDOW_SECONDS` | Partial | STOA uses a per-tenant sliding-window limiter. It is not an Apigee flow-stage clone. |
| Quota | Contract policy `consumer_quota` + `/admin/quotas` endpoints | Partial | Native per-consumer quota support exists, with gateway quota admin endpoints. |
| CORS policy | Dynamic policy type `cors`; built-in security headers middleware | Partial | `cors` exists as a policy type, but the current STOA code here does not define a contract-side CORS config schema. Workaround: keep exact CORS behavior in the backend or a fronting reverse proxy. |
| AssignMessage header/body mutation | No matching native contract feature in the current STOA code | Not yet supported | Move request/response mutation to the backend. |
| SharedFlow | No shared reusable proxy-flow abstraction in the current STOA code | Not yet supported | Repeat explicit contract settings where needed, or move shared logic to the backend. |
| Developer app / app credentials | Control plane applications, consumers, subscriptions | Partial | Control plane resources exist, but this guide focuses on gateway route migration. |
| Analytics / MessageLogging | `/metrics`, access logs, OTel tracing, snapshots | Native | Use gateway env vars and admin routes for tracing and snapshots. |
| Expose APIs to agents | UAC endpoint `llm` metadata or `Tool` CRDs | Native | STOA can expose REST APIs as MCP tools. |

## Migration strategy

For Apigee, the safe plan in the current STOA code is a **direct cutover**.

Why: the current `stoa-connect` code lists adapters for Kong, Gravitee, webMethods, and Envoy, but **not Apigee**. The `GatewayInstance` CRD enum includes `apigee`, but there is no Apigee adapter implementation in the current `stoa-connect` code. That means there is no documented STOA coexistence path where the control plane drives Apigee through `stoa-connect`.

Recommended sequence:

1. Inventory each Apigee proxy bundle and classify it:
   - pure routing
   - routing + JWT/OAuth
   - routing + rate limits / quotas
   - routing + CORS / header mutation
   - routing + SharedFlow dependencies
2. Convert each proxy into a UAC contract and load it into STOA with `POST /admin/contracts`.
3. Recreate native STOA controls first:
   - routing
   - bearer-token validation
   - rate limiting
   - quotas
   - observability
4. Move non-native behaviors into the backend before cutover:
   - AssignMessage-style mutation
   - SharedFlow logic
   - exact CORS parity if you depend on custom CORS behavior
   - API-key-only enforcement when you cannot move clients to JWT yet
5. Validate each route on STOA.
6. Switch ingress or DNS to STOA Gateway.

If you already have an external traffic-mirroring mechanism, you can rehearse with `STOA_GATEWAY_MODE=shadow` before cutover. In the current STOA code, shadow mode is for passive traffic capture and UAC generation; it does **not** replace the missing Apigee `stoa-connect` coexistence adapter.

## Side-by-side configuration migration

### Routing

**Apigee source snippet (illustrative example)**

```xml
<!-- Illustrative Apigee example -->
<ProxyEndpoint name="default">
  <HTTPProxyConnection>
    <BasePath>/orders</BasePath>
  </HTTPProxyConnection>
  <RouteRule name="to-backend">
    <TargetEndpoint>orders-backend</TargetEndpoint>
  </RouteRule>
</ProxyEndpoint>

<TargetEndpoint name="orders-backend">
  <HTTPTargetConnection>
    <URL>https://example.com/orders</URL>
  </HTTPTargetConnection>
</TargetEndpoint>
```

**STOA equivalent**

Declare a UAC contract on the gateway:

```json
{
  "name": "orders-api",
  "version": "1.0.0",
  "tenant_id": "acme",
  "display_name": "Orders API",
  "description": "Migrated from Apigee",
  "classification": "H",
  "status": "published",
  "endpoints": [
    {
      "path": "/orders",
      "methods": ["GET"],
      "backend_url": "https://example.com/orders",
      "operation_id": "listOrders"
    },
    {
      "path": "/orders",
      "methods": ["POST"],
      "backend_url": "https://example.com/orders",
      "operation_id": "createOrder"
    }
  ]
}
```

Load it:

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d @orders-api.json
```

List loaded contracts:

```bash
curl -sS "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

The generated public route shape is:

```text
/apis/acme/orders-api/orders
```

That generated prefix is a common migration surprise. If your Apigee `BasePath` was already `/orders`, the STOA route becomes `/apis/{tenant}/{contract}/orders`, not plain `/orders`.

### Authentication (JWT / OAuth2 / API keys)

**Apigee source snippet (illustrative example)**

```xml
<!-- Illustrative Apigee example -->
<OAuthV2 name="VerifyAccessToken">
  <Operation>VerifyAccessToken</Operation>
</OAuthV2>
```

or:

```xml
<!-- Illustrative Apigee example -->
<VerifyAPIKey name="VerifyKey"/>
```

**STOA equivalent for JWT / OAuth2 bearer validation**

In STOA, put auth on the contract itself:

```json
{
  "name": "orders-api",
  "version": "1.0.0",
  "tenant_id": "acme",
  "classification": "H",
  "status": "published",
  "inboundAuth": "oauth2",
  "inboundAuthAudience": "stoa-mcp-gateway",
  "endpoints": [
    {
      "path": "/orders",
      "methods": ["GET"],
      "backend_url": "https://example.com/orders",
      "operation_id": "listOrders"
    }
  ]
}
```

Supported `inboundAuth` values in the current STOA code that all mean “validate the caller RS256 bearer on generated REST routes” are:

- `jwt`
- `bearer`
- `oauth2`
- `oidc`
- `client_credentials`

Gateway-side environment usually needed for JWT validation:

```bash
export STOA_KEYCLOAK_URL="http://localhost:8080"
export STOA_KEYCLOAK_REALM="quickstart"
# Optional when backend calls should avoid hairpin NAT
export STOA_KEYCLOAK_INTERNAL_URL="http://localhost:8080"
```

If you need anonymous access for a route that was public in Apigee, use the contract field:

```json
{
  "public": true
}
```

That matters because REST routes without caller auth answer `401` unless the contract is explicitly `public: true`. Set `public: true` only on the contracts that must stay anonymous.

:::danger Do not set STOA_REST_DEFAULT_DENY=false
`STOA_REST_DEFAULT_DENY=false` removes the default deny for every REST route that has no declared caller auth, not only the route you are migrating. Do not use it to reproduce anonymous Apigee proxies. Declare `public: true` per contract instead.
:::

**Not yet supported / workaround: API-key-only parity**

The current STOA code shows that STOA has an API key authentication module, but it does **not** show a route-level UAC contract setting equivalent to Apigee `VerifyAPIKey`. For migrations, use one of these real workarounds:

- move the client population to bearer tokens before cutover; or
- keep API-key verification in the backend until you can reissue client credentials

### Rate limiting and quotas

**Apigee source snippet (illustrative example)**

```xml
<!-- Illustrative Apigee example -->
<SpikeArrest name="SpikeArrest">
  <Rate>100ps</Rate>
</SpikeArrest>

<Quota name="DailyQuota">
  <Allow count="10000"/>
</Quota>
```

**STOA equivalent**

STOA gives you two separate mechanisms:

1. **Rate limiting** through gateway env vars
2. **Per-consumer quota enforcement** through quota settings and contract policy

Gateway rate limit configuration:

```bash
export STOA_RATE_LIMIT_DEFAULT="100"
export STOA_RATE_LIMIT_WINDOW_SECONDS="60"

export STOA_QUOTA_ENFORCEMENT_ENABLED="true"
export STOA_QUOTA_DEFAULT_RATE_PER_MINUTE="600"
export STOA_QUOTA_DEFAULT_DAILY_LIMIT="10000"
export STOA_QUOTA_SYNC_INTERVAL_SECS="60"
```

Per-consumer quota policy on the contract:

```json
{
  "name": "orders-api",
  "version": "1.0.0",
  "tenant_id": "acme",
  "classification": "H",
  "status": "published",
  "inboundAuth": "jwt",
  "policies": [
    {
      "type": "consumer_quota",
      "config": {
        "consumers": [
          {
            "consumer_id": "mobile-app",
            "rate_limit_per_minute": 600
          },
          {
            "consumer_id": "partner-batch",
            "rate_limit_per_minute": 60
          }
        ]
      }
    }
  ],
  "endpoints": [
    {
      "path": "/orders",
      "methods": ["GET"],
      "backend_url": "https://example.com/orders"
    }
  ]
}
```

Quota admin endpoints on the gateway are real and useful during cutover:

```bash
curl -sS "$GATEWAY_URL/admin/quotas" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"

curl -sS "$GATEWAY_URL/admin/quotas/mobile-app" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"

curl -sS -X POST "$GATEWAY_URL/admin/quotas/mobile-app/reset" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

This is a good place to reset expectations with Apigee users: STOA’s documented limiter is a per-tenant sliding-window limiter, and quota enforcement is exposed as consumer quota administration. Do not assume Apigee policy semantics are identical.

### CORS and headers

**Apigee source snippet (illustrative example)**

```xml
<!-- Illustrative Apigee example -->
<CORS name="CORS"/>
<AssignMessage name="AddHeaders"/>
```

**STOA equivalent**

STOA natively adds security headers to every response:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 0`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

You can verify them directly:

```bash
curl -sSI "$GATEWAY_URL/health"
```

**Not yet supported / workaround: exact CORS and AssignMessage parity**

The current STOA code shows `cors` as a policy type in the policy registry, but it does **not** provide the contract-side CORS config schema needed to publish a precise migration recipe here. The current STOA code also does not show a native AssignMessage-style request/response transformation feature for UAC contracts.

Real workaround:

- implement exact CORS behavior in the backend or a fronting reverse proxy
- move header/body mutations into the backend

That keeps the cutover deterministic and avoids partial parity claims.

### Observability

**Apigee source snippet (illustrative example)**

```xml
<!-- Illustrative Apigee example -->
<MessageLogging name="LogRequest"/>
<StatisticsCollector name="Stats"/>
```

**STOA equivalent**

Use gateway runtime settings for logs, metrics, traces, and snapshots:

```bash
export STOA_ACCESS_LOG_ENABLED="true"
export STOA_PROXY_METRICS_ENABLED="true"
export STOA_PROXY_TRACING_ENABLED="true"

export STOA_OTEL_ENABLED="true"
export STOA_OTEL_ENDPOINT="http://localhost:4317"
export STOA_OTEL_SAMPLE_RATE="1.0"

export STOA_SNAPSHOT_ENABLED="true"
export STOA_SNAPSHOT_MAX_COUNT="200"
export STOA_SNAPSHOT_MAX_AGE_SECS="3600"
export STOA_SNAPSHOT_BODY_MAX_BYTES="4096"
```

Useful verification endpoints:

```bash
curl -sS "$GATEWAY_URL/metrics"

curl -sS "$GATEWAY_URL/admin/tracing/status" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"

curl -sS "$GATEWAY_URL/admin/snapshots" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

This is usually better than trying to reproduce Apigee logging policy-by-policy. Get the gateway-level telemetry working first, then decide what still belongs in the backend.

### Exposing APIs as MCP tools

Apigee does not have a native MCP model in this scope. In STOA, you can expose a migrated REST endpoint as an MCP tool in two main ways.

#### Option 1: project a UAC endpoint into an MCP tool

Add `llm` metadata to a contract endpoint:

```json
{
  "name": "orders-api",
  "version": "1.0.0",
  "tenant_id": "acme",
  "classification": "H",
  "status": "published",
  "inboundAuth": "jwt",
  "endpoints": [
    {
      "path": "/orders",
      "methods": ["GET"],
      "backend_url": "https://example.com/orders",
      "operation_id": "listOrders",
      "input_schema": {
        "type": "object",
        "properties": {
          "status": { "type": "string" }
        }
      },
      "output_schema": {
        "type": "object"
      },
      "llm": {
        "summary": "List orders",
        "intent": "Use when an agent needs to retrieve current orders.",
        "tool_name": "orders_list",
        "side_effects": "read",
        "safe_for_agents": true,
        "requires_human_approval": false,
        "examples": [
          {
            "input": {
              "status": "open"
            },
            "expected_output_contains": {
              "items": []
            }
          }
        ]
      }
    }
  ]
}
```

If `llm.tool_name` is set, STOA uses it as the MCP tool name. Otherwise the gateway falls back to `uac:{tenant_id}:{contract_name}:{operation_id or <name>-<index>}`.

If you expose authenticated MCP routes, set the audience:

```bash
export STOA_MCP_AUDIENCE="stoa-mcp-gateway"
```

Public MCP discovery endpoints are:

- `GET /mcp`
- `GET /mcp/capabilities`
- `GET /mcp/health`

Protected tool endpoints include:

- `POST /mcp/tools/list`
- `POST /mcp/tools/call`
- `GET /mcp/v1/tools`
- `POST /mcp/v1/tools/invoke`

#### Option 2: generate `Tool` CRDs from OpenAPI

If you want Kubernetes-native MCP exposure, generate `Tool` CRDs with `stoactl`:

```bash
stoactl bridge openapi.yaml --output tools.yaml
```

If you want `stoactl` to apply what it generates, use the bridge command’s documented `--apply` path:

```bash
stoactl bridge openapi.yaml \
  --tenant acme \
  --namespace stoa-demo \
  --apply
```

A concrete `Tool` example:

```yaml
apiVersion: gostoa.dev/v1alpha1
kind: Tool
metadata:
  name: orders-list
spec:
  displayName: Orders List
  description: List orders from the migrated Orders API
  endpoint: https://example.com/orders
  method: GET
  inputSchema:
    type: object
    properties:
      status:
        type: string
  outputSchema:
    type: object
  auth: bearer
  annotations:
    readOnly: true
    destructive: false
    idempotent: true
    openWorld: false
```

If you use `Tool` CRDs, the gateway must watch Kubernetes resources:

```bash
export STOA_K8S_ENABLED="true"
```

The current STOA code also defines a `ToolSet` CRD for describing an upstream tool server. Its documented fields are:

- `spec.upstream.url`
- `spec.upstream.transport`
- `spec.upstream.auth`
- `spec.upstream.timeoutSeconds`
- optional `spec.tools`
- optional `spec.prefix`

The current code snapshot here does not enumerate allowed `transport` or `auth` values, so verify those in your environment before use.

## Common pitfalls

- **Assuming Apigee coexistence through `stoa-connect`.** There is no Apigee adapter in the current `stoa-connect` code, so plan a direct cutover.
- **Forgetting the generated STOA route prefix.** STOA does not preserve a raw Apigee `BasePath`; it generates `/apis/{tenant_id}/{contract_name}{endpoint_path}`.
- **Expecting anonymous routes to stay anonymous by default.** REST routes default to deny unless the contract is `public: true`. Do not set `STOA_REST_DEFAULT_DENY=false` as a shortcut: it opens every route without declared auth.
- **Posting contracts without `STOA_ADMIN_API_TOKEN`.** Admin routes return `403` if the token is not configured.
- **Treating `oauth2` in `inboundAuth` as an introspection policy.** In the current STOA code, these values all mean JWT bearer validation on generated REST routes.
- **Expecting exact VerifyAPIKey parity.** The current STOA code does not show a route-level UAC API-key declaration.
- **Expecting SharedFlow reuse.** Move shared logic to the backend rather than trying to simulate flow composition in the gateway.
- **Turning on `Tool` CRD watching without `STOA_K8S_ENABLED=true`.** The CRDs may exist, but the gateway will not watch them.
- **Exposing authenticated MCP tools without `STOA_MCP_AUDIENCE`.** Authenticated MCP entrypoints reject requests when the audience is unset.

## Verification and cutover checklist

- [ ] Gateway health is green:

```bash
curl -sS "$GATEWAY_URL/health"
curl -sS "$GATEWAY_URL/health/ready"
```

- [ ] The migrated contract is loaded:

```bash
curl -sS "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

- [ ] Anonymous access is denied for protected routes:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  "$GATEWAY_URL/apis/acme/orders-api/orders"
```

- [ ] Invalid bearer tokens are denied:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H "authorization: Bearer invalid" \
  "$GATEWAY_URL/apis/acme/orders-api/orders"
```

- [ ] Valid bearer tokens succeed:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H "authorization: Bearer $TOKEN" \
  "$GATEWAY_URL/apis/acme/orders-api/orders"
```

- [ ] Security headers are present:

```bash
curl -sSI "$GATEWAY_URL/health"
```

- [ ] Metrics are exposed:

```bash
curl -sS "$GATEWAY_URL/metrics"
```

- [ ] Quota admin endpoints respond when quota enforcement is enabled:

```bash
curl -sS "$GATEWAY_URL/admin/quotas" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

- [ ] MCP discovery works if you projected tools:

```bash
curl -sS "$GATEWAY_URL/mcp"
curl -sS "$GATEWAY_URL/mcp/capabilities"
curl -sS "$GATEWAY_URL/mcp/health"
```

- [ ] Snapshot and tracing endpoints respond when enabled:

```bash
curl -sS "$GATEWAY_URL/admin/tracing/status" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"

curl -sS "$GATEWAY_URL/admin/snapshots" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

- [ ] Only after all checks pass, switch traffic from Apigee to STOA at the ingress or DNS layer.

## Related

- [Platform overview](https://github.com/stoa-platform/stoa/blob/main/docs/platform.md)
- [STOA quickstart](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md)
- [Local demo runbook](https://github.com/stoa-platform/stoa/blob/main/docs/runbooks/demo-local.md)
- [stoactl README](https://github.com/stoa-platform/stoa/blob/main/stoa-go/README.md)
