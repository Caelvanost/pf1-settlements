# Passation pour un nouvel agent

## À lire immédiatement

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. ce document
4. [ARCHITECTURE.md](ARCHITECTURE.md)
5. [REQUIREMENTS.md](REQUIREMENTS.md)
6. [KNOWN_ISSUES.md](KNOWN_ISSUES.md)

## Contexte essentiel

`pf1-settlements` est un module Foundry VTT v13 pour Pathfinder 1, destiné à gérer les communautés et leur vie de campagne. Il est devenu progressivement un système riche autour d'une fiche `JournalEntry`.

Le principe à ne pas perdre : **les règles PF1, les outils ajoutés par le module et les contenus maison/générés doivent rester clairement distingués**.

## État au moment de la passation

- Version : **2.6.3**.
- Branche : `main`.
- Auteurs : Gélik, Caelvanost.
- Le runtime n'a pas été modifié par la restructuration documentaire 2.6.3.
- L'historique Git public ne remonte qu'à v2.6.0 ; les versions précédentes sont reconstituées dans [../CHANGELOG.md](../CHANGELOG.md).
- La documentation persistante est désormais la mémoire de référence.

## Architecture à connaître

- Entrée : `scripts/main.mjs`.
- Données/règles : `scripts/data.mjs`, `scripts/calculator.mjs`.
- Fiche principale : `scripts/sheet.mjs` + `templates/settlement-sheet.hbs`.
- Sous-systèmes domaine : market/urban/law/calendar/politics/legislation.
- Entités : settlements/locations/factions.
- Outils transversaux : generator/transfer/trait-library/faction-network/manager.
- Persistance : flags de `JournalEntry` + deux settings monde.

Voir [ARCHITECTURE.md](ARCHITECTURE.md) pour les clés exactes.

## Instructions prioritaires

- Cible : Foundry v13 + PF1 v11.11.
- Préserver les données existantes.
- Pas de règle PF1 inventée.
- Pas de fuite de secrets MJ dans le chat.
- Préserver le scroll des fiches longues.
- Tout contenu généré doit rester identifiable.
- Avant un changement structurel, vérifier l'impact sur import/export et sur l'API publique.
- Pas de commit/push sans autorisation explicite.
- Après publication GitHub autorisée : release obligatoire et manifest cohérent.

## Derniers problèmes/risques importants

- pas de tests runtime automatisés ;
- `scripts/sheet.mjs` et son template sont monolithiques ;
- i18n partielle ;
- usage de `new Dialog` à surveiller avec Foundry ;
- pas de fichier LICENSE ;
- version système PF1 non bornée dans le manifest.

Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Décisions récentes

- documentation Git comme mémoire persistante (ADR-012) ;
- commit/push uniquement sur autorisation explicite, puis release obligatoire en cas de publication module (ADR-013).

## Travaux en cours

Aucun travail métier volontairement en cours au moment de cette passation.

## Prochaines actions concrètes recommandées

1. Sur une machine de développement réelle : vérifier `git status` avant toute chose.
2. Effectuer un smoke test complet dans Foundry v13/PF1 v11.11.
3. Choisir la prochaine priorité avec le propriétaire.
4. Si une refactorisation est demandée, commencer par ajouter des tests sur les fonctions de domaine.
5. Demander au propriétaire de choisir une licence si la redistribution tierce est souhaitée.

## Précautions particulières

### Historique local inconnu

La session de restructuration n'avait **pas accès** aux fichiers locaux non poussés ni à une mémoire locale Codex. Si un autre ordinateur contient un travail en cours, ne pas l'écraser.

### Sources Pathfinder

Les PDF utilisés historiquement ne sont pas dans le dépôt. Vérifier les règles depuis une source licite. Ne pas recopier de longs passages protégés dans le code ou la documentation.

### Release

Le manifest stable est :

~~~text
https://raw.githubusercontent.com/Caelvanost/pf1-settlements/main/module.json
~~~

Le workflow de release attend que la version et l'URL `download` soient cohérentes.

## Connaissances potentiellement manquantes

- Aucun inventaire des mondes Foundry réels utilisant le module.
- Aucun corpus de sauvegardes de données anciennes n'est versionné.
- Aucun résultat de test complet Foundry n'est archivé.
- Aucun choix de licence n'est documenté.
- Les justifications historiques de certains premiers choix (avant v2.6) sont parfois inférées du code ; [DECISIONS.md](DECISIONS.md) marque les dates/justifications inconnues au lieu de les inventer.
