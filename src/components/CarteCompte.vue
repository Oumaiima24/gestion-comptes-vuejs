<template>
  <div class="compte-card" :class="{ inactive: compte.statut === 'inactive' }">
    <h2>{{ compte.nom }}</h2>
    <div class="solde">Solde : {{ compte.solde }}€</div>
    <div class="statut-text">{{ getStatutLabel(compte.statut) }}</div>
    <div class="btn-group">
      <button class="btn btn-active"   @click="$emit('changer-statut', compte, 'active')"   :disabled="compte.statut === 'active'">Set to 'active'</button>
      <button class="btn btn-inactive" @click="$emit('changer-statut', compte, 'inactive')" :disabled="compte.statut === 'inactive'">Set to 'inactive'</button>
      <button class="btn btn-unknown"  @click="$emit('changer-statut', compte, 'unknown')"  :disabled="compte.statut === 'unknown'">Set to 'unknown'</button>
      <button class="btn btn-delete"   @click="$emit('supprimer', compte.id)">Delete Account</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CarteCompte',
  props: {
    compte: {
      type: Object,
      required: true
    }
  },
  emits: ['changer-statut', 'supprimer'],
  methods: {
    getStatutLabel(statut) {
      if (statut === 'active') return 'Cet account est active';
      if (statut === 'inactive') return 'Cet account est inactive';
      return 'Statut inconnu';
    }
  }
}
</script>