# État actuel du projet

## Identité

- **Version documentée** : 2.6.3
- **Branche cible** : `main`
- **Dépôt** : `Caelvanost/pf1-settlements`
- **Module ID** : `pf1-settlements`
- **Cible** : Foundry VTT v13, système PF1 v11.11
- **Auteurs** : Gélik, Caelvanost

## Dernières modifications significatives

### v2.6.3 — 6 décembre 2026

Restructuration documentaire visant à rendre le projet indépendant de la mémoire ChatGPT/Codex :

- ajout de `AGENTS.md`, `CHANGELOG.md`, `.gitignore` et du dossier `docs/` ;
- README restructuré ;
- ajout d'un contrôle CI statique ;
- workflow de release ajusté pour embarquer la documentation ;
- **aucune modification fonctionnelle prévue dans les scripts runtime**.

### v2.6.2 — 11 novembre 2026

- ajout de Caelvanost comme second auteur ;
- release v2.6.2.

## Fonctionnalités présentes dans le code

- communautés et quartiers ;
- calcul des six modificateurs, Danger et marché ;
- PNJ liés ;
- lieux structurés ;
- factions, influences et relations ;
- marché dynamique ;
- rumeurs, événements, rencontres urbaines ;
- garde, autorités, criminalité ;
- calendrier, projets et démographie ;
- politique, opinion et tensions ;
- législation et prélèvements ;
- génération assistée ;
- duplication, import/export et modèles ;
- tableau de bord/navigation ;
- réseau politique ;
- traits personnalisés et bibliothèque de traits ;
- défilement vertical des fiches de communauté/faction.

La présence dans le code ne signifie pas que chaque parcours a été retesté dans une instance Foundry lors de cette restructuration.

## Travaux en cours

Aucun développement métier n'est volontairement laissé en cours dans le dépôt après la restructuration.

## Éléments à vérifier en environnement réel

1. Smoke test complet sous Foundry v13 + PF1 v11.11.
2. Dialogues historiques `new Dialog` dans les parcours complexes.
3. Import/export JSON avec un jeu de données comportant villes, quartiers, lieux, factions et relations croisées.
4. Drag & drop d'Actors et Items PF1.
5. Scroll/navigation sur différentes tailles d'écran.
6. Publication au chat et absence de fuite de secrets MJ.
7. Compatibilité d'un monde ancien créé avant v2.x.

## État des tests

- **Tests unitaires** : aucun framework/suite existante.
- **Validation statique** : prévue par `.github/workflows/ci.yml` (syntaxe JS, JSON, fichiers documentaires obligatoires, cohérence du manifest).
- **Tests runtime Foundry** : manuels ; non exécutables dans l'environnement de restructuration actuel.
- **Test UI complet** : non exécuté dans cette session.

Voir [TESTING.md](TESTING.md).

## Modifications locales non enregistrées

**Inconnues.** L'audit a été réalisé à partir du dépôt GitHub et de l'historique de conversation disponible. L'environnement n'avait pas accès au worktree local du propriétaire, ni à une mémoire locale Codex. Il est donc impossible d'affirmer qu'aucun autre ordinateur ne contient de modifications non poussées.

Avant tout futur développement local, exécuter :

~~~bash
git status --short --branch
git diff
git diff --cached
~~~

et préserver tout travail existant.

## Blocages actuels

Aucun blocage fonctionnel confirmé.

Points nécessitant une décision du propriétaire :
- licence du dépôt ;
- éventuelle borne de version PF1 dans le manifest ;
- priorité des refactorisations techniques proposées.

## Prochaines actions recommandées

1. Effectuer un smoke test Foundry v13/PF1 v11.11 en suivant [TESTING.md](TESTING.md).
2. Décider d'une licence.
3. Prioriser ou refuser les suggestions de [ROADMAP.md](ROADMAP.md).
4. Avant toute refactorisation importante, ajouter des tests de domaine autour de `calculateSettlement`, calendrier et prélèvements.
