# Une solution actuelle pour l'authentification : Firebase

Nous avons effectué des recherches approfondies et identifié plusieurs solutions potentielles, parmi lesquelles Identity Server, Firebase, Azure Id, et la création d'un token JWT directement via le code source.

Identity Server, Firebase, et Azure Id utilisent des technologies modernes et reconnues dans le domaine de l'authentification, notamment OAuth2 et le protocole OpenID Connect.

Suite à une période de réflexion et de concertation au sein de notre groupe, nous avons décidé d'opter pour Firebase et de déléguer ainsi le processus d'authentification à cette plateforme.

## Implémentation

L'inscription se fait en émettant une requête GraphQL d'inscription vers le serveur. Le serveur se charge ensuite d'inscrire l'utilisateur dans Firebase puis d'enregistrer ses données dans CosmoDB. 

L'authentification se fait par le biais de Firebase; l'utilisateur s'authentifie avec son adresse e-mail et son mot de passe et Firebase retourne un JWT Token. Le token est ensuite utilisé par ApolloClient (côté utilisateur) pour pouvoir interagir avec le backend. Celui-ci vérifie ces tokens en interagissant avec Firebase.

## Problème rencontré

Nous avons rapidement pu constater que l'authentification fonctionne lorsque nous ajoutions un jeton d'authentification dans le header Authorization manuellement via l'interface fourni par BananaCakePop pour créer des requêtes GraphQL. Les requêtes qui nécessitent l'authentification fonctionnent et rejettent les autres. 
Le problème survient lorsque nous avons voulu implémenter cette méthode dans l'application React Native, en insérant le token dans le contexte (et donc, le header Authorization) d'ApolloClient. Nous rencontrons aussi des difficultés pour débugger ces requêtes : les outils de debuggage (DevTools proposés par React Native, add-on proposés par Apollo) ne permettent pas à récupérer les requêtes émises; seuls les réponses (les erreurs) y sont visibles. Celles-ci ne sont pas assez explicites. Côté serveur, il est possible d'afficher le token envoyé seulement lorsque l'interface BananaCakePop est utilisée, et Firebase permet bien d'authentifié l'utilisateur qui fait la requête.

## Solution
Pour trouver une solution et accéder aux requêtes émises par ApolloClient, nous avons choisis de développer localement une petite application web avec les mêmes paramètres et dépendances. Grâce à cela, nous nous sommes rendus compte que le problème venait de la manière dont nous ajoutions l'objet qui contient le header au constructeur du client. En effet, cet objet écrasait l'URI destinataire en le remplaçant par celui par défaut, qui ne correspondait pas à l'URL du serveur en production ou local. A partir de cela, il a été assez facile de corriger notre erreur. L'authentification fonctionne.


# Authentification problématique avec HotChocolate & Azure Function

Nous avons rencontré des difficultés lors de la mise en place de l'authentification des requêtes de l'API GraphQL utilisant HotChocolate et notre fonction Azure. Plus précisément, bien que les méthodes (Query et Mutation) soient gérées avec une annotation [Authorize] dans HotChocolate, nous avons éprouvé des difficultés à authentifier correctement un utilisateur. Malgré la génération d'un token valide grâce à Firebase, lorsqu'il est passé dans l'en-tête d'une requête GraphQL, l'utilisateur est signalé comme non authentifié. 

Il nous était uniquement possible de sécuriser l'endpoint de notre API, c'est-à-dire /api/graphql. Dans ce cas, l'authentification fonctionne correctement, mais si un utilisateur peut accéder à cet endpoint, alors, étant donné que l'authentification et les règles d'autorisation ne fonctionnent pas sur nos requêtes GraphQL, l'utilisateur a accès à toutes les méthodes disponibles, posant évidemment de nombreux problèmes. Étant donné que ces solutions sont relativement récentes et qu'il manque un peu de documentation, surtout pour l'implémentation de l'authentification de HotChocolate avec les fonctions Azure, nous avons décidé de ne pas poursuivre dans cette voie et d'explorer d'autres solutions.

## Test avec HotChocoalte & ASP .net core

Après des recherches approfondies, nous avons constaté que l'authentification fonctionne correctement avec un projet ASP.NET Core et HotChocolate. Vous pouvez consulter un exemple ici :

https://github.com/SingletonSean/graphql-demo-net

## Test avec Azure Function & Rest API 

De même, l'authentification a été fructueuse avec un projet .NET Azure Function et une API REST. Vous pouvez trouver un exemple ici :

https://github.com/SingletonSean/bugporter

# Schéma Inscription

![Insc](https://github.com/Obsywon/Escapade/assets/78207168/89a7e0b1-c3c7-4ce5-8e23-e2a0a188dc48)

# Diagramme séquence Inscription
```mermaid
sequenceDiagram
    participant Client
    participant UserMutation
    participant UserRepository
    participant FirebaseAuth

    Client->>+UserMutation: Requête d'inscription avec données utilisateur
    UserMutation->>+UserRepository: RegisterUserAsync(name, lastName, email, password, birthDate)
    UserRepository->>+FirebaseAuth: CreateUserAsync(displayName, email, password, emailVerified)
    FirebaseAuth-->>-UserRepository: FirebaseUser
    alt Utilisateur enregistré avec succès
        UserRepository->>UserRepository: CreateAsync(newUser)
        UserRepository-->>UserMutation: UserRegistrationSuccessResponse
    else else
        UserRepository-->>-UserMutation: UserRegistrationErrorResponse
    end
    UserMutation-->>-Client: RegistrationResponse

```

# Schéma Connexion
![Blank diagram](https://github.com/Obsywon/Escapade/assets/78207168/f4cba349-6041-4d1a-88cf-03be77dc6b35)

# Diagramme séquence Connexion
```mermaid
sequenceDiagram
    participant Client
    participant UserMutation
    participant UserRepository
    participant Utils

    Client->>+UserMutation: Requête de connexion avec identifiants utilisateur
    UserMutation->>+Utils: VerifyFirebaseToken(httpContextAccessor)
    Utils->>+FirebaseAuth: VerifyIdTokenAsync(token)
    FirebaseAuth-->>-Utils: FirebaseToken
    alt Token Firebase valide
        Utils->>-UserRepository: GetUserByEmailAsync(email)
        UserRepository-->>UserMutation: UserAuthenticationSuccessResponse
    else else
        UserRepository-->>UserMutation: UserAuthenticationErrorResponse
    end
    UserMutation-->>-Client: LoginResponse
```



    



