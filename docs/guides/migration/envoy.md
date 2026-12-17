---
sidebar_position: 7
title: Migrate from Envoy to STOA
description: "Move Envoy proxy or Envoy Gateway routes, auth, and selected policies to STOA, with a coexistence path through stoa-connect."
keywords: [migration, envoy, STOA, API gateway, MCP]
---
# Migrate from Envoy to STOA

If you run Envoy today—either with a hand-written `envoy.yaml` or through Envoy Gateway—STOA gives you two migration patterns: coexistence through `stoa-connect` in Envoy mode, or direct cutover to the native STOA Gateway. This guide is for platform engineers and architects who want to move routing, bearer-token auth, rate controls, observability, and MCP exposure without guessing what STOA can and cannot do today.

## Prerequisites

Before you start, make sure you have:

- A running STOA Gateway reachable at `http://localhost:8081` or `$GATEWAY_URL`
- An admin token for the gateway, exported as `$STOA_ADMIN_API_TOKEN`
- A bearer token for protected route and MCP checks, exported as `$TOKEN`
- If you use OIDC/JWT validation, a reachable issuer configured through gateway env vars such as:
  - `STOA_KEYCLOAK_URL`
  - `STOA_KEYCLOAK_REALM`
  - optionally `STOA_KEYCLOAK_INTERNAL_URL`
- If you want MCP tool access, an MCP audience configured with `STOA_MCP_AUDIENCE`
- If you want coexistence with Envoy, a `stoa-connect` deployment in Envoy mode with:
  - `STOA_GATEWAY_TYPE=envoy`
  - `STOA_CONTROL_PLANE_URL`
  - `STOA_GATEWAY_API_KEY`
  - `STOA_ENVOY_ADS_ADDR`
  - `STOA_ENVOY_NODE_URI`
  - `STOA_ENVOY_TLS_CERT`
  - `STOA_ENVOY_TLS_KEY`
  - `STOA_ENVOY_CLIENT_CA`
  - `STOA_ENVOY_LISTENER_PORT`
  - `STOA_ENVOY_AUTH_ADDR`

A minimal native gateway setup often starts with env vars like these:

```bash
export GATEWAY_URL="http://localhost:8081"

export STOA_KEYCLOAK_URL="http://localhost:8080"
export STOA_KEYCLOAK_REALM="quickstart"
export STOA_CONTROL_PLANE_URL="http://localhost:8000"

export STOA_AUTO_REGISTER="false"
export STOA_ROUTE_RELOAD_ENABLED="false"
```

## How STOA maps to Envoy

| Envoy concept | STOA equivalent | Status | Notes |
|---|---|---|---|
| Static listener + `route_config` | UAC contract declared with `POST /admin/contracts` | Native | STOA generates REST routes from contract endpoints. Generated REST path is `/apis/{tenant_id}/{contract_name}{endpoint_path}`. |
| Cluster / upstream service | `backend_url` on each UAC endpoint | Native | STOA binds each contract endpoint to its upstream backend URL. |
| `jwt_authn` filter | UAC contract `inboundAuth` / `inbound_auth` plus optional `inboundAuthAudience` / `inbound_auth_audience` | Native | `jwt`, `bearer`, `oauth2`, `oidc`, and `client_credentials` all store a `jwt_validation` policy on generated REST routes. |
| Envoy Gateway `HTTPRoute` | UAC contract `endpoints` | Native | HTTPRoute path and method intent map cleanly to contract endpoints. |
| Envoy Gateway `SecurityPolicy` for JWT bearer auth | UAC contract auth fields | Native | Same note as above: the generated STOA route enforces JWT validation. |
| `local_ratelimit` filter | STOA quota enforcement and contract `consumer_quota` policy | Partial | The current STOA code exposes quota controls and a `consumer_quota` contract policy. Exact 1:1 per-route `local_ratelimit` config mapping is not documented. |
| Envoy Gateway `BackendTrafficPolicy` | STOA quota controls and gateway runtime limits | Partial | Good fit for “protect this API” goals, but not a documented field-for-field translation of Envoy Gateway policy objects. |
| `cors` filter | Policy type `cors` exists in the gateway policy registry | Partial | A native CORS policy type exists, but the current STOA code does not document a gateway admin payload schema for it in this page. |
| `ext_authz` filter | Native STOA auth, route access checks, and optional Envoy auth listener config | Partial | If your current `ext_authz` is only bearer-token validation and access checks, move that logic into STOA contracts. If it contains custom business logic, keep it behind Envoy during coexistence or move it to the backend. |
| API key auth at the edge | No documented UAC contract declaration for generated REST routes | Not yet supported | The gateway contains API key auth code, but the current STOA code does not expose a native contract field or documented admin payload to declare API-key auth on generated REST routes. |
| Envoy as existing data plane during migration | `stoa-connect` Envoy mode | Native | Envoy mode exists, but its policy translator supports `cors`, `rate_limit`, and `ip_filter` only. `jwt_validation`, `jwt`, `logging`, `caching`, `transform`, and OIDC policies remain explicitly unsupported there. |
| Exposing REST APIs as MCP tools | UAC endpoint `llm` metadata, Tool CRDs, ToolSet CRDs, and MCP routes | Native | STOA can project REST endpoints into MCP tools and also manage explicit Tool and ToolSet resources. |

