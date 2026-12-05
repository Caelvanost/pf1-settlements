# Changelog

Ce fichier conserve l'historique fonctionnel disponible. Les versions **1.0.0 à 2.5.0** sont reconstituées à partir de l'ancien README et de l'historique de développement conversationnel ; leurs dates exactes et tags Git ne sont pas disponibles dans le dépôt actuel. L'historique Git public commence en pratique avec la publication de la v2.6.0 le 11 novembre 2026.

## [2.6.3] - 2026-12-06

### Ajouts
- Architecture documentaire persistante : `AGENTS.md`, `docs/`, `CHANGELOG.md`, `.gitignore`.
- Documentation d'architecture, exigences, décisions, conventions, développement, tests, état et passation.
- Workflow CI statique pour la syntaxe JS, les JSON et les fichiers documentaires obligatoires.

### Modifications
- README recentré sur l'installation, l'usage, la compatibilité et la navigation documentaire.
- Workflow de release étendu pour embarquer la documentation développeur.
- Aucun changement fonctionnel du runtime du module.

## [2.6.2] - 2026-11-11

### Modifications
- Ajout de **Caelvanost** comme second auteur.
- Version manifest portée à 2.6.2.

## [2.6.1] - 2026-11-11

### Modifications
- Auteur principal du manifest changé en **Gélik**.
- Version manifest portée à 2.6.1.

## [2.6.0] - 2026-11-11

### Ajouts
- Bibliothèque globale de traits de communauté.
- Sources explicites pour les traits intégrés et personnalisés.
- Création, modification, import/export JSON et application de traits réutilisables.
- Enregistrement d'un trait local dans la bibliothèque.
- `Sécheresse` identifiée comme provenant de *Skull & Shackles*.

### Compatibilité
- Pas de migration destructive ; données v1.x à v2.5 conservées.

## [2.5.0] - date inconnue

### Ajouts
- Avantages personnalisés symétriques aux inconvénients personnalisés.
- Effets personnalisables sur les six modificateurs, Danger, valeur de base, limite d'achat et incantation.
- Les avantages personnalisés actifs comptent dans la limite d'avantages de la taille de communauté.
- Publication des avantages personnalisés actifs dans le profil.

## [2.4.0] - date inconnue

### Ajouts
- Inconvénient **Sécheresse** : Loi -4, Danger +10.
- Inconvénients personnalisés activables/désactivables avec effets mécaniques et notes/source.
- Assistant de création mis à jour avec Sécheresse.

## [2.3.0] - date inconnue

### Ajouts
- Vue **Réseau politique** globale ou filtrée par ville.
- Représentation graphique des factions, relations et tensions politiques.
- Masquage optionnel des relations neutres et ouverture directe des fiches.

## [2.2.0] - date inconnue

### Ajouts
- Tableau de bord synthétique des villes/quartiers.
- Alertes cliquables.
- Navigation collante vers les grandes sections des fiches.
- Tableau de bord/navigation équivalents sur les factions.

## [2.1.0] - date inconnue

### Ajouts
- Duplication sélective de communautés.
- Export/import JSON avec remappage des identifiants.
- Modèles personnels et cinq modèles génériques : village de pêcheurs, port commercial, port pirate, petite ville fortifiée, métropole.
- Transformation ville ↔ quartier.
- Réinitialisation des seuls contenus marqués comme générés automatiquement.

## [2.0.1] - date inconnue

### Corrections
- Défilement vertical visible pour les fiches de communauté et de faction.
- Blocage du débordement horizontal.
- Compatibilité avec les fenêtres redimensionnables Foundry v13.

## [2.0.0] - date inconnue

### Ajouts
- Assistant de création en quatre étapes.
- Création de ville/quartier.
- Proposition de profil, population, lieux, factions, rumeurs et réglementations.
- Les contenus narratifs générés sont marqués comme propositions du module, pas comme règles PF1.
- API publique `SettlementGenerator`.

## [1.9.0] - date inconnue

### Ajouts
- Registre de lois/édits et états projet/en vigueur/suspendue/abrogée.
- Taxes et prélèvements en pourcentage ou montant fixe.
- Création d'infractions dans le registre criminel.
- Impacts politiques optionnels et publication du code local.
- Persistance : `flags.pf1-settlements.legislationState`.

## [1.8.0] - date inconnue

### Ajouts
- Opinion publique, troubles sociaux, réputations locales et tensions de factions.
- Conséquences politiques historisées.
- Outil « Test de communauté » basé sur les six modificateurs PF1.
- Persistance : `flags.pf1-settlements.politicsState`.

## [1.7.0] - date inconnue

### Ajouts
- Calendrier configurable, dates importantes et événements récurrents.
- Projets/travaux avec progression.
- Évolution démographique et chronique.
- Synchronisation optionnelle avec les semaines de marché.
- Persistance : `flags.pf1-settlements.calendarState`.

## [1.6.0] - date inconnue

### Ajouts
- Autorités liées à des Actors PF1.
- Formations de garde et historique de déploiement.
- Registre criminel, avis de recherche et niveau d'alerte.
- Persistance : `flags.pf1-settlements.lawState`.

## [1.5.0] - date inconnue

### Ajouts
- Rumeurs et événements urbains structurés.
- Tables de rencontres urbaines 7-41 à 7-48 avec Danger.
- Historique des rencontres.
- Persistance : `flags.pf1-settlements.urbanState`.

### Correction de source
- La table 7-42 française « Château/domaine » contient des plages incohérentes, dont `96-71`. Le module emploie les plages de l'édition anglaise originale pour rendre la table résoluble, tout en conservant le contenu des rencontres de la VF.

## [1.4.0] - date inconnue

### Ajouts
- Marché hebdomadaire et quantités d'objets magiques par taille de communauté.
- Règle de disponibilité à 75 % pour les objets sous la valeur de base.
- Stock explicite de véritables Items PF1, vendeurs liés aux lieux et objets vendus.
- Persistance : `flags.pf1-settlements.marketState`.

## [1.3.0] - date inconnue

### Ajouts
- Fiches de factions/organisations en `JournalEntry`.
- Chef lié à un Actor, siège lié à un lieu.
- Zones d'influence et relations synchronisées.
- Champs publics/MJ et publication contrôlée dans le chat.

## [1.2.0] - date inconnue

### Ajouts
- Fiches de lieux/établissements structurées en `JournalEntry`.
- Responsable lié à un Actor PF1.
- Types, prix, services, rumeurs, secrets et notes.
- Détection des lieux orphelins.
- Conservation du champ texte historique « Localités — notes libres ».

## [1.1.0] - date inconnue

### Ajouts
- Quartiers en tant que communautés enfants.
- PNJ importants liés aux Actors PF1.
- Arborescence ville → quartiers dans le gestionnaire.

## [1.0.0] - date inconnue

### Ajouts
- Première fiche de communauté PF1.
- Huit tailles de communauté, alignement, gouvernement, six modificateurs, Danger, démographie et marché.
- Avantages/inconvénients génériques.
- Calculs dérivés et ajustements manuels.
- Outils de marché initiaux, appel de la garde, publication/copie du profil.

> Les détails historiques antérieurs à v2.6.0 ne sont pas attestés par des commits Git de ce dépôt ; ils proviennent de la documentation et de l'historique de développement disponibles lors de la restructuration.
