# Une solution actuelle pour l'authentification.

Nous avons effectué des recherches approfondies et identifié plusieurs solutions potentielles, parmi lesquelles Identity Server, Firebase, Azure Id, et la création d'un token JWT directement via le code source.

Identity Server, Firebase, et Azure Id utilisent des technologies modernes et reconnues dans le domaine de l'authentification, notamment OAuth2 et le protocole OpenID Connect.

Suite à une période de réflexion et de concertation au sein de notre groupe, nous avons décidé d'opter pour Firebase et de déléguer ainsi le processus d'authentification à cette plateforme.


# Problème avec HotChocolate & Azure Function

Nous avons rencontré des difficultés lors de la mise en place de l'authentification des requêtes de l'API GraphQL utilisant HotChocolate et notre fonction Azure. Plus précisément, bien que les méthodes (Query et Mutation) soient gérées avec une annotation [Authorize] dans HotChocolate, nous avons éprouvé des difficultés à authentifier correctement un utilisateur. Malgré la génération d'un token valide grâce à Firebase, lorsqu'il est passé dans l'en-tête d'une requête GraphQL, l'utilisateur est signalé comme non authentifié. 

Il nous était uniquement possible de sécuriser l'endpoint de notre API, c'est-à-dire /api/graphql. Dans ce cas, l'authentification fonctionne correctement, mais si un utilisateur peut accéder à cet endpoint, alors, étant donné que l'authentification et les règles d'autorisation ne fonctionnent pas sur nos requêtes GraphQL, l'utilisateur a accès à toutes les méthodes disponibles, posant évidemment de nombreux problèmes. Étant donné que ces solutions sont relativement récentes et qu'il manque un peu de documentation, surtout pour l'implémentation de l'authentification de HotChocolate avec les fonctions Azure, nous avons décidé de ne pas poursuivre dans cette voie et d'explorer d'autres solutions.

## Test avec HotChocoalte & ASP .net core

Après des recherches approfondies, nous avons constaté que l'authentification fonctionne correctement avec un projet ASP.NET Core et HotChocolate. Vous pouvez consulter un exemple ici :

https://github.com/SingletonSean/graphql-demo-net

## Test avec Azure Function & Rest API 

De même, l'authentification a été fructueuse avec un projet .NET Azure Function et une API REST. Vous pouvez trouver un exemple ici :

https://github.com/SingletonSean/bugporter