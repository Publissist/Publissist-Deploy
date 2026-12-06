<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Publissist/.github/main/profile/assets/logo-dark.svg" />
    <img src="https://raw.githubusercontent.com/Publissist/.github/main/profile/assets/logo.svg" alt="Publissist" width="320" />
  </picture>
</p>

<h1 align="center">Publissist-Deploy</h1>

<p align="center"><strong>Installer Publissist sur un serveur</strong></p>

Ce qu'il faut pour installer Publissist sur un serveur : un fichier Compose, ses réglages, et la marche à suivre. Aucun code source n'est nécessaire : le serveur tire des images déjà construites.

Publissist rédige, planifie et publie sur les réseaux sociaux d'une marque, mesure les résultats et aide à répondre aux commentaires. Une instance installée ici appartient à son client : ses données restent sur son serveur.

---

## Ce qui tourne

| Conteneur | Rôle | Exposé |
|-----------|------|--------|
| `backoffice` | L'interface, et le relais de `/api/` vers l'API | oui, par le reverse proxy du serveur |
| `api` | L'API ; les médias des publications dans le volume `media_data`, sauf stockage S3 | non |
| `worker` | Les tâches de fond | non |
| `postgres` | La base de l'instance, dans le volume `postgres_data` | non |

Une instance répond sur son adresse centrale (`app.exemple.fr` : connexion, compte, liste des organisations) et sur celle de chaque organisation (`<sous-domaine>.exemple.fr`). Toutes mènent au back-office, qui relaie vers l'API : la page ne parle qu'à sa propre origine, sans réglage CORS.

---

## Ce qu'il faut sur le serveur

- Docker et son extension Compose.
- Un domaine pour l'instance, en HTTPS, servi par un reverse proxy : celui du serveur (Traefik, Caddy, nginx) ou celui d'un panneau d'hébergement. Le DNS y fait pointer l'adresse centrale et un joker (`*.exemple.fr`), avec un certificat qui couvre le joker. Les réseaux sociaux téléchargent les images d'un post depuis ces adresses : elles doivent être publiques.
- Les identifiants du registre d'images, remis avec l'accès à Publissist.

---

## Installer

```bash
# 1. Se connecter au registre d'images
docker login hub.rahona.app:8443

# 2. Poser les réglages
cp .env.example .env
#    puis renseigner dans .env :
#    - POSTGRES_PASSWORD et INSTANCE_SECRET, chacun engendré par openssl rand -hex 32 ;
#    - PUBLIC_URL, l'adresse centrale (https://app.exemple.fr) ;
#    - ORGANIZATIONS_DOMAIN, le domaine des organisations (exemple.fr)

# 3. Démarrer
docker compose up -d

# 4. Vérifier
docker compose ps
curl http://127.0.0.1:8080/health        # le back-office répond, et dit sa version
curl http://127.0.0.1:8080/api/status    # l'API répond, et dit si elle joint sa base
```

Reste à faire pointer l'adresse centrale et le joker sur le back-office. Deux cas, selon le reverse proxy du serveur :

**Installé sur le serveur lui-même (Caddy, nginx).** `.env.example` est réglé pour ce cas : `COMPOSE_FILE` y ajoute `compose.port.yml`, qui publie le back-office sur `127.0.0.1:8080`.

| Reverse proxy | Réglage |
|---------------|---------|
| Caddy | `app.exemple.fr, *.exemple.fr { reverse_proxy 127.0.0.1:8080 }` (le certificat du joker demande le défi DNS de Caddy) |
| nginx | `location / { proxy_pass http://127.0.0.1:8080; proxy_http_version 1.1; proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection $connection_upgrade; proxy_set_header Host $host; proxy_set_header X-Forwarded-Proto $scheme; proxy_read_timeout 1h; }`, avec dans `http { }` : `map $http_upgrade $connection_upgrade { default upgrade; '' close; }` |

Les notifications arrivent en temps réel par un WebSocket (`/api/notifications/socket`) : le reverse proxy doit relayer la mise à niveau de la connexion. Caddy et Traefik le font d'eux-mêmes ; nginx demande les en-têtes ci-dessus.

**En conteneur (Traefik, ou un panneau d'hébergement qui le pilote : Dokploy, Coolify, Portainer).** Aucun port ne se publie : retirer `COMPOSE_FILE`, `PUBLISSIST_BIND` et `PUBLISSIST_PORT` de `.env`, et donner au reverse proxy l'adresse centrale, vers le service `backoffice`, port `80`. Le joker passe par les étiquettes Traefik du service `backoffice` (`HostRegexp`, priorité la plus basse), que `TRAEFIK_NETWORK` (`dokploy-network` par défaut) et `TRAEFIK_ENTRYPOINT` (`websecure`) ajustent. Un panneau d'hébergement prend `compose.yml` tel quel et rattache lui-même le service à son réseau.

---

## Premier lancement

À la première visite de l'instance, l'assistant de mise en route crée le compte du propriétaire, sa première organisation et son premier projet. Il ne s'ouvre qu'une fois : dès qu'un compte existe, on rejoint l'instance sur invitation d'un administrateur.

Les propriétaires et les administrateurs activent la double authentification (application TOTP) avant d'aller plus loin.

Ce compte administre aussi l'instance : ses **Paramètres** (en bas de la navigation) disent qui l'administre et règlent l'envoi des e-mails. Sans serveur SMTP, les notifications restent dans la cloche du back-office ; avec, chaque compte choisit ce qu'il reçoit aussi par e-mail. Le serveur s'y renseigne (hôte, port, chiffrement, identifiant), et un essai d'envoi dit aussitôt si le réglage est juste.

---

## Mettre à jour

```bash
docker compose up -d
```

Le compose tire toujours l'image de la version demandée avant de démarrer.

L'API et le worker appliquent eux-mêmes les changements de base à leur démarrage. Une mise à jour qui échouerait sur ce point s'arrête sans rien modifier, et le dit dans ses journaux (`docker compose logs api`).

Pour rester sur une version choisie, donner son numéro à `PUBLISSIST_VERSION` dans `.env`.

---

## Sauvegarder

Les données de l'instance sont dans la base, et les médias des publications dans le volume `media_data` (ou dans le stockage S3, s'il est réglé : on le sauvegarde alors chez son fournisseur). Une sauvegarde est un export de la base, et une archive des médias :

