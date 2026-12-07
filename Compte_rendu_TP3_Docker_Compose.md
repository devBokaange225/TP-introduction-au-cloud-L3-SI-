# TP3 — Une application multi-services avec Docker Compose

**Cours :** Introduction au Cloud Computing — L3 SI  
**Séance :** 4 — Applications multi-services, stockage objet et microservices  
**Sujet :** API + PostgreSQL + MinIO avec Docker Compose  
**Étudiant / binôme :** ANGE-BOKA  
**Environnement :** Windows 11, VirtualBox, Ubuntu Server, Docker Compose  
**Date des manipulations documentées :** 2 décembre 2026

> **Note de méthode :** ce compte rendu distingue les résultats observés des explications théoriques. Les sorties ci-dessous proviennent du journal de travail et du document de continuité. Le dépôt de l'image depuis Windows a été confirmé ensuite par l'étudiant (image visible dans le navigateur et dans MinIO), mais le journal de commande complet et son identifiant exact ne sont pas disponibles dans les éléments consultés. Aucune capture d'écran n'est intégrée artificiellement.

## 1. Introduction

Une application peut être composée de plusieurs services spécialisés. Dans ce TP, Docker Compose orchestre trois services : une API Flask, une base relationnelle PostgreSQL et un stockage objet MinIO compatible avec l'API S3.

L'API reçoit les fichiers et coordonne leur stockage. PostgreSQL conserve les métadonnées (identifiant, nom, clé, taille et date de dépôt), tandis que MinIO conserve le contenu binaire des fichiers. Les services communiquent sur un réseau privé créé automatiquement par Docker Compose.

## 2. Objectifs

- Décrire et lancer plusieurs services à partir d'un fichier `docker-compose.yml`.
- Comprendre le réseau privé et la résolution des noms de services.
- Utiliser des volumes pour assurer la persistance des données.
- Connecter une API Flask à PostgreSQL et à MinIO.
- Tester le dépôt, la liste et la lecture des fichiers.
- Sortir les mots de passe du fichier Compose et les exclure du dépôt Git.

## 3. Environnement et architecture

### 3.1 Environnement utilisé

- Machine hôte : Windows 11.
- Virtualisation : Oracle VirtualBox.
- Machine virtuelle : `ubuntu-srv-tp3` (hostname Linux `ubuntu-srv`).
- Utilisateur Linux : `etudiant`.
- Dossier de travail : `~/tp3`.
- Accès SSH depuis Windows : `ssh -p 2222 etudiant@127.0.0.1`.

### 3.2 Architecture

| Service | Technologie | Fonction | Exposition |
|---|---|---|---|
| `api` | Flask | Réception et restitution des fichiers | Port 5000 publié |
| `db` | PostgreSQL 17 | Métadonnées des fichiers | Port 5432 interne uniquement |
| `minio` | MinIO | Stockage objet compatible S3 | Console 9001 publiée ; API S3 9000 interne |

Les trois services partagent le réseau Docker Compose `tp3_default`. Les volumes nommés sont `tp3_db-data` et `tp3_minio-data`.

## 4. Partie 0 — Préparation de la machine virtuelle

La VM a été démarrée en mode headless depuis PowerShell avec VirtualBox, puis l'accès SSH a été établi sur le port 2222. Les redirections de ports permettent d'accéder depuis Windows à l'API sur le port 5000 et à la console MinIO sur le port 9001.

Le disque de la VM étant presque saturé, la commande `sudo apt clean` a été utilisée pour libérer de l'espace. Le relevé indique environ 690 Mo libres après nettoyage.

**Bilan :** l'environnement a été préparé et les services Docker ont pu être exécutés simultanément.

## 5. Partie 1 — Décrire et lancer l'application

### 5.1 Configuration Compose

Le fichier Compose décrit les trois services. L'API est construite à partir du dossier `api/`. PostgreSQL utilise l'image `postgres:17`. MinIO utilise une image compatible avec le stockage objet S3. Deux volumes sont déclarés pour conserver les données.

Le service PostgreSQL possède un `healthcheck` basé sur `pg_isready`. L'API dépend de PostgreSQL avec la condition `service_healthy`, afin d'éviter de démarrer avant que la base soit prête.

### 5.2 Démarrage et tests

Commandes principales exécutées dans `~/tp3` :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

La configuration Compose a été validée et les services ont été démarrés. Lors du redémarrage documenté, PostgreSQL apparaissait `healthy`, et l'API ainsi que MinIO étaient en fonctionnement.

