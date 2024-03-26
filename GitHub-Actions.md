Nous avons ajouté une GitHub Action (outil de devOps permettant d'automatiser la réalisation de tâches sur des serveurs distants) de deux manières différentes au cours du développement. La particularité du projet est qu'il s'agit d'un monorépo; il contient deux projets, deux codes sources (largement) indépendants.   

Au début de l'application, une GitHub Action avait été crée afin d'automatiser l'exécution de tests sur le code source de l'application mobile afin d'éviter des régressions futures. Malheureusement, nous n'avons pas pris le temps de faire des tests sur les composants, et la GitHub Action a fini par être retirée.    

Par la suite, nous avons rajouté une Github Action qui se charge de compiler le code source du backend et de l'intégrer sur la plateforme Azure. Nous avons adapté cette action afin qu'elle ne prenne pas en compte le code source de l'application mobile.

L'environnement dans lequel cette Action se déroule est: 
* Ubuntu
* SDK .NET 

Les étapes réalisées sont :
1. Mise en place de l'environnement
2. Compilation du code source
3. Publication du projet sur Azure