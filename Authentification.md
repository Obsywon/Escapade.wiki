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


## Diagramme Cas d'utilisation

### Utilisateur

<img width="331" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/e6b08066-f72e-43f5-8ce2-d7e4b04f1515"> 
<img width="332" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/11376565-e475-4b95-b861-0de149850380">

### Parcours / voyage

<img width="244" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/63fc0cf8-4cc3-4707-b439-d2b6d0e6a605"> 
<img width="329" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/35377f6f-3ce7-4bd4-a003-312e54cd7941"> 
<img width="418" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/317686fe-153d-4591-b2da-bcb19e997104">

<img width="769" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/09230f0d-7b1c-4c11-949e-3421f57e6d77">

### Poste

<img width="407" alt="image" src="https://github.com/Obsywon/Escapade/assets/75126396/806c6177-26f6-4f3b-99ea-155c39604ead">

## Schéma Inscription

![Insc](https://github.com/Obsywon/Escapade/assets/78207168/89a7e0b1-c3c7-4ce5-8e23-e2a0a188dc48)

## Diagramme de séquence Inscription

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
**Descriptif:**

* Le client envoie une requête d'inscription avec les données de l'utilisateur à UserMutation.
* UserMutation utilise la méthode RegisterUserAsync de UserRepository pour enregistrer l'utilisateur en fournissant les informations telles que le nom, le prénom, l'e-mail, le mot de passe et la date de naissance.
* UserRepository utilise FirebaseAuth pour créer un nouvel utilisateur dans Firebase en appelant CreateUserAsync avec les informations fournies telles que le nom complet, l'e-mail, le mot de passe et la vérification de l'e-mail.
* Si l'utilisateur est créé avec succès dans Firebase, FirebaseAuth renvoie l'utilisateur Firebase à UserRepository.
* Ensuite, UserRepository crée un nouvel utilisateur dans la base de données de l'application en appelant CreateAsync avec les informations de l'utilisateur.
* Si l'utilisateur est enregistré avec succès dans la base de données de l'application, UserRepository répond à UserMutation avec une réponse d'inscription réussie (UserRegistrationSuccessResponse).
* Sinon, s'il y a une erreur lors de l'enregistrement de l'utilisateur dans la base de données de l'application, UserRepository répond à UserMutation avec une réponse d'échec d'inscription (UserRegistrationErrorResponse).
* Enfin, UserMutation répond au client avec une réponse d'inscription, que ce soit une réponse d'inscription réussie ou un message d'erreur d'inscription.

## Schéma Connexion
![Blank diagram](https://github.com/Obsywon/Escapade/assets/78207168/f4cba349-6041-4d1a-88cf-03be77dc6b35)

## Diagramme de séquence Connexion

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
**Descripif :**

* Le client envoie une requête de connexion avec les identifiants de l'utilisateur à UserMutation.
* UserMutation utilise la méthode VerifyFirebaseToken de Utils pour vérifier le jeton Firebase à l'aide de httpContextAccessor.
* Une fois que le jeton Firebase est vérifié, Utils utilise FirebaseAuth pour vérifier le jeton d'identification en appelant VerifyIdTokenAsync(token).
* Si le jeton Firebase est valide, FirebaseAuth renvoie le jeton Firebase à Utils.
* Ensuite, Utils utilise UserRepository pour rechercher l'utilisateur dans la base de données en appelant GetUserByEmailAsync(email).
* Si l'utilisateur est trouvé, UserRepository répond à UserMutation avec une réponse de connexion réussie (UserAuthenticationSuccessResponse).
* Sinon, si l'utilisateur n'est pas trouvé ou s'il y a une erreur, UserRepository répond à UserMutation avec une réponse d'échec de connexion (UserAuthenticationErrorResponse).
* Enfin, UserMutation répond au client avec une réponse de connexion, que ce soit une réponse de connexion réussie ou un message d'erreur de connexion.

## Diagramme de séquence d'authentification

```mermaid
sequenceDiagram
    participant Client
    participant UserMutation
    participant UserService
    participant FirebaseAuth

    Client->>+UserMutation: Requête d'authentification avec email et mot de passe
    UserMutation->>+UserService: AuthenticateUserWithEmailPassword(email, password)
    UserService->>+FirebaseAuth: VerifyUser(email, password)
    FirebaseAuth-->>-UserService: Résultat de l'authentification
    alt Authentification réussie
        UserService->>UserService: GetUserByEmail(email)
        UserService-->>-UserMutation: Utilisateur authentifié
        UserMutation-->>Client: Réponse de succès avec l'utilisateur authentifié
    else Authentification échouée
        UserMutation-->>-Client: Réponse d'échec d'authentification
    end   
```
**Dans ce diagramme :  processus général d'authentification d'un utilisateur dans le système**

* Le client envoie une requête d'authentification avec l'email et le mot de passe à UserMutation.
* UserMutation transmet cette demande à UserService.
* UserService utilise le service d'authentification Firebase (FirebaseAuth) pour vérifier l'utilisateur avec l'email et le mot de passe fournis.
* Si l'authentification réussit, UserService récupère les informations de l'utilisateur à partir de la base de données.
* Enfin, UserMutation répond au client avec succès et retourne les informations de l'utilisateur authentifié. Sinon, il répond avec un échec d'authentification.

## Diagramme de séquence Mise à jour informations utilisateur

```mermaid
sequenceDiagram
    participant Client
    participant UserMutation
    participant UserRepository
    participant Utils

    Client->>+UserMutation: Requête de mise à jour des informations utilisateur
    UserMutation->>+Utils: VerifyFirebaseToken(httpContextAccessor)
    Utils->>-UserRepository: GetByIdAsync(userId)
    UserRepository-->>Utils: User
    UserMutation->>+UserRepository: UpdateAsync(user)
    UserRepository-->>-UserMutation: UserUpdated
    UserMutation-->>-Client: Réponse de succès

```

**Descriptif :** 
* L'utilisateur envoie une requête de mise à jour des informations utilisateur à UserMutation.
* UserMutation utilise la méthode VerifyFirebaseToken de Utils pour vérifier le jeton Firebase à l'aide de httpContextAccessor.
* Utils utilise UserRepository pour récupérer l'utilisateur à mettre à jour en appelant GetByIdAsync avec l'identifiant de l'utilisateur (userId).
* UserRepository retourne l'utilisateur trouvé à Utils.
* UserMutation utilise UserRepository pour mettre à jour les informations de l'utilisateur en appelant UpdateAsync avec l'utilisateur mis à jour.
* Une fois que l'utilisateur est mis à jour avec succès dans la base de données de l'application, UserRepository renvoie une confirmation de réussite à UserMutation.
* UserMutation renvoie une réponse de succès au client, indiquant que les informations utilisateur ont été mises à jour avec succès.

## Diagramme de séquence Suppression d'un post par l'utilisateur

```mermaid
sequenceDiagram
    participant Client
    participant PostMutation
    participant UserService
    participant Utils

    Client->>+PostMutation: Requête de suppression d'un post
    PostMutation->>+Utils: VerifyFirebaseToken(httpContextAccessor)
    Utils->>+UserService: GetByIdAsync(userId)
    UserService-->>-Utils: User
    alt Utilisateur trouvé
        PostMutation->>+UserService: DeletePostAsync(userId, postId)
        UserService-->>-PostMutation: PostDeleted
        PostMutation-->>Client: Réponse de succès
    else else
        PostMutation-->>-Client: Utilisateur non trouvé
    end
```

**Descriptif :**
* Le client envoie une requête de suppression d'un post à PostMutation.
* PostMutation utilise la méthode VerifyFirebaseToken de Utils pour vérifier le jeton Firebase à l'aide de httpContextAccessor.
* Utils utilise UserService pour récupérer l'utilisateur à l'aide de GetByIdAsync avec l'identifiant de l'utilisateur (userId).
* Si l'utilisateur est trouvé, UserService procède à la suppression du post en appelant DeletePostAsync avec les identifiants de l'utilisateur et du post (userId, postId).
* Une fois que le post est supprimé avec succès, UserService renvoie une confirmation de suppression à PostMutation.
* PostMutation renvoie une réponse de succès au client, indiquant que le post a été supprimé avec succès.
* Si l'utilisateur n'est pas trouvé, PostMutation renvoie un message d'erreur au client indiquant que l'utilisateur n'a pas été trouvé.

