La première approche que l'on a utilisé pour gérer les champs de saisies / formulaire (particulièrement les pages de connexion et d'inscription) a été d'utiliser les hooks useState & useEffect pour mémoriser l'état de chaque entrée et déclencher des effets secondaires (validation, gestion des messages d'erreurs, etc).
Un des problèmes de cette approche est que chaque interaction qu'un utilisateur génère un re-render. Par exemple, chaque fois qu'un utilisateur ajoute une lettre dans un champ -> render -> side-effect change un état -> nouveau render a lieu, etc. Cela peut entraîner des problèmes de performance sur certaines pages (comme la page d'inscription, éventuellement une page de gestion de profil).


React Hook Form permet de résoudre ce problème en utilisant des ref (références à des éléments de l'interface qui nous intéressent, donc les composants de formulaire). Ca évite d'utiliser les states et les render lorsqu'ils évoluent.
Il y a plusieurs manières d'utiliser React Hook Form avec les formulaires / composants de saisies, mais qu'une (a priori) utilisable avec React Native; la version "Form Controlled".

Dans ce cas là, les valeurs inscrites dans le formulaire sont gérés par une hook useForm() qui expose notamment plusieurs fonctions / objets:
* control : un objet à mettre en attribut d'objets du composant Controller, qui gère directement un input
* handleSubmit : une fonction qui prend en paramètre une fonction chargée de gérer l'envoi du formulaire et qui lui confie l'état actuel du formulaire,
* defaultValues : les valeurs par défaut de chaque input
* watch(name: string): permet de récupérer les valeurs courantes des inputs (mais son utilisation entraîne des render dans certains cas).

Controller, comme son nom l'indique, contrôle un champ, identifié par l'attribut 'name'. Il est lié au hook grâce à l'objet control. Il est possible d'ajouter des règles de validation via l'attribut rules.

Utilisation de la documentation de [React Hook Form](https://react-hook-form.com/)

