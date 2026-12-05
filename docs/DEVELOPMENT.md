# Guide de développement

## Prérequis

- Git.
- Node.js récent uniquement pour les vérifications syntaxiques (aucun package npm requis actuellement).
- Foundry VTT v13 pour les tests runtime.
- Système PF1 v11.11 pour la cible de validation.
- Un monde de test séparé recommandé.

Aucun secret n'est nécessaire dans le dépôt.

## Cloner le projet

~~~bash
git clone https://github.com/Caelvanost/pf1-settlements.git
cd pf1-settlements
git status --short --branch
~~~

Lire ensuite `AGENTS.md`, `docs/STATUS.md` et `docs/HANDOVER.md`.

## Dépendances

Le projet n'a actuellement :
- ni `package.json` ;
- ni bundler ;
- ni dépendance npm déclarée ;
- ni étape de compilation.

Foundry charge directement `scripts/main.mjs`.

## Installation locale dans Foundry

Deux approches possibles :

1. copier le dépôt/dossier du module vers le répertoire `Data/modules/pf1-settlements` ;
2. utiliser un lien symbolique depuis `Data/modules/pf1-settlements` vers le clone de développement.

Le dossier servi à Foundry doit avoir `module.json` à sa racine.

Activer ensuite le module dans un monde utilisant le système PF1.

## Vérifications statiques

~~~bash
for f in scripts/*.mjs; do
  node --check "$f"
done

node -e "JSON.parse(require('fs').readFileSync('module.json','utf8')); JSON.parse(require('fs').readFileSync('lang/fr.json','utf8'));"
~~~

Aucune de ces commandes ne valide les APIs Foundry au runtime.

## Debug

- Ouvrir les outils développeur du navigateur/Foundry.
- Filtrer la console sur `pf1-settlements`.
- `scripts/main.mjs` journalise l'initialisation.
- Inspecter `game.modules.get("pf1-settlements").api` pour vérifier l'API exposée.
- Inspecter un Journal via ses flags `pf1-settlements` pour diagnostiquer l'état persistant.

Exemple de lecture dans la console Foundry :

~~~js
const doc = game.journal.getName("Ma ville");
console.log(doc?.flags?.["pf1-settlements"]);
~~~

Ne modifier manuellement les flags en console que dans un monde de test ou avec sauvegarde.

## Flux de développement recommandé

1. vérifier le Git local ;
2. reproduire le comportement/problème ;
3. identifier l'exigence et la décision concernées ;
4. modifier le minimum de fichiers ;
5. exécuter les contrôles statiques ;
6. tester le parcours dans Foundry ;
7. tester les données anciennes si le schéma est touché ;
8. mettre à jour docs + changelog ;
9. inspecter `git diff` ;
10. demander/obtenir l'autorisation avant commit/push si elle n'a pas déjà été donnée.

## Données de test

Créer de préférence un monde de test contenant :
- une ville racine ;
- deux quartiers ;
- plusieurs lieux ;
- trois factions avec relations croisées ;
- un Actor lié comme PNJ/chef/propriétaire ;
- un Item PF1 dans le marché ;
- rumeurs/événements ;
- une affaire criminelle ;
- un calendrier avec projet ;
- opinion/tensions ;
- loi + taxe ;
- traits personnalisés.

Ce jeu de données couvre la majorité des liens et remappages.

## Release

Le workflow `.github/workflows/release.yml` :

1. lit la version de `module.json` ;
2. construit `pf1-settlements-v<version>.zip` ;
3. crée ou met à jour la release `v<version>`.

Avant publication :
- mettre à jour `version` ;
- mettre à jour l'URL `download` ;
- mettre à jour `CHANGELOG.md`, `STATUS.md` et `HANDOVER.md` ;
- exécuter [TESTING.md](TESTING.md).

Manifest stable :

~~~text
https://raw.githubusercontent.com/Caelvanost/pf1-settlements/main/module.json
~~~

## Sources Pathfinder

Ne pas versionner les PDF propriétaires dans le dépôt sauf autorisation/licence explicite. La documentation peut citer le nom de la source et le mécanisme utilisé.

Pour vérifier une règle :
1. consulter les sources PF1 disponibles légalement dans le contexte de travail ;
2. utiliser `pathfinder-fr.org` lorsque pertinent ;
3. distinguer ce qui est sourcé de ce qui est un outil du module.

## Fichiers locaux à ne pas versionner

Voir `.gitignore`. En particulier :
- `.codex/` ;
- `.openai/` ;
- `.chatgpt/` ;
- `.env*` ;
- clés/certificats ;
- ZIPs de build locaux ;
- `dist/`.

## Particularité de l'audit 2026-12-06

L'environnement ayant réalisé la restructuration n'avait pas accès au worktree local du propriétaire. Toute future session sur une machine locale doit donc commencer par `git status` et examiner les éventuels changements préexistants.
