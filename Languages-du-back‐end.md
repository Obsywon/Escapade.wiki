# NodeJS et C#

Au début de notre projet, nous avons hésité sur le langage à utiliser pour la partie back-end entre C# et NodeJS. En effet, comme l'utilisation de React nous était imposé pour la partie front, nous avons pensé qu'écrire notre back en TypeScript aurait pu faciliter la communication entre le front et le back end. D'un autre côté, la mise en place d'un back serverless à l'aide d'Azure Function nous était aussi conseillé. C# et Azure étant deux technologies développées par Microsoft, il y a beaucoup plus de documentation disponible indiquant comment les utiliser de manière complémentaire que pour NodeJS et Azure. 

# Tentatives en NodeJS

Pour le côté back, il nous était aussi conseillé de mettre en place une API GraphQL. Après plusieurs recherches, nous avons vu que la technologie la plus couramment utilisée pour faire le lien entre NodeJS et GraphQL est Apollo Server. Apollo permet de déployer un serveur compatible avec GraphQL et facilite donc sa mise en place. Il existe une documentation assez claire sur comment intégrer Apollo au sein d'un projet Nodejs. De même, il existe aussi des ressources pour intégrer Azure Function à un projet Nodejs. Cependant, nous nous sommes rendus compte qu'il y a beaucoup moins de documentation sur la manière d'intégrer à la fois GraphQL et Azure Function au sein d'un même projet Nodejs.

Au vu de la documentation disponible en C#, nous avons donc choisi de nous orienter plutôt vers ce langage de programmation pour le back end.

# Sources

https://www.apollographql.com/docs/apollo-server/
