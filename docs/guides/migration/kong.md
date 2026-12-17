---
sidebar_position: 4
title: Kong Gateway to STOA
description: "Migrate Kong declarative config, decK, or KIC-managed APIs to STOA with coexistence, JWT cutover, quotas, and MCP exposure."
keywords: [migration, kong, STOA, API gateway, MCP]
---

# Migrate from Kong Gateway to STOA

This guide is for teams moving from Kong Gateway declarative config, decK-managed state, or Kong Ingress Controller-managed HTTP exposure to STOA. It focuses on what maps cleanly, what needs a staged coexistence with `stoa-connect`, and where Kong plugin behavior does not yet have a documented one-to-one STOA equivalent in the current STOA code.

All Kong snippets below are **illustrative examples**. The STOA snippets are grounded in the current gateway, CRD, control plane, and `stoactl` behavior of the current code.

## Prerequisites

- A running STOA Gateway reachable at `http://localhost:8081` or `$GATEWAY_URL`
- A gateway admin token in `$STOA_ADMIN_API_TOKEN` for `/admin/*`
- If you will validate bearer tokens:
  - `STOA_KEYCLOAK_URL`
  - `STOA_KEYCLOAK_REALM`
  - optionally `STOA_KEYCLOAK_INTERNAL_URL`
- If you will expose MCP tools from Kubernetes CRDs:
  - `STOA_K8S_ENABLED=true`
- If you will run coexistence with Kong:
  - a Kong Admin API URL
  - `stoa-connect` configured with `STOA_GATEWAY_TYPE=kong`
- If you want a minimal local lab, the official quickstart exposes:
  - Control plane at `http://localhost:8000`
  - Keycloak at `http://localhost:8080`
  - STOA Gateway at `http://localhost:8081`

## How STOA maps to Kong

| Kong concept | STOA equivalent | Status | Notes |
|---|---|---|---|
| Service + Route | UAC contract declared with `POST /admin/contracts` | Native | Each Kong route usually becomes one `endpoints[]` entry. Generated REST path is `/apis/{tenant_id}/{contract_name}{endpoint_path}`. |
| `kong.yaml` / decK desired state | UAC contract JSON on the gateway | Native | Translate each service/route pair into one contract with one or more `endpoints`. |
| Kong Ingress Controller route exposure | UAC contract JSON | Partial | STOA does not use Kong CRDs. For MCP projection, you can also use `Tool` or `ToolSet` CRDs. |
| `jwt` / OIDC-style bearer validation | `inboundAuth` or `policies` with `jwt_validation` | Native | `jwt`, `bearer`, `oauth2`, `oidc`, and `client_credentials` all store a `jwt_validation` policy on generated REST routes. |
| `key-auth` plugin | API Key Authentication | Partial | The gateway has API key authentication support (`X-API-Key` validation against Control Plane), but the current documentation does not yet show a contract-level declaration equivalent to Kong `key-auth`. |
| `rate-limiting` plugin | `consumer_quota` contract policy + quota enforcement | Partial | STOA supports per-consumer quota enforcement and a gateway rate limiter, but exact Kong plugin strategies are not documented as one-to-one equivalents here. |
| `cors` plugin | `cors` admin policy type | Partial | The gateway supports a `cors` policy type, but the accepted `config` shape is not documented yet. |
| Response security headers | Built-in security headers middleware | Native | STOA adds `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`, and `Permissions-Policy` to every response. |
| Prometheus / OpenTelemetry plugins | `/metrics` plus `STOA_OTEL_*` env vars | Native | Metrics and tracing are built into the gateway runtime. |
| Kong as an existing data plane during migration | `stoa-connect` Kong adapter | Native | Use coexistence first. Important caveat: Kong `ApplyPolicy` is not implemented in the adapter, so Kong plugin parity is not automatic during coexistence. |

## Migration strategy

