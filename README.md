# 🔌 PC Power Controller (IoT)

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Un système IoT complet permettant de contrôler à distance l'alimentation d'un PC fixe. Ce projet relie une interface de commande web/API à l'électronique physique de la carte mère du PC grâce à une architecture distribuée et conteneurisée.

## Description

Ce projet permet d'allumer, d'éteindre ou de forcer l'arrêt d'un ordinateur à distance en simulant une pression sur le bouton d'alimentation physique du boîtier. Il a été conçu avec une approche microservices pour garantir la fiabilité et la rapidité des commandes.

**Fonctionnalités principales :**
- **Contrôle physique sécurisé :** Utilisation d'un optocoupleur connecté à un ESP8266 pour isoler électriquement le circuit du microcontrôleur de celui de la carte mère.
- **Communication Temps Réel :** Utilisation d'un broker MQTT (Eclipse Mosquitto) pour transmettre les commandes de l'API vers le microcontrôleur presque instantanément.
- **API REST Robuste :** Développée avec Fastify pour des performances optimales, incluant la validation des schémas de requêtes.
- **Interface Web Typée :** Application React + TypeScript construite avec Vite, proposant un pupitre de commande adapté au contrôle physique du PC.
- **Déploiement Facilité :** Conteneurisation de la stack (Frontend + API) via Docker Compose. Le broker MQTT est une infrastructure partagée du Raspberry, hébergée dans son propre dépôt.

## Architecture du Système

Le projet est divisé en quatre composants majeurs :
1. **Frontend Web (React / TypeScript / Vite) :** Fournit une interface de commande responsive, servie par Nginx en production et reliée à l'API via un proxy `/api`.

2. **Backend API (Node.js / Fastify) :** Reçoit les requêtes HTTP (ex: `SHORT_PRESS` ou `LONG_PRESS`) et les publie sur le topic MQTT `bureau/pc/power/set`.
3. **Broker MQTT (Eclipse Mosquitto) :** Agit comme un intermédiaire léger pour distribuer les messages entre l'API et le hardware. C'est une infrastructure **partagée** entre tous les projets IoT du Raspberry (un seul broker par machine) : il vit dans le dépôt `~/mosquitto`, et ce projet s'y connecte en simple client via `host.docker.internal:1883` (surchargeable par `.env` : `MQTT_HOST`, `MQTT_PORT`).
4. **Firmware ESP8266 (C++ / Arduino) :** Connecté au réseau WiFi local, il s'abonne au topic MQTT. À la réception d'un message, il déclenche une impulsion (High/Low) d'une durée spécifique (300ms pour un appui court, 6000ms pour un appui long) sur la broche `D1` reliée à l'optocoupleur.

## Choix du système au démarrage

Le PC héberge plusieurs systèmes (Windows, Ubuntu, un Ubuntu dédié à un agent IA). Un petit programme côté PC, le « sélecteur de démarrage » (développé à part), s'exécute à chaque mise sous tension, lit le système souhaité sur le broker MQTT et redémarre dessus. L'application permet de formuler ce souhait à distance et de voir ce que le sélecteur en a fait. L'état vit uniquement dans des messages MQTT retenus : ni base de données ni fichier.

**Topics** (préfixe `bureau/pc/boot` par défaut, messages retenus, QoS 1) :

| Topic | Écrit par | Payload |
| --- | --- | --- |
| `<préfixe>/target` | l'API | Texte brut, un identifiant de système : `windows`, `ubuntu` ou `agent`. Signifie « démarrer sur ce système désormais » et reste en place jusqu'au prochain changement. |
| `<préfixe>/status` | le sélecteur | JSON : `{"event":"selected","target":"<id>","source":"mqtt"}` quand il a suivi le souhait, ou `{"event":"selected","target":"<id>","source":"fallback","reason":"<texte court>"}` quand il n'a pas pu le lire et a pris son choix par défaut. Un payload non JSON est relayé en texte brut. |

**Variables d'environnement de l'API** (surchargeables par `.env`) :

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `BOOT_TOPIC_PREFIX` | `bureau/pc/boot` | Préfixe des deux topics. |
| `BOOT_SYSTEMS` | `windows:Windows,ubuntu:Ubuntu,agent:Agent` | Systèmes proposés, liste de paires `id:Libellé` séparées par des virgules (`id` en `[a-z0-9-]+`). Une liste invalide empêche l'API de démarrer. |

**Endpoints** :

- `GET /api/boot` → `{ "target": "<id>" | null, "systems": [{ "id", "label" }], "status": { ... } | null, "mqtt": "connected" | "disconnected" }`. `target` vaut `null` tant que le broker ne détient aucun souhait. `status` est le dernier compte rendu du sélecteur, complété par l'API de `timestamp` (heure de réception) et de `retained` (`true` si le compte rendu était déjà sur le broker quand l'API s'y est abonnée : son heure réelle est alors inconnue, antérieure à `timestamp`).
- `PUT /api/boot` avec `{ "target": "<id>" }` → publie le souhait retenu. `200 { status, target, topic, timestamp }`, `400` si l'identifiant est inconnu, `503 { error, code: "MQTT_DISCONNECTED" }` si le broker est injoignable, `502` si la publication échoue.
- `GET /api/events` (SSE) relaie en plus `{ "event": "boot_target", "target", "timestamp" }` à chaque changement du souhait, d'où qu'il vienne, et `{ "event": "boot_status", "selector_event", "target", "source", "reason"?, "timestamp", "retained" }` à chaque compte rendu (`selector_event` reprend le champ `event` du sélecteur). Les dernières valeurs connues sont rejouées à chaque nouveau client.

## Installation & Lancement

### 1. Configuration du Hardware (ESP8266)
Le code source se trouve dans le dossier `esp8266/`. Le projet est configuré avec **PlatformIO**.
- Copiez `config.ini.exemple` vers `config.ini` et ajoutez vos identifiants WiFi ainsi que la ou les adresses IP du broker MQTT dans `MQTT_SERVERS`, séparées par des virgules (4 au plus), par exemple `'"192.168.1.100,192.168.1.101"'` pour un Raspberry joignable en Ethernet ou en WiFi. Le firmware les essaie dans l'ordre, revient d'abord à la dernière qui a fonctionné, et n'attend 5 s qu'après un tour complet en échec. L'ancienne clé `MQTT_SERVER` (une seule adresse) reste acceptée.
- Compilez et téléversez le code C++ sur votre Wemos D1 Mini / ESP8266.

### 2. Prérequis : le broker MQTT partagé
Le broker Mosquitto n'est plus embarqué dans ce projet : c'est une infrastructure commune au Raspberry, gérée dans le dépôt `~/mosquitto`. Démarrez-le d'abord s'il ne tourne pas déjà :

```bash
cd ~/mosquitto
docker compose up -d
```

### 3. Lancement de la stack Docker
Assurez-vous d'avoir [Docker](https://www.docker.com/) et Docker Compose installés sur votre machine ou votre serveur cible (ex: Raspberry Pi).

```bash
# Clonez le dépôt
git clone https://github.com/AnMaLeNo/pc-power-controller.git
cd pc-power-controller

# Lancez les conteneurs en tâche de fond
docker compose up -d --build
```

L'interface web est disponible sur `http://localhost:18080`. En mode développement avec l'override Docker Compose, Vite est aussi exposé sur `http://localhost:5174`.
