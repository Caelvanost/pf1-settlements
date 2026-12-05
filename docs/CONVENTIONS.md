# Conventions de développement

## Langue

- Documentation et interface de référence : **français**.
- Identifiants techniques, API Foundry et noms de symboles : anglais lorsque déjà établis.
- Ne pas renommer un symbole existant uniquement pour le traduire.

## JavaScript

- Modules ES `.mjs`.
- Classes : `PascalCase`.
- Fonctions/variables : `camelCase`.
- Constantes exportées : `UPPER_SNAKE_CASE` lorsqu'elles sont réellement constantes globales.
- Fichiers : noms courts en `kebab-case` ou mots simples selon l'existant.
- Préférer `const` ; utiliser `let` pour les valeurs réassignées.
- Les helpers domaine exportés utilisent actuellement des noms `get*State`, `save*State`, `add*`, `update*`, `remove*`.
- Utiliser `foundry.utils.mergeObject` / `deepClone` selon les patterns du projet pour préserver les champs historiques.

## Données

- Namespace de flags : `pf1-settlements`.
- Une nouvelle fonctionnalité persistante importante doit préférer un flag dédié plutôt que gonfler arbitrairement `config`.
- Les données dérivées doivent pouvoir être recalculées depuis la configuration source lorsque c'est raisonnable.
- Les références Actors/Items doivent préférer des UUID plutôt qu'une copie du document.
- Les liens internes entre Journaux doivent prévoir les cas de document manquant.
- Toute opération de duplication/import doit examiner les IDs à remapper.

## UI Foundry

- Cible v13 : privilégier les API Foundry v13 déjà utilisées (`BaseSheet`, `ApplicationV2`, `HandlebarsApplicationMixin`).
- Ne pas introduire de nouvelle dépendance UI externe sans justification.
- Les fenêtres doivent rester redimensionnables.
- Préserver le scroll vertical de la fiche de communauté/faction.
- Éviter le scroll horizontal.
- Toute action destructive doit être réservée au MJ et demander confirmation si le risque de perte est significatif.
- Les listes doivent gérer les références manquantes avec un libellé explicite plutôt qu'échouer silencieusement.

## Sécurité d'affichage

- Échapper le contenu utilisateur injecté dans du HTML construit par script.
- Ne jamais inclure les champs `secrets`/notes MJ dans une carte publique sauf demande explicite.
- Ne pas insérer de HTML arbitraire provenant d'un champ utilisateur sans sanitisation.

## Règles PF1

- Une constante mécanique officielle doit pouvoir être reliée à une source PF1.
- Un outil maison doit être nommé/documenté comme outil du module.
- Ne pas « corriger » une règle à partir de mémoire si une source est disponible.
- Pour un supplément spécifique, documenter sa provenance dans le trait/règle lorsque le système le permet.

## Commentaires

- Commenter les raisons et contraintes, pas les opérations évidentes.
- Pour les contournements de source (ex. table 7-42), conserver un commentaire ou une entrée documentaire expliquant pourquoi.
- Éviter les commentaires de version dispersés si l'information appartient au changelog ; les commentaires CSS existants peuvent être conservés.

## Gestion des erreurs

- Les erreurs bloquantes doivent produire une exception ou notification compréhensible.
- Une référence externe manquante doit être tolérée lorsque possible et affichée comme manquante.
- Utiliser `console.warn` pour une récupération non bloquante utile au diagnostic ; éviter le bruit console systématique.

## Internationalisation

L'i18n actuelle est partielle. Pour tout nouveau texte :
- si la zone est déjà i18n, ajouter une clé ;
- sinon, le français direct est toléré pour cohérence avec l'existant, mais éviter d'aggraver inutilement la dette ;
- une migration globale d'i18n doit être une tâche dédiée.

## Git

- Branche principale : `main`.
- Versionnement sémantique.
- Messages de commit courts, de préférence style Conventional Commits : `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- Pas de force-push.
- Pas de réécriture d'historique.
- Pas de commit/push sans autorisation explicite.
- Après publication autorisée : release GitHub obligatoire et `module.json` cohérent.
- Nettoyer les branches de développement inutiles après publication.

## Documentation

- Les liens Markdown internes doivent être relatifs.
- Ne pas dupliquer l'état courant dans plusieurs fichiers.
- Signaler explicitement **confirmé**, **hypothèse**, **proposition** ou **inconnu** si le statut n'est pas évident.
- Les numéros d'exigences/ADR/issues doivent rester stables.
- Mettre à jour la mémoire seulement pour les connaissances durables.

## Communication avec le propriétaire

Lorsqu'un script doit être fourni pour être collé dans Foundry, renvoyer le fichier/script complet plutôt qu'une liste de fragments à remplacer.
