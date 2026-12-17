---
sidebar_position: 6
title: Migrate from Gravitee APIM to STOA
description: "Move Gravitee APIs, plans, and policy patterns to STOA with coexistence, UAC contracts, and MCP exposure."
keywords: [migration, gravitee, STOA, API gateway, MCP]
---

# Migrate from Gravitee APIM to STOA

This guide is for platform teams migrating from Gravitee APIM to STOA. It focuses on what maps cleanly, what is only partial today, and where you should keep Gravitee in place behind `stoa-connect` during coexistence instead of forcing a premature cutover.

## Prerequisites

- A running STOA Gateway reachable at `http://localhost:8081` or `$GATEWAY_URL`
- The admin token value configured on the gateway with `STOA_ADMIN_API_TOKEN`, used for the STOA admin API under `/admin/*`
- If you migrate JWT or OAuth2-style plans, an RS256 OIDC issuer configured for the gateway, typically with:
  - `STOA_KEYCLOAK_URL`
  - `STOA_KEYCLOAK_INTERNAL_URL`
  - `STOA_KEYCLOAK_REALM`
- If you want Kubernetes-native MCP tools, a cluster where you can apply `Tool` and `ToolSet` CRDs, and `STOA_K8S_ENABLED=true` on the gateway
- If you want coexistence with Gravitee before cutover, `stoa-connect` with the Gravitee adapter:
  - `STOA_CONTROL_PLANE_URL`
  - `STOA_GATEWAY_API_KEY`
  - `STOA_GATEWAY_TYPE=gravitee`
  - `STOA_GATEWAY_ADMIN_URL`
  - `STOA_GATEWAY_ADMIN_USER`
  - `STOA_GATEWAY_ADMIN_PASSWORD`

## How STOA maps to Gravitee

| Gravitee concept | STOA equivalent | Status | Notes |
|---|---|---|---|
| API / API v4 definition | UAC contract via `POST /admin/contracts` | Native | STOA generates REST routes from the contract. Generated REST paths are `/apis/{tenant_id}/{contract_name}{endpoint_path}`. |
| Keyless plan | `public: true` on a UAC contract | Native | Without `public: true`, generated REST routes default to deny when no caller authentication is declared. |
| JWT plan | `inboundAuth: "jwt"` or explicit `jwt_validation` policy on the contract | Native | Generated REST routes validate a caller bearer token. |
| OAuth2 / OIDC plan | `inboundAuth: "oauth2"`, `"oidc"`, or `"client_credentials"` | Partial | STOA validates the caller RS256 bearer on generated REST routes. Token issuance and client lifecycle remain in your IdP. |
| API key plan | No documented UAC contract equivalent | Not yet documented | Keep the API key plan on Gravitee behind `stoa-connect` during coexistence, or validate keys in the backend. |
| Flows / policy chains | Contract policies plus gateway/admin policy mechanisms | Partial | The current STOA code documents `jwt_validation` and `consumer_quota`. The in-memory policy registry also recognizes types such as `cors` and `rate_limit`, but this guide does not invent an undocumented payload schema for `/admin/policies`. |
| Rate limiting / quotas | `consumer_quota` policy on the contract plus quota env vars | Partial | Per-consumer limits are documented. Like-for-like migration of every Gravitee throttling flow is not yet documented. |
| CORS policy | Dynamic policy type `cors` exists; fixed gateway security headers exist | Partial | No documented UAC contract CORS block exists in the current STOA code. Keep CORS on Gravitee during coexistence or enforce it in the backend or reverse proxy. |
| Header transformation | Built-in security headers middleware | Partial | STOA adds fixed security headers. Custom header rewrite or transform parity is not yet documented. |
| Applications / subscriptions | Control plane consumers, subscriptions, and credentials endpoints | Partial | Available in the control plane, but not expressed directly in the UAC contract used in this guide. |
| Gravitee Kubernetes Operator `ApiDefinition` / `ApiV4Definition` | UAC contract, `Tool` / `ToolSet` CRDs, and `stoactl bridge` | Partial | No direct Gravitee CRD import is documented. Export effective API definitions or OpenAPI first, then declare them in STOA. |
| Exposing APIs as AI tools | UAC endpoint `llm` metadata, `Tool` CRDs, `ToolSet` CRDs | Native | STOA can project REST endpoints as MCP tools and expose MCP discovery under `/mcp`. |