Réponse observée de `GET /` :

```json
{"binome":"ANGE-BOKA","message":"API fil rouge","version":"2.0"}
```

Réponse observée de `GET /sante` :

```json
{"base":"ok","stockage":"ok"}
```

### 5.3 Réponses aux questions

**Q1. Quels sont les noms des trois conteneurs ? D'où vient le préfixe `tp3` ?**

Les conteneurs sont `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Docker Compose construit généralement le nom à partir du nom du projet, du service et d'un numéro d'instance. Le préfixe `tp3` correspond au nom du projet Compose, déduit du dossier ou fixé explicitement.

**Q2. Quelles adresses IP ont les trois services sur `tp3_default` ? À quelle adresse `db` se résout-il depuis l'API ?**

Chaque conteneur reçoit une adresse IP privée propre au réseau Docker. Les adresses numériques exactes ne sont pas présentes dans les sorties conservées ; elles ne sont donc pas inventées ici. Depuis l'API, le nom `db` est résolu par le DNS intégré de Docker vers l'adresse IP du conteneur PostgreSQL. L'application doit utiliser `db:5432` plutôt qu'une adresse IP susceptible de changer.

**Q3. Le port 5432 est-il joignable depuis la VM ? Pourquoi ? Est-ce un bon choix de sécurité ?**

Le port 5432 n'est pas publié sur l'hôte dans la configuration cible. Il reste accessible aux services du réseau Docker autorisés, notamment à l'API, mais pas directement via un port publié sur la VM. C'est un meilleur choix de sécurité : la base n'est pas exposée inutilement à l'extérieur. Cela reprend le principe des sous-réseaux privés dans le cloud, où les bases de données restent dans un réseau privé et ne sont accessibles que depuis les composants applicatifs autorisés.

**Q4. À quoi servent le `healthcheck` et `service_healthy` ? Que pourrait-il se passer sans eux ?**

Le `healthcheck` vérifie que PostgreSQL est réellement prêt à accepter des connexions. `depends_on` avec `condition: service_healthy` retarde le démarrage de l'API jusqu'à ce que la base soit déclarée saine. Sans cette condition, l'API pourrait démarrer trop tôt, échouer lors de sa connexion initiale et nécessiter un redémarrage ou une logique de nouvelle tentative.

## 6. Partie 2 — Vérifier la persistance

### 6.1 Expérience avec `docker compose down`

Une table de test a été créée et alimentée :

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

La lecture a retourné `bonjour TP3`.

Les conteneurs et le réseau ont ensuite été supprimés sans supprimer les volumes :

```bash
docker compose down
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

Après le redémarrage, la ligne `bonjour TP3` était toujours présente. Cela démontre que `docker compose down` conserve les volumes nommés.

### 6.2 Emplacement et taille du volume

