# Architecture technique

## Vue d'ensemble

Le module est un module Foundry VTT **sans étape de compilation**. `module.json` charge directement `scripts/main.mjs` et `styles/settlements.css`.

~~~mermaid
flowchart TD
    F[Foundry VTT v13] --> M[scripts/main.mjs]
    M --> S[SettlementSheet]
    M --> L[LocationSheet]
    M --> FA[FactionSheet]
    M --> MG[SettlementManager]
    M --> G[SettlementGenerator]
    M --> N[FactionNetwork]
    M --> TL[TraitLibrary]

    S --> D[Domain modules]
    MG --> D
    G --> D
    N --> D
    TL --> D

    D --> J[(JournalEntry flags)]
    D --> W[(World settings)]
    D --> PF1[Actors / Items PF1]
~~~

## Arborescence technique

- `module.json` : manifest Foundry, compatibilité, auteurs, manifest/download.
- `scripts/main.mjs` : point d'entrée, enregistrement des sheets, settings, API publique et hooks.
- `scripts/data.mjs` : constantes et structures par défaut.
- `scripts/calculator.mjs` : calcul du profil dérivé de communauté et disponibilité magique.
- `scripts/settlements.mjs` : CRUD/logique des villes et quartiers.
- `scripts/locations.mjs` : logique des lieux.
- `scripts/factions.mjs` : logique des factions, influences et relations.
- `scripts/markets.mjs` : marché hebdomadaire et stock.
- `scripts/urban.mjs` : rumeurs, événements et rencontres.
- `scripts/law.mjs` : garde, autorités et affaires criminelles.
- `scripts/calendar.mjs` : calendrier, projets, population et timeline.
- `scripts/politics.mjs` : opinion, troubles, réputations, tensions.
- `scripts/legislation.mjs` : lois, édits, taxes/prélèvements.
- `scripts/generator.mjs` : assistant de génération.
- `scripts/transfer.mjs` : duplication, import/export, modèles, conversion ville/quartier.
- `scripts/trait-library.mjs` : bibliothèque de traits réutilisables.
- `scripts/faction-network.mjs` : vue réseau des factions.
- `scripts/sheet.mjs` : sheet principale de communauté ; contrôleur UI majeur.
- `scripts/faction-sheet.mjs` / `location-sheet.mjs` : sheets spécialisées.
- `scripts/manager.mjs` : gestionnaire global.
- `templates/*.hbs` : vues Handlebars.
- `styles/settlements.css` : styles de toutes les interfaces.
- `lang/fr.json` : i18n minimale ; une grande partie des textes reste codée en français directement.

## Cycle de vie Foundry

### `init`

Dans `scripts/main.mjs` :

1. enregistrement de `SettlementSheet`, `LocationSheet` et `FactionSheet` via `DocumentSheetConfig.registerSheet` ;
2. enregistrement des settings monde `communityTemplates` et `traitLibrary` ;
3. enregistrement du menu `manager`.

### `ready`

Le module expose une API publique sur :

~~~js
game.modules.get("pf1-settlements").api
~~~

Cette API agrège les fonctions de création, calcul, marché, vie urbaine, droit, calendrier, politique, transfert et traits.

### Hooks de répertoire

`renderJournalDirectory` ajoute des boutons MJ **Ville PF1** et **Faction PF1**.

`createJournalEntry` force le `core.sheetClass` approprié lorsqu'un Journal porte les flags `isSettlement`, `isLocation` ou `isFaction`.

## Modèle de données

### Communauté / quartier

Document : `JournalEntry`.

Flags principaux :

| Clé | Rôle |
|---|---|
| `flags.pf1-settlements.isSettlement` | Marqueur de type |
| `config` | Données éditables de la communauté |
| `derived` | Résultat calculé de `calculateSettlement(config)` |
| `marketState` | État du marché |
| `urbanState` | Rumeurs, événements, historique de rencontres |
| `lawState` | Alerte, autorités, crimes, patrouilles |
| `calendarState` | Calendrier, événements, projets, population, timeline |
| `politicsState` | Opinion, troubles, réputations, tensions, conséquences |
| `legislationState` | Lois, taxes et historique |
| `generatedByAssistant` | Marqueur de contenu généré lorsque utilisé |

Un quartier est une communauté dont `config.parentSettlementId` pointe vers la ville parente.

### Configuration de communauté

`defaultSettlementConfig()` dans `scripts/data.mjs` définit notamment :

- `type`, `alignment`, `government` ;
- surnom/rôle de campagne ;
- `parentSettlementId` ;
- PNJ liés ;
- démographie et champs texte historiques ;
- religion officielle, cibles racistes, maladie, modificateur maudit ;
- avantages/inconvénients natifs et personnalisés ;
- ajustements manuels des six modificateurs, Danger et marché.

### Données dérivées

