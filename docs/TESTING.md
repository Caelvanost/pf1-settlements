# Stratégie de validation

## Principe

Ne jamais confondre :
- **syntaxe valide** ;
- **test de domaine** ;
- **test runtime Foundry** ;
- **test UI manuel**.

Un contrôle non exécuté ne doit jamais être annoncé comme réussi.

## Contrôles automatisés disponibles

Le workflow `.github/workflows/ci.yml` vérifie :

1. syntaxe de tous les `scripts/*.mjs` avec `node --check` ;
2. parsing de `module.json` et `lang/fr.json` ;
3. présence des documents persistants obligatoires ;
4. cohérence minimale entre version du manifest et URL de téléchargement.

Ces tests ne chargent pas Foundry et ne valident pas les APIs runtime.

## Commandes locales

~~~bash
for f in scripts/*.mjs; do node --check "$f"; done

node - <<'NODE'
const fs = require("fs");
for (const file of ["module.json", "lang/fr.json"]) {
  JSON.parse(fs.readFileSync(file, "utf8"));
  console.log("OK", file);
}
NODE
~~~

## Matrice manuelle minimale avant release

### T-SET-001 — Création/sauvegarde d'une ville
- Créer une ville.
- Modifier taille, alignement, gouvernement, traits.
- Sauvegarder, fermer, rouvrir.
- Vérifier `config` et `derived`.

### T-SET-002 — Quartier
- Créer un quartier.
- Vérifier le lien parent.
- Détacher/convertir selon le parcours concerné.

### T-UI-001 — Scroll
- Réduire la hauteur d'une fiche de ville longue.
- Vérifier scrollbar verticale et accès à la dernière section.
- Répéter sur une faction.
- Vérifier absence de scroll horizontal parasite.

### T-LOC-001 — Lieu + Actor
- Créer un lieu dans un quartier.
- Lier un propriétaire Actor par sélecteur/drag & drop.
- Ouvrir le responsable.
- Publier la fiche et vérifier l'absence de secrets.

### T-FAC-001 — Faction
- Créer une faction.
- Lier chef et siège.
- Ajouter deux influences.
- Créer une relation avec une autre faction.
- Vérifier symétrie.

### T-NET-001 — Réseau politique
- Ouvrir le réseau global puis filtré.
- Masquer les neutres.
- Ouvrir une faction depuis le graphe.

### T-MKT-001 — Marché
- Générer les slots.
- Ajouter un Item PF1.
- Effectuer un test de disponibilité.
- Vérifier qu'un second jet même semaine est empêché/relit le résultat.
- Avancer d'une semaine.
- Vérifier le traitement des objets vendus.

### T-URB-001 — Vie urbaine
- Ajouter rumeur et événement.
- Publier une rumeur : véracité/notes MJ absentes.
- Lancer une rencontre urbaine et vérifier l'historique.

### T-LAW-001 — Garde/criminalité
- Lier les Actors d'autorité.
- Déployer une formation.
- Ajouter une affaire.
- Publier un avis sans preuves/notes MJ.

### T-CAL-001 — Calendrier
- Configurer des mois non uniformes.
- Ajouter date récurrente et projet.
- Avancer le temps.
- Vérifier statuts/progression/timeline.
- Tester la synchronisation marché si activée.

### T-POL-001 — Politique
- Modifier opinion/troubles.
- Ajouter réputation et tension.
- Appliquer une conséquence.
- Effectuer un test de communauté.

### T-LEG-001 — Législation
- Créer une loi puis changer son statut.
- Créer un prélèvement fixe et un pourcentage.
- Vérifier `calculateLevy`.
- Enregistrer une infraction issue d'une loi.

### T-GEN-001 — Assistant
- Générer une communauté avec chaque type de contenu optionnel.
- Vérifier les marqueurs de contenu généré.
- Lancer la réinitialisation et confirmer que les contenus manuels restent.

### T-XFER-001 — Duplication
- Dupliquer une ville avec quartiers, lieux, factions et états.
- Vérifier les IDs remappés.

### T-XFER-002 — Export/import
- Exporter puis importer dans un monde de test.
- Vérifier relations, influences, lieux et liens internes.

### T-TRAIT-001 — Traits
- Créer avantage et inconvénient personnalisés.
- Vérifier les calculs dérivés.
- Enregistrer en bibliothèque.
- Export/import de la bibliothèque.
- Appliquer à une autre ville.

### T-COMPAT-001 — Données anciennes
- Ouvrir une fiche créée avant l'ajout d'un sous-système.
- Vérifier que les valeurs par défaut sont appliquées sans perte.

## Tests de calcul prioritaires à automatiser à l'avenir

- `calculateSettlement` : toutes tailles, alignements, gouvernements, anarchie, pauvreté, Sécheresse, traits personnalisés ;
- conversion date ↔ ordinal ;
- progression de projet ;
- `calculateLevy` ;
- remappage import/export ;
- relation de faction symétrique.

## Critères avant publication

Une release fonctionnelle ne doit être annoncée comme validée que si :
- CI statique verte ;
- manifest/version/download cohérents ;
- ZIP de release créé ;
- scénarios manuels pertinents exécutés dans Foundry lorsque le changement touche le runtime ;
- documentation mise à jour ;
- aucun secret dans le diff.

Pour une release **documentation-only**, les tests runtime peuvent être marqués « non requis pour le diff » mais ne doivent pas être transformés en validation globale du module.
