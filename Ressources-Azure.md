# Architecture des Ressources dans Azure

Nous avons décider de structurer nos ressources en 3 Groupe de ressources que nous allons détailler en dessous.

## Ressource groupe APIM
L'APIM (API Management) est une couche supplémentaire permettant de gérer la création, la publication et la gestion d'API de manière centralisée. Il offre des fonctionnalités de sécurité, de gestion du cycle de vie, d'analyse, et un portail développeur pour simplifier l'utilisation des API.

## Ressource groupe Espace de travail Log Analytics
Azure Log Analytics permet la collecte, la recherche et l'analyse des logs générés par diverses ressources Azure. Cela facilite la détection des anomalies ainsi que la résolution des problèmes au sein des application Azure. 

## Ressource groupe général
- Base de donnée CosmoDB NoSql (BDD documents en Json.)
- Azure Function (Service serverless qui permet d'exécuter du code, dans notre application nous utilisons un HTTP Trigger)
- Application Insight (Service de surveillance et de diagnostic pour les applications web.)
- Plan App Service (Il s'agit d'un plan d'hébergement pour les applications web dans Azure. Il permet de déployer et de gérer des applications web, des API, et des applications mobiles.)

# Schéma

<img src="https://github.com/Obsywon/Escapade/assets/78207168/69bd5d98-7bab-46b0-9ce8-41d0d1ce89f5" alt="Schéma des ressources Azure" width="490" height="675">


# Source 

https://learn.microsoft.com/fr-fr/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations