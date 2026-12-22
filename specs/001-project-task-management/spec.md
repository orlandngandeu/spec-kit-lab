# Feature Specification: Gestion de projet et de tâches personnelles

**Feature Branch**: `001-project-task-management`

**Created**: 2026-12-22

**Status**: Draft

**Input**: User description: "Un utilisateur connecté peut créer un projet et en devient le propriétaire. Dans ce projet, il crée des tâches avec un titre et une description facultative. Il peut assigner une tâche à lui-même, la marquer comme terminée, et voir la liste des tâches du projet en filtrant celles qui sont à faire ou terminées. Objectif : permettre à une personne d'organiser son travail dans un projet. Hors périmètre pour cette feature : inviter d'autres membres, les dates d'échéance, les commentaires, les notifications."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Créer un projet et en devenir propriétaire (Priority: P1)

Un utilisateur connecté crée un nouveau projet afin de disposer d'un espace dédié pour organiser son travail. Il en devient automatiquement le propriétaire et ce projet n'apparaît que pour lui.

**Why this priority**: Sans projet, aucune tâche ne peut exister. C'est la fondation de la feature et le plus petit incrément livrable de valeur.

**Independent Test**: Peut être testé entièrement en créant un projet via l'API en tant qu'utilisateur connecté, puis en vérifiant que le projet existe, qu'il appartient à cet utilisateur, et qu'un utilisateur non authentifié ne peut pas le créer.

**Acceptance Scenarios**:

1. **Given** un utilisateur authentifié, **When** il crée un projet avec un nom valide, **Then** le projet est créé et l'utilisateur en est le propriétaire.
2. **Given** un utilisateur non authentifié, **When** il tente de créer un projet, **Then** la demande est refusée pour défaut d'authentification.
3. **Given** un utilisateur authentifié, **When** il tente de créer un projet sans nom, **Then** la demande est rejetée avec un message d'erreur de validation.

---

### User Story 2 - Créer des tâches dans un projet (Priority: P1)

Le propriétaire d'un projet crée des tâches avec un titre obligatoire et une description facultative, afin de lister le travail à accomplir.

**Why this priority**: Créer des tâches est le cœur de l'organisation du travail ; sans tâches, le projet est vide. Indispensable au MVP.

**Independent Test**: Peut être testé en créant un projet puis en y ajoutant une tâche avec un titre, en vérifiant que la tâche est rattachée au projet, créée à l'état « à faire », et qu'une tâche sans titre est rejetée.

**Acceptance Scenarios**:

1. **Given** un propriétaire et son projet, **When** il crée une tâche avec un titre, **Then** la tâche est créée dans le projet à l'état « à faire ».
2. **Given** un propriétaire et son projet, **When** il crée une tâche avec un titre et une description, **Then** la description est enregistrée avec la tâche.
3. **Given** un propriétaire et son projet, **When** il crée une tâche sans titre, **Then** la demande est rejetée avec un message de validation.
4. **Given** un utilisateur qui n'est pas le propriétaire du projet, **When** il tente de créer une tâche dans ce projet, **Then** la demande est refusée.

---

### User Story 3 - Assigner une tâche à soi-même (Priority: P2)

Le propriétaire assigne une tâche du projet à lui-même afin d'indiquer qu'il la prend en charge.

**Why this priority**: Utile pour clarifier la prise en charge, mais une tâche reste exploitable sans assignation. Vient après la création.

**Independent Test**: Peut être testé en créant une tâche puis en l'assignant à l'utilisateur courant, et en vérifiant que l'assignataire est bien enregistré.

**Acceptance Scenarios**:

1. **Given** un propriétaire et une tâche de son projet non assignée, **When** il s'assigne la tâche, **Then** la tâche lui est attribuée.
2. **Given** une tâche déjà assignée à l'utilisateur, **When** il la ré-assigne à lui-même, **Then** l'état d'assignation reste cohérent (aucune erreur, assignataire inchangé).

---

### User Story 4 - Marquer une tâche comme terminée (Priority: P2)

Le propriétaire marque une tâche comme terminée afin de suivre son avancement.

**Why this priority**: Le suivi d'avancement donne de la valeur, mais dépend de l'existence de tâches. Priorité intermédiaire.

**Independent Test**: Peut être testé en créant une tâche « à faire », en la marquant terminée, puis en vérifiant que son état est « terminée ».

**Acceptance Scenarios**:

1. **Given** une tâche à l'état « à faire », **When** le propriétaire la marque comme terminée, **Then** son état devient « terminée ».
2. **Given** une tâche déjà « terminée », **When** le propriétaire la marque à nouveau terminée, **Then** l'état reste « terminée » sans erreur.

---

### User Story 5 - Lister et filtrer les tâches d'un projet (Priority: P2)

Le propriétaire consulte la liste des tâches de son projet et peut filtrer pour n'afficher que les tâches « à faire » ou « terminées », afin de se concentrer sur ce qui reste à faire ou de revoir ce qui est accompli.

