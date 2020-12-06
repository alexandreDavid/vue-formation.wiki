# Routage
Dans cette partie, nous allons implémenter le système de routage de Vue.js (https://next.router.vuejs.org/).
Il n'est pas ajouté par défaut.

## Ajouter Vue-router en tant que dépendance
**Petite précision, les fichiers risquent d'être écrasés (surtout App.vue).**
Avant toute chose, on va renommer le fichier App.vue par App2.vue (Juste pour ne pas perdre le travail déjà réalisé)
```
vue add router
```
On va accepter d'utiliser le mode historique
![history-mode](images/cli-router-history-mode.png)

Vue-router est bien installé, on va remettre en place le travail effectué durant les étapes précédentes.

Dans la navbar, remettre le système de recherche.
Remettre la liste des recherches précédentes.
Bien penser à aussi ajouter la partie script.
Et enfin, remettre en place le SASS dans la partie style.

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

## Retravailler l'aspect de la navbar
Pour intégrer correctement le router dans l'architecture de l'application, on va remplacer le code du template de App.vue / ou Navbar.vue par celui là :
```html
<template>
  <nav class="navbar navbar-dark bg-dark navbar-expand">
    <a class="navbar-brand" href="/">
      <img class="logo" alt="Vue logo" src="./assets/logo.png">
      SeekMovie
    </a>
    <div class="collapse navbar-collapse justify-content-between">
      <ul class="navbar-nav">
        <li class="nav-item">
          <router-link class="nav-link" to="/">Accueil</router-link>
        </li>
        <li class="nav-item">
          <router-link class="nav-link" to="/about">A propos</router-link>
        </li>
      </ul>
      <form class="form-inline" @submit.prevent="search(valueToSearchInput)">
        <input class="form-control mr-sm-2"
          v-model="valueToSearchInput"
          type="search"
          placeholder="Saisissez un titre"
          aria-label="Saisissez un titre">
        <button class="btn btn-success my-2 my-sm-0" type="submit">
          Rechercher
        </button>
      </form>
    </div>
  </nav>
  <router-view/>
</template>
```

![routage](images/routage.png)