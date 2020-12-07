# Ouvrir une modal
On va utiliser le Teleport de Vue3 pour créer une modal qui va ouvrir les informations du film cliqué.

## Initialiser la modal
On va créer un composant Modal.vue, ajouter la gestion de la modal.
```html
<teleport to="body">
  <div v-if="modalOpen" class="modal">
    <div>
      I'm a teleported modal! 
      (My parent is "body")
      <button @click="modalOpen = false">
        Close
      </button>
    </div>
  </div>
</teleport>
```

```scss
.modal {
  position: absolute;
  top: 0; right: 0; bottom: 0; left: 0;
  background-color: rgba(0,0,0,.5);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  div {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background-color: white;
    width: 300px;
    height: 300px;
    padding: 5px;
  }
}
```

## Appeler la modal
Dans MovieCard.vue, ajouter la gestion de la modal. Ouvrir celle-ci lorsque l'utilisateur clique sur l'image.

## Insérer du contenu
Dans cette modal, on va ajouter l'affiche et le nom du film.

## Ajouter une transition sur la modal
```scss
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
```
```html
<transition name="fade">
  <div class="modal"></div>
</transition>
```