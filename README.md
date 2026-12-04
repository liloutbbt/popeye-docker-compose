# Popeye

Application de sondage conteneurisée avec Docker et Docker Compose :
poll (Python), redis, worker (Java), db (PostgreSQL), result (Node.js).

## Mots de passe

Aucun mot de passe n'est stocké dans le dépôt.
Ils sont lus depuis un fichier `.env`, ignoré par git (voir `.gitignore`).

Avant de lancer l'application, créer ce fichier à partir du modèle :

    cp .env.example .env

puis remplacer `change-me` par le mot de passe de votre choix dans `.env`.
Docker Compose lit automatiquement ce fichier au lancement.

## Lancer l'application

    docker compose build --no-cache
    docker compose up

- Vote : http://localhost:8080
- Résultats : http://localhost:8081
