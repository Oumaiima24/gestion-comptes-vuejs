<template>
  <div>
    <FormulaireCompte @ajouter="ajouterCompte" />
    <ListeComptes
      :comptes="comptes"
      @changer-statut="changerStatut"
      @supprimer="supprimerCompte"
    />
  </div>
</template>

<script>
import FormulaireCompte from './components/FormulaireCompte.vue';
import ListeComptes from './components/ListeComptes.vue';

export default {
  name: 'App',
  components: { FormulaireCompte, ListeComptes },
  data() {
    return {
      comptes: [
        { id: 1, nom: 'Yannick Account', solde: 120, statut: 'active' },
        { id: 2, nom: 'Marie Account',   solde: 430, statut: 'inactive' }
      ],
      nextId: 3
    };
  },
  methods: {
    ajouterCompte(nouveauCompte) {
      this.comptes.push({ id: this.nextId++, ...nouveauCompte });
    },
    changerStatut(compte, statut) {
      compte.statut = statut;
    },
    supprimerCompte(id) {
      this.comptes = this.comptes.filter(c => c.id !== id);
    }
  }
}
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f0f0f0; padding: 20px; }
.form-section { background: #e8e8e8; padding: 15px; margin-bottom: 15px; }
.form-group { margin-bottom: 10px; }
.form-group label { display: block; font-size: 13px; margin-bottom: 3px; color: #333; }
.form-group input { width: 100%; padding: 5px 8px; border: 1px solid #ccc; font-size: 14px; }
.btn-ajouter { background: #337ab7; color: white; border: none; padding: 8px 16px; cursor: pointer; font-size: 14px; }
.compte-card { border: 1px solid #ccc; background: white; padding: 15px; margin-bottom: 15px; }
.compte-card.inactive { background: #b2ebf2; }
.compte-card h2 { font-size: 18px; margin-bottom: 4px; }
.compte-card .solde { font-size: 14px; margin-bottom: 8px; }
.compte-card .statut-text { font-size: 13px; color: #555; margin-bottom: 10px; padding-bottom: 8px; border-bottom: 1px solid #ddd; }
.btn-group { display: flex; gap: 6px; flex-wrap: wrap; }
.btn { padding: 6px 12px; border: none; cursor: pointer; color: white; font-size: 13px; border-radius: 3px; }
.btn-active   { background: #5cb85c; }
.btn-inactive { background: #d9534f; }
.btn-unknown  { background: #5bc0de; }
.btn-delete   { background: #d9534f; }
.btn:disabled { opacity: 0.6; cursor: not-allowed; }
</style>