## Migration strategy

Because STOA ships a Gravitee adapter in `stoa-connect`, the safest path is **coexistence first, cutover second**.

1. **Keep Gravitee live** for existing traffic.
2. **Run `stoa-connect` next to Gravitee** so the STOA control plane can register the gateway with `POST /v1/internal/gateways/register`, receive heartbeats at `POST /v1/internal/gateways/{gateway_id}/heartbeat`, and discover or sync routes and policies through the adapter.
3. **Stand up a native STOA Gateway** for the APIs you are actively migrating.
4. **Re-declare APIs as UAC contracts** on the STOA Gateway, then validate auth, quotas, and MCP behavior.
5. **Cut consumers over per API or per tenant** only after the STOA path behaves as expected.

Minimal `stoa-connect` environment for Gravitee coexistence:

```bash
export STOA_CONTROL_PLANE_URL="https://api.example.com"   # HTTPS only: the gateway API key is sent to this URL
export STOA_GATEWAY_API_KEY="$STOA_GATEWAY_API_KEY"
export STOA_GATEWAY_TYPE="gravitee"
export STOA_GATEWAY_ADMIN_URL="http://localhost:8083"
export STOA_GATEWAY_ADMIN_USER="admin"
export STOA_GATEWAY_ADMIN_PASSWORD="$GRAVITEE_ADMIN_PASSWORD"
export STOA_INSTANCE_NAME="gravitee-prod-01"
export STOA_ENVIRONMENT="prod"
```

Set `STOA_GATEWAY_API_KEY` and `GRAVITEE_ADMIN_PASSWORD` from your secret store. Use two distinct secrets: the STOA gateway API key and the Gravitee admin password must never share a value.

If you do **not** want coexistence, use a direct cutover: declare the contract on STOA, validate it, then switch traffic.

## Side-by-side configuration migration

### Routing

**Gravitee example (illustrative):**

```json
{
  "name": "orders",
  "version": "4.0.0",
  "listeners": [
    {
      "paths": ["/orders"]
    }
  ],
  "endpointGroups": [
    {
      "endpoints": [
        {
          "target": "https://api.example.com/orders"
        }
      ]
    }
  ]
}
```

**STOA equivalent: declare a UAC contract on the gateway**

```bash
curl -sS -X POST "${GATEWAY_URL:-http://localhost:8081}/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "name": "orders",
    "version": "1.0.0",
    "tenant_id": "demo",
    "display_name": "Orders API",
    "description": "Orders route migrated from Gravitee",
    "classification": "H",
    "status": "published",
    "endpoints": [
      {
        "path": "/status",
        "methods": ["GET"],
        "backend_url": "https://api.example.com/orders/status",
        "operation_id": "getOrderStatus"
      }
    ]
  }'
```

That contract generates a REST route at:

```text
/apis/demo/orders/status
```

**Gravitee Kubernetes Operator example (illustrative):**

```yaml
apiVersion: gravitee.io/v1alpha1
kind: ApiV4Definition
metadata:
  name: orders
spec:
  # Export the effective API definition or OpenAPI first,
  # then declare the equivalent STOA contract.
```

**Not yet supported / workaround**

There is no documented direct import of Gravitee `ApiDefinition` or `ApiV4Definition` CRDs into STOA. Export the effective API shape, then declare a UAC contract or generate `Tool` CRDs with `stoactl bridge`.

### Authentication (JWT / OAuth2 / API keys)

**Gravitee example (illustrative):**

```json
{
  "plans": [
    { "name": "jwt-plan", "security": "JWT" },
    { "name": "oauth2-plan", "security": "OAUTH2" },
    { "name": "public-plan", "security": "KEY_LESS" },
    { "name": "apikey-plan", "security": "API_KEY" }
  ]
}
```

**STOA JWT plan equivalent**

