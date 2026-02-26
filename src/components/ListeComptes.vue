<template>
  <div>
    <CarteCompte
      v-for="compte in comptes"
      :key="compte.id"
      :compte="compte"
      @changer-statut="(c, s) => $emit('changer-statut', c, s)"
      @supprimer="(id) => $emit('supprimer', id)"
    />
  </div>
</template>

<script>
import CarteCompte from './CarteCompte.vue';

export default {
  name: 'ListeComptes',
  components: { CarteCompte },
  props: {
    comptes: {
      type: Array,
      required: true
    }
  },
  emits: ['changer-statut', 'supprimer']
}
</script>