# Connexion API
Il est maintenant temps d'essayer de connecter notre application à des services REST.
Nous allons utiliser l'API http://www.omdbapi.com en tant qu'exemple.

## Création d'une page de résultat de recherche
Nous allons créer une nouvelle route dans le router que nous allons appeler result.
```js
{
  path: '/result',
  name: 'Result',
  component: () => import('../views/Result.vue')
}
```
Pour l'instant nous n'allons mettre qu'un titre "Résultats" sur la page

## Mettre le résultat de la recherche dans l'url
Pour ajouter un nouveau paramètre dans l'URL, il faut utiliser la méthode ci-dessous.
Il faut avoir installé au préalablement Vue-router
```js
this.$router.push({ path: 'result', query: { search } })
```

## Récupération de la recherche courante via l'url
Pour récupérer les querys de l'URL, on peut utiliser la ligne suivante :
```js
const search = this.$route.query.search
```

## Appeler l'API avec la recherche
Vue ne possède pas de client HTTP par défaut. On va donc ajouter la librairie Axios dans notre projet.
Une fois ajoutée, on va pouvoir ajouter la méthode created dans la page Result :
```js
async created () {
  this.movies = (await axios.get(`http://www.omdbapi.com/?s=${this.$route.query.search}&apikey=48d1aa&type=movie&page=1`)).data
}
```

## Afficher les films sur la page.
Créer la boucle qui permet d'afficher les informations. Voir : https://getbootstrap.com/docs/4.5/components/card/#grid-cards

On va créer un composant que l'on va appeler MovieCard :
```js
<template>
  <div class="card">
    <img :src="movieDetails.Poster" class="card-img" :alt="movieDetails.Title">
    <div class="card-body">
      <h5 class="card-title">{{ movieDetails.Title }}</h5>
      <p class="card-text">Director: {{ movieDetails.Director }}</p>
      <p class="card-text">Year: {{ movieDetails.Year }}</p>
    </div>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  name: 'MovieCard',
  props: {
    movie: {
      type: Object,
      required: true
    }
  },
  data () {
    return {
      movieDetails: {}
    }
  },
  async created () {
    this.movieDetails = { ...this.movie }
    await this.fetchMovie()
  },
  methods: {
    async fetchMovie () {
      this.movieDetails = (await axios.get(`http://www.omdbapi.com/?i=${this.movie.imdbID}&apikey=48d1aa`)).data
    }
  }
}
</script>

<style scoped>
.card {
  height: 500px;
}
</style>

```

## Ecouter le changement de valeur de la recherche.
La page affiche bien les résultats mais elle reste statique quant à la modification du champ de recherche.
Pour palier à ce comportement, nous allons ajouter un watcher sur la route :
```js
watch: {
  '$route.query.search': 'fetchMovies'
}
```

## Ajouter un spinner lors du chargement des informations
```html
<div class="spinner-border" role="status">
  <span class="sr-only">Loading...</span>
</div>
```

## Ajouter le nombre de résultat trouvé dans la recherche.

![connexion api](images/connexion-api.png)

## Exporter les appels REST à l'API dans un fichier api/movies.js

## Afficher les premiers résultats des précédentes recherches dans le composant SearchHistoricValue
Refaire l'appel REST à partir du composant et afficher les résultats sous forme de liste horizontale.
Ne prendre que les 4 premiers.

## En cas d'aucun résultat trouvé, afficher un message différent de Résultats (0)
Utiliser un propriété computed pour afficher la valeur