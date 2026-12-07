# TP3 — Application multi-services avec Docker Compose

**Cours :** Introduction au Cloud Computing — L3 SI  
**Séance :** 4 — Applications multi-services, stockage objet et microservices  
**Sujet :** API, PostgreSQL et MinIO avec Docker Compose  
**Étudiant / binôme :** ANGE-BOKA  
**Environnement :** Windows 11, VirtualBox, Ubuntu Server et Docker Compose  
**Date des manipulations :** 2 décembre 2026

## Introduction

Pour ce TP, j’ai déployé une petite application composée de trois services : une API Flask, une base PostgreSQL et MinIO pour stocker les fichiers. Docker Compose permet de lancer ces services ensemble et de les faire communiquer sur un réseau privé.

L’API reçoit les fichiers. PostgreSQL conserve leurs informations (nom, taille et clé de stockage), tandis que MinIO stocke leur contenu. J’ai également vérifié la persistance des données et déplacé les mots de passe dans un fichier `.env` ignoré par Git.

## Environnement et architecture

J’ai utilisé Windows 11 comme machine hôte, Oracle VirtualBox pour la machine virtuelle Ubuntu Server et Docker Compose pour lancer l’application. La VM s’appelle `ubuntu-srv-tp3` dans VirtualBox et son hostname Linux est `ubuntu-srv`. Mon utilisateur Linux est `etudiant` et le dossier de travail est `~/tp3`.

Depuis Windows, je me connectais à la VM avec :

```bash
ssh -p 2222 etudiant@127.0.0.1
```

Les services configurés étaient les suivants :

| Service | Technologie | Rôle | Accès |
|---|---|---|---|
| `api` | Flask | Réception et lecture des fichiers | Port 5000 publié |
| `db` | PostgreSQL 17 | Stockage des métadonnées | Port 5432 accessible sur le réseau Docker uniquement |
| `minio` | MinIO | Stockage des fichiers | Console sur le port 9001 ; API S3 sur le port 9000, interne au réseau |

Compose a créé le réseau `tp3_default` et les volumes nommés `tp3_db-data` et `tp3_minio-data`.

## Préparation de la VM

J’ai démarré la VM en mode headless depuis PowerShell, puis je m’y suis connecté en SSH sur le port 2222. Le disque était presque plein ; j’ai lancé `sudo apt clean`. Il restait environ 690 Mo après le nettoyage. La VM était ensuite prête pour les manipulations Docker.

## Démarrage de l’application

Le fichier Compose décrit les trois services. L’image de l’API est construite depuis le dossier `api/`, PostgreSQL utilise `postgres:17` et MinIO fournit le stockage objet. PostgreSQL possède un contrôle de santé basé sur `pg_isready`. L’API utilise `depends_on` avec `condition: service_healthy` pour attendre que la base soit prête.

J’ai validé la configuration et démarré les services depuis `~/tp3` :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

La configuration a été validée. Lors du redémarrage consigné, PostgreSQL était indiqué comme `healthy` et l’API ainsi que MinIO étaient en fonctionnement. La route `GET /` a renvoyé :

```json
{"binome":"ANGE-BOKA","message":"API fil rouge","version":"2.0"}
```

La route `GET /sante` a répondu :

```json
{"base":"ok","stockage":"ok"}
```

Les conteneurs s’appelaient `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Compose forme généralement ces noms avec le nom du projet, le nom du service et un numéro d’instance. Ici, `tp3` est le nom de projet utilisé.

Chaque service reçoit une adresse IP privée sur `tp3_default`, mais je n’ai pas conservé les adresses exactes ni le résultat de la résolution de `db`. Je ne les indique donc pas. Le nom `db` est le nom de service utilisé par l’API pour joindre PostgreSQL sur le réseau Compose.

Le port 5432 n’étant pas publié dans la configuration, on ne peut pas se connecter à PostgreSQL depuis la VM par un port de l’hôte. Les services qui partagent le réseau Compose peuvent toutefois y accéder. Cela évite d’exposer directement la base. Le `healthcheck` est utile parce que le démarrage d’un conteneur ne signifie pas toujours que PostgreSQL accepte déjà les connexions ; sans cette vérification, l’API pourrait démarrer trop tôt.

## Vérification de la persistance

J’ai créé une table de test dans PostgreSQL et ajouté une ligne :

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

La requête a affiché `bonjour TP3`. J’ai ensuite arrêté et supprimé les conteneurs avec `docker compose down`, puis relancé l’application et refait la lecture : la ligne était toujours là. Les volumes nommés avaient été conservés.

J’ai vérifié le point de montage du volume PostgreSQL avec :

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
```

Le résultat était :

```text
/var/lib/docker/volumes/tp3_db-data/_data
```

La taille relevée pour le volume était d’environ 47 à 48 Mo.

J’ai ensuite lancé `docker compose down -v`, qui a supprimé les volumes `tp3_db-data` et `tp3_minio-data`. Après avoir recréé les services, la table de test n’existait plus :

```text
ERROR: relation "test" does not exist
```

La différence observée est la suivante :

| Élément | `docker compose down` | `docker compose down -v` |
|---|---|---|
| Conteneurs et réseau | Supprimés | Supprimés |
| Volumes nommés | Conservés | Supprimés |
| Ligne `bonjour TP3` | Toujours présente après redémarrage | Perdue avec le volume |

