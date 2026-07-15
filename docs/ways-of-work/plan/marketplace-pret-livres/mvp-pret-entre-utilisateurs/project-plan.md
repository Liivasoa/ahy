# Project Plan - MVP Pret De Livres Entre Utilisateurs

## 1. Project Overview

### Feature Summary
Ce MVP permet a des utilisateurs de publier un livre, demander un emprunt, accepter ou refuser la demande, puis suivre le cycle de pret jusqu'au retour.

### Business Value
- Creer une premiere valeur reseau entre lecteurs.
- Tester l'adoption du pret entre particuliers avec un flux simple et securise.
- Poser la base produit pour futures extensions (messagerie, notation, geolocalisation avancee, assurance).

### Success Criteria (MVP)
- Au moins 1 annonce de livre publiee par utilisateur actif.
- Taux de completion d'un cycle complet (demande -> acceptation -> retour) >= 60%.
- Temps moyen pour trouver et demander un livre < 3 minutes.
- Taux d'incidents critiques (double reservation, etat incoherent) < 2%.

### Key Milestones
- M1: Fondations techniques et authentification.
- M2: Catalogue de livres et recherche.
- M3: Workflow de demande/validation d'emprunt.
- M4: Suivi du pret et confirmation de retour.
- M5: Stabilisation, QA E2E, instrumentation MVP.

### Risk Assessment
- Risque: Faible confiance entre utilisateurs.
  - Mitigation: Afficher profil basique, regles de pret, historique simple.
- Risque: Conflits de disponibilite (deux demandes simultanees).
  - Mitigation: Verrouillage transactionnel cote backend et etats explicites.
- Risque: Friction onboarding.
  - Mitigation: Flux de publication en 1 ecran, champs minimum.

## 2. Work Item Hierarchy

```mermaid
graph TD
    A[Epic: Marketplace Pret Livres] --> B[Feature: MVP Pret Entre Utilisateurs]
    B --> C[Story 1: Inscription et Profil]
    B --> D[Story 2: Publier et Gerer un Livre]
    B --> E[Story 3: Rechercher et Demander un Pret]
    B --> F[Story 4: Valider, Suivre et Clore le Pret]
    B --> G[Enabler 1: Modele de Donnees et Etats]
    B --> H[Enabler 2: Observabilite et Qualite]

    C --> C1[Task: Auth email + session]
    C --> C2[Test: Auth happy/error paths]

    D --> D1[Task: CRUD livre]
    D --> D2[Test: Validation metadonnees]

    E --> E1[Task: Recherche + filtres]
    E --> E2[Task: Creation demande de pret]
    E --> E3[Test: Concurrence demandes]

    F --> F1[Task: Accept/Refuse + transitions]
    F --> F2[Task: Confirmation retour]
    F --> F3[Test: Workflow E2E]

    G --> G1[Task: Schema users/books/loans]
    G --> G2[Task: Contraintes et index]

    H --> H1[Task: Logs et metrics]
    H --> H2[Task: CI tests + quality gates]
```

## 3. GitHub Issues Breakdown

## Suggested Labels
- Type: `epic`, `feature`, `user-story`, `enabler`, `task`, `test`
- Priority: `priority-critical`, `priority-high`, `priority-medium`, `priority-low`
- Value: `value-high`, `value-medium`, `value-low`
- Component: `frontend`, `backend`, `data`, `qa`, `infra`

## Issue Map (Proposed)
- #100 Epic: Marketplace Pret Livres (MVP)
- #101 Feature: MVP Pret Entre Utilisateurs
- #110 Story: Inscription et Profil Basique
- #111 Story: Publication et Gestion D'Un Livre
- #112 Story: Recherche et Demande D'Emprunt
- #113 Story: Validation, Suivi et Retour
- #120 Enabler: Modele de Donnees + Machine A Etats Pret
- #121 Enabler: Observabilite + CI Quality Gates
- #130 Test: E2E Flux Emprunt Bout En Bout
- #131 Test: Non-Regression API Etats Pret

### Epic Issue Template (Filled)

```markdown
# Epic: Marketplace Pret Livres (MVP)

## Epic Description
Construire un MVP permettant aux utilisateurs d'emprunter des livres entre eux via un workflow simple, robuste et testable.

## Business Value
- **Primary Goal**: Valider la desirabilite et la faisabilite du pret P2P de livres.
- **Success Metrics**: Completion cycle, activation, incidents critiques.
- **User Impact**: Acces a plus de livres sans achat, avec une experience de pret claire.

## Epic Acceptance Criteria
- [ ] Un utilisateur peut publier un livre disponible.
- [ ] Un utilisateur peut demander, puis obtenir un pret.
- [ ] Le proprietaire peut accepter/refuser sans ambiguite d'etat.
- [ ] Le retour du livre cloture proprement le pret.

## Features in this Epic
- [ ] #101 - MVP Pret Entre Utilisateurs

## Definition of Done
- [ ] Toutes les stories MVP terminees
- [ ] Tests E2E passes
- [ ] Monitoring minimal actif
- [ ] Documentation API + parcours utilisateur a jour

## Labels
`epic`, `priority-critical`, `value-high`

## Milestone
MVP v0.1

## Estimate
L
```

