# Architecture Backend (Controller, Service, Repository)

## Couche Controller
Afin de structurer au mieux notre projet, nous avons décider de séparer notre code source en 3 couches. Nous allons commencer par présenter la couche Controller. Elle permet de router les requêtes HTTPs envoyés par le frontend.

## Couche Service
La couche Service regroupe la logique métier de notre application. Lorsqu'une requête est envoyé par le frontend, le Controller va la réceptionner et exécuter le code adéquat en utilisant la couche Service.  

## Couche Repository
La couche Repository permet de communiquer avec notre base de donnée. C'est donc une couche DAL (data acces layer) qui est utilisé par les différents Services.