# Exigences fonctionnelles et techniques

Les identifiants servent à relier demandes, code, tests et décisions. Une exigence « implémentée » signifie que le code correspondant existe ; elle n'implique pas qu'un test runtime ait été exécuté récemment.

## Principes globaux

### REQ-GEN-001 — Pathfinder 1re édition

Le module doit se baser sur les règles Pathfinder 1e. Les mécaniques présentées comme officielles doivent être sourcées/confirmables.

**Acceptation** : aucune règle inventée n'est présentée comme règle PF1.

### REQ-GEN-002 — Séparation officiel / outil / maison

Toute échelle ou automatisation non officielle doit être identifiable comme outil du module ou choix du MJ.

**Référence** : ADR-004.

### REQ-GEN-003 — Compatibilité des données

Les évolutions doivent préserver autant que possible les fiches des versions antérieures et éviter les migrations destructives.

**Acceptation** : les champs manquants sont normalisés par défaut ; aucune suppression silencieuse de données legacy.

### REQ-GEN-004 — Confidentialité MJ

Les actions de publication au chat ne doivent pas révéler les secrets/notes MJ prévus comme privés.

## Communautés

### REQ-SET-001 — Profil de communauté

Une communauté doit gérer :
- taille parmi les huit catégories PF1 ;
- alignement ;
- gouvernement ;
- six modificateurs : Corruption, Criminalité, Économie, Loi, Folklore, Société ;
- Danger ;
- population/démographie ;
- valeur de base, limite d'achat, incantation et quantités d'objets magiques ;
- avantages/inconvénients et ajustements manuels.

**Implémentation** : `scripts/data.mjs`, `calculator.mjs`, `sheet.mjs`.

### REQ-SET-002 — Quartiers

Une ville peut contenir des quartiers, chacun étant une fiche de communauté complète liée par `parentSettlementId`.

### REQ-SET-003 — PNJ importants

Les PNJ peuvent être liés à de vrais Actors PF1 par UUID et ouverts depuis la fiche.

### REQ-SET-004 — Scroll et navigation

Toutes les sections d'une fiche longue doivent rester accessibles. Les fiches de communauté/faction doivent conserver un défilement vertical fonctionnel.

## Lieux

### REQ-LOC-001 — Lieux structurés

Le module doit gérer des `JournalEntry` de lieu avec type, rattachement ville/quartier, niveau de prix, adresse, description, services, rumeurs, secrets et notes.

### REQ-LOC-002 — Responsable

Un lieu peut référencer un Actor PF1 comme propriétaire/responsable.

## Factions

### REQ-FAC-001 — Fiche de faction

Une faction doit gérer type, chef, siège, description, objectifs, ressources, méthodes, rumeurs, secrets et notes.

### REQ-FAC-002 — Influences et relations

Une faction peut exercer plusieurs influences par ville/quartier et avoir des relations structurées avec d'autres factions. Les relations modifiées via l'API doivent rester symétriques.

### REQ-FAC-003 — Réseau politique

Une vue doit synthétiser factions, relations et tensions, avec filtre et ouverture des fiches.

## Marché

### REQ-MKT-001 — Marché PF1

La taille de communauté détermine valeur de base, limite d'achat, incantation et emplacements d'objets magiques.

### REQ-MKT-002 — Disponibilité hebdomadaire

Les objets sous/à la valeur de base utilisent la chance de disponibilité prévue par les règles intégrées (75 %) et un résultat ne doit pas être relancé plusieurs fois dans la même semaine.

### REQ-MKT-003 — Stock réel

Le MJ peut ajouter de vrais Items PF1 au stock, avec prix, quantité, puissance, vendeur et état.

### REQ-MKT-004 — Pas de table inventée

Le module ne doit pas inventer l'identité des objets magiques si la source de règle utilisée renvoie à d'autres tables ; il automatise quantités/disponibilité et accepte les Items choisis par le MJ.

## Vie urbaine

### REQ-URB-001 — Rumeurs/événements

Rumeurs et événements doivent être structurés et séparer informations publiques et MJ.

### REQ-URB-002 — Rencontres urbaines

Le module gère les tables urbaines intégrées, applique `1d100 + Danger` selon le mécanisme prévu et conserve un historique.

### REQ-URB-003 — Table 7-42

La résolution doit conserver la correction documentée de la table VF incohérente. Voir ADR-007.

## Garde et criminalité

