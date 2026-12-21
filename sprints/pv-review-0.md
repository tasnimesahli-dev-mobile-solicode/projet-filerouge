# Procès-verbal — Sprint Review 0

**Projet :** Plateforme de partage de livres entre étudiants  
**Product Owner :** ESSARRAJ Fouad  
**Réalisé par :** Tasnime Sahli  
**Branche Git :** `sprint-0`  
**Sprint :** Sprint 0 — Cadrage, conception et socle technique  
**Date :** 21/12/2026

## 1. Objectif du Sprint 0

L'objectif du Sprint 0 était de cadrer la **Plateforme de partage de livres entre étudiants**, d'analyser les besoins des étudiants et de l'administrateur, de définir le Product Backlog et le modèle de données initial, de produire la maquette HTML responsive et de mettre en place le socle technique Laravel / MySQL / PHPUnit.

La plateforme vise à mettre en relation les étudiants qui possèdent des livres scolaires ou universitaires déjà utilisés avec ceux qui souhaitent en obtenir, afin d'encourager le partage et la réutilisation.

## 2. Présentation des livrables

### A. Cadrage, vision produit et Product Backlog

| Livrable | Description | Statut |
|---|---|---|
| `README.md` | Présentation du projet, organisation du dépôt et guide d'installation du socle Laravel. | Réalisé |
| `docs/cadrage/note-cadrage.md` | Contexte, objectifs, périmètre MVP, acteurs, règles métier et risques. | Réalisé |
| `docs/cadrage/stack-technique.md` | Stack technique retenue (PHP 8.3, Laravel 13, MySQL 8, Blade, Tailwind CSS, PHPUnit). | Réalisé |
| `docs/produit/vision-produit.md` | Vision produit, piliers (réemploi, accessibilité, communauté, simplicité) et indicateurs. | Réalisé |
| `docs/architecture/README.md` | Modèle relationnel initial à 4 tables (`Utilisateur`, `Article`, `Categorie`, `Demande`). | Réalisé |
| `scrum/product-backlog.md` | Epics, 15 User Stories priorisées (MoSCoW), règles de gestion et estimations initiales. | Réalisé |

### B. Analyse utilisateurs et conception visuelle

| Livrable | Description | Statut |
|---|---|---|
| `docs/analyse/empathie.md` | Synthèse des besoins, attentes et frustrations des étudiants et de l'administrateur. | Réalisé |
| `docs/analyse/personas.md` | Trois personas de travail (Lina, Yassine, Samira). | Réalisé |
| `docs/conception/user-flow.md` | Parcours principal de recherche et de demande de livre, plus publication et administration. | Réalisé |
| `docs/conception/ui-kit.md` | Palette, typographie, grille responsive, composants et états métier. | Réalisé |
| `docs/conception/maquettes/index.html` | Maquette HTML responsive (catalogue, recherche, filtres par catégorie, détails, publication, demande, connexion). | Réalisé |

### C. Socle technique (`src/`)

| Livrable | Description | Statut |
|---|---|---|
| Installation Laravel (`src/`) | Projet Laravel 13 (`v13.11.0`, framework `v13.48.0`) installé via Composer dans `src/`. | Réalisé |
| Configuration MySQL (`.env` / `.env.testing`) | Deux environnements MySQL configurés (`partage_livres` et `partage_livres_test`). | Configuré (`DB_PASSWORD` local à renseigner) |
| Route `/hello` | `HelloWorldController`, vue `resources/views/hello.blade.php` et route nommée `hello`. | Réalisé |
| Test PHPUnit | `tests/Feature/HelloWorldTest.php` exécuté avec `php artisan test --filter=HelloWorldTest` : **1 passed, 4 assertions (514 ms)**. | Validé |

## 3. Points de vigilance et décisions attendues

- Confirmer le nom définitif de la plateforme.
- Trancher les modalités de partage (don, prêt, ou choix laissé au propriétaire sur chaque annonce).
- Préciser si une adresse email institutionnelle est exigée pour prouver le statut étudiant.
- Définir les informations de contact visibles après acceptation d'une demande.
- Définir le comportement exact lorsqu'un livre reçoit plusieurs demandes simultanées.

## 4. Retour du Product Owner

*À compléter après la présentation réelle devant le Product Owner :*

- Points positifs relevés :
- Remarques et axes d'amélioration :

## 5. Décision

**Décision du Product Owner :** À compléter (`GO` / `NO-GO`).

**Proposition :** Passage au Sprint 1 (migrations et modèles `Utilisateur`, `Categorie`, `Article`, `Demande`, authentification étudiant, catalogue public, recherche et filtrage par catégorie), sous réserve de validation par le Product Owner.

---

**Validation du Product Owner :** À compléter.  
**Date de validation :** À compléter.
