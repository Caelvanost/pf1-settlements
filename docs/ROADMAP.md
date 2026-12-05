# Feuille de route

## Statut de la feuille de route

À la date de cette mise à jour, **aucune nouvelle fonctionnalité métier n'a été explicitement demandée après la restructuration documentaire**. Les éléments ci-dessous distinguent strictement les demandes validées des suggestions techniques.

## Priorité immédiate — demandée et réalisée

### R-001 — Mémoire documentaire persistante

- **Origine** : demande explicite du 6 décembre 2026.
- **Statut** : réalisée dans v2.6.3.
- **Objectif** : permettre la reprise par un autre agent sans mémoire de conversation.
- **Livrables** : `AGENTS.md`, `docs/*`, `CHANGELOG.md`, `.gitignore`, README restructuré.
- **Critère** : un nouvel agent doit pouvoir identifier architecture, exigences, état, risques, tests et procédure de release depuis le dépôt seul.

## Suggestions techniques — non encore demandées/validées

Ces tâches sont des recommandations issues de l'audit. Elles ne doivent pas être traitées comme des engagements fonctionnels.

### S-001 — Découper la sheet principale

- **Priorité suggérée** : haute.
- **Motif** : `scripts/sheet.mjs` (~160 Ko) et `templates/settlement-sheet.hbs` (~70 Ko) concentrent trop de responsabilités.
- **Proposition** : extraire des contrôleurs/partials par sous-système sans changer le schéma de données.
- **Dépendance** : disposer d'une meilleure couverture de non-régression avant refactorisation.
- **Validation** : comportement identique, diff structurel seulement, scénarios manuels inchangés.

### S-002 — Tests automatisés de domaine

- **Priorité suggérée** : haute.
- **Motif** : pas de tests unitaires actuels.
- **Proposition** : isoler les fonctions pures (calcul, calendrier, taxes, normalisation) et créer un harness avec mocks Foundry minimaux.
- **Validation** : tests reproductibles hors Foundry + conservation des tests manuels runtime.

### S-003 — Test d'intégration Foundry

- **Priorité suggérée** : haute.
- **Motif** : les APIs de sheet/dialog ne peuvent pas être validées par `node --check`.
- **Proposition** : définir une procédure reproductible dans un monde de test Foundry v13/PF1 v11.11 ; automatisation éventuelle seulement si l'environnement le permet.

### S-004 — Réduction de la dépendance à `new Dialog`

- **Priorité suggérée** : moyenne.
- **Motif** : le code mélange ApplicationV2/BaseSheet et dialogues historiques.
- **Proposition** : migrer progressivement vers les API de dialogue recommandées par Foundry v13 après vérification de compatibilité.
- **Risque** : forte surface UI ; ne pas faire en même temps qu'un autre refactor.

### S-005 — Internationalisation réelle

- **Priorité suggérée** : moyenne.
- **Motif** : `lang/fr.json` ne contient que quelques clés ; la majorité des textes UI est codée en français.
- **Proposition** : extraire progressivement les chaînes vers i18n.
- **Contrainte** : l'interface française reste la référence.

### S-006 — Stratégie de migration de données

- **Priorité suggérée** : moyenne.
- **Motif** : la compatibilité repose sur la normalisation à la lecture, sans version de schéma.
- **Proposition** : ajouter un `schemaVersion` uniquement si une évolution future rend une migration nécessaire.
- **Refus actuel** : ne pas introduire une migration juste pour « nettoyer » des données qui fonctionnent.

### S-007 — Licence du dépôt

- **Priorité suggérée** : moyenne.
- **Motif** : aucun `LICENSE` n'est présent.
- **Action nécessaire** : le propriétaire doit choisir explicitement une licence adaptée au code et aux contraintes des contenus PF1.
- **Blocage** : aucune licence ne doit être inventée par un agent.

### S-008 — Borne de version du système PF1

- **Priorité suggérée** : basse à moyenne.
- **Motif** : la cible de développement est PF1 v11.11 mais le manifest ne l'exprime pas.
- **Action** : vérifier les capacités du manifest Foundry v13 et décider s'il faut fixer un minimum/maximum système.
- **Validation** : ne pas bloquer inutilement les versions compatibles.

## Fonctionnalités reportées ou abandonnées

Aucune fonctionnalité explicitement demandée n'est actuellement enregistrée comme abandonnée.

Toute nouvelle suggestion fonctionnelle doit être ajoutée ici avec son origine clairement marquée : **demande utilisateur** ou **proposition technique**.
