# Popeye 🐳

**Une application de vote en 5 services, conteneurisée avec Docker et orchestrée avec Docker Compose : une seule commande pour tout lancer.**

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED) ![Python](https://img.shields.io/badge/poll-Flask%20%2B%20Gunicorn-3776AB) ![Java](https://img.shields.io/badge/worker-Java%2025-orange) ![Node.js](https://img.shields.io/badge/result-Node.js%2024-339933) ![PostgreSQL](https://img.shields.io/badge/db-PostgreSQL%2018-4169E1) ![Redis](https://img.shields.io/badge/queue-Redis%208-DC382D)

## Contexte

Projet **DevOps** (module T-DOP-501) réalisé seule à **Epitech Marseille**, dans le cadre du **MSc Pro**, début décembre 2026.

Objectif : conteneuriser une application composée de plusieurs services écrits dans des langages différents, et la rendre lançable par n'importe qui, depuis un clone neuf, avec Docker Compose.

## Architecture

```mermaid
flowchart LR
    U1([Navigateur]) -->|":8080"| poll
    subgraph poll-tier
        poll["poll<br/>Flask + Gunicorn"] -->|"RPUSH votes"| redis[("redis")]
    end
    redis -->|"BLPOP votes"| worker["worker<br/>Java 25<br/>(poll-tier + result-tier)"]
    subgraph result-tier
        worker -->|"INSERT / UPDATE"| db[("db<br/>PostgreSQL 18<br/>volume db-data")]
        result["result<br/>Node.js 24"] -->|"SELECT"| db
    end
    U2([Navigateur]) -->|":8081"| result
```

| Service | Rôle | Image |
| --- | --- | --- |
| **poll** | Page de vote (Flask + Gunicorn). Chaque vote est poussé dans la liste Redis `votes`. | Construite depuis `poll/Dockerfile` (`python:3.14-slim`) |
| **redis** | File d'attente des votes. | `redis:8` |
| **worker** | Lit les votes dans Redis (`BLPOP`) et les écrit dans PostgreSQL (un vote par votant, mis à jour s'il revote). | Construite depuis `worker/Dockerfile` (multi-étapes Maven → JRE 25) |
| **db** | Base PostgreSQL. La table `votes` est créée au premier démarrage par `schema.sql`. | `postgres:18` |
| **result** | Page des résultats, mise à jour en direct via Socket.IO. | Construite depuis `result/Dockerfile` (`node:24-slim`) |

### Points clés

- **Deux réseaux séparés** : `poll-tier` (poll, redis, worker) et `result-tier` (worker, db, result). La page de vote n'a pas accès à la base, la page de résultats n'a pas accès à Redis. Seul le worker fait le lien.
- **Données persistantes** : la base est stockée dans le volume nommé `db-data`, les votes survivent à un `docker compose down`.
- **Initialisation automatique** : `schema.sql` est monté dans `/docker-entrypoint-initdb.d/`, PostgreSQL crée la table au premier lancement.
- **Ordre de démarrage** : `depends_on` démarre redis et db avant les services qui les utilisent. Le worker et result réessaient la connexion toutes les secondes tant que la base ou Redis ne répond pas, et le worker redémarre en cas d'échec (`restart: on-failure`).
- **Endpoints de santé** : poll, worker et result exposent `GET /healthz` (le processus tourne) et `GET /readyz` (ses dépendances Redis / PostgreSQL répondent, sinon 503).
- **Aucun mot de passe dans le dépôt** : ils sont lus depuis un fichier `.env` ignoré par git, créé à partir de `.env.example`.

### Les Dockerfiles

- **poll** : `python:3.14-slim`, dépendances installées avant la copie du code (cache des couches), `pip --no-cache-dir`, lancement avec **Gunicorn**, utilisateur non-root.
- **worker** : **build multi-étapes**. L'étape `maven:3.9-eclipse-temurin-25` télécharge les dépendances (`mvn dependency:go-offline`) puis construit un jar unique. L'image finale `eclipse-temurin:25-jre` ne contient que le JRE et ce jar, sans Maven ni code source. Utilisateur non-root.
- **result** : `node:24-slim`, `npm ci --omit=dev` pour installer exactement les versions du `package-lock.json`, sans les dépendances de développement. Utilisateur `node` (non-root).

## Technologies

Docker, Docker Compose, Python 3.14 (Flask, Gunicorn, redis-py), Java 25 (Maven, Jedis, JDBC PostgreSQL), Node.js 24 (Express, Socket.IO, pg), Redis 8, PostgreSQL 18.

## Lancer le projet

Prérequis : **Docker** avec le plugin **Docker Compose**.

```bash
git clone https://github.com/liloutbbt/popeye-docker-compose.git
cd popeye-docker-compose
cp .env.example .env        # puis remplacer change-me par un mot de passe
docker compose build --no-cache
docker compose up
```

- Vote : http://localhost:8080
- Résultats : http://localhost:8081

Pour tout arrêter : `docker compose down` (ajouter `-v` pour supprimer aussi les votes enregistrés).

## Variables d'environnement

Le fichier `.env` (modèle : `.env.example`) définit `POSTGRES_DB`, `POSTGRES_USER` et `POSTGRES_PASSWORD`. Docker Compose les transmet aux services qui en ont besoin.

### poll

| Variable | Rôle |
| --- | --- |
| `REDIS_HOST` | Hôte Redis (`redis` dans Compose) |
| `REDIS_PASSWORD` | Mot de passe Redis (facultatif) |
| `OPTION_A` à `OPTION_D` | Libellés des choix (par défaut : Ansible, Chef, Puppet, SaltStack) |

### worker

| Variable | Rôle |
| --- | --- |
| `REDIS_HOST`, `REDIS_PASSWORD` | Connexion à Redis |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Connexion à PostgreSQL |

### result

| Variable | Rôle |
| --- | --- |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Connexion à PostgreSQL |

Le fonctionnement de chaque application est détaillé dans [`poll/README.md`](poll/README.md), [`worker/README.md`](worker/README.md) et [`result/README.md`](result/README.md).

## Ce que j'ai réalisé

- Les **3 Dockerfiles** (poll, result, worker multi-étapes), avec des images légères et des utilisateurs non-root.
- Le fichier **`compose.yaml`** : les 5 services, les deux réseaux séparés, le volume persistant, l'initialisation de la base par `schema.sql`, l'ordre de démarrage et la redirection des ports 8080 / 8081.
- La **gestion des secrets** : `.env` non versionné, `.env.example` comme modèle, variables transmises par Compose.
- La **vérification** du résultat depuis un clone neuf avec `docker compose build --no-cache`, puis un vote suivi de bout en bout jusqu'à la page de résultats.
- La **documentation** de lancement.

## Ce que j'ai appris

- Écrire des Dockerfiles pour trois écosystèmes différents (pip, Maven, npm) en profitant du cache des couches.
- Réduire la taille et la surface d'une image avec un build multi-étapes et un utilisateur non-root.
- Isoler les services avec des réseaux Docker et ne laisser communiquer que ceux qui en ont besoin.
- Garder les secrets hors de git tout en rendant le projet facile à lancer.
- Gérer l'ordre de démarrage de services qui dépendent les uns des autres.

---

## English summary

**Popeye** is a DevOps project from **Epitech Marseille (MSc Pro)**: a 5-service voting app containerized with **Docker** and orchestrated with **Docker Compose**. Votes go from a **Flask/Gunicorn** web page to a **Redis** queue, a **Java 25** worker stores them in **PostgreSQL 18**, and a **Node.js 24** page shows live results.

**My part:** three Dockerfiles (including a multi-stage Maven → JRE build, non-root users and `npm ci`), the `compose.yaml` with two isolated networks (`poll-tier` / `result-tier`), a persistent volume, automatic SQL initialization and start-up ordering, and secrets kept out of git with a `.env` file and a `.env.example` template. Each app exposes `/healthz` and `/readyz` endpoints.

Run it with `cp .env.example .env && docker compose up --build`, then vote on http://localhost:8080 and see the results on http://localhost:8081.
