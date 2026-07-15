# Issues Checklist - MVP Pret De Livres Entre Utilisateurs

## Scope
Checklist de creation et de suivi des issues GitHub pour l'epic `Marketplace Pret Livres (MVP)`.

## 1. Pre-Creation Preparation
- [ ] PRD MVP valide avec objectifs et limites de scope.
- [ ] Parcours UX principal valide (publier, demander, valider, retour).
- [ ] Technical breakdown valide (modele de donnees, API, etats).
- [ ] Plan de test MVP defini (unit, integration, E2E).
- [ ] Labels GitHub disponibles (`epic`, `feature`, `user-story`, `enabler`, `test`, priorites, valeur).
- [ ] Project board configure (Backlog -> Done + champs custom).

## 2. Epic Level Issues
- [ ] Creer `#100 Epic: Marketplace Pret Livres (MVP)`.
- [ ] Renseigner KPI de succes MVP.
- [ ] Ajouter labels: `epic`, `priority-critical`, `value-high`.
- [ ] Associer milestone `MVP v0.1`.
- [ ] Ajouter au project board en `Backlog`.

## 3. Feature Level Issues
- [ ] Creer `#101 Feature: MVP Pret Entre Utilisateurs` liee a `#100`.
- [ ] Ajouter dependances (`blocked by #120`).
- [ ] Ajouter labels: `feature`, `priority-critical`, `value-high`.
- [ ] Estimer en taille `M`.
- [ ] Ajouter au project board en `Backlog`.

## 4. Story/Enabler Level Issues

### User Stories
- [ ] Creer `#110 User Story: Inscription et Profil Basique` (3 pts).
- [ ] Creer `#111 User Story: Publication et Gestion D'Un Livre` (5 pts).
- [ ] Creer `#112 User Story: Recherche et Demande D'Emprunt` (5 pts).
- [ ] Creer `#113 User Story: Validation, Suivi et Retour` (5 pts).
- [ ] Verifier qu'elles respectent INVEST.
- [ ] Lier toutes les stories a `#101`.

### Technical Enablers
- [ ] Creer `#120 Technical Enabler: Modele de Donnees + Machine A Etats Pret` (8 pts).
- [ ] Creer `#121 Technical Enabler: Observabilite + CI Quality Gates` (5 pts).
- [ ] Lier les enablers a `#101`.
- [ ] Verifier AC techniques et DoD.

### Test Issues
- [ ] Creer `#130 Test: E2E Flux Emprunt Bout En Bout`.
- [ ] Creer `#131 Test: Non-Regression API Etats Pret`.
- [ ] Lier tests aux stories/enablers correspondants.

## 5. Dependency Mapping Checklist
- [ ] `#120` bloque `#110`, `#111`, `#112`, `#113`.
- [ ] `#110` et `#111` prerequis fonctionnels de `#112`.
- [ ] `#112` prerequis fonctionnel de `#113`.
- [ ] `#121` prerequis go-live pour fermeture de la feature.
- [ ] `#130` bloque la cloture de `#101`.

## 6. Priority and Value Assignment
- [ ] `#100`, `#101`, `#112`, `#113`, `#120` en `priority-critical`.
- [ ] `#110`, `#111`, `#121` en `priority-high`.
- [ ] `#130`, `#131` en `priority-high` ou `priority-medium` selon calendrier release.
- [ ] Appliquer `value-high` sur tout le flux coeur utilisateur.

## 7. Sprint Assignment (Suggested)

### Sprint 1
- [ ] `#120` (8)
- [ ] `#110` (3)
- [ ] `#111` (5)
- [ ] Capacite cible: 16 points

### Sprint 2
- [ ] `#112` (5)
- [ ] `#113` (5)
- [ ] `#121` (5)
- [ ] Capacite cible: 15 points

### Sprint 3 (Hardening)
- [ ] `#130` (3)
- [ ] `#131` (3)
- [ ] Bugfixes et stabilisation (4-6)

## 8. Definition of Ready Validation Per Issue
- [ ] Story statement complete (As a / I want / so that).
- [ ] AC testables et mesurables.
- [ ] Estimation renseignee.
- [ ] Dependances referencees.
- [ ] Composant (`frontend`, `backend`, `data`, `qa`, `infra`) assigne.

## 9. Definition of Done Validation Per Issue
- [ ] Code merge avec revue approuvee.
- [ ] Tests obligatoires passes.
- [ ] AC coches par QA/PO.
- [ ] Observabilite minimale en place pour le scope impacte.
- [ ] Documentation mise a jour.

## 10. Automation Setup Checklist
- [ ] Workflow GitHub Action pour transition vers `In Review` a l'ouverture PR.
- [ ] Workflow GitHub Action pour transition vers `Done` a la fusion PR.
- [ ] Regle de lien issue/PR obligatoire avant merge.
- [ ] Regle de blocage merge si checks CI KO.

## 11. Go/No-Go MVP Checklist
- [ ] 1 cycle complet de pret valide en environnement de preproduction.
- [ ] Taux d'echec parcours principal < 5% sur tests E2E.
- [ ] Aucune anomalie bloquante ouverte.
- [ ] Monitoring de base operationnel.
- [ ] Validation finale PO/Stakeholders.
