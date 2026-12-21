# Présentation du produit & bilan du Sprint 0

<div align="center">

| ![Logo OFPPT](./assets/ofppt-logo.png) | **OFPPT — Centre SoliCode Tanger** | ![Logo SoliCode](./assets/solicode-logo.png) |
|:---:|:---:|:---:|

## Plateforme de partage de livres entre étudiants
### Projet Fil Rouge — Présentation Produit & Sprint 0

| Information | Détail |
|---|---|
| **Apprenant** | Tasnime Sahli |
| **Formateur / Product Owner** | ESSARRAJ Fouad |
| **Branche Git** | `sprint-0` |
| **Date** | 21 décembre 2026 |
| **Diaporama interactif** | [Ouvrir `index.html`](./index.html) |

</div>

---

## Diapositive 1 — Partage de livres entre étudiants

Une plateforme web destinée aux étudiants pour mettre en relation ceux qui possèdent des livres scolaires ou universitaires déjà utilisés avec ceux qui souhaitent en obtenir.

## Diapositive 2 — Constat & Problématique

* Des étudiants conservent des livres scolaires ou universitaires qu'ils n'utilisent plus.
* D'autres étudiants recherchent ces mêmes ouvrages pour leurs cours.
* Les offres et demandes sont dispersées et difficiles à suivre.

**Problématique :** Comment faciliter le partage et la réutilisation des livres entre étudiants grâce à une plateforme simple, pratique et réalisable dans le cadre d'un projet de formation ?

## Diapositive 3 — Acteurs du système

* **Utilisateur (Étudiant)** — compte unique : créer un compte, se connecter/déconnecter, consulter les livres disponibles, rechercher un livre, consulter les détails, publier un livre, modifier et supprimer ses propres publications, effectuer une demande et consulter ses demandes et leur état.
* **Administrateur** : gérer les utilisateurs, ajouter/modifier/supprimer les catégories, consulter les publications et modérer les publications non conformes.

## Diapositive 4 — Objectifs du projet

* Faciliter l'accès aux livres scolaires et universitaires.
* Encourager le partage et la réutilisation des livres.
* Permettre de publier, rechercher et consulter les livres par catégories.
* Faciliter la mise en relation et le suivi des demandes entre étudiants.

## Diapositive 5 — Périmètre du MVP

* **Inclus :** comptes étudiants, catalogue public, recherche et catégories, gestion de ses publications, demandes et suivi de leur état, administration des utilisateurs/catégories et modération.
* **Exclu :** paiement, prix de vente, livraison, messagerie instantanée et application mobile native.

## Diapositive 6 — Modèle de données (4 tables principales)

* `Utilisateur` (`id`, `nom`, `prenom`, `email`, `mot_de_passe`, `role`, `date_inscription`)
* `Article` (`id`, `titre`, `description`, `auteur`, `image`, `etat`, `date_publication`, `statut`, `utilisateur_id`, `categorie_id`)
* `Categorie` (`id`, `nom`, `description`)
* `Demande` (`id`, `utilisateur_id`, `article_id`, `message`, `statut`, `date_demande`)

## Diapositive 7 — Tout ce qui a été réalisé dans le Sprint 0

1. **Cadrage & Backlog :** `README.md`, `docs/cadrage/note-cadrage.md`, `docs/cadrage/stack-technique.md`, `docs/produit/vision-produit.md`, `docs/architecture/README.md`, `scrum/product-backlog.md` (5 Epics, 15 User Stories, 58 SP).
2. **Analyse & Conception :** `docs/analyse/empathie.md`, `docs/analyse/personas.md` (Lina, Yassine, Samira), `docs/conception/user-flow.md`, `docs/conception/ui-kit.md`.
3. **Maquette HTML responsive :** `docs/conception/maquettes/index.html` (catalogue, recherche, filtres par catégorie, tri, détails, demande, publication, connexion) + miroir dans `maquette/`.
4. **Socle technique :** Laravel 13 dans `src/`, configuration MySQL (`.env` et `.env.testing`), route `/hello` (`HelloWorldController` + `hello.blade.php`), test PHPUnit `HelloWorldTest.php` (**1 passed, 4 assertions, 514 ms**).
5. **Revue, rétrospective & supports :** `sprints/sprint.md`, `sprints/pv-review-0.md`, `sprints/retrospective-0.md`, `rapport/` (9 chapitres) et `presentation/index.html` (diaporama avec logos OFPPT & SoliCode).

## Diapositive 8 — Décisions ouvertes & suite du projet

* **À valider avec le Product Owner :** don/prêt, nom définitif, email institutionnel, contact après acceptation, gestion des demandes concurrentes.
* **Sprint 1 :** migrations et modèles Eloquent, authentification étudiant, catalogue public, recherche et filtres par catégorie.
* **Sprint 2 :** CRUD publications propriétaire, gestion/suivi des demandes et espace d'administration.
