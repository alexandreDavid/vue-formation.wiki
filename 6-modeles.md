# Modeles
Dans cette partie, nous allons utiliser des modèles afin de permettre un partage de données efficace entre les éléments de notre application.

## Sauvegarder l'historique de recherche dans un nouveau fichier
L'intérêt de cette étape est de permettre de gérer et d'accéder à l'historique depuis plusieurs endroits.
On va créer un répertoire store dans lequel on va créer un fichier search-history.js 
Le fichier doit contenir le code suivant :
```js
import { reactive } from 'vue'

export default {
  state: reactive({
    list: []
  }),

  add (value) {
    this.state.list.unshift(value)
  }
}

```
Dans App.vue, on va importer ce fichier et remplacer la gestion de searchHistoryValues par notre nouveau fichier.

## Déplacer La visualisation de l'historique dans view/home.vue
On ne veut afficher l'historique que sur la page home. On va donc déplacer le code dans le fichier qui gère l'affichage de cette page.

![routage](images/routage.png)