```json
{
  "name": "orders",
  "version": "1.0.0",
  "tenant_id": "demo",
  "classification": "H",
  "status": "published",
  "inboundAuth": "jwt",
  "inboundAuthAudience": "orders-api",
  "endpoints": [
    {
      "path": "/status",
      "methods": ["GET"],
      "backend_url": "https://api.example.com/orders/status"
    }
  ]
}
```

`inboundAuth: "jwt"` stores a `jwt_validation` policy on the generated REST route.

**STOA OAuth2 / OIDC plan equivalent**

```json
{
  "name": "orders-oauth",
  "version": "1.0.0",
  "tenant_id": "demo",
  "classification": "H",
  "status": "published",
  "inboundAuth": "oauth2",
  "inboundAuthAudience": "orders-api",
  "endpoints": [
    {
      "path": "/status",
      "methods": ["GET"],
      "backend_url": "https://api.example.com/orders/status"
    }
  ]
}
```

Supported `inboundAuth` values that mean “validate the caller bearer token” on generated REST routes are `jwt`, `bearer`, `oauth2`, `oidc`, and `client_credentials`.

**STOA keyless equivalent**

```json
{
  "name": "public-catalog",
  "version": "1.0.0",
  "tenant_id": "demo",
  "classification": "H",
  "status": "published",
  "public": true,
  "endpoints": [
    {
      "path": "/items",
      "methods": ["GET"],
      "backend_url": "https://api.example.com/catalog/items"
    }
  ]
}
```

**Gateway auth settings**

```bash
export STOA_KEYCLOAK_URL="http://localhost:8080"
export STOA_KEYCLOAK_INTERNAL_URL="http://localhost:8080"
export STOA_KEYCLOAK_REALM="demo"
```

**Not yet supported / workaround**

API key plan migration does not have a documented UAC contract equivalent in the current STOA code. If you must keep Gravitee API key behavior during transition, leave that API behind Gravitee and front it with `stoa-connect` until you can replace the scheme, or move key validation into the backend.

### Rate limiting and quotas

**Gravitee example (illustrative):**

```json
{
  "flows": [
    {
      "name": "default-throttle",
      "policies": [
        { "name": "rate-limit", "limit": 100, "periodTime": 60 }
      ]
    }
  ]
}
```

**STOA equivalent for documented per-consumer quotas**

```json
{
  "name": "orders-quota",
  "version": "1.0.0",
  "tenant_id": "demo",
  "classification": "H",
  "status": "published",
  "inboundAuth": "jwt",
  "inboundAuthAudience": "orders-api",
  "endpoints": [
    {
      "path": "/status",
      "methods": ["GET"],
      "backend_url": "https://api.example.com/orders/status"
    }
  ],
  "policies": [
    {
      "type": "consumer_quota",
      "config": {
        "consumers": [
          {
            "consumer_id": "consumer-a",
            "rate_limit_per_minute": 100
          },
          {
            "consumer_id": "consumer-b",
            "rate_limit_per_minute": 20
          }
        ]
      }
    }
  ]
}
```

**Gateway quota settings**

```bash
export STOA_QUOTA_ENFORCEMENT_ENABLED="true"
export STOA_QUOTA_SYNC_INTERVAL_SECS="60"
export STOA_QUOTA_DEFAULT_RATE_PER_MINUTE="60"
export STOA_QUOTA_DEFAULT_DAILY_LIMIT="1000"
```

Relevant admin routes:

- `GET /admin/quotas`
- `GET /admin/quotas/:consumer_id`
- `POST /admin/quotas/:consumer_id/reset`

**Not yet supported / workaround**

The current STOA code documents `consumer_quota` on contracts and quota administration routes, but not a full contract-level schema for every Gravitee flow-based throttling policy. For exact pre-cutover parity, keep complex Gravitee throttling in place during coexistence via `stoa-connect`, then simplify to documented STOA quota controls.

### CORS and headers

**Gravitee example (illustrative):**

