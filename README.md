# RoomBook

API de réservation de salles (Flask) derrière un proxy nginx, avec PostgreSQL et Redis.

## Lancer le projet en trois commandes

```
git clone <url-du-depot> roombook && cd roombook
cp .env.example .env
docker compose up -d --build
```

Adapter les valeurs de `.env` avant la troisième commande.
L'API répond ensuite sur http://localhost:8000/salles.

## Commandes utiles

| Commande | Rôle |
|---|---|
| `docker compose ps` | État et santé des services |
| `docker compose --profile outils up -d` | Ajoute Adminer sur http://localhost:8080 (serveur `db`) |
| `docker compose up -d --scale api=3` puis `docker compose restart proxy` | Trois copies de l'API |
| `docker compose down` | Arrêt, données conservées |
| `docker compose down -v` | Arrêt et suppression des données |

## Architecture

- `frontend` : proxy, api
- `backend` : api, db, cache (et adminer avec le profil `outils`)
- Seul le proxy publie un port (8000).