### REQ-LAW-001 — Autorités

Le module peut relier des Actors aux rôles de garde/officier/capitaine/geôlier.

### REQ-LAW-002 — Appeler la garde

Le mécanisme existant de Diplomatie + Loi et délai doit rester conforme à la règle source implémentée.

### REQ-LAW-003 — Registre criminel

Infractions/affaires doivent gérer suspect, gravité, état, lieu, faction, sanctions, preuves et notes MJ.

## Calendrier

### REQ-CAL-001 — Calendrier configurable

Le calendrier doit permettre de définir mois, durées, semaine et nom d'année sans imposer un calendrier de Golarion non sourcé.

### REQ-CAL-002 — Évolution

Événements datés, projets, population et timeline doivent suivre l'avancement du temps.

### REQ-CAL-003 — Marché

Une option peut synchroniser les tranches de sept jours avec la semaine de marché.

## Politique

### REQ-POL-001 — Opinion/troubles

Le module suit opinion publique et troubles comme outils de campagne, explicitement non présentés comme barème PF1.

### REQ-POL-002 — Réputations/tensions

Réputations locales et tensions de factions doivent être structurées et historisables.

### REQ-POL-003 — Tests de communauté

L'outil de test doit utiliser le modificateur de communauté approprié tout en laissant au MJ/règle le DD lorsque celui-ci n'est pas universel.

## Législation

### REQ-LEG-001 — Lois/édits

Le module gère type, statut, champ d'application, texte public, sanction, autorité, lieu, date, visibilité et notes.

### REQ-LEG-002 — Taxes/prélèvements

Le module gère montant fixe ou pourcentage, fréquence, assiette, exemptions, percepteur et lieu.

### REQ-LEG-003 — Intégrations

Une infraction peut alimenter le registre criminel et une loi peut appliquer des impacts politiques optionnels.

## Génération et transfert

### REQ-GENR-001 — Assistant

L'assistant crée ville/quartier en plusieurs étapes, avec contenu optionnel.

### REQ-GENR-002 — Marquage du généré

Les contenus narratifs automatiques doivent être identifiables comme générés par le module.

### REQ-XFER-001 — Duplication sélective

Le MJ peut choisir quels sous-systèmes et entités copier.

### REQ-XFER-002 — Import/export JSON

L'export/import doit préserver les relations internes et remapper les IDs lorsqu'ils changent.

### REQ-XFER-003 — Modèles

Le module fournit des modèles génériques et permet des modèles personnels monde.

### REQ-XFER-004 — Réinitialisation sélective

`resetGeneratedData` ne doit supprimer que les éléments identifiés comme générés.

### REQ-XFER-005 — Conversion ville/quartier

Les liens lieux/factions doivent être adaptés lors d'une conversion.

## Traits

### REQ-TRAIT-001 — Traits personnalisés

Avantages et inconvénients personnalisés peuvent modifier les six modificateurs, Danger et paramètres de marché/incantation.

### REQ-TRAIT-002 — Sécheresse

`drought` / « Sécheresse » doit appliquer Loi -4 et Danger +10 selon la source de campagne retenue.

### REQ-TRAIT-003 — Bibliothèque

Le monde peut stocker une bibliothèque réutilisable de traits avec type de source, notes et import/export JSON.

## Exigences techniques

### REQ-TECH-001 — Foundry

Cible : Foundry VTT v13.

### REQ-TECH-002 — PF1

Cible de développement : système PF1 v11.11.

### REQ-TECH-003 — Persistance

Aucune base externe. Données dans documents/flags/settings Foundry.

### REQ-TECH-004 — API

Les fonctions exposées sur `game.modules.get("pf1-settlements").api` sont des points d'intégration à préserver ou à versionner explicitement en cas de rupture.

### REQ-TECH-005 — Release

Toute publication GitHub autorisée du module doit avoir un manifest et un asset de release cohérents avec la version.

### REQ-TECH-006 — Documentation

Tout changement de comportement doit mettre à jour les documents concernés conformément à `AGENTS.md`.

## Comportements explicitement refusés

- inventer des règles officielles ;
- supprimer silencieusement les données historiques ;
- publier des secrets MJ ;
- casser le scroll des longues fiches ;
- supprimer des contenus manuels lors de la réinitialisation du générateur ;
- publier des secrets/outils d'authentification dans Git ;
- prétendre qu'un test a réussi sans l'avoir exécuté.