## Migration strategy

Because Envoy has a supported `stoa-connect` adapter, the safest migration is usually **coexistence first**.

### Recommended: coexistence through `stoa-connect` in Envoy mode

Use `stoa-connect` when you want to keep Envoy in service while STOA becomes the control surface. In Envoy mode:

- select it explicitly with `STOA_GATEWAY_TYPE=envoy`
- no gateway admin URL is required
- ADS starts only in this mode
- the agent synchronizes routes and supported policies
- policy translation is intentionally limited

Example `stoa-connect` env block:

```bash
export STOA_GATEWAY_TYPE="envoy"
export STOA_CONTROL_PLANE_URL="https://api.example.com"   # HTTPS only: the gateway API key is sent to this URL
export STOA_GATEWAY_API_KEY="$STOA_GATEWAY_API_KEY"
export STOA_INSTANCE_NAME="envoy-edge-01"
export STOA_ENVIRONMENT="staging"

export STOA_ENVOY_ADS_ADDR="127.0.0.1:18000"
export STOA_ENVOY_NODE_URI="spiffe://example.com/envoy/staging-01"
export STOA_ENVOY_TLS_CERT="/etc/stoa-connect/tls/server.crt"
export STOA_ENVOY_TLS_KEY="/etc/stoa-connect/tls/server.key"
export STOA_ENVOY_CLIENT_CA="/etc/stoa-connect/tls/client-ca.crt"
export STOA_ENVOY_LISTENER_PORT="<loopback-port>"
export STOA_ENVOY_AUTH_ADDR="127.0.0.1:<auth-port>"
```

Use this when:

1. you want gradual route migration
2. you need rollback by keeping Envoy authoritative for some traffic
3. your existing Envoy setup contains CORS or rate policies that the Envoy translator can carry

### When to prefer direct cutover

Do a direct cutover when:

- your current Envoy estate is simple
- you mainly use route matching plus bearer-token auth
- you do **not** rely on unsupported Envoy-mode policy translation such as `jwt_validation` or OIDC policy sync
- you are ready to declare the target surface natively with `POST /admin/contracts`

### Important limit during coexistence

:::note Not yet supported / workaround
In `stoa-connect` Envoy mode, `jwt_validation` (including deprecated `jwt`) and OIDC policies remain explicitly unsupported by the translator. If your current Envoy deployment relies on those policies, keep JWT/OIDC enforcement on Envoy during coexistence, or move the auth decision directly into native STOA contracts on the new gateway and cut routes over one API at a time.
:::

## Side-by-side configuration migration

### Routing

**Illustrative Envoy static config**

```yaml
static_resources:
  listeners:
    - name: public-http
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                route_config:
                  virtual_hosts:
                    - name: apis
                      routes:
                        - match:
                            path: /orders
                          route:
                            cluster: orders-backend
  clusters:
    - name: orders-backend
      load_assignment: {}
```