Les données PostgreSQL étaient donc dans le volume Docker monté sur le répertoire de données de PostgreSQL. Dans le cloud, on peut utiliser un service de base de données géré ou un stockage persistant. Il faut éviter `down -v` sans sauvegarde : cette option supprime les volumes du projet et peut faire perdre les données qu’ils contiennent.

## Connexion de l’API à PostgreSQL et MinIO

L’application utilise Flask, `psycopg` et `boto3`. Au démarrage, elle initialise la table PostgreSQL `fichiers` et le bucket MinIO. Les routes utilisées sont :

| Méthode | Route | Fonction |
|---|---|---|
| GET | `/` | Informations sur l’API |
| GET | `/sante` | Vérification de PostgreSQL et MinIO |
| POST | `/fichiers` | Dépôt d’un fichier |
| GET | `/fichiers` | Liste des métadonnées |
| GET | `/fichiers/<id>` | Téléchargement du fichier |

J’ai reconstruit l’API avec :

```bash
docker compose up -d --build api
```

Les journaux contenaient le message `Base et stockage prêts`. La route de santé renvoyait également `{"base":"ok","stockage":"ok"}`.

Pour tester le dépôt, j’ai créé `releve.txt` avec le texte `Relevé de notes fictif`, puis je l’ai envoyé :

```bash
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
```

La réponse était :

```json
{"cle":"eab82bfaddcf4571b1378b39cf301d03-releve.txt","id":1,"nom":"releve.txt","taille":24}
```

J’ai aussi envoyé le fichier `/etc/hostname` :

```bash
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
```

L’API a renvoyé :

```json
{"cle":"566df99238c845b5853a1672e5762f0b-hostname","id":2,"nom":"hostname","taille":11}
```

`GET /fichiers` affichait les deux entrées. J’ai téléchargé le premier fichier avec `curl -s http://localhost:5000/fichiers/1` ; son contenu était bien `Relevé de notes fictif`.

J’ai aussi vérifié le cas où le champ multipart n’a pas le bon nom :

```bash
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
```

La réponse était `{"erreur":"champ 'fichier' manquant"}` avec le code HTTP 400. Une requête vers `/fichiers/999` a retourné 404.

Pour comparer PostgreSQL et MinIO, j’ai exécuté :

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

Les deux lignes obtenues correspondaient aux objets visibles dans le bucket `fichiers` de MinIO :

| id | Nom | Clé MinIO | Taille |
|---:|---|---|---:|
| 1 | `releve.txt` | `eab82bfaddcf4571b1378b39cf301d03-releve.txt` | 24 octets |
| 2 | `hostname` | `566df99238c845b5853a1672e5762f0b-hostname` | 11 octets |

La console MinIO affichait un total de 35 octets. Les clés des objets correspondaient à celles enregistrées dans PostgreSQL. J’ai également déposé une image et vérifié qu’elle était visible dans le navigateur et dans MinIO ; je n’ai pas conservé le détail de la réponse HTTP.

L’identifiant aléatoire placé devant le nom rend les clés d’objets distinctes, même si deux fichiers ont le même nom. PostgreSQL garde les métadonnées du fichier, tandis que MinIO garde son contenu. Cette séparation évite de stocker directement les fichiers dans la base.

Pour utiliser un service S3 à la place de MinIO, il faudrait notamment configurer l’endpoint et les identifiants adaptés dans l’environnement, ainsi que vérifier les paramètres du client `boto3`. `depends_on` aide à ordonner le démarrage, mais ne garantit pas que tous les services soient immédiatement prêts pour les opérations de l’application. C’est pourquoi l’initialisation vérifie aussi la base et le stockage.

## Gestion des mots de passe et arrêt

J’ai placé les variables contenant les mots de passe dans un fichier `.env` et limité ses permissions :

```bash
chmod 600 .env
```

Le fichier `.gitignore` contient :

```text
.env
```

Le fichier `.env` n’est pas inclus dans les livrables et ne doit pas être envoyé sur GitHub. Dans Compose, les mots de passe codés en dur ont été remplacés par des variables telles que `${POSTGRES_PASSWORD}` et `${MINIO_ROOT_PASSWORD}`. Compose résout ces variables depuis l’environnement ou le fichier `.env` ; les valeurs restent donc présentes sur la machine. Il faut éviter de partager une sortie de `docker compose config` si elle affiche les valeurs résolues.

Dans un environnement cloud, on peut utiliser un gestionnaire de secrets comme AWS Secrets Manager, Azure Key Vault ou Google Secret Manager. Des identités ou rôles managés peuvent aussi éviter de conserver des clés permanentes dans le code.

J’ai terminé en exécutant :

```bash
docker compose down
docker volume ls | grep tp3
```

Les conteneurs et le réseau avaient été supprimés ; les volumes `tp3_db-data` et `tp3_minio-data` étaient encore présents.

## Bilan

Ce TP m’a permis de lancer une API Flask, PostgreSQL et MinIO avec Compose, puis de vérifier leur communication. J’ai constaté que `docker compose down` conserve les volumes, alors que `docker compose down -v` les supprime. J’ai aussi testé le dépôt, la liste et le téléchargement de fichiers, puis comparé les métadonnées dans PostgreSQL avec les objets présents dans MinIO.

Enfin, j’ai déplacé les mots de passe dans `.env` et ajouté ce fichier à `.gitignore`. Ces manipulations m’ont permis de voir concrètement comment le réseau, les volumes, le stockage objet et la gestion des secrets s’articulent dans une application composée de plusieurs services.
