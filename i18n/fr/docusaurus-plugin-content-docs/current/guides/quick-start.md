---
sidebar_position: 1
slug: /guides/quickstart
title: "Démarrage rapide : lancer STOA localement"
description: "Préparez la stack STOA locale avec Docker Compose, renseignez chaque variable obligatoire par son nom, validez la configuration statiquement et démarrez les services sélectionnés."
---

# Démarrage rapide : lancer STOA localement

**iPaaS souverain, plateforme d'API et d'intégration**

Ce guide présente la **stack plateforme locale complète** de [`stoa/deploy/docker-compose`](https://github.com/stoa-platform/stoa/tree/main/deploy/docker-compose), comprenant la Console, le portail développeur, l'API du plan de contrôle, la passerelle, Keycloak et les services d'observabilité (Prometheus, Grafana, Loki, Tempo, OpenSearch). L'offre hébergée est **disponible sur demande** auprès de [notre équipe](mailto:sales@gostoa.dev).

:::tip Deux parcours Docker Compose locaux
**Stack plateforme locale complète (`deploy/docker-compose/`).** Suivez les étapes numérotées ci-dessous. Le raccourci sélectionne **19 services**, dépendances comprises. Compose définit **35 services** au total, dont **28 hors profils** et 7 répartis entre les profils optionnels `demo`, `monitoring-oidc`, `vault`, `federation` et `seed`.

**Vérificateur minimal d'accès R1 ([`quickstart/`](https://github.com/stoa-platform/stoa/tree/main/quickstart)).** Choisissez ce parcours pour vérifier l'accès à une seule route. Utilisez la commande `git clone` de l'étape 1, puis lancez `cd stoa/quickstart` et suivez uniquement cet encadré. Lancez `docker compose version` et vérifiez que vous disposez de Compose 2.1.1 ou d'une version ultérieure. Il vous faut aussi Bash, curl, OpenSSL et, au choix, `timeout`, `gtimeout` ou Perl. Sous macOS, `brew install coreutils` fournit `gtimeout`.

1. Créez vous-même un fichier privé `.env` dans `quickstart/`. Ce répertoire ne contient pas de `.env.example`. Renseignez `POSTGRES_PASSWORD`, `KC_BOOTSTRAP_ADMIN_PASSWORD`, `KEYCLOAK_CLIENT_SECRET`, `KEYCLOAK_ADMIN_CLIENT_SECRET` et `STOA_ADMIN_API_TOKEN`. Sans ces valeurs, Compose renvoie le code 1 avant de télécharger ou de construire les images. Par exemple, `up --no-build --wait` a renvoyé `POSTGRES_PASSWORD is required`.
2. Lancez `docker compose -p stoa-r1 config --quiet`. Une fois les cinq valeurs renseignées, la commande se termine sans rien afficher, avec le code 0. La configuration définit `postgres`, `keycloak`, `control-plane`, `gateway` et `backend`. Les ports `8000`, `8080` et `8081` sont liés à `127.0.0.1`.
3. **Build local requis.** Lancez `docker compose -p stoa-r1 up --wait` pour compiler la passerelle Rust et démarrer les services. Une fois les services prêts, lancez `COMPOSE_PROJECT_NAME=stoa-r1 ./verify.sh` pour que les commandes Compose du script ciblent le même projet. Ces deux commandes n'ont pas été exécutées lors de la validation. Le script doit déclarer `ping-api` via `POST /admin/contracts` avec `inboundAuth: jwt`, vérifier les réponses `401` sans jeton, `401` avec un jeton invalide et `200` avec un jeton Keycloak valide, puis afficher `VERIFY_OK`.
4. Pour supprimer ce projet de test, y compris ses volumes et ses conteneurs orphelins, lancez `docker compose -p stoa-r1 down -v --remove-orphans`. En l'absence de ressources à supprimer, Compose a émis un avertissement et renvoyé le code 0.
:::

:::info Périmètre de validation
À la révision `61779228`, Docker Compose `v5.3.0` a validé les deux configurations sans démarrer de conteneur. Les contrôles ont utilisé une copie existante du code. Le démarrage, la connexion, le chargement des données de démonstration et les appels API restent à vérifier à l'exécution.
:::

## Prérequis

- Git, Docker et le plugin Docker Compose (`docker compose version`).
- Une installation Docker locale dédiée avec des ports hôte libres et aucun conteneur portant les noms fixes `stoa-*`. Le nom de projet Compose ne suffit pas à éviter ces conflits. Préservez les installations existantes.
- Du temps et de l'espace disque pour construire localement `db-migrate`, `control-plane-api`, `control-plane-ui` (Console), `portal` et `stoa-gateway` à partir des sources. La passerelle nécessite une compilation Rust.

## 1. Préparer la configuration

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/deploy/docker-compose
cp .env.example .env
```

La copie laisse **22 variables obligatoires** vides. Si vous lancez maintenant `docker compose -p stoa-local-check config --quiet`, Compose renvoie le code 1 et indique une valeur manquante. Lors de la validation, le message était `required variable POSTGRES_PASSWORD is missing a value`.

Modifiez `.env` et renseignez ces 22 entrées. Ajoutez vous-même `OPENSEARCH_PASSWORD` pour compléter les **23 variables obligatoires** ci-dessous. Utilisez vos propres valeurs et ne versionnez pas `.env`.

| Variable | Utilisée par | Rôle |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | PostgreSQL, migrations, API, Keycloak | Authentification de la base de données. |
| `KEYCLOAK_ADMIN_PASSWORD` | Keycloak, API | Administrateur Keycloak, dont le nom est défini par `KEYCLOAK_ADMIN`. |
| `GATEWAY_API_KEY` | API, passerelle | Clé partagée entre le plan de contrôle et la passerelle. |
| `GRAFANA_PASSWORD` | Grafana | Administrateur Grafana, dont le nom est défini par `GRAFANA_USER`. |
| `KEYCLOAK_CLIENT_SECRET` | Keycloak, API | Client du plan de contrôle dans le realm applicatif. |
| `MCP_KEYCLOAK_CLIENT_SECRET` | Keycloak | Client de la passerelle MCP. |
| `IDENTITY_GOVERNANCE_CLIENT_SECRET` | Keycloak | Client de gouvernance des identités. |
| `E2E_DPOP_CLIENT_SECRET` | Keycloak, générateur de trafic | Client de test DPoP. |
| `OAUTH2_PROXY_CLIENT_SECRET` | Keycloak | Client OIDC d'observabilité, utilisé par le profil optionnel `monitoring-oidc`. |
| `OPENSEARCH_OIDC_CLIENT_SECRET` | Keycloak, OpenSearch Dashboards | Client d'identité d'OpenSearch Dashboards. |
| `OPENSEARCH_ADMIN_PASSWORD` | OpenSearch, initialisation de la sécurité, API, Grafana | Administration et initialisation de la sécurité OpenSearch. |
| `OPENSEARCH_DASHBOARDS_PASSWORD` | OpenSearch Dashboards, initialisation de la sécurité | Compte de service des Dashboards. |
| `OPENSEARCH_LOGWRITER_PASSWORD` | Initialisation de la sécurité | Compte d'ingestion des journaux. |
| `OPENSEARCH_PASSWORD` | Data Prepper | Ingestion des traces dans OpenSearch. Avec la valeur par défaut d'`OPENSEARCH_USER`, utilisez la même valeur qu'`OPENSEARCH_ADMIN_PASSWORD`. |
| `LDAP_ADMIN_PASSWORD` | Keycloak, OpenLDAP (profil `federation`) | Administrateur LDAP référencé par l'import des realms de fédération. |
| `FEDERATION_ALPHA_BROKER_SECRET` | Keycloak | Courtier d'identité entre les realms de démonstration de la fédération. |
| `FEDERATION_DEMO_CLIENT_SECRET` | Keycloak | Client de démonstration de la fédération. |
| `DEMO_DEMO_ORG_ALPHA_DEMO_ALPHA_PASSWORD` | Keycloak | Utilisateur de démonstration d'un realm de fédération. |
| `DEMO_DEMO_ORG_BETA_DEMO_BETA_PASSWORD` | Keycloak | Utilisateur de démonstration d'un realm de fédération. |
| `DEMO_IDP_SOURCE_ALPHA_ALICE_ALPHA_PASSWORD` | Keycloak | Utilisateur de démonstration d'un realm de fédération. |
| `DEMO_IDP_SOURCE_ALPHA_BOB_ALPHA_PASSWORD` | Keycloak | Utilisateur de démonstration d'un realm de fédération. |
| `DEMO_IDP_SOURCE_BETA_CAROL_BETA_PASSWORD` | Keycloak | Utilisateur de démonstration d'un realm de fédération. |
| `DEMO_IDP_SOURCE_BETA_DAVE_BETA_PASSWORD` | Keycloak | Utilisateur de démonstration d'un realm de fédération. |

Keycloak importe les realms de démonstration de la fédération au démarrage. Leurs variables sont donc obligatoires même si le profil `federation` est désactivé.

Pour vous connecter à Grafana via Keycloak, renseignez aussi `GRAFANA_OIDC_CLIENT_SECRET`. Le profil optionnel `monitoring-oidc` utilise `OAUTH2_PROXY_COOKIE_SECRET`. Vous pouvez définir `GATEWAY_ADMIN_TOKEN` pour administrer la passerelle.

Vérifiez que les ports hôte des services sélectionnés sont libres. En plus des entrées `PORT_*` de `.env`, vérifiez ces sept valeurs par défaut absentes de `.env.example`. Ajoutez-les à `.env` si vous devez les modifier.

```dotenv
PORT_REDPANDA=19092
PORT_REDPANDA_ADMIN=9644
PORT_DATA_PREPPER_GRPC=4320
PORT_DATA_PREPPER_HTTP=4321
PORT_TEMPO=3200
PORT_OTLP_GRPC=4317
PORT_OTLP_HTTP=4318
```

:::warning Ports hôte
Par défaut, seul Keycloak écoute sur `127.0.0.1`. Les 18 autres ports publiés écoutent sur toutes les interfaces réseau. Pour limiter l'accès à la machine locale, modifiez votre copie de `docker-compose.yml` avant le démarrage. Ajoutez le préfixe `127.0.0.1:` à chacun de ces ports hôte. Pour nginx, utilisez par exemple `"127.0.0.1:${PORT_PROXY:-80}:80"`.
:::

Validez la configuration sans démarrer les services.

```bash
docker compose -p stoa-local-check config --quiet
```

Une fois les 23 valeurs renseignées, Compose se termine sans rien afficher, avec le code 0. Ce contrôle ne vérifie ni la disponibilité des images et des ports ni l'état des applications.

## 2. Démarrer les services sélectionnés

**Build local requis.** Après avoir vérifié les ports et les noms de conteneurs, démarrez les services sélectionnés depuis `deploy/docker-compose/`.

```bash
docker compose -p stoa-local-check up -d nginx redpanda-init opensearch-init data-prepper tempo
```

Avec les dépendances déclarées dans `depends_on`, ces cinq cibles regroupent **19 services**. Conservez la liste explicite. Un simple `docker compose up -d` sélectionnerait aussi Promtail, Alertmanager, les passerelles de démonstration et d'autres services hors du périmètre de ce guide.

**Vérifiez le démarrage après le build local.** Lancez `docker compose -p stoa-local-check ps -a`. Les services permanents devraient indiquer `healthy` et les tâches `db-migrate`, `redpanda-init`, `opensearch-security-init` et `opensearch-init` devraient se terminer avec le code 0. Utilisez ici `ps -a`, car `scripts/demo/check-health.sh --wait` attend Promtail et Alertmanager, absents de cette sélection.

## 3. Créer le premier administrateur et se connecter

**Le build local doit être terminé et les services démarrés.** Ouvrez le proxy inverse sur le port hôte défini par `PORT_PROXY`. Utilisez `/` pour la Console, `/portal/` pour le portail développeur, `/api/docs` pour la documentation de l'API, `/auth/` pour Keycloak, `/logs/` pour OpenSearch Dashboards et `/gateway/health` pour l'état de la passerelle.

Accédez directement à Grafana sur `http://localhost:3001/` par défaut. Si vous avez modifié `PORT_GRAFANA`, utilisez le port choisi. Compose configure Grafana à la racine de ce port.

Connectez-vous à la console d'administration Keycloak sur `/auth/` avec `KEYCLOAK_ADMIN` et `KEYCLOAK_ADMIN_PASSWORD`. Passez dans le realm applicatif défini par `KEYCLOAK_REALM`, créez un utilisateur, attribuez-lui le rôle de realm `cpi-admin` et définissez un mot de passe non temporaire. Vous pouvez aussi utiliser `deploy/docker-compose/scripts/first-admin.sh` comme indiqué dans `docs/runbooks/first-admin-bootstrap.md`. Connectez-vous ensuite à la Console avec ce nouvel utilisateur.

### Optionnel : charger les données de démonstration

**Build local requis.** Une fois l'API du plan de contrôle opérationnelle, lancez la tâche ponctuelle `stoa-seeder` depuis le répertoire Compose. Cette étape n'a pas été exécutée lors de la validation.

```bash
SEED_PROFILE=dev docker compose -p stoa-local-check --profile seed up stoa-seeder
```

L'ancien script `seed-all.sh` utilise des identifiants Keycloak fixes pour l'une de ses étapes et appelle un script Python obsolète. Utilisez le profil `seed` ci-dessus avec vos paramètres locaux.

## Enregistrer votre propre API {#register-your-own-api}

Après le build local et la connexion, utilisez **Backend APIs** dans la Console pour enregistrer votre backend. Consultez [MCP pour développeurs](/docs/guides/mcp-developer-guide) pour l'accès des agents et le [cycle de vie des abonnements](/docs/guides/subscriptions-lifecycle) pour les abonnements.

## Dépannage

| Problème | Action |
| --- | --- |
| Échec de validation de la configuration | Renseignez la variable indiquée par Compose dans le fichier `.env` du parcours choisi. Pour la stack complète, ajoutez `OPENSEARCH_PASSWORD` à la main. |
| Conflit de port ou de nom de conteneur | Vérifiez les ports supplémentaires indiqués plus haut et utilisez une installation Docker dédiée. Préservez les installations existantes. |
| Le script de santé reste en attente | Cette sélection omet Promtail et Alertmanager. Utilisez `docker compose -p stoa-local-check ps -a`. |
| Échec de connexion après le démarrage | Vérifiez l'utilisateur, son rôle `cpi-admin` et son mot de passe non temporaire dans le realm applicatif. |
| Service indisponible après validation | Vérifiez le build local et l'état des services. La validation statique ne suffit pas à confirmer leur disponibilité. |

## Voir aussi

- [Déploiement hybride](/docs/deployment/hybrid)
- [MCP pour développeurs](/docs/guides/mcp-developer-guide)
