# Utiliser les composants
Maintenant que le système d'affichage dynamique a été abordé, nous allons passer à la gestion de composants.

## Créer son premier composant et l'appeler dans le parent
On va d'abord supprimer le HelloWorld et créer un nouveau composant au même endroit : SearchHistoricValue.vue
L'extension du fichier doit être .vue
```html
<template>
  <div>{{ value }}</div>
</template>

<script>
export default {
  name: 'SearchHistoricValue',
  props: {
    value: String
  }
}
</script>
```

## Appeler le composant
Dans src/App.vue, nous allons remplacer HelloWorld par SearchHistoricValue dans template et dans script.

## Passer les propriétés au composant
Dans le template, on va définir une propriété value qui sera égale à searchedValue.
Si on recharge la page actuellement, le composant va afficher la valeur "searchedValue" en texte.
Pour que la valeur soit bien celle rechercher, ou faut utiliser le binding :
```html
v-bind:value="searchedValue"
# OU
:value="searchedValue"
```
Le composant affiche maintenant la bonne valeur modifiée dynamiquement

## Utiliser le composant dans une liste
Le but maintenant est de lister les dernières recherches en tant que liste. Premièrement on va sauvegarder dans le modèle les dernières recherches.
Nous allons créer une nouvelle valeur dynamique étant un tableau vide par défaut. Nous allons l'appeler searchHistoryValues.

Maintenant, nous allons utiliser la directive v-for de Vue.js.
On va remplacer le nouveau composant par le code suivant :
```html
<h4>Historique</h4>
<div class="list-group">
  <SearchHistoricValue v-for="(searchHistoryValue, key) in searchHistoryValues" :key="key" :value="searchHistoryValue"/>
</div>
```

## Ajouter un évenement custom
Dans le composant SearchHistoricValue, nous allons modifier le contenu par un bouton :
```html
<button type="button" class="list-group-item list-group-item-action">
  {{ value }}
</button>
```
Ensuite, nous allons écouter l'évenement click sur le bouton pour le transmettre à son parent.
On va ajouter une méthode onClick qui sera appelée lorsque l'utilisateur va cliquer :
```html
@click="onClick"
```
Cette methode va contenir la ligne suivante :
```js
this.$emit('reset-search', this.value);
```
Et du coup dans App.vue, on écoute l'évenement créé pour mettre à jour la valeur recherchée.
```html
<SearchHistoricValue
  v-for="(searchHistoryValue, key) in searchHistoryValues"
  :key="key"
  :value="searchHistoryValue"
  @reset-search="changeSearch"/>
```
```js
changeSearch (newValue) {
  this.searchedValue = newValue
  this.valueToSearchInput = newValue
}
```
![compsants](images/utiliser-composants.png)

## Déplacer la navbar dans un nouveau composant nommé Navbar

## Ajouter un footer à l'application
Créer un composant nommé Footer qui va contenir les informations suivantes :
* Formation Vue.js
* Du 7 au 9 Décembre 2020
* Ajouter un lien sur https://v3.vuejs.org/
Ces informations devront être affichées en ligne séparées par des |
Mettre la couleur dark en tant que background-color et blanc pour le texte.