### Feature Issue Template (Filled)

```markdown
# Feature: MVP Pret Entre Utilisateurs

## Feature Description
Flux complet de pret de livre entre deux utilisateurs: publication, recherche, demande, validation, suivi et retour.

## User Stories in this Feature
- [ ] #110 - Inscription et Profil Basique
- [ ] #111 - Publication et Gestion D'Un Livre
- [ ] #112 - Recherche et Demande D'Emprunt
- [ ] #113 - Validation, Suivi et Retour

## Technical Enablers
- [ ] #120 - Modele de Donnees + Machine A Etats Pret
- [ ] #121 - Observabilite + CI Quality Gates

## Dependencies
**Blocks**: #130
**Blocked by**: #120

## Acceptance Criteria
- [ ] Flux complet executables depuis UI
- [ ] Transitions d'etat de pret deterministes et tracees
- [ ] API et validations gerent les cas de concurrence

## Definition of Done
- [ ] Stories et enablers termines
- [ ] Integration et E2E passes
- [ ] UX review validee sur parcours principal

## Labels
`feature`, `priority-critical`, `value-high`, `frontend`, `backend`

## Epic
#100

## Estimate
M
```

### User Story Templates (Filled)

```markdown
# User Story: Inscription et Profil Basique

## Story Statement
As a **reader**, I want **to create an account and profile** so that **I can borrow and lend books securely**.

## Acceptance Criteria
- [ ] Inscription email/mot de passe fonctionnelle
- [ ] Connexion/deconnexion fonctionnelles
- [ ] Profil minimal (nom affichable + ville optionnelle)

## Technical Tasks
- [ ] #210 - API auth + hash mot de passe
- [ ] #211 - Ecran login/signup

## Testing Requirements
- [ ] #310 - Tests unitaires auth

## Dependencies
**Blocked by**: #120

## Labels
`user-story`, `priority-high`, `value-high`, `frontend`, `backend`

## Feature
#101

## Estimate
3
```

```markdown
# User Story: Publication et Gestion D'Un Livre

## Story Statement
As a **book owner**, I want **to publish and manage my books** so that **others can request them**.

## Acceptance Criteria
- [ ] Creation livre avec titre, auteur, etat, disponibilite
- [ ] Edition/suppression de ses propres livres
- [ ] Liste "mes livres" avec statut

## Technical Tasks
- [ ] #212 - CRUD livres API
- [ ] #213 - Ecrans publication + mes livres

## Testing Requirements
- [ ] #311 - Tests validation champs livre

## Dependencies
**Blocked by**: #120

## Labels
`user-story`, `priority-high`, `value-high`, `frontend`, `backend`, `data`

## Feature
#101

## Estimate
5
```

```markdown
# User Story: Recherche et Demande D'Emprunt

## Story Statement
As a **borrower**, I want **to search available books and request a loan** so that **I can access books from the community**.

## Acceptance Criteria
- [ ] Recherche par titre/auteur
- [ ] Filtres disponibilite
- [ ] Creation d'une demande de pret unique pour un livre disponible

## Technical Tasks
- [ ] #214 - Endpoint recherche + pagination
- [ ] #215 - Creation demande pret + idempotence

## Testing Requirements
- [ ] #312 - Tests concurrence sur demandes simultanees

## Dependencies
**Blocked by**: #120

## Labels
`user-story`, `priority-critical`, `value-high`, `frontend`, `backend`

## Feature
#101

## Estimate
5
```

```markdown
# User Story: Validation, Suivi et Retour

## Story Statement
As a **book owner**, I want **to accept/refuse and track a loan until return** so that **the lending process remains reliable**.

## Acceptance Criteria
- [ ] Proprietaire accepte/refuse une demande
- [ ] Etats de pret visibles des deux cotes
- [ ] Confirmation de retour cloture le pret

## Technical Tasks
- [ ] #216 - Transitions et permissions sur etats
- [ ] #217 - Ecran suivi pret cote preteur/emprunteur

## Testing Requirements
- [ ] #313 - E2E transitions et retour

## Dependencies
**Blocked by**: #120

## Labels
`user-story`, `priority-critical`, `value-high`, `frontend`, `backend`

## Feature
#101

## Estimate
5
```

### Technical Enabler Templates (Filled)

```markdown
# Technical Enabler: Modele de Donnees + Machine A Etats Pret

## Enabler Description
Definir le schema central (users, books, loans) et les transitions d'etat de pret robustes.

## Technical Requirements
- [ ] Etats explicites: `requested`, `approved`, `active`, `returned`, `rejected`, `cancelled`
- [ ] Contraintes d'integrite pour eviter le double pret d'un meme livre actif
- [ ] Regles d'autorisation selon role (owner/borrower)

## Implementation Tasks
- [ ] #220 - Migrations + index
- [ ] #221 - Service de transitions transactionnelles

## User Stories Enabled
- #110
- #111
- #112
- #113

## Acceptance Criteria
- [ ] Toutes les transitions invalides sont bloquees
- [ ] Pas de race condition sur demandes concurrentes
- [ ] Bench API transitions < 300 ms p95

## Labels
`enabler`, `priority-critical`, `value-high`, `backend`, `data`

## Feature
#101

## Estimate
8
```

