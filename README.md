# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

> **À compléter par l'équipe** (voir l'énoncé du TP).

## Équipe

| Nom | Rôle |
|---|---|
| | |

## Production

URL : _à compléter_

## Lancer le projet en local

_À compléter : commandes Podman (volume, conteneur, scripts SQL), `.env.local`, `npm install`, `npm run dev`._

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).


| Fonctionnalité | Local | Production |
|---|---|---|
| F1 — Lister les excuses | OK | |
| F2 — Ajouter une excuse | OK | |
| F3 — Voter | OK | |
| F5 — Dégainer une excuse | OK | |
| F6 — Filtrer par catégorie | OK | |
| F7 — Point de santé | | |

## Réponses aux questions de la partie 1

1. Les données de la base de données sont sauvegarder dans le volume pas le conteneur. Quand on recréer un nouveau conteneur celui récupère l'ancien volume 

2. Le .env.local est dans le .gitignore.

## Capture : fusion bloquée par la CI

_À compléter._
