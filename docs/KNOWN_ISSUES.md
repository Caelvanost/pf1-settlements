# Problèmes connus et risques

Les entrées résolues sont conservées lorsqu'elles sont utiles contre les régressions.

## KI-001 — Absence de tests runtime automatisés

- **Statut** : ouvert
- **Gravité** : élevée pour les refactorisations, modérée pour l'usage courant
- **Symptôme** : une modification UI peut casser un parcours sans être détectée par la syntaxe JS.
- **Cause** : aucune infrastructure de test Foundry n'a été mise en place.
- **Fichiers concernés** : ensemble du module, particulièrement `scripts/sheet.mjs`.
- **Contournement** : scénarios manuels de [TESTING.md](TESTING.md).
- **Solution proposée** : tests de fonctions pures + monde de test Foundry.
- **Solutions déjà essayées** : contrôles syntaxiques `node --check` lors de plusieurs versions ; insuffisants pour le runtime.

## KI-002 — Sheet de communauté monolithique

- **Statut** : ouvert / dette technique
- **Gravité** : moyenne
- **Description** : `scripts/sheet.mjs` fait environ 160 Ko et `templates/settlement-sheet.hbs` environ 70 Ko.
- **Impact** : revue difficile, risques de régression et conflits de modification.
- **Cause** : accumulation progressive des sous-systèmes dans une même fiche.
- **Solution proposée** : découpage progressif après mise en place de tests.
- **Références** : [ROADMAP.md](ROADMAP.md) S-001.

## KI-003 — Internationalisation incomplète

- **Statut** : ouvert
- **Gravité** : faible
- **Description** : `lang/fr.json` contient seulement quelques clés alors que de nombreuses chaînes françaises sont codées dans les scripts/templates.
- **Comportement attendu à long terme** : chaînes UI centralisées.
- **Contournement** : interface française uniquement.
- **Solution proposée** : extraction progressive, sans priorité fonctionnelle actuelle.

## KI-004 — Utilisation de dialogues historiques

- **Statut** : risque à surveiller, bug non confirmé
- **Gravité** : moyenne
- **Description** : plusieurs fichiers utilisent `new Dialog` alors que les sheets/gestionnaires utilisent les API v13 (`BaseSheet`, `ApplicationV2`).
- **Symptôme connu** : aucun confirmé dans l'état documenté.
- **Risque** : changement de compatibilité Foundry futur.
- **Fichiers** : surtout `scripts/sheet.mjs`, puis faction/location/manager/trait-library.
- **Solution** : migration ciblée après vérification de l'API v13 et tests UI.

## KI-005 — Version PF1 non bornée dans le manifest

- **Statut** : ouvert
- **Gravité** : faible à moyenne
- **Description** : la cible de développement est PF1 v11.11, mais `module.json` déclare seulement le système `pf1`.
- **Risque** : installation sur une version non testée.
- **Action** : décider si le format du manifest permet/justifie une contrainte de version.

## KI-006 — Aucun fichier LICENSE

- **Statut** : ouvert
- **Gravité** : moyenne pour la redistribution
- **Description** : le dépôt public ne précise pas les droits de réutilisation du code.
- **Cause** : décision non documentée.
- **Solution** : choix explicite du propriétaire ; ne pas inventer une licence.
- **Attention** : séparer la licence du code des contraintes relatives aux contenus Pathfinder/Product Identity.

## KI-007 — Historique Git incomplet avant v2.6.0

- **Statut** : permanent / limitation historique
- **Gravité** : faible
- **Description** : le dépôt GitHub a été initialisé tardivement ; les versions 1.x à 2.5 ne sont pas représentées par des commits/tags.
- **Contournement** : [CHANGELOG.md](../CHANGELOG.md) et [MEMORY.md](MEMORY.md) conservent l'historique reconstitué.
- **Risque** : impossible de produire des diffs Git fiables pour ces versions.

## KI-008 — État local externe non auditable

- **Statut** : permanent tant qu'aucun worktree local n'est fourni
- **Gravité** : processus
- **Description** : l'audit GitHub ne permet pas de savoir si un autre ordinateur possède des modifications non commit/push.
- **Contournement** : vérifier `git status` au début de chaque session locale.

## KI-009 — README décalé par rapport au manifest

- **Statut** : résolu en v2.6.3
- **Gravité** : faible
- **Ancien comportement** : le README commençait par v2.6.0 alors que `module.json` était en v2.6.2.
- **Solution** : README restructuré sans historique de version en titre ; version courante explicitement documentée.

## KI-010 — Fiches longues non scrollables

- **Statut** : résolu en v2.0.1
- **Gravité historique** : élevée pour l'utilisabilité
- **Symptôme** : certaines sections n'étaient pas visibles.
- **Solution** : `overflow-y: auto !important`, `overflow-x: hidden !important`, scrollbar visible.
- **Fichier** : `styles/settlements.css`.
- **Test de non-régression** : obligatoire après refonte CSS.

## KI-011 — Table VF 7-42 incohérente

- **Statut** : résolu par convention en v1.5
- **Gravité** : mécanique localisée
- **Description** : plages de d100 « Château/domaine » incohérentes dans la VF, dont `96-71`.
- **Solution** : plages de l'édition anglaise originale ; contenu des rencontres conservé en VF.
- **Fichier** : `scripts/urban.mjs`.
- **Précaution** : ne pas « recorriger » cette table vers la plage imprimée défectueuse sans nouvelle source.
