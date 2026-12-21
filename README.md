# Plateforme de partage de livres entre étudiants

Projet fil rouge de formation visant à faciliter le partage de livres scolaires et universitaires entre étudiants, afin de leur donner une deuxième vie et de créer une communauté d'entraide.

## Objectif

Permettre à un étudiant (avec un seul compte) de publier des annonces de livres qu'il n'utilise plus, de consulter et rechercher les livres disponibles par catégorie, puis d'effectuer une demande auprès de l'étudiant propriétaire et d'en suivre l'état. Un administrateur gère les utilisateurs, les catégories et la modération des publications.

## Organisation du dépôt

- [docs/](./docs/) : cadrage, vision produit, analyse utilisateurs, conception (`user-flow`, `ui-kit`, maquette responsive) et architecture de données.
- [scrum/](./scrum/) : backlog produit initial et règles de travail Scrum.
- [sprints/](./sprints/) : planification, procès-verbal de revue et rétrospective du Sprint 0.
- [src/](./src/) : socle applicatif Laravel, configuration MySQL (`.env` et `.env.testing`), route `/hello` et test PHPUnit `HelloWorldTest.php`.
- [maquette/](./maquette/) : copie miroir de la maquette et des guides visuels associés.
- [rapport/](./rapport/) : structure du rapport de projet.
- [presentation/](./presentation/) : supports de présentation.

## Livrables du Sprint 0

- **Cadrage et backlog :** [Note de cadrage](./docs/cadrage/note-cadrage.md), [Stack technique](./docs/cadrage/stack-technique.md), [Vision produit](./docs/produit/vision-produit.md), [Product Backlog](./scrum/product-backlog.md).
- **Analyse et maquette :** [Empathie](./docs/analyse/empathie.md), [Personas](./docs/analyse/personas.md), [User Flow](./docs/conception/user-flow.md), [UI Kit](./docs/conception/ui-kit.md), [Maquette HTML responsive](./docs/conception/maquettes/index.html).
- **Architecture de données :** [Modèle relationnel initial](./docs/architecture/README.md) (`Utilisateur`, `Article`, `Categorie`, `Demande`).
- **Socle technique (`src/`) :** Laravel installé, bases MySQL configurées (`.env` et `.env.testing`), route `/hello` (`HelloWorldController` + `hello.blade.php`), test `HelloWorldTest.php`.
- **Revue et rétrospective :** [Planification Sprint 0](./sprints/sprint.md), [PV Review 0](./sprints/pv-review-0.md), [Rétrospective 0](./sprints/retrospective-0.md).

## Installation locale du socle Laravel (`src/`)

```bash
cd src
composer install
cp .env.example .env
php artisan key:generate
# Configurer DB_DATABASE dans .env et .env.testing puis :
php artisan migrate
php artisan test
php artisan serve
```

La route de vérification du socle est accessible sur `http://127.0.0.1:8000/hello`.

## Décisions à confirmer avec le Product Owner

- Nom définitif de la plateforme et établissement concerné.
- Modalités de partage retenues (don, prêt, ou choix laissé au propriétaire sur chaque annonce).
- Règles d'éligibilité des étudiants et vérification éventuelle des comptes.
- Moyens de contact et données personnelles visibles après acceptation d'une demande.
- Règle de gestion des demandes concurrentes lorsqu'une demande est acceptée.