Because a Kong adapter exists, the safest path is **coexistence via `stoa-connect`**, not a direct big-bang cutover.

1. **Attach STOA to Kong first**
   - Run `stoa-connect` with:
     - `STOA_CONTROL_PLANE_URL`
     - `STOA_GATEWAY_API_KEY`
     - `STOA_GATEWAY_TYPE=kong`
     - `STOA_GATEWAY_ADMIN_URL`
     - `STOA_GATEWAY_ADMIN_TOKEN`
     - `STOA_INSTANCE_NAME`
     - `STOA_ENVIRONMENT`
   - This lets STOA discover Kong services/routes and keep Kong visible during migration.

2. **Move route declarations into STOA**
   - Recreate Kong services/routes as UAC contracts on STOA Gateway with `POST /admin/contracts`.
   - Validate generated STOA paths and auth behavior before switching traffic.

3. **Move auth to bearer tokens first**
   - JWT/OIDC-style routes map cleanly.
   - If you still depend on Kong `key-auth`, keep that feature on Kong during coexistence.

4. **Migrate quotas and MCP exposure**
   - Translate rate-limited consumers into `consumer_quota` policy entries.
   - Project high-value operations as MCP tools through contract `llm` metadata or `Tool` / `ToolSet` CRDs.

5. **Cut over traffic**
   - Point the frontend or ingress at STOA Gateway once route coverage, auth, quotas, and observability are verified.

> **Not yet supported / workaround.** `stoa-connect` can discover Kong, sync routes, and inject credentials, but Kong `ApplyPolicy` is explicitly not implemented. During coexistence, keep Kong-native plugin behavior on Kong unless you have already recreated it natively on STOA.

A minimal Kong coexistence environment looks like this:

```bash
export STOA_CONTROL_PLANE_URL="https://api.example.com"   # HTTPS only: the gateway API key is sent to this URL
export STOA_GATEWAY_API_KEY="$GATEWAY_KEY"
export STOA_GATEWAY_TYPE="kong"
export STOA_GATEWAY_ADMIN_URL="http://127.0.0.1:8001"
export STOA_GATEWAY_ADMIN_TOKEN="$KONG_ADMIN_TOKEN"
export STOA_INSTANCE_NAME="kong-migration"
export STOA_ENVIRONMENT="dev"
```

## Side-by-side configuration migration

### Routing

**Kong declarative config (illustrative example)**

```yaml
_format_version: "3.0"

services:
  - name: billing
    url: http://billing.example.com
    routes:
      - name: billing-payments
        paths:
          - /payments
        methods:
          - GET
          - POST
```

**STOA gateway contract (real)**

```bash
export GATEWAY_URL="${GATEWAY_URL:-http://localhost:8081}"

curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "billing-api",
    "version": "1.0.0",
    "tenant_id": "demo",
    "display_name": "Billing API",
    "description": "Migrated from Kong service billing",
    "classification": "H",
    "status": "published",
    "endpoints": [
      {
        "path": "/payments",
        "methods": ["GET", "POST"],
        "backend_url": "http://billing.example.com"
      }
    ]
  }'
```

The generated REST route is:

```text
/apis/demo/billing-api/payments
```

That path pattern is important when you rewrite tests, synthetic checks, or ingress rules.

### Authentication (JWT / OAuth2 / API keys)

**Kong JWT or OIDC-style config (illustrative example)**

```yaml
plugins:
  - name: jwt
    service: billing
```

Or, in a KIC-style ingress flow, you might already rely on an external OIDC bearer token before the request reaches Kong.

**STOA contract with bearer validation (real)**

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "billing-authenticated",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "inboundAuth": "oidc",
    "inboundAuthAudience": "stoa-mcp-gateway",
    "endpoints": [
      {
        "path": "/payments",
        "methods": ["GET"],
        "backend_url": "http://billing.example.com"
      }
    ]
  }'
