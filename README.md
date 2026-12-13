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
Avec Docker Compose :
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

## Kubernetes

Les manifestes se trouvent dans le dossier `k8s/` :
- `Deployment.yaml` : Secret (mot de passe MySQL), volumes persistants (PVC), ConfigMap PHP et Deployments `db` (1 réplica) et `php` (3 réplicas)
- `Service.yaml` : Service `db` (ClusterIP, interne au cluster) et Service `php` (NodePort `30080`)

### Créer le cluster local avec Minikube
```bash
minikube start --driver=docker
```
 Vérification :
```bash
kubectl config current-context   # doit afficher : minikube
kubectl get nodes
```

### Déployer l'application
```bash
kubectl apply -f k8s/
kubectl get pods,svc,pvc
```

### Accéder à l'application
```bash
minikube service php
```
Login `admin` / mot de passe `password`.

### Stockage persistant
| PVC | Monté sur | Contenu |
|---|---|---|
| `db-data-pvc` | `/var/lib/mysql` | Données MySQL |
| `uploads-pvc` | `/var/www/html/uploads` | Photos des produits |
| `sessions-pvc` | `/var/lib/php/sessions` | Sessions PHP partagées entre les réplicas |

Un conteneur d'initialisation (`init-uploads`) copie les photos d'exemple de l'image dans `uploads-pvc` au démarrage, sans écraser les fichiers existants.

### Mise à l'échelle (scaling)
Le Deployment `php` tourne avec 3 réplicas (`replicas: 3`). Le nombre de réplicas peut aussi être modifié à chaud :
```bash
kubectl scale deploy/php --replicas=5
kubectl get pods -l tier=php
```
### Tester le load balancing
La page `whoami.php` affiche le nom du pod qui a répondu. On envoie 20 requêtes au Service depuis le cluster :
```bash
kubectl run lbtest --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'for i in $(seq 1 20); do curl -s http://php/whoami.php | head -1; done'
```
Les réponses proviennent des différents pods `php-...`, ce qui montre que le Service répartit les requêtes entre les réplicas.

### Supprimer le déploiement
```bash
kubectl delete -f k8s/      # supprime aussi les PVC, donc les données
minikube stop
```
