<template>
  <div class="form-section">
    <div class="form-group">
      <label>Nom du compte</label>
      <input type="text" v-model="nom" />
    </div>
    <div class="form-group">
      <label>Solde du compte</label>
      <input type="number" v-model.number="solde" />
    </div>
    <div class="form-group">
      <label>Statut du compte</label>
      <input type="text" v-model="statut" />
    </div>
    <button class="btn-ajouter" @click="soumettre">Ajouter</button>
  </div>
</template>

<script>
export default {
  name: 'FormulaireCompte',
  emits: ['ajouter'],
  data() {
    return {
      nom: '',
      solde: 0,
      statut: ''
    };
  },
  methods: {
    soumettre() {
      if (!this.nom.trim()) {
        alert('Veuillez entrer un nom de compte.');
        return;
      }
      this.$emit('ajouter', {
        nom: this.nom.trim(),
        solde: this.solde || 0,
        statut: this.statut.trim() || 'active'
      });
      this.nom = '';
      this.solde = 0;
      this.statut = '';
    }
  }
}
</script>