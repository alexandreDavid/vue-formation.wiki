# Routage avancé
On va essayer de voir ce qu'on peut faire avec le routage

## Ajouter une redirection sur la page principale lorsque la page demandée n'existe pas
```js
{ path: '/:pathMatch(.*)', redirect: { name: 'Home' } }
```

## Ajouter une fonction de vérification avant la recherche et rediriger sur la page principale si query est vide.
```js
beforeEnter: (to, from, next) => {
  if (!to.query || !to.query.search) {
    next({ name: 'Home' })
  }
  // if the search is empty we go back to the home page
  next()
}
```