```markdown
# Technical Enabler: Observabilite + CI Quality Gates

## Enabler Description
Mettre en place logging, metriques minimales et pipeline CI pour fiabiliser le MVP.

## Technical Requirements
- [ ] Logs structures pour actions critiques (demande, acceptation, retour)
- [ ] Dashboard minimal sur erreurs API et latence
- [ ] Pipeline CI avec tests unitaires + integration

## Implementation Tasks
- [ ] #222 - Instrumentation backend
- [ ] #223 - Workflow CI

## User Stories Enabled
- #110
- #111
- #112
- #113

## Acceptance Criteria
- [ ] Alerting de base configure
- [ ] Build bloque en cas d'echec tests

## Labels
`enabler`, `priority-high`, `value-medium`, `infra`, `qa`

## Feature
#101

## Estimate
5
```

## 4. Priority and Value Matrix

| Priority | Value  | Criteria                               | Labels                            |
| --- | --- | --- | --- |
| P0 | High | Workflow pret bloqueur MVP             | `priority-critical`, `value-high` |
| P1 | High | Fonction coeur utilisateur             | `priority-high`, `value-high`     |
| P1 | Medium | Fiabilite et operations MVP          | `priority-high`, `value-medium`   |
| P2 | Medium | Optimisation non bloquante           | `priority-medium`, `value-medium` |
| P3 | Low | Nice to have post-MVP                 | `priority-low`, `value-low`       |

## 5. Estimation Guidelines Applied

- Stories MVP cibles entre 3 et 5 points.
- Enablers cibles entre 5 et 8 points.
- Feature totale estimee: ~31 points (taille M haute / L basse).

## 6. Dependency Management

```mermaid
graph LR
    A[#120 Modele Donnees + Etats] --> B[#110 Auth Profil]
    A --> C[#111 CRUD Livres]
    A --> D[#112 Recherche + Demande]
    A --> E[#113 Validation + Retour]
    B --> D
    C --> D
    D --> E
    E --> F[#130 E2E MVP]
    G[#121 Observabilite + CI] --> F
```

Dependency types utilises:
- Blocks: #120 bloque les stories coeur.
- Prerequisite: #121 prerequis au go-live MVP.
- Parallel: #110 et #111 peuvent avancer en parallele apres #120.

## 7. Sprint Planning Template (Filled For MVP)

### Sprint Capacity Planning
- Team velocity estimee: 20 points/sprint.
- Sprint duration: 2 semaines.
- Buffer: 20% reserve bugfix/aleas.

### Sprint 1 Goal
- Objectif principal: Socle technique + publication catalogue.
- Issues:
  - #120 (8 pts)
  - #110 (3 pts)
  - #111 (5 pts)
- Total commitment: 16 pts
- Success criteria: utilisateurs authentifies et livres publiables.

### Sprint 2 Goal
- Objectif principal: Flux complet de pret jusqu'au retour.
- Issues:
  - #112 (5 pts)
  - #113 (5 pts)
  - #121 (5 pts)
- Total commitment: 15 pts
- Success criteria: cycle complet E2E operationnel en preprod.

### Sprint 3 Goal (Hardening)
- Objectif principal: Stabilisation, qualite, release MVP.
- Issues:
  - #130 (3 pts)
  - #131 (3 pts)
  - Bugfixes/buffer (4-6 pts)
- Success criteria: criteres go-live valides.

## 8. GitHub Project Board Configuration

### Columns (Kanban)
1. Backlog
2. Sprint Ready
3. In Progress
4. In Review
5. Testing
6. Done

### Custom Fields
- Priority: P0/P1/P2/P3
- Value: High/Medium/Low
- Component: Frontend/Backend/Data/Infra/QA
- Estimate: Story points
- Sprint: Sprint 1/2/3
- Epic: #100

## 9. Automation and GitHub Actions (MVP)

### Suggested Automations
- Auto-assign labels by issue title prefix (`Epic:`, `Feature:`, `User Story:`, `Technical Enabler:`).
- Move issue to `In Review` when PR is opened and linked.
- Move issue to `Done` when linked PR is merged and checks pass.
- Block merge if linked issue has missing acceptance criteria checklist.

### Minimal Workflow Skeleton

```yaml
name: issue-status-automation

on:
  pull_request:
    types: [opened, closed]

jobs:
  sync-project-status:
    runs-on: ubuntu-latest
    steps:
      - name: Update linked issues in project board
        uses: actions/github-script@v7
        with:
          script: |
            core.info('Implement project item status transition logic here')
```

## 10. Definition Of Ready / Done (MVP)

### Definition of Ready
- Story ecrite au format user story.
- AC testables definis.
- Estimation assignee.
- Dependances identifiees.

### Definition of Done
- AC valides.
- Tests unitaires + integration verts.
- Revue code approuvee.
- Monitoring/logging adequats pour la fonctionnalite.
- Documentation minimale a jour.
