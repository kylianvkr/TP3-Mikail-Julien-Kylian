
TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

> **À compléter par l'équipe** (voir l'énoncé du TP).

## Équipe

| Nom | Rôle |
|---|---|
| GAUZERE | COOEQUIPIER |
| TOK | COOEQUIPIER |
| VOLKAERT | PROPRIETAIRE |

## Production

URL : https://tp-3-mikail-julien-kylian-jade.vercel.app

## Lancer le projet en local

podman volume create excuses-data

podman run -d \
  --name excuses-db \
  -e POSTGRES_USER=excuses \
  -e POSTGRES_PASSWORD=excuses \
  -e POSTGRES_DB=excuses \
  -v excuses-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  docker.io/library/postgres:16
  
podman exec -i excuses-db psql -U excuses -d excuses < db/schema.sql
podman exec -i excuses-db psql -U excuses -d excuses < db/seed.sql

npm install

npm run dev

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité | Local | Production |
|---|---|---|
| F1 — Lister les excuses | OK | OK |
| F2 — Ajouter une excuse | OK | OK |
| F3 — Voter | OK | OK |
| F5 — Dégainer une excuse | OK | OK |
| F6 — Filtrer par catégorie | OK | OK |
| F7 — Point de santé | OK | OK |

## Réponses aux questions de la partie 1

1. Les données de la base de données sont sauvegarder dans le volume pas le conteneur. Quand on recréer un nouveau conteneur celui récupère l'ancien volume 

2. Le .env.local est dans le .gitignore.

## Capture : fusion bloquée par la CI

https://github.com/kylianvkr/TP3-Mikail-Julien-Kylian/pull/3
