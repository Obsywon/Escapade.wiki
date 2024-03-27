#Fonctionnement de l'application

## Les différentes fonctionnalités 

L'utilisateur n'a accès aux différentes fonctionnalités de l'application qu'une fois qu'il est connecté. Suite à cela il peut entreprendre les actions suivantes : 

-Inscription : Evidemment, avant de pouvoir effectuer toute action, l'utilisateur doit s'enregistrer. Pour cela il doit renseigné son adresse mail, son nom, son prénom, son âge et son genre.

-Paramétrer un circuit : Un circuit par défaut constitué de 5 lieux dans un périmètre de 500m est déjà proposé à l'utilisateur lors du lancement de l'application. Cependant, l'utilisateur a la possibilité de modifier ces paramètres pour créer un circuit personnalisé.

-Navigation : L'utilisateur peut passer en mode navigation quand il le souhaite. L'application va alors le renvoyer vers Google Map où son circuit sera affiché.

-Ajouter un lieu : Si au cours d'une ballade l'utilisateur rencontre un lieu qu'il estime digne d'apparaître dans l'application il a alors la possibilité de le soumettre via une page consacrée à l'ajout des lieux. L'utilisateur devra alors renseigner les coordonnées du lieu, soit en sélectionnant les coordonnées où il se trouve, soit en les saisissant manuellement sur une carte, ainsi qu'associer une photo. Si le lieu est valide il sera rajouté dans la base de données.

-Modifier son compte : L'utilisateur peut a tout moment modifier ses informations via une page dédiée à la modification du compte utilisateur.

![image](https://github.com/Obsywon/Escapade/assets/81462334/6dca19cc-ede0-42b3-b235-f987217fb38f)

## Fonctionnement détaillé

```mermaid
flowchart TD
    A( ) --> |Application started| B(Welcome page)
    B --> C{Se connecter?}
    C --> |False| D(Register Page)
    C --> |True| E(Connection Page)
    D --> |Register user| F( )
    E --> |Connexion réussie| G(Dashboard)
    G --> H{Navigate app}
    H --> G
    G --> |Search for places|I(Display found places)
    I --> H
    G --> |Parameter a trip|J(Display trips)
    J --> |Pick trip| K(Open Google Map)
    H --> L(Profile page)
    L --> |Disconnect| M( )
    L --> |Modify user profile| N(Update Profile Page)
    N --> L
    H --> O(Create Place Page)
    O --> |Set parameters| P{Send data}
    P --> |New place saved| G
    P --> |Fail| O
```

## Diagramme de séquence Création nouveau parcours / voyage

```mermaid
sequenceDiagram
    participant Client
    participant JourneyMutation
    participant JourneyService
    participant PlaceService
    participant UserService
    participant Utils

    Client->>+JourneyMutation: Requête de création d'un nouveau voyage
    JourneyMutation->>+Utils: VerifyFirebaseToken(httpContextAccessor)
    Utils->>+JourneyService: CreateAsync(journey)
    JourneyService->>+PlaceService: GetByIdAsync(departurePlaceId)
    PlaceService-->>-JourneyService: DeparturePlace
    JourneyService->>+PlaceService: GetByIdAsync(arrivalPlaceId)
    PlaceService-->>-JourneyService: ArrivalPlace
    alt PlacesToCross non vide
        JourneyMutation->>+PlaceService: GetByIdAsync(placeId)
        PlaceService-->>-JourneyMutation: Place
    end
    JourneyService-->>-JourneyMutation: Nouveau voyage créé
    JourneyMutation-->>-Client: Réponse de succès
```
Descriptif :

-Le client envoie une requête de création d'un nouveau voyage à JourneyMutation.

-JourneyMutation utilise la méthode VerifyFirebaseToken de Utils pour vérifier le jeton d'authentification Firebase via httpContextAccessor.

-Une fois que l'authentification est vérifiée, JourneyMutation utilise JourneyService pour créer un nouveau voyage en appelant la méthode CreateAsync(journey).

-Avant de créer le voyage, JourneyService récupère les détails du lieu de départ en appelant GetByIdAsync(departurePlaceId) de PlaceService.

-Une fois les détails du lieu de départ récupérés, PlaceService retourne les informations à JourneyService.

-De même, JourneyService récupère les détails du lieu d'arrivée en appelant GetByIdAsync(arrivalPlaceId) de PlaceService.

-Une fois les détails du lieu d'arrivée récupérés, PlaceService retourne les informations à JourneyService.

-Si la liste des lieux à traverser n'est pas vide, JourneyMutation récupère également les détails de chaque lieu à traverser en appelant GetByIdAsync(placeId) de PlaceService.

-Une fois que tous les détails nécessaires sont obtenus, le nouveau voyage est créé avec succès et JourneyMutation répond au client avec un message indiquant que le nouveau voyage a été créé.