```

For gateway-side validation, configure the IdP connection on STOA Gateway:

```bash
export STOA_KEYCLOAK_URL="http://localhost:8080"
export STOA_KEYCLOAK_REALM="quickstart"
export STOA_KEYCLOAK_INTERNAL_URL="http://localhost:8080"
export STOA_MCP_AUDIENCE="stoa-mcp-gateway"
```

Notes:

- `inboundAuth` values `jwt`, `bearer`, `oauth2`, `oidc`, and `client_credentials` all mean: validate the caller RS256 bearer on generated REST routes.
- `inboundAuthAudience` is for the generated REST JWT policy.
- `STOA_MCP_AUDIENCE` is for MCP entrypoints. Do not confuse the two.

**Kong `key-auth` (illustrative example)**

```yaml
plugins:
  - name: key-auth
    service: billing
```

> **Not yet supported / workaround.** The gateway has API key authentication support and validates `X-API-Key` against Control Plane, but the current documentation does not yet show a UAC contract field equivalent to Kong `key-auth`. If you use Kong API keys today, keep `key-auth` on Kong behind `stoa-connect` during coexistence, or move API key validation into the backend until you standardize on bearer tokens in STOA.

Also remember that STOA REST routes default to deny unless you declare caller auth or set `public: true` on the contract. A contract without `inboundAuth` and without `public: true` will answer `401`.

### Rate limiting and quotas

**Kong plugin (illustrative example)**

```yaml
plugins:
  - name: rate-limiting
    service: billing
    config:
      minute: 120
      policy: local
```

**STOA contract with per-consumer quotas (real)**

The `consumer_quota` policy requires JWT authentication on the contract so that each request carries a verifiable consumer identity. Include `inboundAuth` alongside the policy:

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "billing-quota",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "inboundAuth": "jwt",
    "endpoints": [
      {
        "path": "/payments",
        "methods": ["GET"],
        "backend_url": "http://billing.example.com"
      }
    ],
    "policies": [
      {
        "type": "consumer_quota",
        "config": {
          "consumers": [
            {
              "consumer_id": "partner-a",
              "rate_limit_per_minute": 120
            },
            {
              "consumer_id": "partner-b",
              "rate_limit_per_minute": 60
            }
          ]
        }
      }
    ]
  }'
```

Enable quota enforcement on the gateway:

```bash
export STOA_QUOTA_ENFORCEMENT_ENABLED="true"
export STOA_QUOTA_DEFAULT_RATE_PER_MINUTE="60"
export STOA_QUOTA_DEFAULT_DAILY_LIMIT="10000"
export STOA_QUOTA_SYNC_INTERVAL_SECS="30"
```

Operational endpoints are available on the gateway admin API:

- `GET /admin/quotas`
- `GET /admin/quotas/:consumer_id`
- `POST /admin/quotas/:consumer_id/reset`

> **Not yet supported / workaround.** Kong `rate-limiting` has multiple deployment patterns and plugin behaviors. The current code provides STOA per-consumer quota enforcement and a gateway rate limiter, but not a documented one-to-one mapping for every Kong mode. If you need exact Kong plugin semantics during coexistence, keep rate limiting on Kong until you can accept STOA quota behavior.

### CORS and headers

**Kong CORS plugin (illustrative example)**

```yaml
plugins:
  - name: cors
    service: billing
```

**STOA route-bound policy entry (real fields, config shape not documented yet)**

For a UAC-generated route, the route ID format is `uac:{tenant}:{name}:{i}`. For the first endpoint in `demo:billing-api`, that is `uac:demo:billing-api:0`.

```bash
curl -sS -X POST "$GATEWAY_URL/admin/policies" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "id": "billing-cors",
    "name": "billing-cors",
    "policy_type": "cors",
    "config": {},
    "priority": 100,
    "api_id": "uac:demo:billing-api:0"
  }'
```

