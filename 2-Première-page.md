# Première page
Nous allons utiliser le CLI pour initialiser un premier projet.
**Attention !** Le CLI va créer un dossier à l'endroit où vous lancez la commande.
https://cli.vuejs.org/guide/creating-a-project.html#vue-create

1. Ouvrir un terminal de commande
2. Se diriger à l'endroit où vous désirez créer votre première application
````
cd ~/dev
````
3. Lancer la commande du CLI
```
vue create vue-formation
```
4. Le CLI va vous demander de répondre à une question. Sélectionnez l'option : Default (Vue 3 preview)

![preset](images/cli-choice-preset.png)

5. Le projet est maintenant initialisé. Vous pouvez accéder à son répertoire root avec la commande suivante :
````
cd vue-formation
````

6. Ouvrir le projet dans votre éditeur de code (VSCode)
![vscode](images/vscode.png)

7. Depuis le terminal, vous pouvez dorénavant lancer la commande de démarrage du projet sur vos machines :
```
npm run serve
# OU
yarn run serve
```

8. Le terminal devrait vous donner une URL locale sur laquelle le projet est disponible (http://localhost:8080)
![cli](images/cli-app.png)

Félicitations vous venez de créer votre première application Vue.js

9. Afficher le projet dans l'interface de Vue-cli
Pour lancer l'interface de Vue-cli, jouez la commande suivante
```
vue ui
```
Ensuite ajouter le projet dans l'interface