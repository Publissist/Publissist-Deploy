# Publissist-Deploy

Ce qu'il faut pour installer Publissist sur un serveur : un fichier Compose, ses réglages, et la marche à suivre. Aucun code source n'est nécessaire : le serveur tire des images déjà construites.

---

## Ce qui tourne

| Conteneur | Rôle | Exposé |
|-----------|------|--------|
| `backoffice` | L'interface, et le relais de `/api/` vers l'API | oui, par le reverse proxy du serveur |
| `api` | L'API | non |
| `worker` | Les tâches de fond | non |
| `postgres` | La base de l'instance, dans le volume `postgres_data` | non |

Une instance n'a qu'un domaine. Le navigateur ne parle qu'au back-office, qui relaie vers l'API : il n'y a ni second domaine ni réglage CORS.

---

## Ce qu'il faut sur le serveur

- Docker et son extension Compose.
- Un nom de domaine pour l'instance, en HTTPS, servi par un reverse proxy : celui du serveur (Traefik, Caddy, nginx) ou celui d'un panneau d'hébergement. Les réseaux sociaux téléchargent les images d'un post depuis cette adresse : elle doit être publique.
- Les identifiants du registre d'images, remis avec l'accès à Publissist.

---

## Installer

```bash
# 1. Se connecter au registre d'images
docker login hub.rahona.app:8443

# 2. Poser les réglages
cp .env.example .env
#    puis renseigner POSTGRES_PASSWORD dans .env (openssl rand -hex 32)

# 3. Démarrer
docker compose up -d

# 4. Vérifier
docker compose ps
curl http://127.0.0.1:8080/health        # le back-office répond, et dit sa version
curl http://127.0.0.1:8080/api/status    # l'API répond, et dit si elle joint sa base
```

Reste à faire pointer le domaine de l'instance sur le back-office. Deux cas, selon le reverse proxy du serveur :

**Installé sur le serveur lui-même (Caddy, nginx).** `.env.example` est réglé pour ce cas : `COMPOSE_FILE` y ajoute `compose.port.yml`, qui publie le back-office sur `127.0.0.1:8080`.

| Reverse proxy | Réglage |
|---------------|---------|
| Caddy | `publissist.exemple.fr { reverse_proxy 127.0.0.1:8080 }` |
| nginx | `location / { proxy_pass http://127.0.0.1:8080; proxy_set_header Host $host; proxy_set_header X-Forwarded-Proto $scheme; }` |

**En conteneur (Traefik, ou un panneau d'hébergement qui le pilote : Dokploy, Coolify, Portainer).** Aucun port ne se publie : retirer `COMPOSE_FILE`, `PUBLISSIST_BIND` et `PUBLISSIST_PORT` de `.env`, et donner au reverse proxy le domaine de l'instance, vers le service `backoffice`, port `80`. Un panneau d'hébergement prend `compose.yml` tel quel et rattache lui-même le service à son réseau.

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

Toutes les données de l'instance sont dans la base :

```bash
docker compose exec -T postgres pg_dump -U publissist -d publissist --format=custom > publissist-$(date +%F).dump
```

---

## Réglages

| Variable | Requise | Défaut | Rôle |
|----------|---------|--------|------|
| `POSTGRES_PASSWORD` | **oui** | — | Mot de passe de la base |
| `PUBLISSIST_VERSION` | non | `latest` | Version des images |
| `COMPOSE_FILE` | non | `compose.yml` | `compose.yml:compose.port.yml` pour publier le back-office sur un port du serveur |
| `PUBLISSIST_BIND` | non | `127.0.0.1` | Avec `compose.port.yml` : adresse du serveur où le back-office écoute |
| `PUBLISSIST_PORT` | non | `8080` | Avec `compose.port.yml` : port du serveur où le back-office écoute |
| `PUBLISSIST_REGISTRY` | non | `hub.rahona.app:8443/publissist` | Registre d'images |
