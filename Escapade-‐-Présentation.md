# Escapade
L'application Escapade utilise votre GPS pour vous faire découvrir les lieux qui vous entourent!

## Aspects techniques
### Idées

Notre backend tourne totalement sur Azure en Serverless; cela permet de faire correspondre nos frais d'hébergement à notre besoin réel. 
Notre architecture en 3 couches aura quelques spécificités : 
* Couche contrôleur en GraphQL, pour limiter les quantités de données à transmettre sur le réseau et router les requêtes,
* Couche service pour permettre d'effectuer des opérations sur nos objets métiers,
* 
* Persistence: CosmoDB en NoSQL pour permettre une certaine flexibilité dans les entités,

L'application tourne sur React Native et est prévue pour fonctionner sur des smartphones Android. Le support iOs est possible mais pas prévue.
Les composants de l'interface proviennent majoritairement de [React Native Paper](https://reactnativepaper.com/), et le routing se base sur [React Navigation](https://reactnavigation.org/).
