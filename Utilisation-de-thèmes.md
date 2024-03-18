# Figma
Nous avons eu besoin de customiser l'expérience utilisateur. Cela a été fait grâce à un projet commun sur Figma que Catherine a adapté avec des couleurs et d'autres additions.

# React Native Paper & Material Design 3
En ce qui concerne l'implémentation: jusque là, nous utilisions les composants standards de la librairie React Native Paper avec Material Design 3 sans appliquer de style particulier. C'est maintenant chose faite, avec un choix d'une palette bleu / vert pour stylisé les composants.
React Native Paper respecte le Material Design en utilisant quelques couleurs principales (2 ou 3, dites primaires, secondaires et tertiaires) pour générer la palette de couleur de chacun de ces composants.

J'ai souhaité tiré parti de ça en utilisant les outils et informations disponibles dans la documentation de React Native Paper [Using Schemes](https://callstack.github.io/react-native-paper/docs/guides/theming#using-schemes). Cela nous permet d'avoir une palette globale qui s'applique sur tous les éléments de l'application (qui dépendent de cette librairie en tout cas).
Ensuite, pour se rapprocher de l'objectif, il a fallu modifié manuellement les styles des composants en récupérant les couleurs définis, et ajouter une police.

Pour pouvoir utiliser une police custom avec Expo & React Native Paper, je me suis inspiré de ce Snack:
[React Native Paper - Snack - Font Styles Variant](https://snack.expo.dev/@react-native-paper/font-styles-variants)
Mais j'ai préféré séparer la logique d'importation et d'intégration de la police en utilisant une hook, appelé dans le point d'entré de l'application. Il sera facile de l'adapter par la suite si nécessaire.
La police choisie a quelques limitations: elle ne permet pas les caractères gras ou italiques par exemple.
