# Mémoire persistante du projet

## But de ce document

Ce fichier remplace la dépendance à la mémoire de conversation pour les connaissances durables. Il ne doit pas servir de journal de session ; l'état courant appartient à [STATUS.md](STATUS.md) et la passation immédiate à [HANDOVER.md](HANDOVER.md).

## Origine et intention

Le projet a commencé comme un module Foundry destiné à **gérer les villes de Pathfinder 1** à partir des règles du *Guide du Maître*. Il a progressivement évolué d'une fiche de communauté vers un système de campagne urbaine complet.

L'objectif constant est de faciliter le travail du MJ sans faire passer les outils inventés par le module pour des règles officielles Pathfinder.

### Principe majeur validé

Toujours distinguer :

1. **règle PF1** : valeur ou mécanisme provenant d'une source Pathfinder ;
2. **outil de suivi du module** : échelle ou structure ajoutée pour Foundry ;
3. **contenu maison/généré** : valeur décidée par le MJ ou produite par l'assistant.

Exemples :
- tailles de communautés, modificateurs, marché et Danger : mécaniques PF1 ;
- niveaux d'alerte 0–5, opinion -100/+100, niveaux de tension : outils du module ;
- noms de lieux, lois générées, rumeurs générées : propositions du module.

## Cible technique imposée

- Pathfinder **1re édition**.
- Foundry VTT **v13**.
- Système Foundry **PF1 v11.11** comme cible de développement.
- Interface et documentation de projet en français.
- ES modules natifs, pas de bundler actuellement.

Le manifest ne fixe actuellement qu'un minimum/verified Foundry 13 et une dépendance au système `pf1`, sans version précise du système.

## Sources de règles utilisées historiquement

Les développements ont été fondés principalement sur :

- *Pathfinder JdR — Guide du Maître* pour les communautés, marché, Danger et rencontres urbaines ;
- *Pathfinder JdR — Manuel des Joueurs* et suppléments PF1 lorsque les règles de base y renvoient ;
- *Skull & Shackles* pour certains éléments de campagne, notamment l'inconvénient **Sécheresse** ;
- au besoin, les PDF légitimement disponibles dans le contexte de projet ou le site `pathfinder-fr.org`.

Les PDF de travail ne sont **pas** versionnés dans ce dépôt. Un nouvel agent doit consulter une source PF1 licite lorsqu'il doit vérifier une règle au lieu de supposer qu'une ancienne conversation reste accessible.

## Évolution fonctionnelle reconstituée

L'historique Git public ne commence qu'en v2.6.0. La chronologie fonctionnelle antérieure est conservée dans [../CHANGELOG.md](../CHANGELOG.md).

Les étapes structurantes ont été :

- v1.0 : fiche de communauté et calculs de base ;
- v1.1 : quartiers et PNJ liés ;
- v1.2 : lieux structurés ;
- v1.3 : factions structurées ;
- v1.4 : marché dynamique ;
- v1.5 : vie urbaine/rumeurs/rencontres ;
- v1.6 : garde/criminalité ;
- v1.7 : calendrier/évolution ;
- v1.8 : politique/opinion ;
- v1.9 : législation/taxes ;
- v2.0 : assistant de génération ;
- v2.0.1 : défilement des longues fiches ;
- v2.1 : modèles, duplication, import/export ;
- v2.2 : tableau de bord/navigation ;
- v2.3 : réseau politique ;
- v2.4 : Sécheresse et inconvénients personnalisés ;
- v2.5 : avantages personnalisés ;
- v2.6 : bibliothèque de traits et sources.

## Préférences et exigences du propriétaire

- Lorsqu'un script doit être corrigé dans une réponse, fournir le **script complet prêt à copier-coller**.
- Préserver les fonctionnalités déjà acquises et la compatibilité avec les données précédentes.
- Ne pas inventer de règle PF1 manquante pour « compléter » une automatisation.
- Les fiches longues doivent rester **scrollables** ; ce point a déjà provoqué une régression utilisateur et a été corrigé en v2.0.1.
- Les secrets MJ ne doivent pas apparaître dans les cartes de chat publiques.
- Les systèmes de campagne ajoutés doivent être explicitement étiquetés comme tels.
- Quand une mise à jour du module est publiée sur GitHub après autorisation, créer une release correspondante, mettre `module.json` à jour et éviter de conserver des branches de développement inutiles.
- Auteurs du module : **Gélik** et **Caelvanost**.

## Solutions validées

### Documents Foundry

Les villes, quartiers, lieux et factions utilisent des `JournalEntry` avec des sheets personnalisées. Ce choix permet de rester dans un type de document standard et d'ajouter progressivement des flags sans base de données externe.

### Persistance additive

Les sous-systèmes sont séparés dans des flags dédiés (`marketState`, `urbanState`, etc.). Les fonctions de lecture fusionnent généralement les données existantes avec des valeurs par défaut. Cela a permis d'éviter des migrations destructives.

### Liens vers le système PF1

- Actors : UUID conservé plutôt qu'une copie des données.
- Items de marché : UUID/référence d'Item lorsque disponible.
- Liens internes entre Journaux : IDs remappés lors des transferts lorsque prévu.

### Champs historiques conservés

Les anciens champs texte de localités/factions ont été conservés comme notes libres lors de l'introduction des entités structurées. Ne pas les supprimer sans migration explicite.

### Contenus générés

Les éléments automatiques utilisent un marqueur permettant à `resetGeneratedData` de supprimer uniquement le contenu généré sans toucher aux créations manuelles.

## Problèmes historiques utiles à retenir

### Table urbaine 7-42

La VF du *Guide du Maître* contient des plages de d% incohérentes pour « Château/domaine », notamment `96-71`. Le module utilise les plages cohérentes de l'édition anglaise originale pour la résolution, tout en conservant le contenu VF. Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

### Défilement des fiches

Les fiches de ville et de faction sont devenues très longues. Le correctif v2.0.1 impose un `overflow-y: auto` et masque le débordement horizontal. Toute refonte CSS doit tester cette régression.

### Marché

Le module automatise les quantités et la disponibilité hebdomadaire. Il ne fabrique pas une table d'identité d'objets magiques lorsqu'elle n'est pas fournie par la source de règle utilisée ; le MJ peut glisser de vrais Items PF1.

## Approches volontairement évitées/rejetées

- Inventer des tables ou barèmes PF1 absents des sources.
- Remplacer les données existantes par une migration destructive lors de l'ajout d'un sous-système.
- Exposer des notes/secrets MJ dans les messages publics.
- Copier aveuglément des contenus de suppléments comme s'ils étaient libres de droits.
- Générer automatiquement l'identité des objets magiques sans source fiable lorsque le Guide renvoie à d'autres tables.

## Contexte Foundry plus large

Dans les développements PF1 du propriétaire, des scripts peuvent être attachés à des objets via trois phases :
- **Utilisation**, avec notamment le tableau `attacks` ;
- **Après Utilisation** ;
- **Basculer**, avec la variable `state`.

Ce mécanisme n'est pas utilisé par `pf1-settlements` aujourd'hui, mais il fait partie des conventions de l'écosystème de modules du propriétaire.

## Informations non disponibles lors de la restructuration

La restructuration du 6 décembre 2026 n'avait pas accès :
- à un worktree local du propriétaire ;
- à une mémoire locale Codex ;
- au dossier `.codex` ou à ses éventuels états ;
- à des modifications non poussées présentes sur un autre ordinateur.

Ces éléments ne doivent pas être supposés inexistants. Le dépôt GitHub et la documentation présente deviennent la base portable de reprise.
