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
- **Vérificateur minimal d'accès R1** — Utilisez [`quickstart/`](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md) pour vérifier les accès avec cinq services (`postgres`, `keycloak`, `control-plane`, `gateway` et `backend`). Dépliez les instructions ci-dessous pour suivre ce parcours.
- **Stack plateforme locale complète** — Suivez les étapes 1 à 3 dans `deploy/docker-compose/`. La commande de l'étape 2 sélectionne **19 services**, dépendances comprises. Compose définit **35 services** au total, dont 28 hors profils et 7 répartis entre les profils optionnels `demo`, `monitoring-oidc`, `vault`, `federation` et `seed`.

Suivez un seul parcours à la fois. Chacun utilise son propre fichier `.env`, mais certains ports hôtes sont communs.
:::

:::info Périmètre de validation
À la révision `7b36c4e3` de STOA, la commande `docker compose config --quiet` a réussi pour les deux parcours avec les variables obligatoires renseignées. **Les deux parcours nécessitent une compilation locale.** Le démarrage complet et les vérifications qui suivent n'ont pas été testés. Lors de l'essai partiel de R1 avec `--no-build`, Docker n'a pas pu récupérer toutes les images nécessaires.
:::

<details>
<summary>Lancer la vérification minimale des accès R1</summary>

Prévoyez Git, Docker, Docker Compose 2.1.1 ou version ultérieure, Bash, curl, OpenSSL et l'un des outils `timeout`, `gtimeout` ou Perl. Les ports `8000`, `8080` et `8081` doivent être libres sur `127.0.0.1`.

Depuis la racine d'un nouveau [clone de STOA](https://github.com/stoa-platform/stoa), créez un fichier `.env` privé (mode `0600`). Conservez le nom de projet Compose par défaut `stoa-quickstart`. Si vous choisissez un autre nom, exportez `COMPOSE_PROJECT_NAME` avant le démarrage et conservez sa valeur jusqu'à la fin du nettoyage. Le script appelle Compose sans `-p`.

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

Sans ce fichier, Compose renvoie le code 1 et signale une variable manquante. Lors de l'audit, le message était `KEYCLOAK_CLIENT_SECRET is required`. Avec les cinq valeurs, la commande s'est terminée sans sortie avec le code 0.

**Le démarrage et la vérification nécessitent une compilation locale.** Docker compile `gateway` avec `rust:1.100-alpine` (musl) et `cargo build --release --locked`, puis place le binaire dans l'image `gcr.io/distroless/static-debian13`. La commande limite l'attente à 300 secondes. Sous macOS, remplacez `timeout` par `gtimeout` ou exécutez `perl -e 'alarm shift; exec @ARGV' 300 docker compose up --wait`.

```bash
timeout 300 docker compose up --wait
```

Une fois les cinq services à l'état `healthy`, lancez `./verify.sh`. Le script déclare `ping-api` via `POST /admin/contracts`. Les réponses attendues sont `401` sans jeton, `401` avec un jeton invalide et `200` avec un jeton Keycloak valide, suivies de `VERIFY_OK`.

Pour réinitialiser R1, exécutez les commandes suivantes depuis `quickstart/`. **Cette opération supprime les volumes du projet, y compris les données PostgreSQL.** La dernière commande ne doit lister aucun conteneur.

```bash
docker compose down -v --remove-orphans
docker compose ps -a
```

</details>

## Prérequis