**Illustrative Envoy Gateway config**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: orders
spec:
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /orders
      backendRefs:
        - name: orders-backend
```

**STOA native config**

Declare the route surface as a UAC contract:

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "orders",
    "version": "1.0.0",
    "tenant_id": "demo",
    "display_name": "Orders API",
    "description": "Migrated from Envoy",
    "classification": "H",
    "status": "published",
    "endpoints": [
      {
        "path": "/orders",
        "methods": ["GET", "POST"],
        "backend_url": "http://example.com",
        "operation_id": "orders"
      },
      {
        "path": "/orders/{id}",
        "methods": ["GET"],
        "backend_url": "http://example.com",
        "operation_id": "get-order"
      }
    ]
  }'
```

What STOA generates:

- route base: `/apis/demo/orders`
- full paths:
  - `/apis/demo/orders/orders`
  - `/apis/demo/orders/orders/{id}`

That path shape is the most common routing surprise in Envoy migrations: STOA keeps the contract name in the public route.

---

### Authentication (JWT / OAuth2 / API keys)

**Illustrative Envoy auth filter**

```yaml
http_filters:
  - name: envoy.filters.http.jwt_authn
    typed_config:
      providers:
        main:
          issuer: https://example.com/realms/demo
          audiences:
            - stoa-mcp-gateway
```

**STOA native config for bearer-token validation**

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "payments",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "inboundAuth": "jwt",
    "inboundAuthAudience": "stoa-mcp-gateway",
    "endpoints": [
      {
        "path": "/payments",
        "methods": ["GET"],
        "backend_url": "http://example.com",
        "operation_id": "list-payments"
      }
    ]
  }'
```

Gateway env vars for OIDC/JWKS discovery:

```bash
export STOA_KEYCLOAK_URL="http://localhost:8080"
export STOA_KEYCLOAK_REALM="quickstart"
export STOA_KEYCLOAK_INTERNAL_URL="http://localhost:8080"
```

For OAuth2/OIDC bearer tokens on generated REST routes, the migration rule is simple:

- Envoy `jwt_authn` bearer validation
- becomes STOA `inboundAuth` / `inbound_auth`
- and STOA stores a `jwt_validation` policy on the generated route

In the current STOA code, accepted contract values that mean “validate the caller RS256 bearer” are `jwt`, `bearer`, `oauth2`, `oidc`, and `client_credentials`.

For MCP-protected routes, also set:

```bash
export STOA_MCP_AUDIENCE="stoa-mcp-gateway"
```

:::note Not yet supported / workaround
API-key auth is not yet a documented native UAC-contract declaration for generated REST routes in the current STOA code. The gateway has API key authentication code, but this migration surface does not expose a contract field or documented admin payload for it. Real workaround: keep API-key enforcement on the legacy Envoy side behind `stoa-connect` during coexistence, or validate API keys in the backend until you can move callers to bearer tokens.
:::

---

### Rate limiting and quotas

**Illustrative Envoy local rate limit**

```yaml
http_filters:
  - name: envoy.filters.http.local_ratelimit
    typed_config:
      token_bucket:
        max_tokens: <max_tokens>
        tokens_per_fill: <tokens_per_fill>
        fill_interval: <fill_interval>
```

**Illustrative Envoy Gateway traffic policy**

```yaml
kind: BackendTrafficPolicy
spec:
  rateLimit:
    type: Local
    local: {}
```

**STOA native config**

At runtime, enable quota enforcement:

```bash
export STOA_QUOTA_ENFORCEMENT_ENABLED="true"
export STOA_QUOTA_SYNC_INTERVAL_SECS="<seconds>"
export STOA_QUOTA_DEFAULT_RATE_PER_MINUTE="<rpm>"
export STOA_QUOTA_DEFAULT_DAILY_LIMIT="<daily-limit>"
```

If you already know consumer-specific limits, use the contract policy shape supported by the current code:

- `policies[].type: "consumer_quota"`
- `policies[].config.consumers[].consumer_id`
- `policies[].config.consumers[].rate_limit_per_minute`

For inspection and operations, the gateway exposes:

- `GET /admin/quotas`
- `GET /admin/quotas/:consumer_id`
- `POST /admin/quotas/:consumer_id/reset`

This is a good cutover target when your real goal is “per consumer protection” rather than a literal reproduction of Envoy’s local token bucket.

---

### CORS and headers

**Illustrative Envoy CORS**

```yaml
http_filters:
  - name: envoy.filters.http.cors
