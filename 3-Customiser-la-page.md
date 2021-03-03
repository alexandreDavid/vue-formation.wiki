# Customiser la page
Le but de cette partie est de vous faire découvrir, par le biais d'un exmple simple, les différents moyens que propose Vue.js afin de permettre de customiser une page et de la rendre dynamique.

## Importer une librairie de composants
Pour avoir un rendu final intéressant et ne pas avoir à passer du temps sur la partie CSS, nous allons importer Bootstrap dans le projet.

Petite précision, une librairie Bootstrap développée en Vue.js existe (https://bootstrap-vue.org/). Cependant, nous n'allons pas l'utiliser. Nous allons récupérer que le CSS de base via le CDN que nous allons utiliser via les classes standards de la librairie.
** Bootstrap-vue n'est pas encore compatible avec la nouvelle version de Vue.js. **

Dans le fichier index.html présent dans le répertoire, ajoutez la ligne suivante dans la partie head (https://getbootstrap.com/docs/4.5/getting-started/download/)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/css/bootstrap.min.css" integrity="sha384-TX8t27EcRE3e/ihU7zmQxVncDAy5uIKz4rEkgIXeMed4M0jlfIDPvg6uqKI2xXr2" crossorigin="anonymous">
```
Nous avons maintenant accès au style CSS de bootstrap.

## Mise en page
Nous allons ajouter une navbar sur la page actuelle. Pour cela, nous allons suivre la documentation de Bootstrap (https://getbootstrap.com/docs/4.5/components/navbar/).
Dans le fichier src/App.vue, nous allons ajouter les lignes suivantes au début de l'élément template :
```html
<nav class="navbar navbar-dark bg-dark">
  <a class="navbar-brand" href="/">
    <img class="logo" alt="Vue logo" src="./assets/logo.png">
    SeekMovie
  </a>
  <form class="form-inline">
    <input class="form-control mr-sm-2"
      type="search"
      placeholder="Saisissez un titre"
      aria-label="Saisissez un titre">
    <button class="btn btn-success my-2 my-sm-0" type="submit">
      Rechercher
    </button>
  </form>
</nav>
```
Si on rafraichit notre page dans le navigateur, on s'aperçoit que le rendu n'est pas vraiment parfait

## Installation de Sass pour la customisation du style
Vue.js propose différents langages de programmation. En ce qui concerne le style, il peut utiliser le CSS classique, SASS, LESS ou bien STYLUS (https://cli.vuejs.org/guide/css.html).
Nous allons donc utiliser SASS pour gérer notre rendu de manière efficace.

Dans le terminal, lancez la commande suivante :
```
npm install -D sass-loader@10.1.1 sass
```
Il faut redémarrer le serveur s'il est toujours en marche
```
npm run serve
```

On a maintenant la possibilité de saisir le style en Sass. On va donc changer la partie style de src/App.vue :
```css
<style lang="scss">
#app {
  text-align: center;

  .navbar {
    .logo {
      width: 30px;
    }
  }
}
</style>
```

## Rendre le champ de recherche dynamique
Afin de cabler le champ de recherche, une liste d'action doit être fait.
D'abord, nous allons faire comprendre au script que nous voulons un champ dynamique.

Dans la partie script, nous allons ajouter une nouvelle propriété à l'objet d'export par défaut.
```js
data () {
  return {
    valueToSearchInput: ''
  }
},
```

Ensuite, on va utiliser la directive v-model dans l'input pour relier le template et le script.
```
v-model="valueToSearchInput"
```
Le champ est maintenant dynamique. Si on affiche le résultat dans le template, il se mettra à jour en même temps que l'utilisateur saisit du contenu.
Nous allons ajouter la balise suivante dans le template sous la navbar précédemment insérée :
```html
<div class="container mt-3">
  <div>Ma recherche est : {{ valueToSearchInput }}</div>
</div>
```

## Utiliser un évenement pour gérer la recherche
Dans notre cas, il parait assez compliquer de faire une recherche sur chaque changement de la valeur de l'input.
Dans ce cas, on peut utiliser un évenement que l'on va écouter.

Sur le form que nous avons mis en place, nous allons récupérer l'action de submit.
Il faut ajouter la propriété suivante sur le form :
```html
@submit.prevent="search(valueToSearchInput)"
```
Dès que l'utilisateur submit, Vue.js va appeler une méthode 'search'.
Pour définir cette méthode search, dans la partie script, nous allons ajouter le code suivant sous data :
```js
methods: {
  search (search) {
    this.searchedValue = search
  }
}
```
On va aussi ajouter une nouvelle valeur dynamique searchedValue qu'on pourra ajouter au template.

## Afficher un message lorsqu'aucune valeur n'a été renseignée
On va ajouter un message d'aide lorsque l'utilisateur n'a pas renseigné de valeur. On va utiliser une directive v-if couplé à v-else dans ce cas là (https://v3.vuejs.org/guide/conditional.html#v-if).
On va ajouter la directive v-if dans la div affichant les résultats de recherche :
```html
v-if="searchedValue"
```

Et le code suivant doit être ajouté après cette même balise :
```html
<div class="alert alert-info" role="alert" v-else>
  Saisissez le nom d'un titre pour rechercher un film.
</div>
```
![customiser](images/customiser-page.png)

## Rendre le bouton inutilisable lorsqu'il y a moins de 3 lettres dans la recherche