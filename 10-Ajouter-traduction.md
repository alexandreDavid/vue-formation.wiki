# Ajouter une traduction
On va créer un plugin I18n qu'on va pouvoir executer sur notre application.

## Installer la plugin
Créer un fichier plugins/i18n.js qui va contenir :
```js
const i18nStrings = {
  about: 'Page à propos'
}

export default {
  install: (app) => {
    app.provide('i18n', i18nStrings)

    app.mixin({
      inject: ['i18n']
    })
  }
}
````

## Importer le plugin dans main.js
il faut utiliser la ligne suivante :
```js
app.use(i18nPlugin)
```

## Utiliser le plugin dans la page about
Remplacer "This is about page" par l'information stockée dans le plugin