```json
{
  "flows": [
    {
      "name": "cors",
      "policies": [
        {
          "name": "cors",
          "allowOrigin": ["https://app.example.com"],
          "allowMethods": ["GET", "POST"]
        }
      ]
    },
    {
      "name": "headers",
      "policies": [
        {
          "name": "assign-headers",
          "headers": {
            "X-Env": "prod"
          }
        }
      ]
    }
  ]
}
```

**What STOA gives you natively**

STOA Gateway adds standard security headers to every HTTP response:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 0`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

The gateway policy registry also recognizes policy types such as `cors`, `rate_limit`, and `jwt_validation`.

**Not yet supported / workaround**

The current STOA code does not document a UAC contract CORS block or a request schema for `/admin/policies`, so this guide does not invent one. If your Gravitee APIs depend on specific CORS behavior or custom header transforms, keep those rules on Gravitee during coexistence with `stoa-connect`, or implement them in the backend or upstream reverse proxy while you complete the migration.

### Observability

**Gravitee example (illustrative):**

```json
{
  "logging": { "enabled": true },
  "analytics": { "enabled": true }
}
```

**STOA gateway settings**

```bash
export STOA_OTEL_ENABLED="true"
export STOA_OTEL_ENDPOINT="http://localhost:4317"
export STOA_OTEL_SAMPLE_RATE="1.0"
export STOA_ACCESS_LOG_ENABLED="true"
export STOA_PROXY_METRICS_ENABLED="true"
export STOA_PROXY_TRACING_ENABLED="true"
export STOA_SNAPSHOT_ENABLED="true"
```

Useful routes and APIs:

- Gateway:
  - `GET /metrics`
  - `GET /admin/tracing/status`
  - `GET /admin/diagnostics/summary`
  - `GET /admin/snapshots`
  - `GET /admin/snapshots/:request_id`
- Control plane:
  - `GET /v1/logs/calls`
  - `GET /v1/traces`
  - `GET /v1/traces/live`
  - `GET /v1/traces/stats`

This is the place to confirm that the migrated STOA route produces the logs, traces, and metrics you expect before you move consumers.

### Exposing APIs as MCP tools

This is the part Gravitee does not natively cover the same way: STOA can project your migrated REST contract into MCP.

**From a UAC contract**

```json
{
  "name": "orders-mcp",
  "version": "1.0.0",
  "tenant_id": "demo",
  "classification": "H",
  "status": "published",
  "inboundAuth": "jwt",
  "endpoints": [
    {
      "path": "/lookup",
      "methods": ["POST"],
      "backend_url": "https://api.example.com/orders/lookup",
      "operation_id": "lookupOrder",
      "input_schema": {
        "type": "object",
        "properties": {
          "orderId": { "type": "string" }
        }
      },
      "output_schema": {
        "type": "object"
      },
      "llm": {
        "summary": "Look up an order by ID",
        "intent": "Use this when an agent needs the latest order status",
        "tool_name": "orders_lookup",
        "side_effects": "read",
        "safe_for_agents": true,
        "requires_human_approval": false,
        "examples": [
          {
            "input": {
              "orderId": "A-1001"
            }
          }
        ]
      }
    }
  ]
}
```

If `llm.tool_name` is set, the MCP binder uses it. Otherwise, the gateway falls back to a generated name such as `uac:{tenant_id}:{contract_name}:{operation_id}`.

**From Kubernetes `Tool` CRDs**

```yaml
apiVersion: gostoa.dev/v1alpha1
kind: Tool
metadata:
  name: orders-lookup
spec:
  displayName: Orders lookup
  description: Look up an order by ID
  endpoint: https://api.example.com/orders/lookup
  method: POST
  inputSchema:
    type: object
    properties:
      orderId:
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

**From Kubernetes `ToolSet` CRDs**

A `ToolSet` CRD is also available with:

- `spec.upstream.url`
- `spec.upstream.transport`
- `spec.upstream.auth`
- `spec.upstream.timeoutSeconds`
- optional `spec.tools`
- optional `spec.prefix`

To let the gateway watch those CRDs:

```bash
export STOA_K8S_ENABLED="true"
```

For authenticated MCP requests, configure an audience:

```bash
export STOA_MCP_AUDIENCE="stoa-mcp-gateway"
```

