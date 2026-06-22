TP2 Docker Compose (API + Frontend + PostgreSQL + Adminer)

Objectif du TP:

Ce projet met en place une stack complète composée de :

Un frontend statique servi par Nginx

Une API Node.js qui lit/écrit dans PostgreSQL

Une base PostgreSQL persistante

Une interface d’administration Adminer

Un fichier docker-compose.yml permettant de lancer l’ensemble

Le but est de démontrer :

- Le fonctionnement d’une architecture multi‑services

- La communication entre containers via un réseau interne

- La persistance des données PostgreSQL

- L’utilisation d’un fichier .env pour les secrets

- L’ajout d’un service tiers (Adminer)

Structure du projet:

tp2/
├── api/
│   ├── index.js
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   └── Dockerfile
├── .env
└── docker-compose.yml

1. Docker Compose — Stack multi‑services

Le fichier docker-compose.yml définit 4 services :

Service	Rôle	Port hôte
frontend	Interface web (Nginx)	8080
api	API Node.js	3001
database	PostgreSQL	non exposé
adminer	Interface d’administration SQL	8081


Pourquoi l’API écoute sur 3001 ?
Le port 3000 est déjà utilisé par le TP1.
Pour éviter tout conflit, l’API du TP2 est exposée sur 3001, mais continue d’écouter en 3000 dans le container.

2. Variables d’environnement (.env)

Le fichier .env contient les secrets :

DB_NAME=tp2db
DB_USER=tp2user
DB_PASSWORD=supersecret123
✔ Aucun mot de passe n’apparaît dans docker-compose.yml  
✔ Les valeurs sont injectées automatiquement dans les services

3. Persistance des données PostgreSQL:

Le service database utilise un volume nommé :

tp2-data:/var/lib/postgresql/data
Cela garantit que :

Les messages restent stockés même après docker compose down

La base n’est jamais perdue tant que le volume n’est pas supprimé

4. Communication entre services:

Tous les services sont sur le réseau interne :

tp2-net
L’API se connecte à PostgreSQL via :

DB_HOST=database
DB_PORT=5432
Le frontend communique avec l’API via :

http://localhost:3001

5. Tests à effectuer

5.1 Lancer la stack

docker compose up --build

5.2 Tester le frontend

http://localhost:8080

La page s’affiche

Le statut passe à API connectée

L’envoi de message fonctionne

5.3 Tester l’API

http://localhost:3001/health

Attendu :

{"status":"ok"}

5.4 Tester la persistance

Envoyer plusieurs messages

Faire :

docker compose down
docker compose up -d
Retourner sur http://localhost:8080

→ Les messages sont toujours là

5.5 Tester Adminer

 http://localhost:8081

Connexion :

Système : PostgreSQL

Serveur : database

Utilisateur : tp2user

Mot de passe : supersecret123

Base : tp2db

→ La table messages apparaît avec les données

5.6 Vérifier que PostgreSQL n’est pas exposé

telnet localhost 5432
→ Connexion impossible (normal)

5.7 Vérifier l’absence de secrets en clair

grep -i password docker-compose.yml
→ Aucun mot de passe affiché

6. Commandes utiles
Lancer la stack

docker compose up --build
Arrêter la stack

docker compose down
Lancer en arrière‑plan

docker compose up -d
Voir les logs de l’API

docker compose logs -f api

7. Notes importantes
L’API écoute en 3000 dans le container, mais est exposée en 3001 sur la machine hôte.

Le frontend appelle l’API via :

const API_URL = "http://localhost:3001";
Le service PostgreSQL n’est jamais exposé sur l’hôte (sécurité).

Les données sont persistées grâce au volume tp2-data.

Adminer permet de vérifier visuellement la base.