# Ouvrir une modal
On va utiliser le Teleport de Vue3 pour créer une modal qui va ouvrir les informations du film cliqué.

## Initialiser la modal
On va créer un composant Modal.vue, ajouter la gestion de la modal.
```html
<teleport to="body">
  <div class="modal">
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">
            <slot name="header">Titre</slot>
          </h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close" @click="$emit('close')">
            <span aria-hidden="true">×</span>
          </button>
        </div>
        <div class="modal-body">
          <slot></slot>
        </div>
        <div class="modal-footer">
          <slot name="footer">
            <button type="button" class="btn btn-secondary" data-dismiss="modal" @click="$emit('close')">Fermer</button>
          </slot>
        </div>
      </div>
    </div>
  </div>
</teleport>
```

```js
<script>
export default {
  inheritAttrs: false,
  data() {
    return {
      show: false
    }
  },
  mounted() {
    this.show = true
  }
}
</script>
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

  .modal-body {
    max-height: 400px;
    overflow: auto;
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