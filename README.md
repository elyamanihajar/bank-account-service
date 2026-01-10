# Compte Rendu : Microservice de Gestion de Comptes Bancaires

**Étudiante :** Hajar ELYAMANI  
**Filière :** 5IIR  
**Module :** JEE & Microservices  
**Année Universitaire :** 2025-2026

---

## 1. Introduction
Ce projet consiste en la réalisation d'un microservice complet pour la gestion de comptes bancaires. L'objectif principal est de maîtriser les différents modes d'exposition d'une API sous Spring Boot, en combinant les approches REST classiques, les standards HATEOAS et le langage de requête GraphQL.

## 2. Stack Technologique
*   **Backend** : Spring Boot 3, Spring Data JPA
*   **Base de données** : H2 Database (In-memory)
*   **APIs** : REST (@RestController), Spring Data REST, GraphQL
*   **Documentation** : Swagger UI / OpenAPI 3
*   **Tests** : Postman, GraphiQL

---

## 3. Architecture et Persistance des Données

### a. Initialisation des données
Au démarrage, l'application utilise un `CommandLineRunner` pour injecter automatiquement 10 comptes bancaires de test dans la base H2, avec des types et des soldes générés aléatoirement.

![Code Initialisation](screenshots/01-initialization-code.png)
*Capture 1 : Utilisation du pattern Builder pour l'insertion des données initiales.*

### b. Consultation de la base H2
La console H2 permet de vérifier que les données ont bien été persistées avec leurs identifiants uniques (UUID).

![Base H2](screenshots/02-h2-database.png)
*Capture 2 : Vue de la table BANK_ACCOUNT via la console H2.*

---

## 4. Web Services REST Classiques
Nous avons implémenté un `AccountRestController` pour exposer manuellement les ressources.

![Code Controller](screenshots/03-controller-rest-code.png)
*Capture 3 : Implémentation des endpoints GET pour l'accès aux comptes.*

### Test des Endpoints
*   **Liste des comptes** : `http://localhost:8081/bankAccounts`
*   **Détail d'un compte** : `http://localhost:8081/bankAccounts/{id}`

![JSON REST](screenshots/04-rest-list-accounts.png)
*Capture 4 : Réponse JSON standard de la liste des comptes.*

---

## 5. Spring Data REST & HATEOAS
En utilisant Spring Data REST, les ressources sont exposées selon le modèle de maturité de Richardson (Niveau 3), incluant des liens hypermédias.

### a. Format HATEOAS
![HATEOAS](screenshots/09-hateoas-format.png)
*Capture 5 : Format de réponse enrichi avec l'objet `_embedded` et les liens `_links`.*

### b. Recherche et Projections
L'API permet d'effectuer des recherches filtrées (ex: par type de compte) et d'appliquer des projections pour limiter les champs retournés.

![Projection](screenshots/11-projection-test.png)
*Capture 6 : Test de l'application d'une projection personnalisée.*

---

## 6. Documentation Swagger UI
L'intégration de Swagger (OpenAPI) permet de générer une documentation interactive complète facilitant la découverte et le test de l'API.

![Swagger UI](screenshots/08-swagger-ui.png)
*Capture 7 : Interface Swagger UI exposant tous les services REST.*

---

## 7. API GraphQL
Une interface GraphQL a été mise en place pour offrir plus de flexibilité aux clients, leur permettant de choisir précisément les champs à récupérer.

### a. Requêtes (Queries)
![GraphQL Query](screenshots/12-graphql-query-simple.png)
*Capture 8 : Requête GraphQL demandant uniquement les IDs et les soldes.*

### b. Mutations
![GraphQL Mutation](screenshots/13-graphql-mutation.png)
*Capture 9 : Création d'un nouveau compte via une mutation GraphQL.*

### c. Relations Clients-Comptes
GraphQL facilite la récupération de données liées (Un client et ses comptes) en une seule requête.

![GraphQL Relations](screenshots/15-graphql-relationships.png)
*Capture 10 : Requête hiérarchique Customers -> BankAccounts.*

---

## 8. Tests avec Postman
Nous avons validé les opérations de mise à jour (PUT) et de suppression (DELETE) via Postman pour assurer le bon fonctionnement du CRUD.

![Postman PUT](screenshots/07-postman-update-put.PNG)
*Capture 11 : Mise à jour de la devise d'un compte spécifique.*

---

## 9. Conclusion
Ce projet a permis de mettre en évidence la puissance de Spring Boot pour la création de microservices. La coexistence de REST et GraphQL offre une solution robuste et flexible, répondant aux besoins variés des consommateurs d'API modernes.
