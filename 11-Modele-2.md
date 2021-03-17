# Modele 2
On va reprendre la notion de modèle pour ajouter une page Ma liste dans l'application.

## Installer vuex
```sh
npm install vuex@next --save
```

## Initialiser Vuex en module
Ajouter une fichier nommé favourites.js. Ce fichier doit contenir la liste des films que l'utilisateur à ajouter dans ses favories.
Pensez au fait que l'utilisateur peut supprimer un film de sa liste de favoris.
On utilise le local storage pour garder en mémoire la liste des favoris si l'utilisateur change de page.
```js
const favourites = (localStorage.favourites && localStorage.favourites.split(',')) || []

export default {
  namespaced: true,
  state: () => ({
    favourites
  }),
  mutations: {
    addFav (state, fav) {
      state.favourites.push(fav)
      localStorage.favourites = state.favourites
    },
    removeFav (state, fav) {
      state.favourites = state.favourites.filter(f => f !== fav)
      localStorage.favourites = state.favourites
    }
  },
  actions: {
  },

  getters: {
    isFav: (state) => (fav) => {
      return state.favourites.includes(fav)
    }
  }
}
```

Créer un fichier index.js dans le répertoire ./src/store
```js
import { createStore } from 'vuex'
import favourites from './favourites'

export default createStore({
  modules: {
    favourites
  }
})
```

## Ajouter un film 
Ajouter un bouton Ajouter à ma liste dans la modal d'ouverture du détail d'un film
Une fois cliqué, le film en question sera ajouté (ou supprimé) à la liste des favoris.
Pour gérer la liste des favoris, on peut utiliser ces types de synthaxe :
```js
methods: {
  addToFav () {
    this.$store.commit('favourites/addFav', this.movie.imdbID)
  },
},
computed: {
  isFav() {
    return this.$store.getters['favourites/isFav'](this.movie.imdbID)
  }
}
```

## Créer une page Ma liste
Cette page listera les films ajoutés aux favoris.
On peut réutiliser le composant MovieCard.vue

## Ajouter Search history dans les modules de Vuex (Optionnel)
On peut aussi ajouter la partie recherche en tant que nouveau module de Vuex si on le souhaite.