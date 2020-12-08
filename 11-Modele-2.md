# Modele 2
On va reprendre la notion de modèle pour ajouter une page Ma liste dans l'application.

## Gérer la liste des favoris de l'utilisateur
Ajouter une fichier nommé favourites.js. Ce fichier doit contenir la liste des films que l'utilisateur à ajouter dans ses favories.
Pensez au fait que l'utilisateur peut supprimer un film de sa liste de favoris
Pour rendre un tableau reactif avec un composant, il se peut que vous ayez besoin de la méthode suivante :
```js
import { ref } from 'vue'

export default {
  state: {
    list: ref([])
  }
}
```

## Ajouter un film 
Ajouter un bouton Ajouter à ma liste dans la modal d'ouverture du détail d'un film
Une fois cliqué, le film en question sera ajouté (ou supprimé) à la liste des favoris

## Créer une page Ma liste
Cette page listera les films ajoutés aux favoris.
On peut réutiliser le composant MovieCard.vue