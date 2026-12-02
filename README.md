# Application de gestion de paris sportifs sur des matchs de football

## Présentation du projet

Ce projet collectif a été réalisé dans le cadre de ma formation de conceptrice développeuse d’applications.

L’objectif était de concevoir et de développer une application permettant de gérer des paris sportifs portant sur des matchs de football.

Ce projet m'a permis de mettre en pratique les compétences acquises en conception et développement d’une application, en gestion de base de données et en travail collaboratif.

## Objectifs du projet

- Concevoir une application répondant à un besoin fonctionnel défini
- Organiser et gérer les données relatives aux matchs, aux clubs, aux utilisateurs et aux paris
- Mettre en oeuvre une architecture applicative adaptée
- Collaborer en équipe tout au long du développement
- Gérer une demande client en fonction des sprints 

## Technologies utilisées

- Langage backend : Java
- Framework backend : Spring Boot
- Sécurité : Spring security
- Frontend : HTML5, CSS3, TypeScript
- Framework frontend : Angular
- Bibliothèque CSS : Bootstrap 5
- ORM : JPA / Hibernate
- Base de données : MySQL
- Environnement local : MAMP
- Gestion de versions : Git et Gitlab
- Tests d'API : Postman

## Fonctionnalités principales

- Gestion des matchs de football
- Gestion des clubs de football
- Gestion des utilisateurs
- Consultation des résultats des matchs
- Gestion des paris sportifs
  
## Ma contribution personnelle
Principales réalisations

- Développement de l'API Match en Java Spring Boot
- Conception du modèle de données Match / Rencontre / Club
- Développement de plusieurs endpoints REST
- Mise en place de Spring Security et JWT
- Réalisation de tests unitaires sur l'API Club
- Participation à l'architecture en services du projet

Dans le cadre de ce projet collectif, j'ai principalement contribué au développement de l'API Match avec Java et Spring Boot. Mes travaux ont porté sur la gestion des matchs, les opérations de consultation, les tests unitaires sur certaines fonctionnalités de l'API Clubs et la sécurisation des endpoints.

### 1. Développement de l'API Match

- Conception et développement de l'entité `Match` et de son modèle de données
- Développement des couches : Repository, Service et Controller.
- Conception du modèle de données des rencontres de football à travers une entité Rencontre faisant le lien entre les entités Match et Club.
Cette modélisation permet d'associer à chaque participation d'un club :
- son rôle dans le match (DOMICILE ou EXTERIEUR) ;
- le nombre de buts marqués ;
- les informations relatives à la rencontre concernée.

Une contrainte d'unicité a également été mise en place afin d'empêcher l'association d'un même club plusieurs fois à un même match.
- Développement de la création d'un match avec sa date, son club à domicile et son club à l'extérieur.
- Implémentation des fonctionnalités `getById` et `getAllMatch` pour consulter un match par son identifiant ou récupérer la liste des matchs.
- Mise à jour des services et des controllers associés.
- Restriction de la mise à jour du nombre de buts aux utilisateurs disposant du rôle administrateur.

### 2. Participation à l'API Clubs

- Développement des fonctionnalités `getById` et `getAll` pour consulter un club par son identifiant ou récupérer la liste des clubs.
- Mise à jour de `ClubController` et du service associé.
- Réalisation des tests unitaires associés à ces fonctionnalités.

### 3. Sécurisation des API avec Spring Security et JWT

Participation à la mise en place de la sécurité de l'API Match, notamment :

- Configuration de Spring Security et des règles d'accès selon les rôles utilisateurs.
- Mise à jour de `ClubController` et `MatchController` pour prendre en compte l'authentification et les autorisations.
- Intégration de l'authentification par jetons JWT (*JSON Web Token*).
- Mise en place et configuration des composants de sécurité :
  - `JwtAuthenticationFilter.java` : filtre d'authentification JWT.
  - `JwtUtil.java` : utilitaires liés aux jetons JWT.
  - `SecurityConfig.java` : configuration de Spring Security.
  - `CorsConfig` : configuration des échanges entre origines différentes.
- Configuration des paramètres JWT dans `application.properties`, notamment le secret et la durée d'expiration des jetons.

### Défis techniques rencontrés

- Concevoir un modèle de données permettant de relier un match à plusieurs clubs tout en distinguant les rôles domicile et extérieur.
- Sécuriser les API avec Spring Security et JWT.
- Assurer la communication entre les deux API grâce à WebClient.
- Mettre en œuvre un travail collaboratif avec Git et GitLab tout en gérant les merges et les évolutions du projet.

### Compétences mises en pratique

Java, Spring Boot, conception d'API REST, architecture en couches, JPA/Hibernate, MySQL, Spring Security, JWT, gestion des rôles, tests unitaires, Git et GitLab.


### Conception fonctionnelle et technique

Avant le développement, nous avons réalisé plusieurs travaux de conception :

- Élaboration du MCD (Modèle Conceptuel de Données) et du MLD (Modèle Logique de Données) à l'aide de draw.io.
- Réalisation d'une maquette de l'application avec draw.io.
- Définition de l'architecture applicative et découpage des services :
  - **d'une API Match :** gestion des matchs, des rencontres et des clubs de football
  - **d'une API Paris :** gestion des paris et des relations avec les utilisateurs
  - **d'une application frontend Angular dédiée à l'interface utilisateur**


## Architecture de l'application

### Architecture générale : trois tiers

L'application repose sur une architecture en trois tiers composée :

- **d'un frontend Angular - Couche présentation :** interface utilisateur, formulaires, navigation et appels HTTP vers les API.
- **de 2 API backend - Couche logique applicative :** règles métier, traitements, validations et exposition des endpoints REST.
- **Couche données :** stockage dans les bases de données MySQL, gestion des tables et des relations, accès aux données via JPA/Hibernate.

### Architecture applicative : découpage en services

Le backend est organisé autour de deux API :
- **API Match :** gestion des matchs de football et des clubs.
- **API Paris :** gestion des paris et des utilisateurs.

Chaque API backend dispose de sa propre base de données MySQL.

### Communication entre les API

Les deux API communique par requêtes HTTP grâce à `WebClient`.

L'API Paris utilise notamment l'identifiant d'un match géré par l'API Match afin de relier un pari à la rencontre correspondante. Cet identifiant est également enregistré dans la base de données de l'API Paris.


### Organisation du projet

Le projet a été mené en équipe selon une organisation agile basée sur trois sprints. 
Les besoins ont été formalisés sous forme de user stories dans GitLab. Chaque membre de l'équipe a pris en charge différentes tâches en fonction des priorités de chaque sprint.
Git et GitLab ont été utilisés pour la gestion de versions, le suivi des tâches et la collaboration entre développeurs.

Projet collectif réalisé durant ma formation de conceptrice développeuse d’applications (titre professionnel de niveau 6).