STOA also adds standard security headers to **every** HTTP response:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 0`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

> **Not yet supported / workaround.** The current code provides a native `cors` policy type and `/admin/policies`, but they do not show the accepted `config` keys. If you need precise Kong-style origin, method, or header allowlists during coexistence, keep CORS on Kong behind `stoa-connect`, or enforce it at the frontend reverse proxy until you standardize the STOA policy payload in your deployed build.

### Observability

**Kong plugins (illustrative example)**

```yaml
plugins:
  - name: prometheus
  - name: opentelemetry
```

**STOA gateway runtime settings (real)**

```bash
export STOA_OTEL_ENABLED="true"
export STOA_OTEL_ENDPOINT="http://127.0.0.1:4317"
export STOA_OTEL_SAMPLE_RATE="1.0"
export STOA_ACCESS_LOG_ENABLED="true"
export STOA_PROXY_METRICS_ENABLED="true"
export STOA_PROXY_TRACING_ENABLED="true"
export STOA_SNAPSHOT_ENABLED="true"
export STOA_SNAPSHOT_MAX_COUNT="100"
export STOA_SNAPSHOT_MAX_AGE_SECS="3600"
```

Useful endpoints:

- `GET /metrics`
- `GET /admin/tracing/status`
- `GET /admin/snapshots`
- `GET /admin/diagnostics/summary`

This gives you built-in metrics, tracing hooks, structured access logs, and opt-in error snapshots for `5xx` responses.

### Exposing APIs as MCP tools

Kong does not expose MCP tools natively. This is one of the reasons teams move to STOA.

**Source OpenAPI operation (illustrative example)**

```yaml
paths:
  /invoices/{id}:
    get:
      operationId: getInvoice
```

**Option 1: project MCP tools directly from a UAC contract (real)**

```bash
curl -sS -X POST "$GATEWAY_URL/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "invoices",
    "version": "1.0.0",
    "tenant_id": "demo",
    "classification": "H",
    "status": "published",
    "inboundAuth": "jwt",
    "endpoints": [
      {
        "path": "/invoices/{id}",
        "methods": ["GET"],
        "backend_url": "http://billing.example.com",
        "operation_id": "getInvoice",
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
          "summary": "Read one invoice",
          "intent": "Use when an agent needs invoice details by identifier",
          "tool_name": "get_invoice",
          "side_effects": "read",
          "safe_for_agents": true,
          "requires_human_approval": false,
          "examples": [
            {
              "input": { "id": "inv-1" }
            }
          ]
        }
      }
    ]
  }'
```

With `llm.tool_name`, the MCP tool name becomes `get_invoice`. Without it, the gateway falls back to `uac:{tenant_id}:{contract_name}:{operation_id or <name>-<index>}`.

**Option 2: register tools from Kubernetes CRDs (real fields)**

```yaml
apiVersion: gostoa.dev/v1alpha1
kind: Tool
spec:
  displayName: Get invoice
  description: Read one invoice
  endpoint: https://api.example.com/invoices/{id}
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

```yaml
apiVersion: gostoa.dev/v1alpha1
kind: ToolSet
spec:
  prefix: billing
  upstream:
    url: https://mcp.example.com
    transport: "<transport>"
    auth: "<auth>"
    timeoutSeconds: 30
```

To watch CRDs dynamically, enable the Kubernetes watcher:

```bash
export STOA_K8S_ENABLED="true"
```

If you already have OpenAPI and want CRDs generated for you, use `stoactl bridge`:

```bash
stoactl bridge openapi.yaml \
  --namespace stoa-demo \
  --tenant demo \
  --apply
```

Useful `stoactl` MCP commands after registration:

```bash
stoactl mcp list-tools
stoactl mcp health
stoactl mcp call get_invoice
```

## Common pitfalls

