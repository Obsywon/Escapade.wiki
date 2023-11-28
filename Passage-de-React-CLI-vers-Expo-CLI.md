# Passage de React CLI vers Expo CL

## Pourquoi React CLI
Dans un premier temps, nous avions choisis d'initialiser et de faire tourner le projet sur le CLI de React Native, qui se voulait plus performant sur les différents mobiles et plus personnalisable, principalement car tout le monde n'arrivait pas à le faire fonctionner. Le problème principal est qu'il est assez contraignant, car il nécessite une étape de compilation vers du code natif invisible sur Expo CLI. Cette étape nécessite plusieurs installation lourdes et coûteuses (Android Studio & Android SDK pour Android, d'autres installations pour iOs...) et limitait notre application à Android, alors qu'une partie de l'équipe a des difficultés à obtenir un Android / avoir assez d'espace disponible pour faire tourner un émulateur.

## Transition vers Expo
Le problème avec CLI Expo a été résolu (problème de réseau public au lieu de privé, ce qui empêché le PC et le téléphone visé de communiquer sur le même réseau), nous avons décidé de basculer notre développement sur Expo CLI. Pourquoi? 
Car Expo est beaucoup moins contraignant (pas besoin de dépendances supplémentaires, gain de place, de nombreuses API disponibles (comme la caméra, le GPS, etc.) et la documentation est très bien écrite.
La transition vers ce CLI a nécessité de regénéré un nouveau projet avec ce CLI, ajouter les dépendances (en faisant attention au versionnage) et de copier/coller le code source. Quelques adaptations de la configuration (pour tests et Babel) étaient nécessaires mais rapides à faire.