# TP Docker — Niveau 1 : WordPress + MySQL en CLI

Déploiement de WordPress et MySQL uniquement avec la CLI Docker, avec réseau dédié et volumes persistants.

## 1. Création du réseau et des volumes

Création d'un réseau bridge dédié (`wp-net`) pour que WordPress puisse joindre MySQL par son nom de conteneur :

```bash
docker network create wp-net
```

![Création du réseau](screenshots/01-network.png)

Création des deux volumes nommés (`db-data` pour la base MySQL et `wp-data` pour les fichiers WordPress) afin de garder les données même si on supprime les conteneurs :

```bash
docker volume create db-data
docker volume create wp-data
```

![Création des volumes](screenshots/02-volumes.png)

## 2. Lancement de MySQL et WordPress

Lancement du conteneur MySQL (`mysql:8.4`) sur le réseau `wp-net` avec son volume et les variables d'environnement de la base :

```bash
docker run -d --name mysql-db --network wp-net -e MYSQL_ROOT_PASSWORD=rootpass -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wpuser -e MYSQL_PASSWORD=wppass -v db-data:/var/lib/mysql mysql:8.4
```

![Lancement MySQL](screenshots/03-run-mysql.png)

Lancement de WordPress sur le même réseau `wp-net`, relié à MySQL via `WORDPRESS_DB_HOST=mysql-db:3306`, avec son volume `wp-data` et le port `3000` exposé vers le port `80` du conteneur :

```bash
docker run -d --name wordpress-app --network wp-net -e WORDPRESS_DB_HOST=mysql-db:3306 -e WORDPRESS_DB_USER=wpuser -e WORDPRESS_DB_PASSWORD=wppass -e WORDPRESS_DB_NAME=wordpress -v wp-data:/var/www/html -p 3000:80 wordpress
```

![Lancement WordPress](screenshots/04-run-wordpress.png)

Vérification que les deux conteneurs tournent bien :

```bash
docker ps
```

![Vérification docker ps](screenshots/05-docker-ps.png)

## 3. Installation de WordPress et création d'un article

Après l'installation rapide sur `http://localhost:3000`, création d'un article de test (« Article test ») depuis l'interface d'administration WordPress :

![Article créé sur WordPress](screenshots/06-article.png)

## 4. Arrêt, suppression et relancement (test de persistance)

Arrêt des deux conteneurs :

```bash
docker stop wordpress-app mysql-db
```

![Arrêt des conteneurs](screenshots/07-stop.png)

Suppression des deux conteneurs :

```bash
docker rm wordpress-app mysql-db
```

![Suppression des conteneurs](screenshots/08-rm.png)

Vérification avec `docker ps -a` que `wordpress-app` et `mysql-db` n'existent plus :

```bash
docker ps -a
```

![Vérification suppression](screenshots/09-ps-a.png)

Relancement des deux conteneurs en réutilisant le même réseau (`wp-net`) et les mêmes volumes (`db-data` et `wp-data`) :

```bash
docker run -d --name mysql-db --network wp-net -e MYSQL_ROOT_PASSWORD=rootpass -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wpuser -e MYSQL_PASSWORD=wppass -v db-data:/var/lib/mysql mysql:8.4
```

![Relancement MySQL](screenshots/10-relaunch-mysql.png)

```bash
docker run -d --name wordpress-app --network wp-net -e WORDPRESS_DB_HOST=mysql-db:3306 -e WORDPRESS_DB_USER=wpuser -e WORDPRESS_DB_PASSWORD=wppass -e WORDPRESS_DB_NAME=wordpress -v wp-data:/var/www/html -p 3000:80 wordpress
```

![Relancement WordPress](screenshots/11-relaunch-wordpress.png)

Vérification que les nouveaux conteneurs sont bien actifs :

```bash
docker ps
```

![Conteneurs relancés](screenshots/12-relaunch-ps.png)

## 5. Résultat final

En rafraîchissant `http://localhost:3000`, le site WordPress répond toujours et l'article « Article test » est bien conservé grâce aux volumes Docker :

![WordPress fonctionnel après relancement](screenshots/13-final.png)

## Erreurs rencontrées

### 1. Impossible de joindre le daemon Docker au démarrage
- **Erreur** : `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine`
- **Cause** : Docker Desktop n'était pas lancé en arrière-plan lorsque j'ai exécuté les premières commandes `docker`.
- **Correction** : Démarrage de Docker Desktop et attente que le moteur soit actif avant de relancer les commandes.

### 2. WordPress inaccessible après une pause (`Exited (255)`)
- **Erreur** : `http://localhost:3000` ne répondait plus en reprenant le TP.
- **Cause** : En vérifiant avec `docker ps -a`, les conteneurs `mysql-db` et `wordpress-app` s'étaient arrêtés (`Exited (255)`) suite à une coupure / mise en veille de Docker, sans restart policy configurée.
- **Correction** : Redémarrage des deux conteneurs avec `docker start mysql-db wordpress-app`, puis attente de quelques secondes le temps que MySQL soit prêt avant de rafraîchir le navigateur.
