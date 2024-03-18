Un utilisateur doit être amené à pouvoir consulter et modifier son profil à condiftion d'être authentifié.
**Le problème principale que nous rencontrons actuellement est l'authentification depuis l'application.** Néanmoins, des tests nous ont permis de vérifier que ces fonctionnalités fonctionnent correctement; mais sans authentification par token, elles sont vulnérables à de graves problèmes de sécurité.

L'accès à ces fonctionnalités est possible grâce l'utilisation de react-

# Consulter son profil
La consultation du profil se base sur ApolloClient (donc une requête GraphQL) et le stockage des données dans CosmoDB pour récupérer les données.
Voici un diagramme (simplifié, qui suppose que l'utilisateur est bien authentifié) pour détailler le processus côté frontend:
```mermaid
sequenceDiagram
    User->>+router: Veut consulter son profil
    router->>+ ProfileScreen: render()
    ProfileScreen-->>router: S'affiche
    router-->>-User: Page visible
    ProfileScreen->>+backend: getUserByID()
    ProfileScreen->>ProfileScreen: Re-render (loading)
    backend->>-ProfileScreen: Réponse
    ProfileScreen->>ProfileScreen: Re-render (info user)
    ProfileScreen-->-User: Page contient données user
```


![image](https://github.com/Obsywon/Escapade/assets/86168898/ddd07c75-2534-412f-b7e8-8d0d73fde5f7)


ApolloClient permet de mettre en cache les données reçues, ce qui permet de réduire la quantité de requête -- mais ne garantie pas que les données affichées soient encore d'actualité. Nous avons expérimenté et choisis d'utiliser une méthode de caching qui garde les données précédentes le temps de faire une nouvelle requête.



Le problème d'actualisation des données provient surtout du fonctionnement de React Native. En effet, une fois que l'écran est instantié, il n'est pas mis à jour (ce qui pose problème après modification du profil). Pour corriger cela, nous pouvons vérifier si cet écran est de nouveau "affiché" pour relancé les requêtes.

# Modifier son profil
La modification du profil fonctionne de la même manière que la consultation :  ApolloClient (donc une requête GraphQL) et stockage des données dans CosmoDB pour mettre à jour les données. La stratégie de caching choisie est différente, puisqu'elle n'utilise aucun cache, et l'écran s'instancie à chaque nouvelle consultation. Cela permet de garantir des données à jour lorsqu'un utilisateur veut modifier quelque chose.

Voici un diagramme d'activité simplifié expliquant le cas où la modification du profile est un succès : 
![image](https://github.com/Obsywon/Escapade/assets/86168898/0609325f-4e9b-43e5-a4d0-efae2045a113)
