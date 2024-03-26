sequenceDiagram
    actor Utilisateur
    participant Système

    Utilisateur->>+Système: S'inscrit sur la plateforme
    Utilisateur->>Système: Fournit ses informations (nom, prénom, e-mail, mot de passe, date de naissance)

    alt Données valides
        Système->>Système: Vérification des données
        Système->>Système: Création utilisateur dans la base de données
        Système->>Utilisateur: Envoi confirmation d'inscription
    else Données invalides
        Système->>-Utilisateur: Affichage message d'erreur
    end