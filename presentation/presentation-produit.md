# Présentation du produit

Support de présentation du projet **Plateforme de partage de livres entre étudiants**.

## Diapositive 1 — Partage de livres entre étudiants

Une plateforme web pour mettre en relation les étudiants qui possèdent des livres scolaires ou universitaires avec ceux qui souhaitent en obtenir.

## Diapositive 2 — Constat

* Des étudiants possèdent des livres scolaires ou universitaires déjà utilisés qui restent inutilisés.
* D'autres étudiants recherchent ces mêmes ouvrages pour leurs cours.
* Les offres et demandes sont dispersées et difficiles à suivre.

## Diapositive 3 — Problématique

Comment faciliter le partage et la réutilisation des livres entre étudiants grâce à une plateforme simple, pratique et réalisable dans le cadre d'un projet de formation ?

## Diapositive 4 — Acteurs du système

* **Utilisateur (Étudiant)** : un seul compte pour publier ses propres livres, modifier/supprimer ses publications, rechercher des livres, effectuer une demande et suivre son état.
* **Administrateur** : gérer les utilisateurs, ajouter/modifier/supprimer les catégories, consulter et modérer les publications non conformes.

## Diapositive 5 — Objectifs du projet

* Faciliter l'accès aux livres scolaires et universitaires.
* Encourager le partage et la réutilisation des livres.
* Publier, rechercher et organiser les livres par catégories.
* Faciliter la mise en relation et le suivi des demandes entre étudiants.

## Diapositive 6 — Parcours principal

1. L'étudiant consulte le catalogue des livres disponibles.
2. Il recherche par titre/auteur ou filtre par catégorie.
3. Il consulte les détails d'un livre (état, description, auteur).
4. Il se connecte et envoie une demande au propriétaire.
5. Le propriétaire accepte ou refuse la demande ; l'étudiant suit son état dans « Mes demandes ».

## Diapositive 7 — Périmètre du MVP

Comptes étudiants, catalogue public, recherche et catégories, gestion de ses publications, demandes et suivi de leur état, administration des utilisateurs/catégories et modération.

Paiement, prix de vente, livraison, messagerie instantanée et application mobile native sont hors périmètre.

## Diapositive 8 — Modèle de données (4 tables)

* `Utilisateur` (`id`, `nom`, `prenom`, `email`, `mot_de_passe`, `role`, `date_inscription`)
* `Article` (`id`, `titre`, `description`, `auteur`, `image`, `etat`, `date_publication`, `statut`, `utilisateur_id`, `categorie_id`)
* `Categorie` (`id`, `nom`, `description`)
* `Demande` (`id`, `utilisateur_id`, `article_id`, `message`, `statut`, `date_demande`)

## Diapositive 9 — Sprint 0 & Suite du projet

Le Sprint 0 livre le cadrage, l'analyse, la maquette responsive et le socle Laravel / MySQL / PHPUnit (`/hello`). Les sprints suivants développeront progressivement les fonctionnalités du MVP selon les priorités du Product Backlog.