**Why this priority**: La visualisation donne de la valeur en fin de chaîne, une fois que créer et mettre à jour des tâches existe.

**Independent Test**: Peut être testé en créant plusieurs tâches dans des états différents, puis en appelant la liste sans filtre, avec le filtre « à faire », et avec le filtre « terminées », et en vérifiant le contenu renvoyé à chaque fois.

**Acceptance Scenarios**:

1. **Given** un projet contenant des tâches à faire et terminées, **When** le propriétaire liste les tâches sans filtre, **Then** toutes les tâches du projet sont renvoyées.
2. **Given** le même projet, **When** le propriétaire filtre sur « à faire », **Then** seules les tâches non terminées sont renvoyées.
3. **Given** le même projet, **When** le propriétaire filtre sur « terminées », **Then** seules les tâches terminées sont renvoyées.
4. **Given** un utilisateur qui n'est pas le propriétaire, **When** il tente de lister les tâches du projet, **Then** la demande est refusée.

---

### Edge Cases

- Que se passe-t-il lorsqu'on tente de créer une tâche dans un projet inexistant ? La demande est rejetée (projet introuvable).
- Comment le système gère-t-il un titre de tâche composé uniquement d'espaces ? Il est traité comme vide et rejeté par la validation.
- Comment le système gère-t-il la liste d'un projet sans aucune tâche ? Une liste vide est renvoyée sans erreur.
- Que se passe-t-il si une valeur de filtre inconnue est fournie (ni « à faire » ni « terminées ») ? La demande est rejetée avec une erreur de validation.
- Que se passe-t-il lorsqu'un utilisateur agit sur une tâche ou un projet appartenant à quelqu'un d'autre ? L'accès est refusé.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Le système DOIT permettre à un utilisateur authentifié de créer un projet en lui fournissant un nom.
- **FR-002**: Le système DOIT enregistrer le créateur d'un projet comme son propriétaire.
- **FR-003**: Le système DOIT refuser la création d'un projet à un utilisateur non authentifié.
- **FR-004**: Le système DOIT rejeter la création d'un projet dont le nom est absent ou vide.
- **FR-005**: Le système DOIT permettre au propriétaire d'un projet d'y créer une tâche avec un titre obligatoire et une description facultative.
- **FR-006**: Le système DOIT rejeter la création d'une tâche sans titre valide (absent ou vide).
- **FR-007**: Le système DOIT créer toute nouvelle tâche à l'état « à faire ».
- **FR-008**: Le système DOIT permettre au propriétaire d'un projet d'assigner une tâche de ce projet à lui-même.
- **FR-009**: Le système DOIT permettre au propriétaire de marquer une tâche de son projet comme terminée.
- **FR-010**: Le système DOIT permettre au propriétaire de lister les tâches d'un projet.
- **FR-011**: Le système DOIT permettre de filtrer la liste des tâches par état « à faire » ou « terminées ».
- **FR-012**: Le système DOIT restreindre la création, la consultation, l'assignation et la mise à jour des tâches d'un projet à son propriétaire.
- **FR-013**: Le système DOIT rejeter toute opération portant sur un projet ou une tâche inexistant.
- **FR-014**: Le système DOIT conserver de manière persistante les projets et les tâches créés.

### Key Entities *(include if feature involves data)*

- **Projet**: Espace de travail appartenant à un unique propriétaire ; porte un nom et contient zéro ou plusieurs tâches.
- **Tâche**: Élément de travail rattaché à un projet ; porte un titre (obligatoire), une description (facultative), un état (« à faire » ou « terminée ») et un assignataire éventuel (l'utilisateur).
- **Utilisateur**: Personne authentifiée qui crée des projets et des tâches ; propriétaire de ses projets et assignataire possible de tâches.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un utilisateur peut créer un projet puis y ajouter une première tâche en moins de 2 minutes.
- **SC-002**: 100 % des tâches créées sans titre valide sont rejetées avec un message d'erreur compréhensible.
- **SC-003**: Lorsqu'un filtre d'état est appliqué, 100 % des tâches renvoyées correspondent à l'état demandé.
- **SC-004**: 100 % des tentatives d'accès aux projets ou tâches d'autrui sont refusées.
- **SC-005**: Chaque scénario d'acceptation de cette spécification est couvert par un test automatisé réussi.

## Assumptions

- Un système d'authentification existant est réutilisé ; cette feature ne couvre pas l'inscription ni la connexion.
- Chaque projet a un unique propriétaire ; le partage ou l'invitation d'autres membres est hors périmètre.
- Un projet est visible et modifiable uniquement par son propriétaire pour cette version.
- Une tâche ne peut être assignée qu'à l'utilisateur lui-même (le propriétaire) ; l'assignation à d'autres personnes est hors périmètre.
- Les états d'une tâche se limitent à « à faire » et « terminée » ; aucun état intermédiaire n'est prévu.
- Les dates d'échéance, les commentaires et les notifications sont explicitement hors périmètre.
- La suppression de projets ou de tâches n'est pas requise pour cette version.
