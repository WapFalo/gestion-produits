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

### Preuves de déploiement et de scalabilité
Sorties des commandes relevées sur le cluster Minikube.

**Cluster opérationnel et kubectl configuré**
```text
$ kubectl config current-context
minikube

$ kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   13h   v1.37.0
```

**Application déployée : 1 pod MySQL + 3 réplicas PHP**
```text
$ kubectl get deploy
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
db     1/1     1            1           13h
php    3/3     3            3           13h

$ kubectl get pods -o wide
NAME                   READY   STATUS    RESTARTS      AGE   IP           NODE
db-6f96886498-ghvfp    1/1     Running   1 (13m ago)   13h   10.244.0.2   minikube
php-66b96b84dd-dc8s8   1/1     Running   0             12m   10.244.0.5   minikube
php-66b96b84dd-hjhrd   1/1     Running   0             11m   10.244.0.8   minikube
php-66b96b84dd-v4ddx   1/1     Running   0             11m   10.244.0.9   minikube
```

**Services et stockage persistant**
```text
$ kubectl get svc
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
db           ClusterIP   10.99.31.242   <none>        3306/TCP       13h
kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP        13h
php          NodePort    10.97.235.78   <none>        80:30080/TCP   13h

$ kubectl get pvc
NAME           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
db-data-pvc    Bound    pvc-0fec631c-6b63-4a1f-a657-e6d0e3fee60b   1Gi        RWO            standard
sessions-pvc   Bound    pvc-f557ecf6-21e8-40e0-a0f3-98b55791906f   100Mi      RWO            standard
uploads-pvc    Bound    pvc-7913a2ec-df68-4175-811a-68332d88e86b   1Gi        RWO            standard

$ kubectl get endpointslices -l kubernetes.io/service-name=php
NAME        ADDRESSTYPE   PORTS   ENDPOINTS                          AGE
php-7tn6x   IPv4          80      10.244.0.5,10.244.0.8,10.244.0.9   13h
```
Le Service `php` pointe bien vers les 3 pods PHP.

**L'application répond via le Service**
```text
GET  http://php/                 -> 200
POST http://php/auth.php (admin) -> 302 http://php/home.php   (connexion réussie)
```

**Scaling à chaud de 3 à 5 réplicas, puis retour à 3**
```text
$ kubectl scale deploy/php --replicas=5
deployment.apps/php scaled

$ kubectl get deploy php
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
php    5/5     5            5           13h

$ kubectl get pods -l tier=php
NAME                   READY   STATUS    RESTARTS   AGE
php-66b96b84dd-dc8s8   1/1     Running   0          12m
php-66b96b84dd-gll4j   1/1     Running   0          10s
php-66b96b84dd-hjhrd   1/1     Running   0          12m
php-66b96b84dd-m9c9t   1/1     Running   0          10s
php-66b96b84dd-v4ddx   1/1     Running   0          12m

$ kubectl scale deploy/php --replicas=3
deployment.apps/php scaled

$ kubectl get deploy php
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
php    3/3     3            3           13h
```

**Load balancing : 30 requêtes envoyées au Service `php`**
```text
$ kubectl run lbtest --rm -i --restart=Never --image=curlimages/curl -- \
    sh -c 'for i in $(seq 1 30); do curl -s http://php/whoami.php | head -1; done'
Pod : php-66b96b84dd-v4ddx
Pod : php-66b96b84dd-v4ddx
Pod : php-66b96b84dd-dc8s8
Pod : php-66b96b84dd-dc8s8
Pod : php-66b96b84dd-hjhrd
Pod : php-66b96b84dd-hjhrd
Pod : php-66b96b84dd-hjhrd
Pod : php-66b96b84dd-hjhrd
Pod : php-66b96b84dd-v4ddx
Pod : php-66b96b84dd-dc8s8
...
```
Répartition des 30 réponses :

| Pod | Requêtes servies |
|---|---|
| php-66b96b84dd-dc8s8 | 9 |
| php-66b96b84dd-hjhrd | 13 |
| php-66b96b84dd-v4ddx | 8 |

