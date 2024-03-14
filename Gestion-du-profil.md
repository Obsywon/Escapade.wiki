Un utilisateur doit être amené à pouvoir consulter et modifier son profil à condiftion d'être authentifié.
**Le problème principale que nous rencontrons actuellement est l'authentification depuis l'application.** Néanmoins, des tests nous ont permis de vérifier que ces fonctionnalités fonctionnent correctement; mais sans authentification par token, elles sont vulnérables à de graves problèmes de sécurité.

# Consulter son profil
La consultation du profil se base sur ApolloClient (donc une requête GraphQL) et le stockage des données dans CosmoDB pour récupérer les données. ApolloClient permet de mettre en cache les données reçues, ce qui permet de réduire la quantité de requête -- mais ne garantie pas que les données affichées soient encore d'actualité. Nous avons expérimenté et choisis d'utiliser une méthode de caching qui garde les données précédentes le temps de faire une nouvelle requête.

Le problème d'actualisation des données provient surtout du fonctionnement de React Native. En effet, une fois que l'écran est instantié, il n'est pas mis à jour (ce qui pose problème après modification du profil). Pour corriger cela, nous pouvons vérifier si cet écran est de nouveau "affiché" pour relancé les requêtes.

# Modifier son profil
La modification du profil fonctionne de la même manière que la consultation :  ApolloClient (donc une requête GraphQL) et stockage des données dans CosmoDB pour mettre à jour les données. La stratégie de caching choisie est différente, puisqu'elle n'utilise aucun cache, et l'écran s'instancie à chaque nouvelle consultation. Cela permet de garantir des données à jour lorsqu'un utilisateur veut modifier quelque chose.

Ces deux fonctionnalités sont indépendantes par design. 