`calculateSettlement` produit notamment :

- libellé/type et plage de population ;
- limite d'avantages et dépassement ;
- modificateurs finaux + ventilation ;
- Danger ;
- marché : valeur de base, limite d'achat, incantation, quantités d'objets magiques et pauvreté.

Le résultat est enregistré dans `flags.pf1-settlements.derived` lors des sauvegardes/recalculs.

### Lieu

Document : `JournalEntry`.

- `isLocation`
- `locationConfig`
- liens vers ville/quartier ;
- type/prix/adresse/tags ;
- propriétaire par UUID Actor ;
- description/services/rumeurs/secrets/notes.

### Faction

Document : `JournalEntry`.

- `isFaction`
- `factionConfig`
- chef par UUID Actor ;
- siège par ID de lieu ;
- influences : ville/quartier + niveau ;
- relations : faction cible + état ;
- champs publics et MJ.

Les relations sont écrites de façon symétrique par `setFactionRelation`.

## Settings monde

| Clé | Définition | Stockage |
|---|---|---|
| `communityTemplates` | `TEMPLATE_SETTING` dans `transfer.mjs` | String JSON |
| `traitLibrary` | `TRAIT_LIBRARY_SETTING` dans `trait-library.mjs` | String JSON |

Ces settings sont `scope: "world"`, `config: false`.

## Références externes

- Actors PF1 : UUID et nom/image de présentation selon les écrans.
- Items PF1 du marché : les helpers de `markets.mjs` lisent le prix et stockent la référence nécessaire au stock.
- Journaux liés : identifiants Foundry, avec remappage lors des opérations de transfert prévues par `transfer.mjs`.

## API publique

L'API exposée par `main.mjs` inclut les grands groupes suivants :

- communautés : `createSettlement`, `createDistrict`, `getSettlements`, etc. ;
- lieux : `createLocation`, `getLocations`, etc. ;
- factions : `createFaction`, influences et relations ;
- calcul : `calculateSettlement` ;
- marché : lecture/sauvegarde, génération de slots, semaine, stock ;
- vie urbaine : rumeurs, événements, rencontres ;
- loi : alerte, autorités, crimes, patrouilles ;
- calendrier : date, entrées, projets, population ;
- politique : opinion, troubles, réputation, tensions ;
- législation : lois, taxes et calculs ;
- transfert/modèles ;
- bibliothèque de traits ;
- classes UI : Manager, Generator, Network, Sheets.

Avant de modifier cette API, vérifier les usages externes potentiels : elle constitue un point d'extension public même s'il n'existe pas encore de versionnement d'API formel.

## Flux principal de sauvegarde

~~~mermaid
sequenceDiagram
    participant U as MJ
    participant S as SettlementSheet
    participant C as calculateSettlement
    participant J as JournalEntry

    U->>S: modifie le formulaire
    S->>S: fusionne config existante + formulaire
    S->>C: calculateSettlement(config)
    C-->>S: derived
    S->>J: update(config, derived)
    J-->>S: document mis à jour
    S->>S: render()
~~~

Les sous-systèmes spécialisés utilisent leurs propres fonctions `get*State` / `save*State` et leur flag dédié.

## Compatibilité

Le projet évite une migration globale de schéma. Les fonctions de lecture normalisent/fusionnent les états avec des valeurs par défaut. Les nouveaux champs de config sont optionnels pour les anciennes fiches.

Cette stratégie facilite la compatibilité mais augmente le besoin de tests de non-régression sur des données anciennes.

## Points d'extension

- ajouter un nouveau sous-système sous forme de module domaine + flag séparé ;
- exposer les helpers utiles dans `mod.api` ;
- ajouter une section UI à la sheet principale ;
- ajouter des traits via la bibliothèque plutôt que coder chaque supplément en dur lorsque le comportement peut être décrit par les effets génériques ;
- ajouter des modèles de communauté génériques dans `BUILTIN_TEMPLATES`.

## Dépendances

Dépendances runtime explicites :

- Foundry VTT v13 ;
- système `pf1` ;
- APIs Foundry : `foundry.applications`, `JournalEntry`, `game.settings`, `Hooks`, `Roll`, `ChatMessage`, `fromUuid`.

Aucune dépendance npm n'est déclarée.

## Dette architecturale principale

- `scripts/sheet.mjs` est très volumineux (~160 Ko) et concentre de nombreux contrôleurs de sous-systèmes.
- `templates/settlement-sheet.hbs` est également très volumineux (~70 Ko).
- `deepMerge` et `escapeHtml` sont dupliqués entre plusieurs sheets.
- l'i18n est partielle ;
- de nombreux dialogues utilisent encore `new Dialog` alors que le reste de l'UI utilise les API v13 ;
- absence de tests runtime automatisés.

Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md) et [ROADMAP.md](ROADMAP.md).
