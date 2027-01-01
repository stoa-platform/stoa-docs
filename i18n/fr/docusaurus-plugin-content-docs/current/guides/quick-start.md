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
- **Le vérificateur minimal d'accès R1 (`quickstart/`, 5 conteneurs)** teste une route protégée par JWT. Il utilise des images épinglées pour `postgres`, `keycloak`, `control-plane` et `backend`, et compile `gateway` localement. **`POST /v1/tenants/{id}/apis` sur `main` n'applique pas encore de validation JWT entrante sur la passerelle.** Voir le [README du vérificateur R1](https://github.com/stoa-platform/stoa/blob/main/quickstart/README.md).
- **La stack plateforme locale complète (`deploy/docker-compose/`, ce guide)** sélectionne **19 services**, dépendances comprises. Le fichier Compose définit **35 services** au total, dont **28 hors profils** et 7 répartis entre les profils optionnels `demo`, `monitoring-oidc`, `vault`, `federation` et `seed`.
:::

:::info Périmètre de validation
À la révision `00ede50b`, les deux parcours ont passé le contrôle `docker compose config --quiet` avec Docker Compose `v5.3.0` et toutes les variables obligatoires renseignées. Aucun service de la plateforme complète n'a été lancé. Seule une partie des services R1 a démarré. Les deux démarrages complets nécessitent un build local. Sauf mention d'un résultat observé, les contrôles en exécution ci-dessous décrivent les résultats attendus.
:::

<details>
<summary>Choisir le vérificateur minimal R1</summary>

Prévoyez Git, Docker, Compose 2.1.1 ou version ultérieure, Bash, curl, OpenSSL et l'un des outils `timeout`, `gtimeout` ou Perl.

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/quickstart
docker compose version
```

Avant le démarrage, vérifiez que les ports fixes sur `127.0.0.1` sont libres — `8000` pour le plan de contrôle, `8080` pour Keycloak et `8081` pour la passerelle. Ce fichier Compose ne permet pas de les modifier via `PORT_*`. En cas de conflit, choisissez un hôte où les trois ports sont libres.

Lors d'un essai partiel avec `--no-build`, `postgres`, `backend` et `control-plane` ont atteint l'état `healthy`. Le plan de contrôle a renvoyé le code HTTP `200` sur `GET /health`, mais Keycloak n'a pas pu démarrer car le port `8080` était occupé.

En l'absence des cinq valeurs obligatoires, `docker compose config --quiet` a renvoyé le code 1 avec le message `POSTGRES_PASSWORD is required`. Dans un nouveau clone, générez une seule fois un fichier `.env` privé. Gardez-le en local et préservez tout fichier existant.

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

Le fichier doit contenir cinq lignes. La validation a réussi sans afficher de message, avec le code de sortie 0.

**Build local requis — démarrage complet non effectué.** Compose compile `gateway` avec `rust:1.100-alpine` et utilise `gcr.io/distroless/static-debian13` à l'exécution. La commande suivante accorde aux cinq services un délai maximal de 300 secondes pour atteindre l'état `healthy`.

```bash
timeout 300 docker compose up --wait
```

Sur macOS, si `timeout` est absent, utilisez `gtimeout 300 docker compose up --wait` ou `perl -e 'alarm shift; exec @ARGV' 300 docker compose up --wait`.

**La vérification nécessite un build local de la passerelle et un service Keycloak opérationnel.** Après un démarrage réussi, lancez `./verify.sh` dans le même terminal et le même répertoire. Conservez le même projet tout au long du parcours car le script appelle lui-même Compose. Le script n'a pas été exécuté. Il doit déclarer une route via `POST /admin/contracts` avec `inboundAuth: jwt` car `POST /v1/tenants/{id}/apis` sur `main` n'applique pas encore de validation JWT entrante sur la passerelle. Il doit ensuite vérifier les réponses `401` sans jeton, `401` avec un jeton Bearer invalide et `200` avec un jeton Keycloak valide, puis afficher `VERIFY_OK`.

Arrêtez le vérificateur avec `docker compose down`. Pour un projet jetable uniquement, `docker compose down -v --remove-orphans` supprime aussi ses volumes et ses conteneurs orphelins. Après ce nettoyage, `docker compose ps -a` n'affichait plus aucun conteneur.

</details>

## Prérequis

- Git, OpenSSL, Docker et Docker Compose v2 ou version ultérieure.
- Une machine locale dédiée à Docker. Dans le fichier Compose complet, seul Keycloak limite explicitement l'écoute à l'interface de bouclage. Avant le démarrage, liez tous les ports publiés à `127.0.0.1` dans les sections `ports` de `docker-compose.yml`.
- Des ports hôte libres et aucun conteneur portant les noms fixes `stoa-*`. Le nom de projet Compose ne suffit pas à éviter ces conflits. Laissez les installations existantes en fonctionnement.
- Du temps et de l'espace disque pour construire localement les images de `db-migrate`, `control-plane-api`, `control-plane-ui` (Console), `portal` et `stoa-gateway` (Rust).

## 1. Préparer la configuration

```bash
git clone https://github.com/stoa-platform/stoa.git
cd stoa/deploy/docker-compose
cp .env.example .env
chmod 600 .env
```

:::warning[Protégez l'accès à l'administration de la passerelle avant le démarrage]
Si `GATEWAY_ADMIN_TOKEN` est absent ou vide, Compose utilise la valeur publique `local-dev-key`. Par défaut, Compose publie aussi le port de la passerelle sur les interfaces réseau externes. Toute personne ayant accès à ce port peut utiliser le jeton par défaut pour administrer la passerelle.

Générez un jeton aléatoire une seule fois pour le nouveau fichier `.env`. En cas d'échec, ne démarrez pas la stack.

```bash
unset GATEWAY_ADMIN_TOKEN
(
  token=$(openssl rand -hex 32) &&
    printf '\nGATEWAY_ADMIN_TOKEN=%s\n' "$token" >> .env
)
```
:::

Compose exige **23 variables non vides**. Parmi les variables du tableau, renseignez les 22 entrées laissées vides dans `.env.example` et ajoutez la ligne manquante `OPENSEARCH_PASSWORD` dans `.env`. Générez vos propres valeurs localement. Ne publiez et ne commitez jamais ce fichier.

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

Keycloak importe les realms de démonstration de la fédération au démarrage. Leurs variables sont donc obligatoires même sans le profil `federation`.

Pour la connexion à Grafana via Keycloak, renseignez aussi `GRAFANA_OIDC_CLIENT_SECRET`. Le profil optionnel `monitoring-oidc` utilise `OAUTH2_PROXY_COOKIE_SECRET`.

Vérifiez les ports hôte dans les sections `ports` de `docker-compose.yml`. Le modèle omet sept paramètres utilisés par le raccourci. Ajoutez à `.env` ceux que vous devez modifier avant la validation.

- Redpanda utilise `PORT_REDPANDA` et `PORT_REDPANDA_ADMIN`.
- Data Prepper utilise `PORT_DATA_PREPPER_GRPC` et `PORT_DATA_PREPPER_HTTP`.
- Tempo utilise `PORT_TEMPO`, `PORT_OTLP_GRPC` et `PORT_OTLP_HTTP`.

Le modèle omet aussi `PORT_LINK_PROXY`, `PORT_CONNECT_PROXY` et `PORT_MOCK_BACKEND` pour des services hors sélection. Compose ignore les entrées `PORT_GATEWAY_STAGING` et `PORT_VAULT` du modèle.

Validez la configuration sans démarrer les services.

```bash
docker compose -p stoa-local-check --env-file .env -f docker-compose.yml config --quiet
```

Avec le modèle non modifié, Compose a renvoyé le code 1 et affiché `required variable DEMO_IDP_SOURCE_BETA_DAVE_BETA_PASSWORD is missing a value`. Renseignez toute variable signalée et relancez le contrôle. Une fois les 23 valeurs renseignées, Compose a renvoyé le code 0 sans afficher de message. Ce contrôle vérifie uniquement l'interpolation. Il ne vérifie ni les images, ni la disponibilité des ports, ni l'état des services.

## 2. Démarrer les services sélectionnés

**Build local requis.** Le démarrage et le contrôle de l'état des services n'ont pas été exécutés. Une fois les ports hôte et les noms de conteneurs disponibles, démarrez les services sélectionnés.

```bash
docker compose -p stoa-local-check up -d nginx redpanda-init opensearch-init data-prepper tempo
```

Ces cinq cibles et leurs dépendances `depends_on` sélectionnent **19 services**.

- La stack applicative comprend `postgres`, `redpanda`, `redpanda-init`, `keycloak`, `db-migrate`, `control-plane-api`, `control-plane-ui`, `portal`, `stoa-gateway` et `nginx`.
- La recherche et l'observabilité regroupent `opensearch`, `opensearch-security-init`, `opensearch-init`, `opensearch-dashboards`, `prometheus`, `grafana`, `loki`, `tempo` et `data-prepper`.

Conservez la liste explicite. Un `docker compose up -d` sans liste sélectionnerait aussi les 9 autres services hors profils, dont Promtail, Alertmanager, les démonstrations link et connect et `traffic-seeder`. Promtail monte la socket Docker et lit les journaux de tous les conteneurs de la machine.

Après le build local, vérifiez l'état des services avec le même nom de projet.

```bash
docker compose -p stoa-local-check ps -a
```

Attendez que les services permanents indiquent `healthy` et que les tâches ponctuelles (`db-migrate`, `redpanda-init`, `opensearch-security-init`, `opensearch-init`) se terminent avec le code 0. Évitez `scripts/demo/check-health.sh --wait` car il attend également Promtail et Alertmanager.

## 3. Créer le premier administrateur et se connecter

**Build local requis.** Les accès et la connexion n'ont pas été testés. Une fois la stack prête, ouvrez le proxy inverse sur le port hôte défini par `PORT_PROXY`. Utilisez `/` pour la Console, `/portal/` pour le portail développeur, `/api/docs` pour la documentation de l'API, `/auth/` pour Keycloak, `/logs/` pour OpenSearch Dashboards et `/gateway/health` pour l'état de la passerelle.

Pour Grafana, essayez le port direct `PORT_GRAFANA` (par défaut `http://localhost:3001/`). Le proxy transmet `/grafana/` sans réécriture, mais Compose définit `GF_SERVER_SERVE_FROM_SUB_PATH` à `false` et fait pointer `GF_SERVER_ROOT_URL` vers la racine de l'URL directe. L'accès par le proxy peut échouer.

Le realm applicatif importé ne contient aucun utilisateur humain et l'inscription se fait uniquement sur invitation. Connectez-vous à la console d'administration Keycloak sur `/auth/` avec le compte défini par `KEYCLOAK_ADMIN` et `KEYCLOAK_ADMIN_PASSWORD`. Passez au realm applicatif défini par `KEYCLOAK_REALM`, créez un utilisateur, attribuez-lui le rôle de realm `cpi-admin` et définissez un mot de passe non temporaire. Pour utiliser le script `deploy/docker-compose/scripts/first-admin.sh`, suivez le [guide de création du premier administrateur](https://github.com/stoa-platform/stoa/blob/main/docs/runbooks/first-admin-bootstrap.md). Connectez-vous ensuite à la Console avec cet utilisateur.

### Optionnel : charger les données de démonstration

**Build local requis.** Le chargement n'a pas été exécuté. Une fois l'API opérationnelle, utilisez le profil `seed` depuis le même répertoire Compose pour construire l'image et lancer la tâche ponctuelle `stoa-seeder`.

```bash
docker compose -p stoa-local-check --profile seed up stoa-seeder
```

L'ancien script `seed-all.sh` appelle le script obsolète `seed-demo-data.py` et utilise des identifiants fixes pour configurer Keycloak. Il peut donc échouer avec un mot de passe administrateur personnalisé. Il nécessite Python et `httpx` sur l'hôte. Lors de l'audit, `httpx` était absent.

Si vous utilisez encore ce script, chargez votre propre fichier `.env` et exportez les variables `ANORAK_USER` et `ANORAK_PASSWORD` de l'administrateur applicatif dans le même shell sans les afficher. Utilisez `../../scripts/demo/seed-all.sh --skip-traffic --skip-mtls` pour désactiver à la fois la génération de trafic et l'initialisation mTLS. L'option `--skip-traffic` seule laisse l'initialisation mTLS active.

## Enregistrer votre propre API {#register-your-own-api}

Après le build local et une connexion réussie, utilisez **Backend APIs** dans la Console pour enregistrer votre backend. Consultez [MCP pour développeurs](/docs/guides/mcp-developer-guide) pour l'accès des agents et le [cycle de vie des abonnements](/docs/guides/subscriptions-lifecycle) pour les abonnements.

## Dépannage

| Problème | Action |
| --- | --- |
| Échec de validation de la configuration | Renseignez la variable nommée par Compose dans votre `.env` local. Rappelez-vous qu'`OPENSEARCH_PASSWORD` doit être ajoutée à la main. |
| Conflit de port ou de nom de conteneur | Utilisez un environnement dédié. Préservez les installations existantes. |
| Le script de santé ne se termine jamais | `check-health.sh --wait` attend Promtail et Alertmanager, que cette sélection ne démarre pas. Utilisez plutôt `docker compose -p stoa-local-check ps -a`. |
| Échec de connexion après le démarrage | Vérifiez l'utilisateur, son rôle `cpi-admin` et son mot de passe non temporaire dans le realm applicatif. |
| Service indisponible après validation | Vérifiez son état localement. La validation statique ne prouve pas son bon fonctionnement. |

## Voir aussi

- [Déploiement hybride](/docs/deployment/hybrid)
- [MCP pour développeurs](/docs/guides/mcp-developer-guide)