- **Forgetting the STOA route prefix.** Kong `/payments` becomes STOA `/apis/{tenant_id}/{contract_name}/payments`.
- **Expecting Kong plugin sync through `stoa-connect`.** The Kong adapter does **not** implement `ApplyPolicy`.
- **Assuming anonymous access still works.** STOA REST routes require caller auth unless the contract declares `public: true` or gateway policy is changed explicitly.
- **Treating API key migration as solved.** The current documentation does not show a contract-level `key-auth` equivalent.
- **Binding a policy to the wrong route.** UAC route IDs use `uac:{tenant}:{name}:{i}`.
- **Confusing REST and MCP audiences.** `inboundAuthAudience` is for generated REST JWT validation; `STOA_MCP_AUDIENCE` is for MCP entrypoints.
- **Applying Tool or ToolSet CRDs without enabling the watcher.** If `STOA_K8S_ENABLED` is false, the gateway will not watch CRDs for dynamic tool registration.
- **Missing admin token.** If `STOA_ADMIN_API_TOKEN` is not set, the gateway admin API returns `403`.
- **Omitting `inboundAuth` from a `consumer_quota` contract.** The `consumer_quota` policy requires JWT authentication on the contract to identify the caller as a consumer. Without `inboundAuth` (or an equivalent `jwt_validation` policy entry), consumer identity is unavailable and quota enforcement will not work.

## Verification and cutover checklist

Use these checks before moving traffic.

- [ ] Gateway is healthy

```bash
curl -fsS "${GATEWAY_URL:-http://localhost:8081}/health"
curl -fsS "${GATEWAY_URL:-http://localhost:8081}/health/ready"
```

- [ ] Admin API is reachable with your admin token

```bash
curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "${GATEWAY_URL:-http://localhost:8081}/admin/health"
```

- [ ] A migrated contract can be created

```bash
curl -sS -X POST "${GATEWAY_URL:-http://localhost:8081}/admin/contracts" \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  -H "content-type: application/json" \
  -d '{
    "name": "cutover-check",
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
```

- [ ] The contract is stored under its canonical key

```bash
curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "${GATEWAY_URL:-http://localhost:8081}/admin/contracts/demo:cutover-check"
```

- [ ] Anonymous access is blocked on a JWT-protected route

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  "${GATEWAY_URL:-http://localhost:8081}/apis/demo/cutover-check/ping"
```

- [ ] An invalid bearer token is blocked

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H "authorization: Bearer invalid" \
  "${GATEWAY_URL:-http://localhost:8081}/apis/demo/cutover-check/ping"
```

- [ ] Metrics are exposed

```bash
curl -fsS "${GATEWAY_URL:-http://localhost:8081}/metrics"
```

- [ ] MCP discovery is available

```bash
curl -fsS "${GATEWAY_URL:-http://localhost:8081}/mcp"
curl -fsS "${GATEWAY_URL:-http://localhost:8081}/mcp/health"
curl -fsS "${GATEWAY_URL:-http://localhost:8081}/mcp/capabilities"
```

- [ ] If quotas are enabled, you can inspect quota state

```bash
curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "${GATEWAY_URL:-http://localhost:8081}/admin/quotas"
```

- [ ] If tracing or snapshots are enabled, you can inspect them

```bash
curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "${GATEWAY_URL:-http://localhost:8081}/admin/tracing/status"

curl -fsS \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "${GATEWAY_URL:-http://localhost:8081}/admin/snapshots"
```

- [ ] Rollback is tested before production cutover

```bash
curl -sS -X DELETE \
  -H "authorization: Bearer $STOA_ADMIN_API_TOKEN" \
  "${GATEWAY_URL:-http://localhost:8081}/admin/contracts/demo:cutover-check"
```

## Related

- [Migration guides index](./index.md)
- [Connect a Third-Party Gateway with stoa-connect](../stoa-connect-quickstart.md)
- [Hybrid Gateway Adapter — Bring Your Own Gateway](../hybrid-gateway-adapter.md)
- [MCP getting started](../mcp-getting-started.md)
- [CLI reference](../../reference/cli.md)
