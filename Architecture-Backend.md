# Architecture Backend (Controller, Service, Repository)
![Archi](https://github.com/Obsywon/Escapade/assets/78207168/5724274b-58e4-4038-83fa-9621a6306cb5)

![Archi](https://github.com/Obsywon/Escapade/assets/78207168/d98b99b7-54ba-45b2-9e9a-9a3ae7004dcb)

## Couche Controller
Afin de structurer de manière optimale notre projet, nous avons décidé de le diviser en trois couches distinctes. Commençons par présenter la couche Contrôleur. Elle joue un rôle essentiel dans le routage des requêtes HTTP émises par le frontend.

## Couche Service
La couche Service regroupe la logique métier de notre application. Lorsqu'une requête est transmise par le frontend, le Contrôleur la réceptionne et exécute le code approprié en utilisant la couche Service. Cette dernière contient les opérations métier, la gestion des règles de l'application et la coordination des actions entre le Contrôleur et le Repository.  

## Couche Repository
La couche Repository est responsable de la communication avec notre base de données. Il s'agit d'une couche DAL (Data Access Layer) utilisée par les différents Services. Les Repositories offrent une abstraction de la logique de persistance, permettant aux Services de manipuler les données sans se soucier des détails spécifiques à la source de données.

# Accès aux donnés

## Entity Framework Core
Pour optimiser la gestion des données au sein de notre application, nous avons judicieusement sélectionné Entity Framework Core. En tant qu'ORM (Object-Relational Mapper), il simplifie l'interaction avec les bases de données relationnelles en permettant aux développeurs de travailler avec des objets plutôt qu'avec des requêtes SQL directes. L'utilisation d'Entity Framework Core facilite grandement la mise en place de la couche Repository en automatisant de nombreuses tâches liées à l'accès et à la manipulation des données. Cette approche renforce considérablement la modularité et la maintenabilité de notre architecture backend.

## La base de donnée CosmosDB
Dans le contexte de notre projet basé sur le cloud, plus précisément dans Azure, le choix de la base de données était crucial. Initialement familiarisés avec SQL Server, nous avons envisagé cette option. Cependant, à la suggestion de notre enseignant, nous avons entrepris des recherches approfondies sur CosmosDB.

CosmosDB s'est révélée être une base de données documentaire, stockant les données au format JSON. Ce choix nous a permis d'explorer et d'élargir nos connaissances dans le domaine. Bien que nous ayons envisagé SQL Server en raison de notre familiarité avec cette technologie, CosmosDB s'est avérée être une solution pertinente pour notre projet basé sur le cloud, offrant une approche documentaire flexible et adaptée à nos besoins évolutifs.

## EF Core et CosmoDB
L'utilisation conjointe d'Entity Framework Core et de CosmosDB dans notre architecture renforce notre capacité à gérer efficacement les données, en combinant les avantages d'un ORM bien établi avec la flexibilité d'une base de données documentaire dans le cloud. Cette combinaison offre une solution complète, alignée sur nos besoins spécifiques et notre environnement technologique Azure.

# Schéma

<img src="https://github.com/Obsywon/Escapade/assets/78207168/ad784631-7c95-4ec3-8137-8836ffa67796" alt="Architecture Backend" width="450" height="800">

# Source 

https://medium.com/@harrison.childs/serverless-crud-app-with-azure-functions-cosmos-db-and-ef-core-part-1-610d2369c9a

https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cfunctionsv2&pivots=programming-language-csharp

https://learn.microsoft.com/fr-fr/azure/api-management/import-function-app-as-api

https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio