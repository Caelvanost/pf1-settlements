# AGENTS.md

## Projet

**PF1 - Villes et Communautés** (`pf1-settlements`) est un module Foundry VTT pour gérer des communautés Pathfinder 1 : villes, quartiers, lieux, factions, marchés, vie urbaine, autorités, calendrier, politique, législation, génération assistée, import/export et traits de communauté.

Cible permanente : **Foundry VTT v13** avec le système **PF1 v11.11**. Le manifest impose Foundry v13 et le système `pf1`, mais ne borne pas actuellement la version du système PF1.

## Sources de vérité

1. Le **code source** décrit ce qui est actuellement implémenté.
2. [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) décrit le comportement attendu.
3. [docs/DECISIONS.md](docs/DECISIONS.md) décrit les décisions validées.
4. [docs/MEMORY.md](docs/MEMORY.md) conserve le contexte durable non déductible du code.
5. [docs/STATUS.md](docs/STATUS.md) et [docs/HANDOVER.md](docs/HANDOVER.md) décrivent l'état de reprise.
6. Les règles de jeu doivent être fondées sur **Pathfinder 1re édition**. Pour les règles de communautés, privilégier le *Guide du Maître* et les sources PF1 pertinentes. Ne pas inventer une règle officielle : distinguer explicitement règle PF1, outil du module et règle maison.

## Contraintes impératives

- Préserver les données existantes et la compatibilité des mondes ; éviter les migrations destructives.
- Ne pas modifier le comportement du module pour une préférence documentaire ou esthétique sans demande fonctionnelle.
- Ne jamais publier de secret, jeton, mot de passe, fichier d'authentification ChatGPT/Codex ou contenu aveuglément copié depuis `.codex/`.
- Ne jamais réécrire l'historique Git ni effectuer de push forcé.
- Ne pas supprimer, déplacer ou renommer un fichier source sans justification technique documentée.
- Ne pas présenter un test non exécuté comme réussi.
- Les textes destinés aux joueurs ne doivent pas révéler les champs MJ/secrets.
- Les contenus générés par l'assistant doivent rester identifiés comme **propositions du module**, pas comme tables/règles PF1 officielles.
- Lorsqu'un script est fourni à l'utilisateur pour copier-coller, fournir le **script complet**, pas seulement un fragment de remplacement.
- Dans le contexte Foundry PF1 général, les scripts d'objet peuvent être appelés en **Utilisation** (avec `attacks`), **Après Utilisation**, et **Basculer** (avec `state`). Le module Settlements n'en dépend pas actuellement.

## Début de session

Avant toute modification :

1. Lire `AGENTS.md`.
2. Lire [docs/STATUS.md](docs/STATUS.md).
3. Lire [docs/HANDOVER.md](docs/HANDOVER.md).
4. Consulter [docs/INDEX.md](docs/INDEX.md).
5. Lire les sections pertinentes de la documentation.
6. Vérifier l'état Git et la branche.
7. Identifier les modifications locales éventuelles.
8. Examiner les contraintes et décisions existantes avant de modifier le code.

Si l'environnement ne permet pas de voir un worktree local ou une mémoire externe, le signaler au lieu de supposer qu'il est propre.

## Pendant le développement

- Respecter les décisions acceptées et les exigences traçables.
- Limiter le diff à la demande.
- Conserver les anciens champs/flags lorsqu'ils assurent la compatibilité.
- Mettre à jour la documentation concernée lorsque le comportement change.
- Ajouter une décision dans `docs/DECISIONS.md` pour tout choix architectural ou fonctionnel durable.
- Consigner les erreurs significatives et leur solution dans `docs/KNOWN_ISSUES.md`.
- Ne pas répéter une approche rejetée sans nouvelle justification.
- Favoriser les API Foundry v13 et les structures déjà utilisées dans le dépôt.

## Vérifications minimales

Il n'existe pas encore de suite de tests unitaires. Avant publication, exécuter au minimum :

~~~bash
for f in scripts/*.mjs; do node --check "$f"; done
node -e "JSON.parse(require('fs').readFileSync('module.json','utf8')); JSON.parse(require('fs').readFileSync('lang/fr.json','utf8'));"
~~~

Puis exécuter les scénarios manuels pertinents de [docs/TESTING.md](docs/TESTING.md) dans Foundry v13 + PF1 v11.11 lorsque l'environnement est disponible.

## Git, version et release

- Versionnement sémantique `MAJOR.MINOR.PATCH`.
- Les commits existants utilisent principalement `feat:` et `chore:`; conserver des messages courts et explicites.
- **Ne pas commit/push sans autorisation explicite de l'utilisateur.**
- Une fois une mise à jour GitHub explicitement autorisée, créer une **release GitHub** et garder `module.json` cohérent avec le tag et l'asset ZIP.
- Le manifest d'installation stable est : `https://raw.githubusercontent.com/Caelvanost/pf1-settlements/main/module.json`.
- Supprimer les branches de développement devenues inutiles après publication, sans toucher à `main`.

## Fin de session

Avant de considérer une tâche terminée :

1. Vérifier le diff.
2. Exécuter les tests pertinents lorsque possible.
3. Mettre à jour `docs/STATUS.md`.
4. Mettre à jour `docs/HANDOVER.md`.
5. Mettre à jour `docs/MEMORY.md` si une connaissance durable a été acquise.
6. Mettre à jour `docs/DECISIONS.md` si une décision importante a été prise.
7. Mettre à jour `docs/KNOWN_ISSUES.md` si un problème a été identifié/résolu.
8. Mettre à jour `docs/ROADMAP.md` si les priorités évoluent.
9. Mettre à jour les spécifications/architecture si le comportement a changé.
10. Mettre à jour `CHANGELOG.md` lorsque pertinent.
11. Fournir un bilan des modifications et vérifications.

La documentation fait partie intégrante de la définition de « terminé ».
