# Revue de cadrage — Sprint 0

Support de présentation pour la revue du Sprint 0 de la **Plateforme de partage de livres entre étudiants**.

## Diapositive 1 — Objectif du Sprint 0

Cadrer le projet, analyser les besoins des étudiants et de l'administrateur, concevoir la maquette responsive et initialiser le socle technique Laravel / MySQL / PHPUnit.

## Diapositive 2 — Besoin ciblé

Mettre en relation les étudiants qui possèdent des livres scolaires ou universitaires avec ceux qui souhaitent en obtenir, afin de leur donner une deuxième vie.

## Diapositive 3 — Livrables de cadrage et backlog

* `README.md`
* `docs/cadrage/note-cadrage.md`
* `docs/cadrage/stack-technique.md`
* `docs/produit/vision-produit.md`
* `scrum/product-backlog.md`

## Diapositive 4 — Livrables d'analyse et de conception

* `docs/analyse/empathie.md` et `docs/analyse/personas.md`
* `docs/conception/user-flow.md` et `docs/conception/ui-kit.md`
* Maquette HTML responsive : `docs/conception/maquettes/index.html`

## Diapositive 5 — Modèle de données initial

4 tables principales : `Utilisateur`, `Article`, `Categorie` et `Demande` (déduite du suivi des demandes).

## Diapositive 6 — Socle technique (`src/`)

* Installation de Laravel dans `src/`.
* Configuration des deux bases MySQL (`.env` et `.env.testing`).
* Route `/hello` (`HelloWorldController` + `hello.blade.php`).
* Test automatisé `HelloWorldTest.php` exécuté avec `php artisan test`.

## Diapositive 7 — Décisions à confirmer

* Don, prêt ou choix laissé au propriétaire sur chaque annonce.
* Preuve d'éligibilité étudiante (email institutionnel ou non).
* Informations de contact partagées après acceptation d'une demande.
* Gestion des demandes concurrentes sur un même livre.

## Diapositive 8 — Prochaines étapes

Valider les livrables du Sprint 0, confirmer les arbitrages métier et démarrer le Sprint 1 (migrations, authentification, catalogue et recherche).