```bash
docker compose exec -T postgres pg_dump -U publissist -d publissist --format=custom --no-owner --no-acl \
  | gzip > publissist-$(date +%F).dump.gz
docker compose exec -T api tar -czf - -C /data/media . > publissist-media-$(date +%F).tar.gz
```

À lancer chaque nuit (tâche planifiée du serveur, ou sauvegarde de base de votre panneau d'hébergement : base `publissist`, utilisateur `publissist`, service `postgres`), et à copier hors du serveur. Une sauvegarde gardée sur le seul serveur protège d'une erreur, pas de la perte du serveur.

## Restaurer

Sur une instance arrêtée, base vide :

```bash
docker compose stop api worker backoffice
docker compose exec -T postgres dropdb -U publissist --if-exists publissist
docker compose exec -T postgres createdb -U publissist publissist
gunzip -c publissist-AAAA-MM-JJ.dump.gz | docker compose exec -T postgres pg_restore -U publissist -d publissist --no-owner --no-acl
docker compose run --rm -T --no-deps --entrypoint tar api -xzf - -C /data/media < publissist-media-AAAA-MM-JJ.tar.gz
docker compose up -d
```

`pg_restore` peut signaler que le rôle `publissist_tenant` n'existe pas : une sauvegarde n'emporte pas les rôles de PostgreSQL. L'API le recrée à son démarrage, avec les droits et les règles qui cloisonnent les organisations.

L'API et le worker appliquent au démarrage les migrations que la sauvegarde n'aurait pas encore. Une restauration se vérifie avant d'en avoir besoin : restaurer la dernière sauvegarde dans une base jetable, puis comparer ses tables et leurs lignes à celles de l'instance.

---

## Réglages

| Variable | Requise | Défaut | Rôle |
|----------|---------|--------|------|
| `POSTGRES_PASSWORD` | **oui** | — | Mot de passe de la base |
| `PUBLIC_URL` | **oui** | — | Adresse centrale, sans barre finale : connexion, compte, liste des organisations, base des liens d'invitation et des retours de Google et GitHub |
| `ORGANIZATIONS_DOMAIN` | **oui** | — | Domaine des adresses des organisations, `<sous-domaine>.<domaine>`, au schéma et au port de `PUBLIC_URL` |
| `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ZONE_ID` | non | — | Domaines des clients par Cloudflare for SaaS : jeton limité à la zone (« SSL and Certificates: Edit ») et sa zone ; les deux, ou aucun. Les clients font pointer un CNAME vers `clients.<ORGANIZATIONS_DOMAIN>` |
| `INSTANCE_SECRET` | **oui** | — | Clé de l'instance, 32 caractères au moins : elle chiffre les secrets gardés en base. À sauvegarder avec la base ; la perdre oblige chaque membre à réactiver sa double authentification |
| `PLATFORM_API_TOKEN` | non | — | Jeton de l'API machine (`/api/platform/*`, sur l'adresse centrale), 32 caractères au moins : l'administration de l'éditeur y lit les organisations et règle leur offre. Sans lui, cette API n'existe pas |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | non | — | Connexion par Google : client OAuth « Application Web », URI de redirection `<PUBLIC_URL>/api/auth/oauth/google/callback` |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | non | — | Connexion par GitHub : OAuth App, URL de rappel `<PUBLIC_URL>/api/auth/oauth/github/callback` |
| `MEDIA_MAX_IMAGE_MB`, `MEDIA_MAX_VIDEO_MB` | non | `25`, `250` | Taille maximale d'une image et d'une vidéo envoyées, en Mo |
| `MEDIA_S3_ENDPOINT`, `MEDIA_S3_BUCKET`, `MEDIA_S3_ACCESS_KEY_ID`, `MEDIA_S3_SECRET_ACCESS_KEY` | non | — | Un stockage S3-compatible pour les médias, les quatre ensemble ; sans eux, les médias restent dans le volume `media_data` |
| `MEDIA_S3_REGION` | non | `auto` | Région du stockage S3 |
| `MEDIA_S3_FORCE_PATH_STYLE` | non | `true` | Adresses « path-style » (`<adresse>/<seau>/<clé>`), qu'attendent MinIO et la plupart des services compatibles |
| `PUBLISSIST_VERSION` | non | `latest` | Version des images |
| `COMPOSE_FILE` | non | `compose.yml` | `compose.yml:compose.port.yml` pour publier le back-office sur un port du serveur |
| `PUBLISSIST_BIND` | non | `127.0.0.1` | Avec `compose.port.yml` : adresse du serveur où le back-office écoute |
| `PUBLISSIST_PORT` | non | `8080` | Avec `compose.port.yml` : port du serveur où le back-office écoute |
| `PUBLISSIST_REGISTRY` | non | `hub.rahona.app:8443/publissist` | Registre d'images |
| `TRAEFIK_NETWORK` | non | `dokploy-network` | Avec un Traefik en conteneur : réseau par lequel il joint le back-office |
| `TRAEFIK_ENTRYPOINT` | non | `websecure` | Avec un Traefik en conteneur : point d'entrée HTTPS du routeur des organisations |
