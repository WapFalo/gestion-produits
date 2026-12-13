# GESTION PRODUITS

## Prérequis
Cette application est compatible `PHP8` et a été testée avec une base de données `MySQL 8.4`.

## Installation
- Copier les fichiers du dossier `www` dans un dossier accessible par le serveur Web.
- Assurez vous que le dossier `uploads` est accessible en lecture et écriture par le serveur Web : `chmod 777 uploads`
- Importez la base de données test à partir du dump SQL `database/gestion_produits.sql`.
- Connectez vous à l'application avec l'url adaptée avec les informations suivantes :
    - Login : `admin`
    - Mot de passe : `password`

## Fonctionnalités
L'application permet de :
- Lister les produits
- Afficher la fiche produit en lecture seule
- Ajouter des produits
- Modifier les produits
- Supprimer les produits
- Pour chaque produit, il est possible d'ajouter autant de photos que nécessaire

## Docker

### Images Docker publiées
| Image | URL Docker Hub |
|---|---|
| Application PHP (Apache) | https://hub.docker.com/r/wapfalo/gestion-produits-php |
| Base de données MySQL | https://hub.docker.com/r/wapfalo/gestion-produits-db |

Récupération directe :
```bash
docker pull wapfalo/gestion-produits-php:1.0
docker pull wapfalo/gestion-produits-db:1.0
```

### Construire les images
Avec Docker Compose (nom et tag des images définis par `DOCKERHUB_USER` et `APP_VERSION` dans `.env`) :
```bash
docker compose build
```

Ou manuellement, image par image :
```bash
docker build -t wapfalo/gestion-produits-php:1.0 ./php
docker build -t wapfalo/gestion-produits-db:1.0 ./database
```

### Publier les images
```bash
docker login -u wapfalo
docker compose push
```

### Lancer l'application
```bash
docker compose up -d
```
L'application est accessible sur http://localhost:8080 (login `admin` / mot de passe `password`).

Les paramètres se règlent dans le fichier `.env` :

| Variable | Rôle | Défaut |
|---|---|---|
| `APP_VERSION` | Version (tag) des images | `1.0` |
| `WEB_PORT` | Port externe de l'application web | `8080` |
| `DB_PORT` | Port externe de MySQL | `3306` |
| `MYSQL_ROOT_PASSWORD` | Mot de passe root MySQL | `root` |

Ils peuvent aussi être passés en ligne de commande : `WEB_PORT=9000 APP_VERSION=1.1 docker compose up -d`

### Données persistantes
- `db_data` : données MySQL (`/var/lib/mysql`)
- `uploads` : photos des produits (`/var/www/html/uploads`)

`docker compose down` conserve les volumes ; `docker compose down -v` les supprime.