```

**STOA native behavior**

STOA automatically adds these security headers to every HTTP response:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 0`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

No extra route declaration is required for those headers.

You can verify them directly:

```bash
curl -i "$GATEWAY_URL/health"
```

:::note Not yet supported / workaround
A native `cors` policy type exists in the gateway policy registry, and `/admin/policies` exists, but the current STOA code does not document a request schema for a CORS payload in this page. If you need exact Envoy CORS parity on day one, keep CORS on Envoy behind `stoa-connect` during coexistence. If the backend already owns CORS safely, move it there instead of inferring an undocumented STOA payload.
:::

---

### Observability

**STOA native config**

For gateway traces, metrics, and access logs:

```bash
export STOA_OTEL_ENABLED="true"
export STOA_OTEL_ENDPOINT="http://127.0.0.1:4318"
export STOA_PROXY_METRICS_ENABLED="true"
export STOA_PROXY_TRACING_ENABLED="true"
export STOA_DETAILED_TRACING="true"
export STOA_ACCESS_LOG_ENABLED="true"
```

For opt-in 5xx snapshots, the current gateway configuration exposes these env vars:

- `STOA_SNAPSHOT_ENABLED`
- `STOA_SNAPSHOT_MAX_COUNT`
- `STOA_SNAPSHOT_MAX_AGE_SECS`
- `STOA_SNAPSHOT_BODY_MAX_BYTES`
- `STOA_SNAPSHOT_EXTRA_PII_PATTERNS`

Useful gateway endpoints during migration:

- `GET /metrics`
- `GET /tracing/status`
- `GET /admin/snapshots`
- `GET /admin/snapshots/:request_id`
- `GET /admin/diagnostics/summary`
- `GET /admin/diagnostics/:request_id`

This gives you a practical replacement for the usual Envoy “stats + trace + access log” feedback loop, with the addition of opt-in error snapshots.

---

### Exposing APIs as MCP tools

Envoy does not natively project HTTP routes into MCP tools. STOA does.

**Illustrative source OpenAPI operation**

```yaml
paths:
  /orders/{id}:
    get:
      operationId: getOrder
```

**STOA native config through UAC contract**

Add `input_schema`, `output_schema`, and `llm` metadata:

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "orders-mcp",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "endpoints": [
      {
        "path": "/orders/{id}",
        "methods": ["GET"],
        "backend_url": "http://example.com",
        "operation_id": "get-order",
        "input_schema": {
          "type": "object",
          "properties": {
            "id": { "type": "string" }
          }
        },
        "output_schema": {
          "type": "object"
        },
        "llm": {
          "summary": "Get one order",
          "intent": "Read a single order by ID",
          "tool_name": "orders_get_order",
          "side_effects": "read",
          "safe_for_agents": true,
          "requires_human_approval": false,
          "examples": [
            {
              "input": {
                "id": "123"
              }
            }
          ]
        }
      }
    ]
  }'
```

MCP tool naming rules are explicit:

- if `endpoint.llm.tool_name` is set, STOA uses it
- otherwise STOA generates `uac:{tenant_id}:{contract_name}:{operation_id or <name>-<index>}`

You can also manage tools directly with CRDs.

**Tool CRD**

```yaml
apiVersion: gostoa.dev/v1alpha1
kind: Tool
metadata:
  name: orders-get-order
spec:
  displayName: Get order
  description: Read one order by ID
  endpoint: https://example.com/orders/{id}
  method: GET
  inputSchema:
    type: object
    properties:
      id:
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

**ToolSet CRD**

```yaml
apiVersion: gostoa.dev/v1alpha1
kind: ToolSet
metadata:
  name: upstream-mcp
spec:
  prefix: env-
  upstream:
    url: https://example.com/mcp
  tools: []
```

And if you already have an OpenAPI file, `stoactl` can generate Tool CRDs:

