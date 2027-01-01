---
sidebar_position: 1
slug: /guides/quickstart
title: "Quickstart: Run STOA Locally"
description: "Prepare the local STOA stack with Docker Compose, set every required variable by name, validate the configuration statically and start the selected services."
---

# Quickstart: Run STOA Locally

**Sovereign iPaaS — API & integration platform**

This guide covers the **full local platform stack** in [`stoa/deploy/docker-compose`](https://github.com/stoa-platform/stoa/tree/main/deploy/docker-compose), including the Console, the Developer Portal, the control plane API, the gateway, Keycloak, and the observability services (Prometheus, Grafana, Loki, Tempo, OpenSearch). Hosted access is **available on request** through [our team](mailto:sales@gostoa.dev).

:::tip Two local Docker Compose paths
- **Minimal R1 Access Verifier (`quickstart/`, 5 containers)** checks a JWT-protected route. It uses pinned images for `postgres`, `keycloak`, `control-plane` and `backend`, and builds `gateway` locally. **`POST /v1/tenants/{id}/apis` on `main` does not yet attach inbound JWT enforcement on the gateway.** See the [R1 README](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md).
- **Full Local Platform Stack (`deploy/docker-compose/`, this guide)** selects **19 services** including dependencies. The Compose file defines **35 services** in total, **28 outside profiles** and 7 in the optional `demo`, `monitoring-oidc`, `vault`, `federation` and `seed` profiles.
:::

:::info Validation scope
At revision `00ede50b`, both paths passed `docker compose config --quiet` with Docker Compose `v5.3.0` and all required variables set. The audit did not start the full platform. Only a subset of the R1 services ran. Both complete startups require a local build. The runtime checks below describe expected results unless marked as observed.
:::

<details>
<summary>Run the minimal R1 verifier instead</summary>

You need Git, Docker, Compose 2.1.1 or later, Bash, curl, OpenSSL and one of `timeout`, `gtimeout` or Perl.

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/quickstart
docker compose version
```

Before starting, check that the fixed ports on `127.0.0.1` are free — `8000` for the control plane, `8080` for Keycloak and `8081` for the gateway. This Compose file has no `PORT_*` overrides. If a port is busy, choose a host with all three ports free.

In a partial run with `--no-build`, `postgres`, `backend` and `control-plane` were `healthy`. The control plane returned HTTP `200` on `GET /health`, but Keycloak could not bind to port `8080` because it was in use.

Without the five required values, `docker compose config --quiet` exited with status 1 and reported `POSTGRES_PASSWORD is required`. In a fresh checkout, generate a private `.env` once. Keep it local and leave any existing file intact.

```bash
(
  umask 077
  set -C
  for name in POSTGRES_PASSWORD KC_BOOTSTRAP_ADMIN_PASSWORD KEYCLOAK_CLIENT_SECRET \
              KEYCLOAK_ADMIN_CLIENT_SECRET STOA_ADMIN_API_TOKEN; do
    printf '%s=%s\n' "$name" "$(openssl rand -hex 24)"
  done > .env
)
docker compose config --quiet
```

The file should contain five lines. Validation succeeded silently with exit status 0.

**Local build required — full startup was not run.** Compose builds `gateway` with `rust:1.100-alpine` and uses `gcr.io/distroless/static-debian13` at runtime. Allow up to 300 seconds for all five services to become `healthy` with this command.

```bash
timeout 300 docker compose up --wait
```

On macOS, if `timeout` is unavailable, use `gtimeout 300 docker compose up --wait` or `perl -e 'alarm shift; exec @ARGV' 300 docker compose up --wait`.

**Verification requires the local gateway build and a running Keycloak.** Once startup succeeds, run `./verify.sh` in the same shell and directory. It calls Compose internally, so keep the same project throughout. The script was not run. It should declare a route via `POST /admin/contracts` with `inboundAuth: jwt` because `POST /v1/tenants/{id}/apis` on `main` does not yet attach inbound JWT enforcement on the gateway. It should check for `401` without a token, `401` with an invalid Bearer token and `200` with a valid Keycloak token, then print `VERIFY_OK`.

Stop the verifier with `docker compose down`. For a disposable project only, `docker compose down -v --remove-orphans` also removes its volumes and orphan containers. After that cleanup, `docker compose ps -a` listed no containers.

</details>

## Prerequisites

- Git, OpenSSL, Docker and Docker Compose v2 or later.
- A dedicated local Docker host. In the full Compose file, only Keycloak explicitly binds to the loopback interface. Before starting, bind all published ports to `127.0.0.1` in the `ports` sections of `docker-compose.yml`.
- Free host ports and no containers using the fixed `stoa-*` names. A Compose project name alone cannot prevent these conflicts. Leave existing installations running.
- Time and disk space to build `db-migrate`, `control-plane-api`, `control-plane-ui` (Console), `portal` and `stoa-gateway` (Rust) locally.

## 1. Prepare the configuration

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/deploy/docker-compose
cp .env.example .env
chmod 600 .env
```

:::warning[Secure gateway administration before startup]
If `GATEWAY_ADMIN_TOKEN` is unset or empty, Compose uses the publicly known default `local-dev-key`. Compose also publishes the gateway port on external network interfaces by default. Anyone with network access to that port can use the default token to administer the gateway.

Generate a random token once for the new `.env` file. If generation fails, do not start the stack.

```bash
unset GATEWAY_ADMIN_TOKEN
(
  token=$(openssl rand -hex 32) &&
    printf '\nGATEWAY_ADMIN_TOKEN=%s\n' "$token" >> .env
)
```
:::

Compose requires **23 nonempty variables**. Fill in the 22 blank entries listed below that are in `.env.example` and add the missing `OPENSEARCH_PASSWORD` line to `.env`. Generate your own values locally. Never publish or commit this file.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | PostgreSQL, migrations, API, Keycloak | Database authentication. |
| `KEYCLOAK_ADMIN_PASSWORD` | Keycloak, API | Keycloak administrator, with the username set in `KEYCLOAK_ADMIN`. |
| `GATEWAY_API_KEY` | API, gateway | Shared key between the control plane and the gateway. |
| `GRAFANA_PASSWORD` | Grafana | Grafana administrator, with the username set in `GRAFANA_USER`. |
| `KEYCLOAK_CLIENT_SECRET` | Keycloak, API | Control plane client in the application realm. |
| `MCP_KEYCLOAK_CLIENT_SECRET` | Keycloak | MCP gateway client. |
| `IDENTITY_GOVERNANCE_CLIENT_SECRET` | Keycloak | Identity governance client. |
| `E2E_DPOP_CLIENT_SECRET` | Keycloak, traffic seeder | DPoP test client. |
| `OAUTH2_PROXY_CLIENT_SECRET` | Keycloak | Observability OIDC client, used by the optional `monitoring-oidc` profile. |
| `OPENSEARCH_OIDC_CLIENT_SECRET` | Keycloak, OpenSearch Dashboards | OpenSearch Dashboards identity client. |
| `OPENSEARCH_ADMIN_PASSWORD` | OpenSearch, security initialization, API, Grafana | OpenSearch administration and security initialization. |
| `OPENSEARCH_DASHBOARDS_PASSWORD` | OpenSearch Dashboards, security initialization | Dashboards service account. |
| `OPENSEARCH_LOGWRITER_PASSWORD` | Security initialization | Log ingestion account. |
| `OPENSEARCH_PASSWORD` | Data Prepper | Trace ingestion into OpenSearch. With the default `OPENSEARCH_USER`, use the same value as `OPENSEARCH_ADMIN_PASSWORD`. |
| `LDAP_ADMIN_PASSWORD` | Keycloak, OpenLDAP (`federation` profile) | LDAP administrator referenced by the federation realm import. |
| `FEDERATION_ALPHA_BROKER_SECRET` | Keycloak | Identity broker between the federation demo realms. |
| `FEDERATION_DEMO_CLIENT_SECRET` | Keycloak | Federation demo client. |
| `DEMO_DEMO_ORG_ALPHA_DEMO_ALPHA_PASSWORD` | Keycloak | Demo user of a federation demo realm. |
| `DEMO_DEMO_ORG_BETA_DEMO_BETA_PASSWORD` | Keycloak | Demo user of a federation demo realm. |
| `DEMO_IDP_SOURCE_ALPHA_ALICE_ALPHA_PASSWORD` | Keycloak | Demo user of a federation demo realm. |
| `DEMO_IDP_SOURCE_ALPHA_BOB_ALPHA_PASSWORD` | Keycloak | Demo user of a federation demo realm. |
| `DEMO_IDP_SOURCE_BETA_CAROL_BETA_PASSWORD` | Keycloak | Demo user of a federation demo realm. |
| `DEMO_IDP_SOURCE_BETA_DAVE_BETA_PASSWORD` | Keycloak | Demo user of a federation demo realm. |

Keycloak imports the federation demo realms at startup, so their variables are required even without the `federation` profile.

For Grafana sign-in through Keycloak, also set `GRAFANA_OIDC_CLIENT_SECRET`. The optional `monitoring-oidc` profile uses `OAUTH2_PROXY_COOKIE_SECRET`.

Check the host ports in the `ports` sections of `docker-compose.yml`. The template omits seven settings used by the shortcut. Add any you need to change to `.env` before validation.

- Redpanda uses `PORT_REDPANDA` and `PORT_REDPANDA_ADMIN`.
- Data Prepper uses `PORT_DATA_PREPPER_GRPC` and `PORT_DATA_PREPPER_HTTP`.
- Tempo uses `PORT_TEMPO`, `PORT_OTLP_GRPC` and `PORT_OTLP_HTTP`.

The template also omits `PORT_LINK_PROXY`, `PORT_CONNECT_PROXY` and `PORT_MOCK_BACKEND` for services outside this selection. Compose ignores the template's `PORT_GATEWAY_STAGING` and `PORT_VAULT` entries.

Validate the configuration without starting services.

```bash
docker compose -p stoa-local-check --env-file .env -f docker-compose.yml config --quiet
```

During validation with the unedited template, Compose exited with status 1 and reported `required variable DEMO_IDP_SOURCE_BETA_DAVE_BETA_PASSWORD is missing a value`. Fill in any variable named in the error and repeat the check. With all 23 values set, Compose exited silently with status 0. This check covers interpolation only. It does not check images, free ports or service health.

## 2. Start the selected services

**Local build required.** Startup and health checks were not run. Once the host ports and container names are available, start the selected services.

```bash
docker compose -p stoa-local-check up -d nginx redpanda-init opensearch-init data-prepper tempo
```

These five targets and their `depends_on` dependencies select **19 services**.

- The application stack includes `postgres`, `redpanda`, `redpanda-init`, `keycloak`, `db-migrate`, `control-plane-api`, `control-plane-ui`, `portal`, `stoa-gateway` and `nginx`.
- Search and observability include `opensearch`, `opensearch-security-init`, `opensearch-init`, `opensearch-dashboards`, `prometheus`, `grafana`, `loki`, `tempo` and `data-prepper`.

Keep the explicit list. An unqualified `docker compose up -d` would also select the other 9 services outside profiles, including Promtail, Alertmanager, the link and connect demos and `traffic-seeder`. Promtail mounts the Docker socket and reads logs from all containers on the host.

After the local build, check readiness with the same project name.

```bash
docker compose -p stoa-local-check ps -a
```

Wait for the long-running services to report `healthy` and the one-shot jobs (`db-migrate`, `redpanda-init`, `opensearch-security-init`, `opensearch-init`) to exit with status 0. Skip `scripts/demo/check-health.sh --wait` because it also waits for Promtail and Alertmanager.

## 3. Create the first administrator and sign in

**Local build required.** Access and sign-in were not tested. Once the stack is ready, open the reverse proxy on the host port set by `PORT_PROXY`. Use `/` for the Console, `/portal/` for the Developer Portal, `/api/docs` for API documentation, `/auth/` for Keycloak, `/logs/` for OpenSearch Dashboards and `/gateway/health` for gateway health.

For Grafana, try the direct port `PORT_GRAFANA` (default `http://localhost:3001/`). The proxy forwards `/grafana/` unchanged, but Compose sets `GF_SERVER_SERVE_FROM_SUB_PATH` to `false` and `GF_SERVER_ROOT_URL` to the root of the direct URL. The proxy path may fail.

The imported application realm has no human users and registration is invitation-only. Sign in to the Keycloak administration console at `/auth/` with the account defined by `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD`. Switch to the application realm named by `KEYCLOAK_REALM`, create a user, assign the `cpi-admin` realm role and set a non-temporary password. For scripted setup with `deploy/docker-compose/scripts/first-admin.sh`, follow [the first administrator runbook](https://github.com/stoa-platform/stoa/blob/main/docs/runbooks/first-admin-bootstrap.md). Then sign in to the Console with that user.

### Optional: seed demo data

**Local build required.** Seeding was not run. Once the API is healthy, use the `seed` profile from the same Compose directory to build and run the one-shot `stoa-seeder` service.

```bash
docker compose -p stoa-local-check --profile seed up stoa-seeder
```

The older `seed-all.sh` script calls the deprecated `seed-demo-data.py` and uses fixed credentials for Keycloak setup, so it can fail with a custom administrator password. It requires Python and `httpx` on the host. The audit found `httpx` missing.

If you still use that script, load your own `.env` and export the application administrator's `ANORAK_USER` and `ANORAK_PASSWORD` in the same shell without displaying them. Use `../../scripts/demo/seed-all.sh --skip-traffic --skip-mtls` to skip both traffic generation and mTLS setup. The `--skip-traffic` flag alone leaves mTLS setup enabled.

## Register your own API {#register-your-own-api}

After the local build and a successful sign-in, use **Backend APIs** in the Console to register your backend. Continue with [MCP for Developers](/docs/guides/mcp-developer-guide) for agent access and [Subscription Lifecycle](/docs/guides/subscriptions-lifecycle) for subscriptions.

## Troubleshooting

| Problem | Action |
| --- | --- |
| Configuration validation fails | Set the variable named by Compose in your local `.env`. Remember that `OPENSEARCH_PASSWORD` must be added by hand. |
| Port or container-name collision | Use a dedicated environment. Leave existing installations untouched. |
| Health check script never completes | `check-health.sh --wait` expects Promtail and Alertmanager, which this selection does not start. Use `docker compose -p stoa-local-check ps -a` instead. |
| Sign-in fails after startup | Verify the user, its `cpi-admin` role and its non-temporary password in the application realm. |
| Service unavailable after configuration validation | Check application readiness locally. Static validation does not prove runtime health. |

## See also

- [Installation guide](/docs/deployment/hybrid)
- [MCP for Developers](/docs/guides/mcp-developer-guide)
