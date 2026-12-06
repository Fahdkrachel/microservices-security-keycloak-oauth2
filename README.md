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