```bash
stoactl bridge ./openapi.yaml --apply
```

Useful `stoactl` MCP commands after migration:

```bash
stoactl mcp list-tools
stoactl mcp call orders_get_order
stoactl mcp health
```

## Common pitfalls

- **Forgetting the generated REST prefix.** STOA does not publish `/orders` directly from the contract above. It publishes `/apis/{tenant_id}/{contract_name}{endpoint_path}`.
- **Omitting `STOA_ADMIN_API_TOKEN`.** If it is not set, the admin API returns `403`.
- **Assuming anonymous access by default.** REST routes without caller auth and without `public: true` answer `401`.
- **Treating `oauth2` or `oidc` as a different REST policy type.** For generated REST routes, those values still store a `jwt_validation` policy.
- **Expecting full Envoy-policy parity in `stoa-connect` Envoy mode.** The Envoy translator supports `cors`, `rate_limit`, and `ip_filter` only. It does not translate `jwt_validation`, `jwt`, OIDC, `logging`, `caching`, or `transform`.
- **Trying to reproduce API-key auth from Envoy on day one.** For this migration surface, keep it on Envoy during coexistence or move it to the backend until callers can use bearer tokens.
- **Testing MCP routes without `STOA_MCP_AUDIENCE`.** Public discovery endpoints work anonymously, but authenticated MCP entrypoints require a configured MCP audience.
- **Expecting Envoy discovery behavior from `stoa-connect` Envoy mode.** In Envoy mode, Detect, Discover, and InjectCredentials still return explicit unsupported errors.

## Verification and cutover checklist

Use these checks before you switch traffic.

- [ ] Gateway health is green

```bash
curl -fsS "$GATEWAY_URL/health"
curl -fsS "$GATEWAY_URL/health/ready"
curl -fsS "$GATEWAY_URL/health/live"
```

- [ ] Admin API is reachable with the configured token

```bash
curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "$GATEWAY_URL/admin/contracts"
```

- [ ] Contract declaration succeeds

```bash
curl -sS -o /tmp/stoa-contract.json -w '%{http_code}\n' \
  -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "ping-api",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "inboundAuth": "jwt",
    "endpoints": [
      {
        "path": "/ping",
        "methods": ["GET"],
        "backend_url": "http://example.com"
      }
    ]
  }'
cat /tmp/stoa-contract.json
```

- [ ] Anonymous requests are rejected when auth is required

```bash
curl -i "$GATEWAY_URL/apis/demo/ping-api/ping"
```

- [ ] Invalid bearer tokens are rejected

```bash
curl -i \
  -H "authorization: Bearer invalid" \
  "$GATEWAY_URL/apis/demo/ping-api/ping"
```

- [ ] Valid bearer tokens succeed

```bash
curl -i \
  -H "authorization: Bearer $TOKEN" \
  "$GATEWAY_URL/apis/demo/ping-api/ping"
```

- [ ] Metrics are exposed

```bash
curl -fsS "$GATEWAY_URL/metrics"
```

- [ ] Security headers are present

```bash
curl -i "$GATEWAY_URL/health"
```

- [ ] MCP discovery responds

```bash
curl -fsS "$GATEWAY_URL/mcp"
curl -fsS "$GATEWAY_URL/mcp/capabilities"
curl -fsS "$GATEWAY_URL/mcp/health"
```

- [ ] MCP tool listing works with an authenticated token after MCP audience is configured

```bash
curl -fsS \
  -H "authorization: Bearer $TOKEN" \
  "$GATEWAY_URL/mcp/v1/tools"
```

- [ ] Quota inspection works if quota enforcement is enabled

```bash
curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "$GATEWAY_URL/admin/quotas"
```

## Related

- [STOA quickstart](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md)
- [stoa-connect Envoy mode](https://github.com/stoa-platform/stoa/blob/main/stoa-go/cmd/stoa-connect/ENVOY.md)
- [stoactl CLI](https://github.com/stoa-platform/stoa/blob/main/stoa-go/README.md)
- [Local demo runbook](https://github.com/stoa-platform/stoa/blob/main/docs/runbooks/demo-local.md)