And if you want to generate `Tool` CRDs from OpenAPI instead of hand-writing them:

```bash
stoactl bridge openapi.yaml --namespace stoa-demo --tenant demo --apply
```

**Not yet supported / workaround**

There is no documented direct “Gravitee API definition to MCP tool” importer in the current STOA code. The real paths today are:

- declare a UAC contract with `llm` metadata, or
- convert OpenAPI into `Tool` CRDs with `stoactl bridge`.

## Common pitfalls

- **Forgetting `public: true` on a formerly keyless API.** Generated REST routes default to deny unless caller auth is declared or the contract is explicitly public.
- **Expecting API key plans to migrate 1:1.** The current STOA code does not document a native UAC contract mapping for API key enforcement on generated REST routes.
- **Assuming every Gravitee flow has a contract field.** The current STOA code explicitly documents bearer-token validation and consumer quotas; it does not define a full Gravitee policy DSL.
- **Calling `/admin/*` without `STOA_ADMIN_API_TOKEN`.** If that token is not set, the admin API returns `403`.
- **Testing the wrong route path.** UAC-generated REST paths are `/apis/{tenant_id}/{contract_name}{endpoint_path}`.
- **Enabling MCP clients without `STOA_MCP_AUDIENCE`.** Authenticated MCP requests are rejected when the MCP audience is unset.
- **Applying `Tool` or `ToolSet` CRDs without `STOA_K8S_ENABLED=true`.** The CRDs may exist in the cluster, but the gateway will not watch them.
- **Expecting custom header rewrites from built-in security headers.** STOA’s fixed security headers are not the same as Gravitee request or response header transformation policies.

## Verification and cutover checklist

Set a gateway URL once:

```bash
export GATEWAY_URL="${GATEWAY_URL:-http://localhost:8081}"
```

- [ ] Gateway is live and ready

```bash
curl -fsS "$GATEWAY_URL/health"
curl -fsS "$GATEWAY_URL/health/ready"
```

- [ ] Declare the migrated contract

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "name": "orders",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "inboundAuth": "jwt",
    "endpoints": [
      {
        "path": "/status",
        "methods": ["GET"],
        "backend_url": "https://api.example.com/orders/status"
      }
    ]
  }'
```

- [ ] Confirm the contract is registered

```bash
curl -sS -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "$GATEWAY_URL/admin/contracts"
```

- [ ] Protected route rejects anonymous access

```bash
curl -i "$GATEWAY_URL/apis/demo/orders/status"
```

- [ ] Protected route rejects an invalid bearer token

```bash
curl -i "$GATEWAY_URL/apis/demo/orders/status" \
  -H "authorization: Bearer invalid"
```

- [ ] Protected route accepts a valid bearer token from your IdP

```bash
curl -i "$GATEWAY_URL/apis/demo/orders/status" \
  -H "authorization: Bearer $TOKEN"
```

- [ ] MCP discovery is reachable

```bash
curl -fsS "$GATEWAY_URL/mcp"
curl -fsS "$GATEWAY_URL/mcp/health"
curl -fsS "$GATEWAY_URL/mcp/capabilities"
```

- [ ] MCP tool listing works with an authenticated caller

```bash
curl -sS "$GATEWAY_URL/mcp/v1/tools" \
  -H "authorization: Bearer $TOKEN"
```

- [ ] Metrics and tracing endpoints respond

```bash
curl -fsS "$GATEWAY_URL/metrics"
curl -sS "$GATEWAY_URL/admin/tracing/status" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

- [ ] If quota enforcement is enabled, quota stats are visible

```bash
curl -sS "$GATEWAY_URL/admin/quotas" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN"
```

- [ ] Security headers are present on responses

```bash
curl -I "$GATEWAY_URL/health"
```

- [ ] Final cutover decision: move traffic only after the STOA route, auth behavior, and MCP exposure all match your intended target behavior

## Related

- [STOA quickstart](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md)
- [Platform overview](https://github.com/stoa-platform/stoa/blob/main/docs/platform.md)
- [stoactl CLI](https://github.com/stoa-platform/stoa/blob/main/stoa-go/README.md)