Les 3 réplicas reçoivent du trafic. La répartition n'est pas strictement égale, car kube-proxy choisit un pod au hasard pour chaque nouvelle connexion.
Pourquoi 30 requêtes : chaque `curl` ouvre une nouvelle connexion, donc un nouveau tirage de pod. Avec 30 tirages (10 par pod en moyenne), il est quasi certain que les 3 réplicas soient sollicités, tout en gardant une sortie courte.

**Session conservée malgré le load balancing** : après connexion, 20 requêtes sur `home.php` réparties entre les pods → 20 réponses `200` et 0 redirection vers la page de login (sessions partagées via `sessions-pvc`).

### Supprimer le déploiement
```bash
kubectl delete -f k8s/      # supprime aussi les PVC, donc les données
minikube stop
```

## CI/CD (GitHub Actions)

Le pipeline est défini dans [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml). Il se déclenche :
- à chaque push sur `main` modifiant `php/`, `database/`, `k8s/` ou le workflow ;
- à chaque tag `v*` (ex. `v1.1` → images taguées `1.1`) ;
- sur les pull requests (build uniquement, sans push ni déploiement) ;
- manuellement depuis l'onglet **Actions** (*Run workflow*).

### Fonctionnement
| Job | Exécuté sur | Rôle |
|---|---|---|
| `build` – Build & push des images | Runner GitHub (`ubuntu-latest`) | Construit les images `gestion-produits-php` et `gestion-produits-db`, puis les publie sur Docker Hub avec les tags `sha-<commit>` et `latest` |
| `deploy` – Déploiement Kubernetes | Runner auto-hébergé (PC hébergeant Minikube) | Remplace le tag des images dans les manifestes `k8s/` par `sha-<commit>`, applique les manifestes, attend la fin du rollout puis exécute un test de fumée via le Service |

Le cluster Minikube étant local, il n'est pas joignable depuis les runners hébergés par GitHub : le déploiement est donc exécuté par un runner auto-hébergé installé sur la machine du cluster.

### Configuration du dépôt GitHub
1. **Secret Docker Hub** : *Settings → Secrets and variables → Actions* → secret `DOCKERHUB_TOKEN` (token d'accès Docker Hub en *Read & Write*).
2. **Runner auto-hébergé** : *Settings → Actions → Runners → New self-hosted runner* (Windows x64), avec le label supplémentaire `minikube`, lancé via `run.cmd` sous le compte utilisateur qui dispose de `kubectl` et de Minikube.
3. Avant chaque déploiement : Docker Desktop et Minikube démarrés (`minikube start`), runner en écoute.

### Démonstration du pipeline
Exécution déclenchée par un push sur `main` (commit `b652dac`).

**1. Pipeline complet : build puis déploiement, les deux jobs réussis**

![Pipeline GitHub Actions](docs/ci-cd/02-pipeline.png)

**2. Image construite et publiée automatiquement sur Docker Hub avec le tag du commit**

![Tag sha-b652dac sur Docker Hub](docs/ci-cd/06-dockerhub.png)

**3. Le runner auto-hébergé récupère et exécute le job de déploiement**

![Runner auto-hébergé](docs/ci-cd/01-runner.png)

**4. Rollout terminé : les Deployments utilisent les nouvelles images `sha-b652dac`, les pods sont recréés**

![Attente de la fin du déploiement](docs/ci-cd/03-rollout.png)

**5. Test de fumée : l'application répond via le Service et les requêtes sont réparties sur les 3 pods**

![Test de fumée](docs/ci-cd/04-smoke-test.png)

**6. Vérification depuis le poste : le cluster tourne avec la version déployée par le pipeline**

![kubectl get deploy -o wide](docs/ci-cd/05-kubectl.png)

### Vidéo de démonstration

![CI-CD](docs/ci-cd/CI-CD.mp4)

Si l'aperçu ne passe pas, vous pouvez télécharger la vidéo en allant directement sur le fichier et sélectionner "View raw file", cela devrait télécharger le fichier
