# Planification du Sprint 0 — Plateforme de partage de livres entre étudiants

**Projet :** Plateforme de partage de livres entre étudiants  
**Sprint :** Sprint 0 — Cadrage, conception et socle technique  
**Branche Git :** `sprint-0`  
**Durée prévue :** 10 jours ouvrés  
**Product Owner :** ESSARRAJ Fouad (Formateur)  
**Réalisé par :** Tasnime Sahli  
**Statut :** En cours de finalisation

---

## 1. Objectif du Sprint 0 (Sprint Goal)

Cadrer la **Plateforme de partage de livres entre étudiants** en organisant le dépôt Git et la documentation, en analysant les besoins des étudiants et de l'administrateur, en définissant le modèle de données initial (`Utilisateur`, `Article`, `Categorie`, `Demande`) et en préparant le Product Backlog initial.

Concevoir l'interface de la page d'accueil sous forme d'une maquette HTML responsive permettant de consulter les livres disponibles, rechercher un livre, filtrer par catégorie, consulter les détails, publier un livre et envoyer une demande de partage.

Installer et configurer le socle technique Laravel dans `src/` avec MySQL (`.env` et `.env.testing`), créer la route `/hello` (`HelloWorldController`, `hello.blade.php`) et valider `HelloWorldTest.php` via `php artisan test`.

## 2. Travail à réaliser

### Bloc 1 — Cadrage et backlog
- Organiser le dépôt Git sur la branche `sprint-0` avec `README.md`.
- Rédiger `docs/cadrage/note-cadrage.md`.
- Rédiger `docs/cadrage/stack-technique.md`.
- Rédiger `docs/produit/vision-produit.md`.
- Rédiger `scrum/product-backlog.md` (Epics, User Stories, règles de gestion, 4 tables principales).

### Bloc 2 — Analyse et maquette
- Rédiger `docs/analyse/empathie.md`.
- Rédiger `docs/analyse/personas.md`.
- Rédiger `docs/conception/user-flow.md`.
- Rédiger `docs/conception/ui-kit.md`.
- Créer la maquette HTML responsive dans `docs/conception/maquettes/index.html`.

### Bloc 3 — Socle technique Laravel, MySQL et PHPUnit
- Installer Laravel dans `src/`.
- Configurer les deux bases MySQL (`.env` et `.env.testing`).
- Créer `HelloWorldController`, la vue `hello.blade.php` et la route `/hello`.
- Écrire et exécuter `HelloWorldTest.php` avec `php artisan test`.

### Bloc 4 — Revue et rétrospective
- Rédiger le procès-verbal de revue (`sprints/pv-review-0.md`).
- Rédiger le bilan de rétrospective (`sprints/retrospective-0.md`).

## 3. Definition of Done (DoD)

Le Sprint 0 est considéré comme terminé lorsque :

- [x] Le dépôt Git est organisé avec `README.md` sur la branche `sprint-0`.
- [x] Les documents de cadrage, vision produit et Product Backlog sont rédigés et cohérents avec le projet de partage de livres entre étudiants.
- [x] Les documents d'empathie, personas, user flow et UI kit sont rédigés.
- [x] La maquette HTML responsive est réalisée dans `docs/conception/maquettes/index.html`.
- [x] Le modèle de données initial (`Utilisateur`, `Article`, `Categorie`, `Demande`) est documenté dans `docs/architecture/README.md`.
- [x] Laravel est installé dans `src/`.
- [x] Les deux configurations MySQL (`.env` et `.env.testing`) sont en place.
- [x] La route `/hello` (`HelloWorldController`, `hello.blade.php`) fonctionne.
- [x] `HelloWorldTest.php` passe au vert avec `php artisan test`.
- [x] `sprints/pv-review-0.md` et `sprints/retrospective-0.md` sont rédigés.

## 4. Validation du Sprint 0

La fiche de planification et l'ensemble des livrables sont présentés au Product Owner pour validation.

**Validation du Product Owner :** À compléter.  
**Date de validation :** À compléter.

---

## 5. Prochains sprints

Les prochains sprints permettront de développer progressivement les fonctionnalités du MVP :
- **Sprint 1 :** migrations et modèles (`Utilisateur`, `Categorie`, `Article`, `Demande`), authentification étudiant, catalogue public, recherche et filtrage par catégorie.
- **Sprint 2 :** publication, modification et suppression de ses livres, gestion des demandes et suivi de leur état, espace administrateur (utilisateurs, catégories, modération).