La commande suivante a permis d'obtenir le point de montage du volume PostgreSQL :

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
```

Résultat observé :

```text
/var/lib/docker/volumes/tp3_db-data/_data
```

La taille relevée était d'environ 47 à 48 Mo pour le volume PostgreSQL.

### 6.3 Expérience avec `docker compose down -v`

La commande `docker compose down -v` a ensuite été exécutée dans le cadre de l'expérience demandée. Elle a supprimé les volumes `tp3_db-data` et `tp3_minio-data`. Après recréation des services, la requête sur la table `test` a renvoyé :

```text
ERROR: relation "test" does not exist
```

Cette erreur confirme que la base a été recréée sans les anciennes données persistantes.

### 6.4 Réponses aux questions

**Q1. Que se passe-t-il avec `down` puis `down -v` ?**

| Élément | `docker compose down` | `docker compose down -v` |
|---|---|---|
| Conteneurs | Supprimés | Supprimés |
| Réseau Compose | Supprimé | Supprimé |
| Volumes nommés | Conservés | Supprimés |
| Ligne `bonjour TP3` | Conservée après redémarrage | Perdue après suppression du volume |

**Q2. Où se trouvent les données PostgreSQL ? Quel est l'équivalent cloud ?**

Les données sont conservées dans le volume Docker monté dans le répertoire de données de PostgreSQL. Sur la VM, le point de montage observé était `/var/lib/docker/volumes/tp3_db-data/_data`. Dans le cloud, l'équivalent conceptuel est un volume de stockage bloc persistant attaché à une instance ou à un service de calcul.

**Q3. Pourquoi ne faut-il jamais lancer `down -v` en production sans sauvegarde ?**

Parce que l'option `-v` supprime les volumes associés au projet. Elle peut donc détruire les données de la base et les objets stockés. En production, il faut disposer de sauvegardes vérifiées et d'une stratégie de restauration avant toute opération destructive.

## 7. Partie 3 — Brancher l'API sur PostgreSQL et MinIO

### 7.1 API version 2.0

Les dépendances utilisées sont Flask, `psycopg` et `boto3`. L'application initialise la table PostgreSQL `fichiers` et le bucket MinIO au démarrage, puis expose les routes suivantes :

| Méthode | Route | Fonction |
|---|---|---|
| GET | `/` | Informations sur l'API |
| GET | `/sante` | Vérification de PostgreSQL et MinIO |
| POST | `/fichiers` | Dépôt d'un fichier |
| GET | `/fichiers` | Liste des métadonnées |
| GET | `/fichiers/<id>` | Téléchargement du contenu |

### 7.2 Construction et santé de l'API

La commande de reconstruction exécutée était :

```bash
docker compose up -d --build api
```

Les journaux ont notamment affiché `Base et stockage prêts`. Les réponses de santé ont confirmé que la base et le stockage étaient joignables :

```json
{"base":"ok","stockage":"ok"}
```

### 7.3 Dépôt et lecture des fichiers de test

Le fichier de test `releve.txt` a été créé avec le contenu `Relevé de notes fictif`, puis envoyé :

```bash
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
```

Réponse observée :

```json
{"cle":"eab82bfaddcf4571b1378b39cf301d03-releve.txt","id":1,"nom":"releve.txt","taille":24}
```

Un second fichier, `/etc/hostname`, a été déposé :

```bash
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
```

Réponse observée :

```json
{"cle":"566df99238c845b5853a1672e5762f0b-hostname","id":2,"nom":"hostname","taille":11}
```

La liste `GET /fichiers` a retourné les deux entrées. La lecture du premier fichier a été testée :

```bash
curl -s http://localhost:5000/fichiers/1
```

Résultat :

```text
Relevé de notes fictif
```

### 7.4 Gestion des erreurs

Une requête a volontairement utilisé le champ multipart `autre` au lieu de `fichier` :

```bash
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
```

Réponse :

```json
{"erreur":"champ 'fichier' manquant"}
```

Le code HTTP observé était `400`. Une demande portant sur un identifiant inexistant (`/fichiers/999`) a retourné le code HTTP `404`.

### 7.5 Vérification croisée PostgreSQL / MinIO

La requête SQL exécutée était :

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

Les deux lignes observées étaient :

| id | Nom | Clé MinIO | Taille |
|---:|---|---|---:|
| 1 | `releve.txt` | `eab82bfaddcf4571b1378b39cf301d03-releve.txt` | 24 octets |
| 2 | `hostname` | `566df99238c845b5853a1672e5762f0b-hostname` | 11 octets |

Dans la console MinIO, le bucket `fichiers` contenait les deux objets correspondants, pour un total affiché de 35 octets. Les clés correspondaient aux clés enregistrées dans PostgreSQL.

**Dépôt d'image :** l'étudiant a confirmé ultérieurement que l'image avait bien été déposée et qu'il l'avait visualisée dans le navigateur ainsi que dans MinIO. Le détail de la réponse HTTP et l'identifiant exact ne figurent pas dans le journal technique consulté ; ils ne sont donc pas reproduits.

### 7.6 Réponses aux questions

**Q1. Pourquoi ajouter un UUID devant le nom ? Que se passerait-il avec deux fichiers `photo.jpg` ?**

L'UUID fournit une clé pratiquement unique pour chaque objet. Deux fichiers portant le même nom peuvent ainsi être stockés sans écraser le même objet dans le bucket. Le nom original reste conservé dans les métadonnées pour l'affichage.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO ? Pourquoi ne pas stocker directement le fichier dans la base ?**

PostgreSQL contient les métadonnées : identifiant, nom d'origine, clé de stockage, taille et date de dépôt. MinIO contient le fichier lui-même sous forme d'objet. Séparer les deux permet d'utiliser une base relationnelle pour les recherches et les relations, et un stockage objet adapté aux fichiers binaires volumineux, plus évolutif et compatible avec les interfaces S3.

**Q3. Quelles lignes changer pour utiliser Amazon S3 à la place de MinIO ? Et dans Compose ?**

Dans le code, il faut principalement remplacer la valeur de `S3_ENDPOINT` par l'endpoint du service S3 choisi et fournir les identifiants/permissions adaptés. Le code utilise déjà `boto3`, client compatible avec l'API S3. Dans Compose, il faut retirer le service MinIO local et ses paramètres/volume, puis configurer l'API avec l'endpoint et les variables nécessaires à Amazon S3. En production AWS, il est préférable d'utiliser un rôle IAM plutôt que des clés statiques.

**Q4. Pourquoi `initialiser()` attend-elle la base et le stockage même avec `depends_on` ?**

`depends_on` ordonne le démarrage des services, mais ne garantit pas à lui seul que chaque service tiers accepte déjà toutes les opérations nécessaires. La fonction `initialiser()` effectue des tentatives répétées, crée la table et vérifie/crée le bucket. Cette attente améliore la robustesse au démarrage.

## 8. Partie 4 — Sortir les secrets et nettoyer

### 8.1 Fichier `.env` et `.gitignore`

Un fichier `.env` a été créé pour contenir les variables de mots de passe. Les permissions ont été limitées avec :

```bash
chmod 600 .env
```

Le fichier `.gitignore` a été créé et son contenu confirmé :

```text
.env
```

Le fichier `.env` n'est pas inclus dans les livrables et ne doit pas être envoyé sur GitHub.

### 8.2 Variables d'environnement dans Compose

Les mots de passe codés en dur ont été remplacés par des références telles que `${POSTGRES_PASSWORD}` et `${MINIO_ROOT_PASSWORD}`. La configuration a été validée avec `docker compose config`, puis les services ont été relancés. Le test de santé a de nouveau retourné :

```json
{"base":"ok","stockage":"ok"}
```

### 8.3 Réponses aux questions

**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu ?**

Compose remplace la variable par sa valeur résolue provenant de l'environnement ou du fichier `.env`. Le secret n'a donc pas disparu de la machine : il a été déplacé hors du fichier Compose et doit être protégé localement. Il ne doit pas être exposé dans les sorties copiées dans le dépôt.

**Q2. Citez deux solutions plus sûres qu'un fichier `.env` pour gérer les secrets dans le cloud.**

Deux solutions sont :
1. AWS Secrets Manager ou un service équivalent de gestion centralisée des secrets.
2. Azure Key Vault ou Google Secret Manager, selon le fournisseur cloud.

On peut également utiliser des rôles et identités managées pour éviter de stocker des clés d'accès permanentes dans le code.

### 8.4 Arrêt final

L'application a été arrêtée avec :

```bash
docker compose down
docker volume ls | grep tp3
```

Les conteneurs et le réseau ont été supprimés, tandis que les volumes `tp3_db-data` et `tp3_minio-data` étaient toujours présents.

## 9. Bilan général

Le TP a permis de mettre en œuvre une application composée de trois services distincts, de les connecter au moyen du réseau privé de Docker Compose et de vérifier la communication entre l'API, PostgreSQL et MinIO.

Les tests ont démontré :
- le démarrage des trois services et la réponse de l'API ;
- la persistance des données après `docker compose down` ;
- la suppression des données persistantes après `docker compose down -v` ;
- le dépôt, la liste et la lecture de fichiers ;
- la correspondance entre les métadonnées PostgreSQL et les objets MinIO ;
- la séparation des secrets dans `.env` et leur exclusion avec `.gitignore`.

Ce TP illustre plusieurs principes du cloud : architecture multi-services, réseau privé, stockage persistant, stockage objet compatible S3, séparation des responsabilités et gestion des secrets.

## 10. Limites des preuves disponibles

Les éléments de travail consultés ne contiennent pas les adresses IP exactes attribuées aux conteneurs, ni toutes les captures d'écran, ni la réponse HTTP complète de l'envoi de l'image. Les adresses IP n'ont donc pas été inventées. L'envoi de l'image est mentionné comme confirmé par l'étudiant, sans inventer son identifiant ni une sortie de commande. Les captures réelles doivent être ajoutées au dépôt si elles sont disponibles.

## 11. Livrables à déposer sur Git

Le sujet demande au minimum `TP3.md`, `docker-compose.yml`, `.gitignore` et le dossier `api/`. Le fichier `.env` doit rester exclu du dépôt.
