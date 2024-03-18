# API Rest


## La gestion des Users
Dans le contexte de l'API Rest, la gestion des utilisateurs (Users) implique la création, la modification, la récupération et la suppression d'entités liées aux utilisateurs au sein du système. Ces opérations peuvent inclure l'inscription de nouveaux utilisateurs, la mise à jour de leurs informations, la récupération de détails spécifiques, et la désactivation de comptes.

Les endpoints de l'API associés à la gestion des utilisateurs sont conformes aux principes RESTful, avec des URL et des méthodes HTTP spécifiques pour chaque opération. Par exemple, l'ajout d'un nouvel utilisateur utilise la méthode HTTP POST sur l'URL /api/users, tandis que la récupération des détails d'un utilisateur spécifique utilise la méthode HTTP GET sur l'URL /users/{id}.

## Swagger
Par la suite, nous avons décidé d'ajouter Swagger à notre API. L'avantage de Swagger réside dans sa capacité à générer une documentation interactive appelée Swagger UI disponible via l'url /api/swagger/ui. Cette interface nous permet de visualiser et de tester les différentes fonctionnalités de l'API directement depuis le navigateur. 

## Suppression de l'API Rest du projet
Nous avons finalement décider de migrer notre API sur une API GraphQL. L'API Rest a donc été totalement supprimé du projet.