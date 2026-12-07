# Keycloak Config

Mise en place de **Keycloak** pour sécuriser une application (`spring-app`) : création d'un realm, d'un client, d'utilisateurs et de rôles, puis validation de l'authentification avec **Postman** (Password Grant, Refresh Token, Client Credentials) et analyse des **JWT**.

**Auteur :** KRACHEL Fahd

---

## Table des matières

1. [Présentation](#1-présentation)
2. [Prérequis](#2-prérequis)
3. [Démarrer Keycloak](#3-démarrer-keycloak)
4. [Créer un compte Admin](#4-créer-un-compte-admin)
5. [Créer un Realm](#5-créer-un-realm)
6. [Créer un client à sécuriser](#6-créer-un-client-à-sécuriser)
7. [Créer des utilisateurs](#7-créer-des-utilisateurs)
8. [Créer des rôles](#8-créer-des-rôles)
9. [Affecter les rôles aux utilisateurs](#9-affecter-les-rôles-aux-utilisateurs)
10. [Tests avec Postman](#10-tests-avec-postman)
    - [10.1 Authentification avec mot de passe](#101-authentification-avec-mot-de-passe-password-grant)
    - [10.2 Analyse des JWT](#102-analyse-des-jwt-access-token-et-refresh-token)
    - [10.3 Authentification avec le Refresh Token](#103-authentification-avec-le-refresh-token)
    - [10.4 Authentification avec Client ID et Client Secret](#104-authentification-avec-client-id-et-client-secret-client-credentials)
11. [Récapitulatif](#11-récapitulatif)

---

## 1. Présentation

Keycloak est un serveur open source de gestion des identités et des accès (IAM). Il implémente les protocoles **OpenID Connect** et **OAuth 2.0** et délivre des jetons **JWT**.

Ce document décrit pas à pas la configuration réalisée :

| Élément | Valeur |
|---------|--------|
| URL du serveur | `http://localhost:8080` |
| Realm | `my-realm` |
| Client (OpenID Connect) | `spring-app` |
| Rôles du realm | `admin`, `user` |
| Utilisateurs | `user1`, `user2` |

## 2. Prérequis

- **Keycloak** installé en local (distribution ZIP ou conteneur Docker)
- **Java 17 ou supérieur** si Keycloak est lancé depuis la distribution ZIP
- **Postman** pour tester les requêtes d'authentification
- Un navigateur, et le site [jwt.io](https://jwt.io) pour décoder les jetons

## 3. Démarrer Keycloak

Depuis le dossier d'installation de Keycloak, en mode développement :

```bash
# Linux / macOS
bin/kc.sh start-dev

# Windows
bin\kc.bat start-dev
```

Ou avec Docker :

```bash
docker run -p 8080:8080 quay.io/keycloak/keycloak:latest start-dev
```

Keycloak est ensuite accessible sur **http://localhost:8080**.

## 4. Créer un compte Admin

Au premier accès à `http://localhost:8080`, Keycloak demande de créer un utilisateur administrateur. Renseigner le **nom d'utilisateur**, le **mot de passe** et sa confirmation, puis valider.

![Création du compte administrateur](images/01-admin-creation.png)

## 5. Créer un Realm

Un **realm** est un espace isolé qui regroupe ses propres utilisateurs, rôles, clients et identifiants.

1. Ouvrir la console d'administration, puis **Manage realms** → **Create realm**.
2. Saisir le nom du realm : `my-realm`.
3. Laisser l'option **Enabled** sur *On*, puis cliquer sur **Create**.

![Création du realm my-realm](images/02-create-realm.png)

## 6. Créer un client à sécuriser

Un **client** représente l'application qui demande l'authentification à Keycloak.

1. Dans `my-realm`, ouvrir **Clients** → **Create client**.
2. **Client type** : `OpenID Connect`.
3. **Client ID** : `spring-app`, puis **Next** et enregistrer.

![Création du client spring-app](images/03-create-client.png)

Dans l'onglet **Settings**, section **Capability config**, les flux suivants sont activés :

- **Standard flow**
- **Direct access grants** (nécessaire pour l'authentification avec identifiant et mot de passe via Postman)

![Capability config du client (Client authentication à Off)](images/12-client-capability-config.png)

Pour le test avec **Client ID et Client Secret** (section 10.4), le client est ensuite configuré ainsi :

- **Client authentication** : `On` (client confidentiel)
- **Service account roles** : activé

Le secret est alors disponible dans l'onglet **Credentials** du client.

![Client authentication activé et Service account roles](images/18-client-authentication-on.png)

## 7. Créer des utilisateurs

1. Ouvrir **Users** → **Add user**.
2. Renseigner le **Username**, l'**Email**, le **First name** et le **Last name**, puis cliquer sur **Create**.

![Formulaire de création d'un utilisateur](images/07-add-user.png)

Définir ensuite le mot de passe dans l'onglet **Credentials** → **Set password**.

> Pour utiliser le Password Grant avec ce mot de passe, désactiver l'option **Temporary**. Si elle reste sur *On*, Keycloak impose un changement de mot de passe à la première connexion et peut refuser la requête.

![Définition du mot de passe de user1](images/08-set-password.png)

Deux utilisateurs sont créés dans le realm :

| Username | Email | Prénom | Nom |
|----------|-------|--------|-----|
| `user1` | krachelfahd@gmail.com | fahd | KRACHEL |
| `user2` | test@gmail.com | test | test |

![Liste des utilisateurs du realm](images/09-users-list.png)

## 8. Créer des rôles

Les rôles sont définis au niveau du realm : **Realm roles** → **Create role**.

1. Saisir le **Role name** (`user`, puis `admin`).
2. Cliquer sur **Save**. Le message *Role created* confirme la création.

![Création du rôle user](images/04-create-role-user.png)

![Rôle admin créé](images/05-role-admin-created.png)

La liste des rôles du realm contient désormais `admin` et `user`, en plus des rôles par défaut de Keycloak (`default-roles-my-realm`, `offline_access`, `uma_authorization`).

![Liste des rôles du realm](images/06-realm-roles-list.png)

## 9. Affecter les rôles aux utilisateurs

Pour chaque utilisateur :

1. Ouvrir **Users** → sélectionner l'utilisateur (par exemple `user1`).
2. Onglet **Role mapping** → **Assign role**.
3. Sélectionner le rôle souhaité (`admin` ou `user`) puis cliquer sur **Assign**.

| Utilisateur | Rôle affecté |
|-------------|--------------|
| `user1` | `admin` |
| `user2` | `user` |

Le rôle `admin` de `user1` apparaît dans le claim `realm_access.roles` de l'Access Token (voir [section 10.2](#102-analyse-des-jwt-access-token-et-refresh-token)).

## 10. Tests avec Postman

Toutes les requêtes ciblent le **token endpoint** du realm :

```
POST http://localhost:8080/realms/my-realm/protocol/openid-connect/token
```

En-tête commun : `Content-Type: application/x-www-form-urlencoded`. Les paramètres sont envoyés dans l'onglet **Body**, en mode `x-www-form-urlencoded`.

![Requête POST vers le token endpoint avec l'en-tête Content-Type](images/10-postman-token-request.png)

### 10.1 Authentification avec mot de passe (Password Grant)

| Clé | Valeur |
|-----|--------|
| `grant_type` | `password` |
| `username` | `user1` |
| `password` | mot de passe de `user1` |
| `client_id` | `spring-app` |

![Paramètres du Password Grant](images/11-postman-password-body.png)

Équivalent en ligne de commande :

```bash
curl -X POST "http://localhost:8080/realms/my-realm/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "username=user1" \
  -d "password=<PASSWORD>" \
  -d "client_id=spring-app"
```

La réponse est **200 OK** et contient l'`access_token`, le `refresh_token` et leurs durées de validité :

- `expires_in` : **300 s** (5 minutes) pour l'Access Token
- `refresh_expires_in` : **1800 s** (30 minutes) pour le Refresh Token

![Réponse 200 OK avec l'Access Token et le Refresh Token](images/16-postman-password-response.png)

### 10.2 Analyse des JWT (Access Token et Refresh Token)

Un JWT se compose de trois parties séparées par un point : **Header**, **Payload** et **Signature**. Les jetons obtenus sont collés dans [jwt.io](https://jwt.io) pour être décodés.

#### Access Token

**Header**

| Champ | Valeur | Signification |
|-------|--------|---------------|
| `alg` | `RS256` | Signature asymétrique RSA + SHA-256 |
| `typ` | `JWT` | Type du jeton |
| `kid` | identifiant de clé | Clé utilisée par Keycloak pour signer |

![Header de l'Access Token](images/13-jwt-access-header.png)

**Payload (claims principaux)**

| Claim | Description |
|-------|-------------|
| `exp` / `iat` | Dates d'expiration et d'émission |
| `jti` | Identifiant unique du jeton |
| `iss` | Émetteur : `http://localhost:8080/realms/my-realm` |
| `aud` | Audience : `account` |
| `sub` | Identifiant de l'utilisateur |
| `typ` | `Bearer` |
| `azp` | Client autorisé : `spring-app` |
| `sid` | Identifiant de la session |
| `realm_access.roles` | Rôles du realm : `offline_access`, `admin`, `uma_authorization`, `default-roles-my-realm` |
| `resource_access.account.roles` | Rôles du client `account` : `manage-account`, `manage-account-links`, `view-profile` |
| `scope` | `profile email` |
| `email_verified` | `false` |

![Payload de l'Access Token : rôles et claims](images/14-jwt-access-payload.png)

#### Refresh Token

**Header** : `alg` = `HS512` (signature symétrique HMAC + SHA-512), `typ` = `JWT`.

**Payload** : le claim `typ` vaut `Refresh`. On retrouve l'émetteur (`iss`), l'utilisateur (`sub`), le client (`azp` = `spring-app`), la session (`sid`) et les scopes. Son audience (`aud`) est le realm lui-même, car ce jeton n'est destiné qu'à Keycloak.

![Header et payload du Refresh Token](images/15-jwt-refresh-token.png)

#### Comparaison

| | Access Token | Refresh Token |
|---|---|---|
| Usage | Accéder aux ressources protégées | Obtenir un nouvel Access Token |
| `typ` | `Bearer` | `Refresh` |
| Algorithme | `RS256` | `HS512` |
| Durée | 300 s | 1800 s |
| Contenu | Rôles et informations utilisateur | Informations de session |

### 10.3 Authentification avec le Refresh Token

Quand l'Access Token expire, le Refresh Token permet d'en obtenir un nouveau sans ressaisir le mot de passe.

| Clé | Valeur |
|-----|--------|
| `grant_type` | `refresh_token` |
| `client_id` | `spring-app` |
| `refresh_token` | valeur du Refresh Token reçu à l'étape 10.1 |

```bash
curl -X POST "http://localhost:8080/realms/my-realm/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token" \
  -d "client_id=spring-app" \
  -d "refresh_token=<REFRESH_TOKEN>"
```

La réponse est **200 OK** : un nouvel `access_token` et un nouveau `refresh_token` sont émis.

![Obtention de nouveaux jetons avec le Refresh Token](images/17-postman-refresh-token.png)

### 10.4 Authentification avec Client ID et Client Secret (Client Credentials)

Ce flux est destiné à la communication de **service à service**, sans utilisateur. Il nécessite un client confidentiel (**Client authentication** = *On*) avec **Service account roles** activé (voir [section 6](#6-créer-un-client-à-sécuriser)).

| Clé | Valeur |
|-----|--------|
| `grant_type` | `client_credentials` |
| `client_id` | `spring-app` |
| `client_secret` | secret de l'onglet **Credentials** du client |

```bash
curl -X POST "http://localhost:8080/realms/my-realm/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=spring-app" \
  -d "client_secret=<CLIENT_SECRET>"
```

La réponse est **200 OK** et contient un `access_token` au nom du compte de service du client.

![Authentification avec Client ID et Client Secret](images/19-postman-client-credentials.png)

> Le Client Secret est une donnée sensible : il ne doit jamais être publié dans un dépôt public. En cas d'exposition, le régénérer depuis l'onglet **Credentials**.

## 11. Récapitulatif

| Étape | Résultat |
|-------|----------|
| Démarrage de Keycloak | Serveur accessible sur `localhost:8080` |
| Compte Admin | Administrateur créé |
| Realm | `my-realm` |
| Client | `spring-app` (OpenID Connect) |
| Utilisateurs | `user1`, `user2` |
| Rôles | `admin`, `user` |
| Password Grant | Access Token et Refresh Token obtenus |
| Analyse des JWT | Rôles et claims vérifiés |
| Refresh Token | Nouveaux jetons obtenus |
| Client Credentials | Access Token obtenu avec Client ID et Secret |

### Endpoints utiles

| Usage | URL |
|-------|-----|
| Console d'administration | `http://localhost:8080/admin/master/console/` |
| Token endpoint | `http://localhost:8080/realms/my-realm/protocol/openid-connect/token` |
| Configuration OpenID | `http://localhost:8080/realms/my-realm/.well-known/openid-configuration` |


---

# Application e-commerce sécurisée

Le dépôt contient aussi une application e-commerce de démonstration composée de deux services Spring Boot et d’un client Angular. Le code Java (services et tests) utilise l’espace de noms `com.krachel`.

| Module | Rôle | Adresse locale |
|---|---|---|
| `inventory-service` | Catalogue produits, données de démonstration et API REST | `http://localhost:8087` |
| `order-service` | Commandes et lignes de commande ; récupère les détails produits via OpenFeign | `http://localhost:8088` |
| `ecom-app-angular` | Interface web Angular avec connexion Keycloak | `http://localhost:4200` |

### API disponibles

Les endpoints métier exposés par les services sont :

| Méthode | Endpoint | Service | Description |
|---|---|---|---|
| `GET` | `/api/products` | Inventaire | Liste les produits |
| `GET` | `/api/products/{id}` | Inventaire | Récupère un produit par identifiant |
| `GET` | `/api/auth` | Inventaire | Renvoie les informations d’authentification |
| `GET` | `/api/orders` | Commandes | Liste les commandes avec leurs produits |
| `GET` | `/api/orders/{id}` | Commandes | Récupère une commande par identifiant |

Les routes Angular associent le rôle `ADMIN` à la page des produits et le rôle `USER` aux pages clients et commandes. Côté services, les endpoints exigent un jeton JWT valide. Les données de démonstration sont stockées dans des bases H2 en mémoire et sont recréées au redémarrage.

### Compilation et démarrage

La racine contient un Maven reactor qui regroupe les deux services. Depuis la racine du dépôt, compiler les modules avec :

```bash
mvn clean package
```

Lancer chaque service dans un terminal distinct :

```bash
mvn -pl inventory-service spring-boot:run
```

```bash
mvn -pl order-service spring-boot:run
```

Démarrer également Keycloak sur `http://localhost:8080`, puis créer le realm `bdcc-realm`, le client Angular `ecom-client-ang` et les rôles de realm `ADMIN` et `USER`. Les services utilisent ce realm pour valider les JWT. Aucun export de configuration Keycloak n’est inclus dans le dépôt.

Enfin, installer les dépendances et démarrer Angular :

```bash
cd ecom-app-angular
npm install
npm start
```

Le guide Keycloak plus haut dans ce README décrit une configuration distincte (`my-realm` et `spring-app`) pour les exemples Postman. Pour l’application e-commerce, utiliser `bdcc-realm` et `ecom-client-ang`.
