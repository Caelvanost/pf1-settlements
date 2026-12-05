# PF1 - Villes et Communautés

Module Foundry VTT de gestion avancée des communautés pour **Pathfinder 1re édition**.

- Module ID : `pf1-settlements`
- Version : **2.6.3**
- Auteurs : **Gélik**, **Caelvanost**
- Cible : **Foundry VTT v13**
- Système cible de développement : **PF1 v11.11**
- Dépôt : https://github.com/Caelvanost/pf1-settlements

## Objectifs

Le module transforme les règles de communautés de Pathfinder 1 en outils Foundry structurés tout en séparant clairement :

- les mécaniques PF1 issues des règles ;
- les outils de suivi ajoutés par le module ;
- les valeurs et contenus personnalisés du MJ.

La compatibilité des données existantes est prioritaire : les versions successives ont privilégié l'ajout de flags et de valeurs par défaut plutôt que des migrations destructives.

## Fonctionnalités

Le module fournit notamment :

- fiches de villes/communautés et quartiers, avec taille, alignement, gouvernement, six modificateurs, Danger, démographie et marché ;
- PNJ importants reliés à des Actors PF1 ;
- lieux/établissements structurés et responsables liés ;
- factions, zones d'influence, relations et réseau politique ;
- marché hebdomadaire, stocks d'Items PF1 et disponibilité ;
- rumeurs, événements et rencontres urbaines ;
- garde, autorités, patrouilles et registre criminel ;
- calendrier, événements datés, projets et évolution démographique ;
- opinion publique, réputation locale, troubles et tensions de factions ;
- lois, édits, taxes et prélèvements ;
- assistant de génération de communautés ;
- modèles, duplication, import/export JSON et conversion ville ↔ quartier ;
- tableau de bord, navigation rapide et défilement vertical des fiches longues ;
- avantages/inconvénients personnalisés et bibliothèque réutilisable de traits avec source.

Voir [CHANGELOG.md](CHANGELOG.md) pour l'historique reconstitué des versions.

## Prérequis

- Foundry VTT v13.
- Système Foundry `pf1` installé. Le développement vise PF1 v11.11.
- Droits de MJ pour les opérations de gestion.

Le manifest actuel ne borne pas la version du système PF1 ; voir [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

## Installation

Dans Foundry VTT, installer le module à partir du manifest :

~~~text
https://raw.githubusercontent.com/Caelvanost/pf1-settlements/main/module.json
~~~

Puis activer **PF1 - Villes et Communautés** dans le monde PF1.

## Utilisation

Le module ajoute des actions de création **Ville PF1** et **Faction PF1** au répertoire des Journaux pour les MJ.

Le gestionnaire principal est disponible dans les paramètres du module sous **Gestionnaire de villes PF1**. Il permet de créer/ouvrir les villes, quartiers, lieux, factions, modèles, réseau politique et bibliothèque de traits.

Les données sont stockées dans des `JournalEntry` et dans les flags du namespace `pf1-settlements`. Les détails sont décrits dans [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Configuration et données

Deux réglages monde non affichés directement stockent des données globales :

- `communityTemplates` : modèles personnels de communautés ;
- `traitLibrary` : bibliothèque personnelle de traits.

Les références aux Actors/Items externes utilisent des UUID lorsque possible. Les relations entre Journaux utilisent des identifiants de documents et sont remappées lors des importations/duplications prévues par le module.

## Développement

Le projet n'utilise actuellement ni bundler ni gestionnaire de paquets. Les fichiers `.mjs`, Handlebars et CSS sont chargés directement par Foundry.

Validation statique minimale :

~~~bash
for f in scripts/*.mjs; do node --check "$f"; done
node -e "JSON.parse(require('fs').readFileSync('module.json','utf8')); JSON.parse(require('fs').readFileSync('lang/fr.json','utf8'));"
~~~

Voir :

- [AGENTS.md](AGENTS.md) — règles permanentes pour les agents ;
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) — environnement et procédure de développement ;
- [docs/TESTING.md](docs/TESTING.md) — stratégie de validation ;
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — architecture détaillée ;
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — exigences fonctionnelles et techniques.

## Publication

`.github/workflows/release.yml` construit l'archive Foundry et crée/met à jour une release GitHub lorsque `module.json` change sur `main`.

Le champ `download` de `module.json` doit toujours pointer vers l'asset du tag correspondant à la version.

## Compatibilité et limites

Le module est conçu pour Foundry v13 et le système PF1. Une partie de l'interface combine les API ApplicationV2/BaseSheet de v13 avec des `Dialog` historiques ; cela fonctionne dans l'état connu du projet mais constitue une zone à surveiller.

Aucune suite de tests runtime Foundry automatisée n'existe encore. Les validations de publication doivent donc combiner contrôles statiques et tests manuels.

## Documentation

L'index complet se trouve dans [docs/INDEX.md](docs/INDEX.md). Pour reprendre le projet sans historique de conversation, commencer par [AGENTS.md](AGENTS.md), [docs/STATUS.md](docs/STATUS.md) et [docs/HANDOVER.md](docs/HANDOVER.md).

## Licence

Aucun fichier `LICENSE` n'est présent dans le dépôt à ce jour. Le statut de licence du code du module reste à clarifier avant une redistribution par des tiers. Les règles Pathfinder utilisées par le module doivent être traitées en respectant les licences et la Product Identity applicables.
