# Constitution de taskflow

taskflow est une API de gestion de tâches : des utilisateurs créent des projets, puis y créent,
assignent et terminent des tâches. L'équipe travaille en Extreme Programming, en TDD et en
Spec-Driven Development (SDD).

## Core Principles

### I. Test d'abord (NON NÉGOCIABLE)

- Aucun code de production ne DOIT être écrit sans un test automatisé écrit avant lui.
- Ce test DOIT avoir été exécuté et avoir échoué avant l'écriture du code qui le fait passer.
- Le travail suit le cycle rouge → vert → refactor : test en échec, code minimal pour le faire
  passer, puis nettoyage avec la suite de tests toujours verte.
- Dans `tasks.md`, chaque tâche de code DOIT être précédée de la tâche de test correspondante.
- Dans l'historique Git, un test DOIT arriver avant ou dans le même commit que le code qu'il couvre.

**Justification** : un test qui n'a jamais échoué ne prouve rien. L'échec initial démontre que le
test détecte l'absence du comportement, et c'est ce qui permet de faire confiance au code produit
par un agent.

### II. Chaque scénario d'acceptation devient un test

- Chaque scénario Given/When/Then d'une spécification DOIT avoir un test d'intégration automatisé
  qui appelle l'API par HTTP.
- Chaque test d'acceptation DOIT citer l'identifiant du scénario qu'il couvre (par exemple
  `US1/AC1`) dans son nom ou dans un commentaire.
- Un scénario sans test, ou un test d'acceptation sans scénario, est une non-conformité.

**Justification** : c'est le pont entre la spécification (SDD) et le code (TDD). La spec devient
exécutable, et la couverture des exigences se vérifie mécaniquement.

### III. Simplicité d'abord (YAGNI)

- taskflow DOIT rester un seul service déployable.
- Aucune abstraction (interface, couche, fabrique, module générique) ne DOIT être introduite sans
  au moins deux usages réels dans le code.
- Aucune dépendance externe ne DOIT être ajoutée sans une justification écrite dans `research.md`
  (décision, raison, alternatives écartées).
- Toute exception à ce principe DOIT être justifiée dans la section « Complexity Tracking » du
  plan, avec l'alternative plus simple qui a été rejetée et pourquoi.

**Justification** : le design simple d'XP. On construit pour le besoin présent, et la
complexité doit se mériter. Les agents de code ont tendance à sur-architecturer : ce principe les
en empêche.

### IV. Sécurité par défaut

- Chaque endpoint DOIT exiger une authentification, à la seule exception de `/health`.
- Un utilisateur NE DOIT voir et modifier que les tâches des projets dont il est membre.
- Aucun secret (mot de passe, clé d'API, jeton, chaîne de connexion) ne DOIT être présent dans le
  dépôt ; les secrets passent par l'environnement.
- Chaque endpoint protégé DOIT avoir des tests « accès refusé » : un appel sans authentification,
  et un appel authentifié par un utilisateur qui n'a pas accès à la ressource.

**Justification** : une fuite de données entre utilisateurs est le défaut le plus grave d'une API
multi-utilisateurs. L'empêcher dès la conception coûte bien moins cher que de le corriger après.

### V. Petits pas, branche principale toujours verte

- Chaque user story DOIT pouvoir être livrée et démontrée seule.
- La suite complète de tests DOIT passer avant toute fusion dans `main`.
- La suite complète de tests DOIT s'exécuter en moins de 2 minutes.
- L'intégration continue DOIT bloquer la fusion dans `main` si un test échoue.

**Justification** : les petites livraisons et l'intégration continue d'XP. Une branche principale
toujours verte peut être livrée à tout moment, et une suite rapide est une suite qu'on lance
souvent.

## Portes de qualité et vérification

Chaque principe est vérifié à un point précis du cycle Spec Kit :

| Principe | Vérifié par | Moment |
| --- | --- | --- |
| I. Test d'abord | Ordre des tâches dans `tasks.md` ; historique Git | `/speckit-tasks`, `/speckit-analyze`, revue de PR |
| II. Scénarios → tests | Correspondance `USx/ACy` ↔ test d'intégration | `/speckit-analyze`, `/speckit-converge` |
| III. Simplicité | Constitution Check et Complexity Tracking du plan ; `research.md` | `/speckit-plan`, revue de PR |
| IV. Sécurité | Tests « accès refusé » par endpoint ; absence de secrets dans le dépôt | `/speckit-converge`, revue de PR |
| V. Petits pas | Intégration continue ; durée de la suite de tests | Chaque pull request |

Une violation non justifiée d'un principe est une non-conformité de sévérité CRITICAL et bloque
l'implémentation ou la fusion.

## Flux de développement

- Chaque fonctionnalité suit le cycle SDD : `/speckit-specify` → `/speckit-clarify` (si une
  ambiguïté touche le périmètre, la sécurité ou les données) → `/speckit-plan` → `/speckit-tasks` →
  `/speckit-analyze` → `/speckit-implement` → `/speckit-converge`.
- Un humain relit et valide la spécification et le plan avant de passer à l'étape suivante.
- Chaque fonctionnalité est développée sur sa propre branche et fusionnée dans `main` par une pull
  request relue.
- Quand l'implémentation révèle un changement d'intention, la spécification est mise à jour
  d'abord, puis le plan et les tâches sont régénérés.

## Governance

- Cette constitution prime sur toute autre pratique, convention ou instruction du projet.
- Elle ne se modifie que par une pull request qui décrit le changement et sa raison.
- Chaque modification DOIT changer sa version selon SemVer : MAJOR pour le retrait ou la
  redéfinition d'un principe, MINOR pour l'ajout d'un principe ou d'une section, PATCH pour une
  clarification sans changement de sens.
- Chaque revue de pull request DOIT vérifier la conformité aux principes ci-dessus.

**Version**: 1.0.0 | **Ratified**: 2026-12-22 | **Last Amended**: 2026-12-22
