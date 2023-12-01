# Présentation de GraphQL

## Query
En GraphQL, une "Query" est une opération utilisée pour récupérer des données côté serveur. Elle ressemble à une requête de lecture dans le contexte des bases de données traditionnelles. Les "Queries" permettent de spécifier les données exactes que l'on souhaite récupérer et leur structure, évitant ainsi de rapatrier des données inutiles. Les "Queries" sont exécutées de manière côté serveur et renvoient les résultats demandés au client.

## Mutation
À la différence des "Queries", les "Mutations" sont utilisées pour effectuer des modifications côté serveur, telles que la création, la mise à jour ou la suppression de données. Les "Mutations" sont l'équivalent des opérations de modification dans les bases de données traditionnelles. Elles permettent au client de spécifier les changements souhaités dans les données et sont exécutées côté serveur, renvoyant souvent un résultat pour indiquer le succès ou l'échec de l'opération.

## Pourquoi ce choix
Nous avons choisi d'adopter une architecture basée sur GraphQL pour plusieurs raisons significatives. Tout d'abord, cette approche gagne en popularité de manière exponentielle, devenant une norme de facto dans le développement d'API. GraphQL est largement adopté par de nombreux projets, témoignant de sa robustesse et de sa flexibilité.

En optant pour GraphQL, nous avons également saisi l'opportunité d'explorer une ressource innovante, enrichissante sur le plan technique. Cette démarche nous permet d'élargir nos compétences en travaillant avec une technologie émergente et en appréhendant les avantages qu'elle peut offrir.

Enfin, les performances des API GraphQL constituent un autre motif essentiel de notre choix. La nature flexible de GraphQL permet de récupérer précisément les données nécessaires, éliminant ainsi les surcharges d'informations souvent associées aux requêtes REST traditionnelles. Cette optimisation contribue à une expérience utilisateur plus fluide et à des performances système améliorées, renforçant ainsi notre engagement envers l'efficacité et la réactivité de notre application.

# L'implémentation de GraphQL dans notre projet

## La partie Frontend
Concernant le frontend, étant donné que nous utilisons React Native, nos recherches nous ont conduits à découvrir Apollo Client, une solution robuste pour implémenter et simplifier l'utilisation de GraphQL du côté client.

## Les problèmes rencontrés
Notre exploration initiale de GraphQL a commencé par des recherches approfondies, étant donné notre manque de familiarité avec cette technologie. Nous avons rencontré des difficultés initiales pour trouver des bibliothèques adaptées aux Azure Functions. En effet, de nombreux tutoriels et explications se concentrent sur ASP.NET Core, mais nous avions besoin de solutions compatibles avec les Azure Functions.

Après plusieurs investigations, nous avons présélectionné deux bibliothèques, GraphQL .NET et HotChocolate. La première, téléchargée par un grand nombre d'utilisateurs (plus de 20 millions), et la seconde, moins téléchargée (moins d'un million), mais bénéficiant d'une documentation et de tutoriels plus abondants. Après des discussions avec notre enseignant, il est apparu que les deux options étaient solides. Nous avons finalement opté pour HotChocolate pour la gestion de notre API GraphQL.

## Utilisation de l'API Rest existante
Nous avons découvert qu'il était possible de réutiliser une API Rest déjà existante en l'intégrant à un schéma GraphQL. Les endpoints de l'API Rest sont ainsi réutilisés et surmontés par une couche d'abstraction supplémentaire, notre API GraphQL avec son unique endpoint.

Dans notre cas, l'API Rest comprend les endpoints pour les opérations CRUD des utilisateurs. Ainsi, l'intégrer ou la recréer manuellement avec les requêtes Query et Mutation de GraphQL ne prendrait pas beaucoup plus de temps. Cependant, pour des API plus complexes, cette approche serait encore plus avantageuse.

Bien que cette solution soit pratique, elle reste une découverte enrichissante que nous sommes ravis d'avoir mise en œuvre.


# Source

https://chillicream.com/docs/hotchocolate/v13/fetching-data/fetching-from-rest

https://learn.microsoft.com/en-us/azure/api-management/graphql-api?tabs=portal