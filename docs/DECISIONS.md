# Registre des décisions

Format inspiré des ADR. Lorsque la date historique n'est pas connue, elle est indiquée comme telle plutôt que déduite.

## ADR-001 — JournalEntry comme support principal

- **Date** : inconnue (avant v1.0)
- **Statut** : acceptée
- **Contexte** : le module doit gérer des villes dans Foundry sans introduire un type de document serveur personnalisé.
- **Décision** : représenter villes/quartiers, lieux et factions par des `JournalEntry` marqués par des flags et associés à des sheets personnalisées.
- **Justification historique** : non documentée explicitement ; le code confirme ce choix.
- **Conséquences** : intégration native au répertoire des Journaux ; relations internes basées sur IDs/flags ; nécessité de définir `core.sheetClass`.
- **Références** : `scripts/main.mjs`, `scripts/settlements.mjs`, `scripts/locations.mjs`, `scripts/factions.mjs`.

## ADR-002 — Persistance additive par flags séparés

- **Date** : évolution v1.x
- **Statut** : acceptée
- **Problématique** : ajouter des sous-systèmes sans casser les anciennes fiches.
- **Décision** : conserver `config` et `derived` pour le profil, puis stocker marché, vie urbaine, loi, calendrier, politique et législation dans des flags dédiés.
- **Alternatives** : un objet monolithique ou une migration globale ; non retenus.
- **Conséquences** : bonne compatibilité ascendante, mais plusieurs états à exporter/remapper.
- **Références** : `scripts/markets.mjs`, `urban.mjs`, `law.mjs`, `calendar.mjs`, `politics.mjs`, `legislation.mjs`.

## ADR-003 — Compatibilité avant nettoyage de schéma

- **Date** : v1.2/v1.3 et suivantes
- **Statut** : acceptée
- **Décision** : conserver les champs texte historiques « localités » et « factions » comme notes libres après l'introduction des entités structurées ; les nouveaux champs restent optionnels.
- **Justification** : éviter la perte de données.
- **Conséquences** : coexistence de données structurées et de champs legacy.
- **Références** : `scripts/data.mjs`, `templates/settlement-sheet.hbs`.

## ADR-004 — Distinguer règles PF1 et outils du module

- **Date** : évolution v1.5–v1.9
- **Statut** : acceptée
- **Décision** : les échelles narratives (alerte, opinion, troubles, tensions, gravité, etc.) sont explicitement présentées comme outils de campagne et non règles PF1.
- **Justification** : ne pas inventer de règle officielle absente des sources.
- **Conséquences** : documentation/UI doivent préciser l'origine des mécaniques.
- **Références** : `README.md` historique, `scripts/law.mjs`, `politics.mjs`, `legislation.mjs`.

## ADR-005 — Liens vers Actors/Items plutôt que duplication

- **Date** : v1.1–v1.4
- **Statut** : acceptée
- **Décision** : lier les PNJ/chefs/propriétaires via UUID et utiliser de vrais Items PF1 pour le marché.
- **Conséquences** : données à jour avec le système PF1 ; références potentiellement manquantes si le document source disparaît.
- **Références** : sheets, `markets.mjs`.

## ADR-006 — Ne pas inventer une table d'identité d'objets magiques

- **Date** : v1.4
- **Statut** : acceptée
- **Contexte** : le Guide donne quantités/disponibilité mais renvoie à d'autres tables pour l'identité précise des objets.
- **Décision** : automatiser quantités, semaines et 75 %, mais laisser le MJ choisir/glisser les Items précis.
- **Alternative rejetée** : créer une table non sourcée.
- **Références** : `scripts/markets.mjs`, historique dans `CHANGELOG.md`.

## ADR-007 — Correction pragmatique de la table urbaine 7-42

- **Date** : v1.5
- **Statut** : acceptée
- **Contexte** : la VF de la table « Château/domaine » possède des plages incohérentes.
- **Décision** : utiliser les plages d100 cohérentes de l'édition anglaise originale, en conservant le contenu VF.
- **Conséquences** : divergence volontaire et documentée par rapport à l'impression VF.
- **Références** : `scripts/urban.mjs`, [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## ADR-008 — Contenus générés identifiables et réinitialisables

- **Date** : v2.0 puis v2.1
- **Statut** : acceptée
- **Décision** : marquer les contenus générés et permettre à `resetGeneratedData` de supprimer uniquement ces éléments.
- **Justification** : protéger les créations manuelles du MJ.
- **Références** : `scripts/generator.mjs`, `scripts/transfer.mjs`.

## ADR-009 — Défilement vertical obligatoire des longues fiches

- **Date** : v2.0.1
- **Statut** : acceptée
- **Contexte** : certaines sections devenaient inaccessibles car la fiche dépassait la fenêtre.
- **Décision** : `overflow-y: auto`, `overflow-x: hidden` sur les contenus des sheets de communauté et faction.
- **Conséquences** : toute refonte CSS doit préserver ce comportement.
- **Références** : `styles/settlements.css`.

## ADR-010 — Bibliothèque de traits réutilisables

- **Date** : v2.6.0
- **Statut** : acceptée
- **Décision** : stocker les traits personnalisés globaux dans le setting monde `traitLibrary`, tout en gardant les traits appliqués localement modifiables.
- **Conséquences** : séparation entre catalogue global et copie locale.
- **Références** : `scripts/trait-library.mjs`.

## ADR-011 — Publication GitHub + manifest Foundry stable

- **Date** : 2026-11-11
- **Statut** : acceptée
- **Décision** : héberger le code sur `Caelvanost/pf1-settlements`, utiliser le raw `module.json` de `main` comme manifest stable et une release taggée pour l'asset ZIP.
- **Conséquences** : toute publication doit synchroniser version, tag et URL `download`.
- **Références** : `module.json`, `.github/workflows/release.yml`, commits `8756535`, `a195fa6`, `ac06a6f`.

## ADR-012 — Documentation comme mémoire persistante

- **Date** : 2026-12-06
- **Statut** : acceptée
- **Contexte** : le développement doit pouvoir reprendre depuis un autre compte/ordinateur/assistant sans mémoire conversationnelle.
- **Décision** : instaurer `AGENTS.md` et le corpus `docs/` comme mémoire portable ; l'état, les décisions, exigences et problèmes doivent être mis à jour avec le code.
- **Alternative rejetée** : dépendre de la mémoire ChatGPT/Codex ou d'un dossier local non versionné.
- **Conséquences** : la mise à jour documentaire devient un critère de fin de tâche.
- **Références** : `AGENTS.md`, [INDEX.md](INDEX.md).

## ADR-013 — Pas de commit/push implicite

- **Date** : 2026-12-06
- **Statut** : acceptée
- **Décision** : un agent ne commit/push qu'après autorisation explicite de l'utilisateur. Lorsqu'une mise à jour GitHub du module est autorisée, une release correspondante est obligatoire selon la convention du projet.
- **Conséquences** : distinguer préparation locale et publication.
- **Références** : `AGENTS.md`.