- Git, Docker et Docker Compose v2 ou version ultérieure. Vérifiez la version avec `docker compose version` (testé avec la v5.3.0).
- Une machine locale dédiée à Docker. Le [guide Compose](https://github.com/stoa-platform/stoa/blob/7b36c4e3/deploy/docker-compose/README.md) recommande d'allouer au moins 8 Go de RAM à Docker.
- Du temps et de l'espace disque pour construire localement les images de cinq services à partir des sources — `control-plane-api`, `db-migrate`, `control-plane-ui`, `portal` et `stoa-gateway` (Rust).
- Des ports hôtes libres pour les services sélectionnés. Vérifiez les variables `PORT_*` de `.env` et les ports par défaut absents de `.env.example` pour Redpanda (`19092`, `9644`), Data Prepper (`4320`, `4321`) et Tempo (`3200`, `4317`, `4318`).
- Aucun conteneur existant portant les noms fixes `stoa-*` du fichier Compose. Changer de nom de projet ne suffit pas à éviter ces conflits. Laissez les installations existantes en service.

:::caution Vérifiez les interfaces réseau avant le démarrage
Parmi les 15 services sélectionnés qui publient des ports, seul `keycloak` les limite à `127.0.0.1`. Les 14 autres les publient sur toutes les interfaces par défaut. Utilisez une machine isolée ou ajoutez le préfixe `127.0.0.1:` à chacune de ces correspondances de ports hôtes dans `docker-compose.yml` avant le démarrage.
:::

## 1. Préparer la configuration

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/deploy/docker-compose
(umask 077 && cp .env.example .env)
```

Le modèle contient 30 entrées vides. Renseignez les 22 entrées obligatoires déjà présentes dans le modèle, puis **ajoutez `OPENSEARCH_PASSWORD`** pour obtenir les 23 variables obligatoires. Utilisez vos propres valeurs et gardez `.env` privé. Ne le publiez jamais et ne l'ajoutez pas à Git.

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

Pour vous connecter à Grafana via Keycloak, renseignez `GRAFANA_OIDC_CLIENT_SECRET` avant le démarrage. La validation Compose réussit sans cette variable, mais le formulaire de connexion locale de Grafana est désactivé. Le profil optionnel `monitoring-oidc` utilise aussi `OAUTH2_PROXY_COOKIE_SECRET`.

Validez la configuration depuis `deploy/docker-compose/` sans démarrer les conteneurs.

```bash
docker compose --env-file .env -f docker-compose.yml config --quiet
```

| Configuration | Résultat observé |
| --- | --- |
| Copie intacte de `.env.example` | Code 1. Compose a signalé `POSTGRES_PASSWORD is required`. La première variable signalée peut varier. |
| Les 22 entrées obligatoires du modèle sont renseignées | Code 1. Pour Data Prepper, Compose a signalé `required variable OPENSEARCH_PASSWORD is missing a value`. |
| Les 23 variables obligatoires sont renseignées | Code 0, sans sortie. |

Poursuivez uniquement si la commande se termine sans sortie avec le code 0. Ce contrôle porte uniquement sur la configuration. Il reste à vérifier localement la disponibilité des images et des ports ainsi que l'état des services.

## 2. Démarrer les services sélectionnés

**Le démarrage et le contrôle de l'état des services nécessitent une compilation locale.** Après avoir vérifié les interfaces réseau, les ports et les noms de conteneurs, exécutez cette commande depuis le même répertoire.

```bash
docker compose up -d nginx redpanda-init opensearch-init data-prepper tempo
```

Compose suit les dépendances `depends_on` pour sélectionner **19 services**. Conservez la liste explicite. Une commande `docker compose up -d` sans liste sélectionne aussi les neuf autres services hors profils, dont Promtail et Alertmanager.

```bash
docker compose ps -a
```

Avant de poursuivre, vérifiez que les services permanents indiquent `healthy` et que les quatre tâches ponctuelles (`db-migrate`, `redpanda-init`, `opensearch-security-init` et `opensearch-init`) se sont terminées avec le code 0. Évitez `scripts/demo/check-health.sh --wait` ici. Ce script attend Promtail et Alertmanager, absents de cette sélection.

## 3. Créer le premier administrateur et se connecter

**Ces opérations nécessitent la compilation locale de l'étape 2.** Ouvrez le proxy inverse sur le port hôte défini par `PORT_PROXY`. Les routes configurées comprennent la Console (`/`), le portail développeur (`/portal/`), la documentation de l'API (`/api/docs`), Keycloak (`/auth/`), OpenSearch Dashboards (`/logs/`) et le contrôle de santé de la passerelle (`/gateway/health`).

Le realm `stoa` importé ne contient aucun utilisateur humain et l'inscription libre est désactivée.

1. Ouvrez la console d'administration Keycloak sur `/auth/` et connectez-vous avec `KEYCLOAK_ADMIN` et `KEYCLOAK_ADMIN_PASSWORD`.
2. Sélectionnez le realm `stoa`, créez un utilisateur, attribuez-lui le rôle de realm `cpi-admin` et définissez un mot de passe non temporaire.
3. Connectez-vous à la Console sur `/` avec ce nouvel utilisateur.

Pour automatiser la création du compte, consultez `deploy/docker-compose/scripts/first-admin.sh` et `docs/runbooks/first-admin-bootstrap.md`.

:::note Grafana
Utilisez l'URL directe configurée par Compose, `http://localhost:3001/` par défaut (port `PORT_GRAFANA`). Le proxy transmet `/grafana/` sans réécriture, alors que Grafana attend `/` (`GF_SERVER_SERVE_FROM_SUB_PATH=false`). Pour vous connecter via Keycloak, renseignez `GRAFANA_OIDC_CLIENT_SECRET` à l'étape 1. Le formulaire de connexion locale par mot de passe est désactivé (`GF_AUTH_DISABLE_LOGIN_FORM=true`).
:::

### Optionnel : charger les données de démonstration

**Cette étape nécessite une compilation locale** de `stoa-seeder` et un service `control-plane-api` à l'état `healthy`. Dans un autre terminal, placez-vous dans `deploy/docker-compose/` et utilisez le chargeur de données unifié avec le profil `seed`.

```bash
SEED_PROFILE=dev docker compose --profile seed up stoa-seeder
```

L'ancien script `seed-all.sh` utilise des identifiants Keycloak fixes pour une partie de la configuration et peut échouer avec le mot de passe administrateur que vous avez choisi.

## Enregistrer votre propre API {#register-your-own-api}

Une fois connecté à la Console compilée localement, utilisez **Backend APIs** pour enregistrer votre backend. Consultez [MCP pour développeurs](/docs/guides/mcp-developer-guide) pour l'accès des agents et le [cycle de vie des abonnements](/docs/guides/subscriptions-lifecycle) pour les abonnements.

## Dépannage

| Problème | Action |
| --- | --- |
| Échec de validation de la configuration | Renseignez la variable signalée par Compose dans le fichier `.env` du parcours choisi. Pour la stack complète, ajoutez `OPENSEARCH_PASSWORD` à la main. |
| Conflit de port ou de nom de conteneur | Vérifiez les ports supplémentaires indiqués dans les prérequis et utilisez une machine dédiée. |
| Le script de santé reste en attente | Lancez `docker compose ps -a`. La sélection ne comprend ni Promtail ni Alertmanager. |
| Échec de connexion à la Console | Vérifiez le rôle `cpi-admin` et le mot de passe non temporaire de l'utilisateur dans le realm `stoa`. |
| Service indisponible après validation | Vérifiez la compilation locale et consultez l'état des services avec `docker compose ps -a`. |

## Voir aussi

- [Déploiement hybride](/docs/deployment/hybrid)
- [MCP pour développeurs](/docs/guides/mcp-developer-guide)
