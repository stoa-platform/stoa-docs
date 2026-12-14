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
**Full local platform stack (`deploy/docker-compose/`).** Follow the numbered steps below. The shortcut selects **19 services** including dependencies. Compose defines **35 services** in all, **28 outside profiles** and 7 in the optional `demo`, `monitoring-oidc`, `vault`, `federation` and `seed` profiles.

**Minimal R1 Access Verifier ([`quickstart/`](https://github.com/stoa-platform/stoa/tree/main/quickstart)).** Choose this path to check access to a single route. Use the `git clone` command in step 1, then run `cd stoa/quickstart` and follow only this tip. Run `docker compose version` and check for Compose 2.1.1 or later. You also need Bash, curl, OpenSSL and one of `timeout`, `gtimeout` or Perl. On macOS, `brew install coreutils` provides `gtimeout`.

1. Create a private `.env` in `quickstart/` by hand. There is no `.env.example` here. Set `POSTGRES_PASSWORD`, `KC_BOOTSTRAP_ADMIN_PASSWORD`, `KEYCLOAK_CLIENT_SECRET`, `KEYCLOAK_ADMIN_CLIENT_SECRET` and `STOA_ADMIN_API_TOKEN`. Without these values, Compose exits with status 1 before pulling or building images. For example, `up --no-build --wait` reported `POSTGRES_PASSWORD is required`.
2. Run `docker compose -p stoa-r1 config --quiet`. With all five values set, it exits silently with status 0. The configuration defines `postgres`, `keycloak`, `control-plane`, `gateway` and `backend`. Ports `8000`, `8080` and `8081` are bound to `127.0.0.1`.
3. **Local build required.** Run `docker compose -p stoa-r1 up --wait` to build the Rust gateway and start the services. Once ready, run `COMPOSE_PROJECT_NAME=stoa-r1 ./verify.sh` so the script's Compose commands use the same project. Neither command was run during validation. The script should declare `ping-api` via `POST /admin/contracts` with `inboundAuth: jwt`, check for `401` without a token, `401` with an invalid token and `200` with a valid Keycloak token, then print `VERIFY_OK`.
4. To remove this test project, including its volumes and orphaned containers, run `docker compose -p stoa-r1 down -v --remove-orphans`. With no resources to remove, Compose issued a warning and exited with status 0.
:::

:::info Validation scope
At revision `61779228`, Docker Compose `v5.3.0` validated both configurations without starting containers. The checks used an existing checkout. Startup, sign-in, demo data and API calls still need runtime verification.
:::

## Prerequisites

- Git, Docker and the Docker Compose plugin (`docker compose version`).
- A dedicated local Docker setup with free host ports and no containers using the fixed `stoa-*` names. A Compose project name alone cannot prevent these conflicts. Leave existing installations untouched.
- Time and disk space to build `db-migrate`, `control-plane-api`, `control-plane-ui` (Console), `portal` and `stoa-gateway` locally from source. The gateway build compiles Rust.

## 1. Prepare the configuration

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/deploy/docker-compose
cp .env.example .env
```

The copy leaves **22 required variables** empty. If you run `docker compose -p stoa-local-check config --quiet` now, Compose exits with status 1 and names a missing value. One example from validation was `required variable POSTGRES_PASSWORD is missing a value`.

Edit `.env` and fill in the 22 entries. Add `OPENSEARCH_PASSWORD` yourself to complete the **23 required variables** below. Use your own values and keep `.env` out of version control.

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

Keycloak imports the federation demo realms at startup, so their variables are required even when the `federation` profile is disabled.

For Grafana sign-in through Keycloak, also set `GRAFANA_OIDC_CLIENT_SECRET`. The optional `monitoring-oidc` profile uses `OAUTH2_PROXY_COOKIE_SECRET`. You can set `GATEWAY_ADMIN_TOKEN` for gateway administration.

Check that the host ports used by the selected services are free. In addition to the `PORT_*` entries in `.env`, check these seven defaults missing from `.env.example`. Add them to `.env` if you need to change them.

```dotenv
PORT_REDPANDA=19092
PORT_REDPANDA_ADMIN=9644
PORT_DATA_PREPPER_GRPC=4320
PORT_DATA_PREPPER_HTTP=4321
PORT_TEMPO=3200
PORT_OTLP_GRPC=4317
PORT_OTLP_HTTP=4318
```

:::warning Host ports
Only Keycloak binds to `127.0.0.1` by default. The other 18 published ports listen on all network interfaces. For local-only access, prefix each of those host port mappings in your local `docker-compose.yml` with `127.0.0.1:` before starting. For example, use `"127.0.0.1:${PORT_PROXY:-80}:80"` for nginx.
:::

Validate the configuration without starting services.

```bash
docker compose -p stoa-local-check config --quiet
```

With all 23 values set, Compose exits silently with status 0. This check does not test image availability, port availability or application health.

## 2. Start the selected services

**Local build required.** Once you have checked the ports and container names, start the selected services from `deploy/docker-compose/`.

```bash
docker compose -p stoa-local-check up -d nginx redpanda-init opensearch-init data-prepper tempo
```

The five targets and their `depends_on` dependencies select **19 services**. Keep the explicit list. An unrestricted `docker compose up -d` would also select Promtail, Alertmanager, the demo gateways and other services outside this walkthrough.

**Check startup after the local build.** Run `docker compose -p stoa-local-check ps -a`. Expect `healthy` on long-running services and exit status 0 for `db-migrate`, `redpanda-init`, `opensearch-security-init` and `opensearch-init`. Use `ps -a` here because `scripts/demo/check-health.sh --wait` waits for Promtail and Alertmanager, which this selection omits.

## 3. Create the first administrator and sign in

**Requires the local build and running services.** Open the reverse proxy on the host port set by `PORT_PROXY`. Use `/` for the Console, `/portal/` for the Developer Portal, `/api/docs` for API documentation, `/auth/` for Keycloak, `/logs/` for OpenSearch Dashboards and `/gateway/health` for gateway health.

Open Grafana directly at `http://localhost:3001/` by default. Substitute your `PORT_GRAFANA` value if you changed it. Compose configures Grafana to serve from the root of that port.

In the Keycloak administration console at `/auth/`, sign in with `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD`. Switch to the application realm named by `KEYCLOAK_REALM`, create a user, assign the `cpi-admin` realm role and set a non-temporary password. You can also use `deploy/docker-compose/scripts/first-admin.sh` as described in `docs/runbooks/first-admin-bootstrap.md`. Then sign in to the Console with the new user.

### Optional: seed demo data

**Local build required.** With the control plane API healthy, run the one-shot `stoa-seeder` service from the Compose directory. This step was not run during validation.

```bash
SEED_PROFILE=dev docker compose -p stoa-local-check --profile seed up stoa-seeder
```

The older `seed-all.sh` script uses fixed Keycloak credentials in one step and calls a deprecated Python script. Use the `seed` profile above with your local settings.

## Register your own API {#register-your-own-api}

After the local build and sign-in, use **Backend APIs** in the Console to register your backend. Continue with [MCP for Developers](/docs/guides/mcp-developer-guide) for agent access and [Subscription Lifecycle](/docs/guides/subscriptions-lifecycle) for subscriptions.

## Troubleshooting

| Problem | Action |
| --- | --- |
| Configuration validation fails | Set the variable named by Compose in the correct directory's `.env`. For the full stack, add `OPENSEARCH_PASSWORD` by hand. |
| Port or container-name collision | Check the additional port defaults above and use a dedicated Docker setup. Leave existing installations untouched. |
| Health check script keeps waiting | This selection omits Promtail and Alertmanager. Use `docker compose -p stoa-local-check ps -a`. |
| Sign-in fails after startup | Verify the user, its `cpi-admin` role and its non-temporary password in the application realm. |
| Service unavailable after configuration validation | Check the local build and service status. Static validation alone cannot confirm readiness. |

## See also

- [Installation guide](/docs/deployment/hybrid)
- [MCP for Developers](/docs/guides/mcp-developer-guide)
