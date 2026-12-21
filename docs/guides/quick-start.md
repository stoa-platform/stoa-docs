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
- **Minimal R1 Access Verifier** — Use [`quickstart/`](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md) to check access with five services (`postgres`, `keycloak`, `control-plane`, `gateway` and `backend`). Expand the instructions below for this path.
- **Full Local Platform Stack** — Follow steps 1–3 in `deploy/docker-compose/`. The command in step 2 selects **19 services**, including dependencies. Compose defines **35 services** in all, with 28 outside profiles and 7 under the optional profiles `demo`, `monitoring-oidc`, `vault`, `federation` and `seed`.

Choose one path at a time. They use separate `.env` files and share some host ports.
:::

:::info Validation scope
At STOA revision `7b36c4e3`, `docker compose config --quiet` passed for both paths with the required variables set. **Both paths require a local build.** Neither full startup nor the subsequent runtime checks were tested. The partial R1 startup with `--no-build` could not fetch all required images.
:::

<details>
<summary>Run the minimal R1 access check</summary>

Use Git, Docker, Docker Compose 2.1.1 or later, Bash, curl, OpenSSL and one of `timeout`, `gtimeout` or Perl. Keep ports `8000`, `8080` and `8081` free on `127.0.0.1`.

From the root of a fresh [STOA checkout](https://github.com/stoa-platform/stoa), create a private `.env` file (mode `0600`). Keep the default Compose project name `stoa-quickstart`. If you choose a custom name, export `COMPOSE_PROJECT_NAME` before starting and keep it set through verification and cleanup. The script runs Compose without `-p`.

```bash
cd quickstart
(
  umask 077
  for name in POSTGRES_PASSWORD KC_BOOTSTRAP_ADMIN_PASSWORD KEYCLOAK_CLIENT_SECRET \
              KEYCLOAK_ADMIN_CLIENT_SECRET STOA_ADMIN_API_TOKEN; do
    printf '%s=%s\n' "$name" "$(openssl rand -hex 24)"
  done > .env
)
docker compose config --quiet
```

Without the file, Compose exits with status 1 and names a missing variable. The audit returned `KEYCLOAK_CLIENT_SECRET is required`. With all five values, Compose exited silently with status 0.

**Startup and verification require a local build.** Docker builds `gateway` with `rust:1.100-alpine` (musl) and `cargo build --release --locked`, then packages it in `gcr.io/distroless/static-debian13`. The 300-second timeout limits the wait. On macOS, use `gtimeout` in place of `timeout` or run `perl -e 'alarm shift; exec @ARGV' 300 docker compose up --wait`.

```bash
timeout 300 docker compose up --wait
```

Once all five services report `healthy`, run `./verify.sh`. It declares `ping-api` via `POST /admin/contracts`. Expect `401` without a token, `401` with an invalid token and `200` with a valid Keycloak token, followed by `VERIFY_OK`.

To reset R1, run the following from `quickstart/`. **This deletes the project's volumes, including PostgreSQL data.** The final command should list no containers.

```bash
docker compose down -v --remove-orphans
docker compose ps -a
```

</details>

## Prerequisites

- Git, Docker and Docker Compose v2 or later. Check with `docker compose version` (tested with v5.3.0).
- A dedicated local Docker host. The [Compose guide](https://github.com/stoa-platform/stoa/blob/7b36c4e3/deploy/docker-compose/README.md) recommends allocating at least 8 GB of RAM to Docker.
- Time and disk space to build five services locally from source — `control-plane-api`, `db-migrate`, `control-plane-ui`, `portal` and `stoa-gateway` (Rust).
- Free host ports for the selected services. Check `PORT_*` in `.env` and the defaults missing from `.env.example` for Redpanda (`19092`, `9644`), Data Prepper (`4320`, `4321`) and Tempo (`3200`, `4317`, `4318`).
- No existing containers with the fixed `stoa-*` names in the Compose file. A different project name cannot prevent these collisions. Leave existing installations running.

:::caution Check port bindings before startup
Of the 15 selected services that publish ports, only `keycloak` binds them to `127.0.0.1`. The other 14 publish on all interfaces by default. Use an isolated host or prefix each of those host port mappings with `127.0.0.1:` in `docker-compose.yml` before starting.
:::

## 1. Prepare the configuration

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/deploy/docker-compose
(umask 077 && cp .env.example .env)
```

The template contains 30 empty entries. Fill in the 22 required entries listed below, then **add `OPENSEARCH_PASSWORD`** to complete the 23 required variables. Use your own values and keep `.env` private. Never publish or commit it.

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

Keycloak imports the federation demo realms at startup, so their variables are required even with the `federation` profile off.

For Grafana sign-in through Keycloak, set `GRAFANA_OIDC_CLIENT_SECRET` before startup. Compose validation passes without it, but Grafana's local login form is disabled. The optional `monitoring-oidc` profile also uses `OAUTH2_PROXY_COOKIE_SECRET`.

Validate the configuration from `deploy/docker-compose/` without starting containers.

```bash
docker compose --env-file .env -f docker-compose.yml config --quiet
```

| Configuration | Observed result |
| --- | --- |
| Unedited copy of `.env.example` | Exit 1. Compose reported `POSTGRES_PASSWORD is required`. The first variable named can vary. |
| All 22 required template entries filled in | Exit 1. Compose reported a missing value for Data Prepper, `required variable OPENSEARCH_PASSWORD is missing a value`. |
| All 23 required variables set | Exit 0, no output. |

Continue only after a silent exit with status 0. This check covers configuration only. Image availability, free ports and service health still need to be checked locally.

## 2. Start the selected services

**Startup and health checks require a local build.** After checking port bindings and container names, run this command from the same directory.

```bash
docker compose up -d nginx redpanda-init opensearch-init data-prepper tempo
```

Compose follows `depends_on` to select **19 services**. Keep the explicit list. An unqualified `docker compose up -d` also selects the other nine services outside profiles, including Promtail and Alertmanager.

```bash
docker compose ps -a
```

Before continuing, look for `healthy` on the long-running services and exit code 0 on the four one-shot jobs (`db-migrate`, `redpanda-init`, `opensearch-security-init` and `opensearch-init`). Avoid `scripts/demo/check-health.sh --wait` here. It waits for Promtail and Alertmanager, which this selection omits.

## 3. Create the first administrator and sign in

**These steps require the local build from step 2.** Open the reverse proxy on the host port set by `PORT_PROXY`. The configured routes include the Console (`/`), Developer Portal (`/portal/`), API documentation (`/api/docs`), Keycloak (`/auth/`), OpenSearch Dashboards (`/logs/`) and gateway health (`/gateway/health`).

The imported `stoa` realm has no human users and self-registration is disabled.

1. Open the Keycloak administration console at `/auth/` and sign in with `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD`.
2. Switch to the `stoa` realm, create a user, assign the `cpi-admin` realm role and set a non-temporary password.
3. Sign in to the Console at `/` with the new user.

For scripted setup, see `deploy/docker-compose/scripts/first-admin.sh` and `docs/runbooks/first-admin-bootstrap.md`.

:::note Grafana
Use the direct URL configured by Compose, `http://localhost:3001/` by default (port `PORT_GRAFANA`). The proxy forwards `/grafana/` unchanged, while Grafana expects `/` (`GF_SERVER_SERVE_FROM_SUB_PATH=false`). For Keycloak sign-in, set `GRAFANA_OIDC_CLIENT_SECRET` in step 1. The local password form is disabled (`GF_AUTH_DISABLE_LOGIN_FORM=true`).
:::

### Optional: seed demo data

**This step requires a local build** of `stoa-seeder` and a `healthy` status for `control-plane-api`. In a separate terminal, open `deploy/docker-compose/` and use the unified seeder with the `seed` profile.

```bash
SEED_PROFILE=dev docker compose --profile seed up stoa-seeder
```

The legacy `seed-all.sh` uses fixed Keycloak credentials for part of its setup and can fail with the administrator password you chose.

## Register your own API {#register-your-own-api}

After signing in to the locally built Console, use **Backend APIs** to register your backend. Continue with [MCP for Developers](/docs/guides/mcp-developer-guide) for agent access and [Subscription Lifecycle](/docs/guides/subscriptions-lifecycle) for subscriptions.

## Troubleshooting

| Problem | Action |
| --- | --- |
| Configuration validation fails | Fill in the variable named by Compose in the correct `.env` file. Add `OPENSEARCH_PASSWORD` by hand for the full stack. |
| Port or container-name collision | Check the additional ports in Prerequisites and use a dedicated host. |
| Health check script keeps waiting | Run `docker compose ps -a`. The selected services omit Promtail and Alertmanager. |
| Console sign-in fails | Check the user's `cpi-admin` role and non-temporary password in the `stoa` realm. |
| Service unavailable after configuration validation | Check the local build and service status with `docker compose ps -a`. |

## See also

- [Installation guide](/docs/deployment/hybrid)
- [MCP for Developers](/docs/guides/mcp-developer-guide)
