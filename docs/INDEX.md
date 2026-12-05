# Index de la documentation

Cette documentation est conçue pour permettre la reprise du projet sans mémoire ChatGPT/Codex préalable.

| Fichier | Rôle | Quand le consulter |
|---|---|---|
| [../AGENTS.md](../AGENTS.md) | Règles opérationnelles permanentes pour les agents | **Toujours en premier** |
| [STATUS.md](STATUS.md) | État actuel, vérifications et prochaines actions | Début et fin de session |
| [HANDOVER.md](HANDOVER.md) | Passation immédiate à un nouvel agent | Reprise après interruption/changement d'agent |
| [MEMORY.md](MEMORY.md) | Contexte historique et connaissances durables | Pour comprendre les choix non évidents |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture, données, API et cycle de vie | Avant toute modification structurelle |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Exigences fonctionnelles/techniques traçables | Avant de changer un comportement |
| [DECISIONS.md](DECISIONS.md) | Registre des décisions durables | Avant de remettre en cause un choix existant |
| [ROADMAP.md](ROADMAP.md) | Demandes ouvertes, priorités et suggestions | Planification |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Problèmes, risques et régressions connues | Débogage et revue |
| [CONVENTIONS.md](CONVENTIONS.md) | Style, nommage, Git et pratiques | Pendant le développement |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Installation, exécution, debug, release | Mise en place d'un environnement |
| [TESTING.md](TESTING.md) | Stratégie et scénarios de validation | Avant publication |
| [../CHANGELOG.md](../CHANGELOG.md) | Historique des versions | Analyse de régression/historique |

## Ordre recommandé pour un nouvel agent

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. [HANDOVER.md](HANDOVER.md)
4. [MEMORY.md](MEMORY.md)
5. [ARCHITECTURE.md](ARCHITECTURE.md)
6. [REQUIREMENTS.md](REQUIREMENTS.md)
7. Les documents spécialisés nécessaires à la tâche.

## Règle de maintenance

Éviter de recopier la même information partout :

- l'état **actuel** va dans `STATUS.md` ;
- le contexte **durable** va dans `MEMORY.md` ;
- une décision **durable et motivée** va dans `DECISIONS.md` ;
- une anomalie va dans `KNOWN_ISSUES.md` ;
- une intention future va dans `ROADMAP.md` ;
- une exigence normative va dans `REQUIREMENTS.md`.

Les documents doivent utiliser des liens relatifs et signaler explicitement les informations inconnues ou non vérifiées.
