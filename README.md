# TP - Liste de courses conteneurisée

Page HTML fond rouge qui permet d'ajouter des articles à une liste. Les articles sont stockés dans PostgreSQL et persistés même si les conteneurs sont détruits.

### Architecture

| Service | Rôle | Port hôte |
|---------|------|-----------|
| `web` | Backend Flask (sert l'HTML + API REST) | 5000 |
| `db` | PostgreSQL 15 avec volume persistant | 5433 |

Les deux conteneurs communiquent via le réseau Docker `app-network` (résolution DNS par nom de service).

### Prérequis

- Docker installé + run

### Lancement

## Construire les images et démarrer les conteneurs
docker compose up --build

## Ou en arrière-plan
docker compose up --build -d

### Accès

- Site web : <url>http://localhost:8080</url>
- PostgreSQL : localhost:5433 (user: `app_user`, db: `shopping_db`)

### Fonctionnement

1. Ouvrez <url>http://localhost:8080</url>
2. Tapez un article dans le champ et validez -> mais pas de fonction delete.
3. L'article apparaît immédiatement dans la liste ci-dessous (mise à jour en temps réel via l'API)
4. Fermez le navigateur ou redémarrez les conteneurs : la liste est conservée grâce au volume `db_data`

### Commandes utiles

## Voir les logs
docker compose logs -f

## Arrêter et supprimer les conteneurs (garder les données)
docker compose down

## Arrêter et supprimer aussi le volume de données (perte de la liste)
docker compose down -v

## Reconstruire seulement le backend
docker compose build web


### Structure des fichiers
.
├── app.py ->  Backend Flask + API REST
├── requirements.txt -> Dépendances Python
├── Dockerfile.web -> Image du backend Flask
├── Dockerfile.db ->  Image PostgreSQL
├── docker-compose.yml -> Orchestration (réseau + volume)
├── .dockerignore
├── templates/
│   └── index.html -> On a du html, JS et css
└── README.md
