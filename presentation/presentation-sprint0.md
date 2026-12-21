# Présentation complète — Sprint 0

<div align="center">

| ![Logo OFPPT](./assets/ofppt-logo.png) | **OFPPT — Centre SoliCode Tanger** | ![Logo SoliCode](./assets/solicode-logo.png) |
|:---:|:---:|:---:|

## Plateforme de partage de livres entre étudiants
### Projet Fil Rouge — Bilan et revue complète du Sprint 0

| Information | Détail |
|---|---|
| **Apprenant** | Tasnime Sahli |
| **Formateur / Product Owner** | ESSARRAJ Fouad |
| **Branche Git** | `sprint-0` |
| **Date** | 21 décembre 2026 |
| **Support interactif** | [Ouvrir le diaporama HTML (`index.html`)](./index.html) |

</div>

---

## Diapositive 1 — Page de garde

- **Établissement :** OFPPT — SoliCode Tanger
- **Projet Fil Rouge :** Plateforme de partage de livres entre étudiants
- **Sprint présenté :** Sprint 0 — Cadrage, conception et socle technique
- **Apprenant :** Tasnime Sahli
- **Formateur / Product Owner :** ESSARRAJ Fouad
- **Logos :** OFPPT & SoliCode (`./assets/ofppt-logo.png`, `./assets/solicode-logo.png`)

---

## Diapositive 2 — Objectif & Plan du Sprint 0

Cadrer intégralement le projet **Plateforme de partage de livres entre étudiants**, produire les livrables d'analyse et de conception responsive, mettre en place le socle Laravel / MySQL / PHPUnit et préparer le Sprint 1.

1. **Cadrage & Backlog** (`README.md`, `docs/cadrage/`, `docs/produit/`, `docs/architecture/`, `scrum/product-backlog.md`).
2. **Analyse & Maquette** (`docs/analyse/`, `docs/conception/`, `docs/conception/maquettes/index.html`).
3. **Socle technique** (`src/` Laravel 13, MySQL `.env` & `.env.testing`, `/hello`, `HelloWorldTest.php`).
4. **Revue & Rétrospective** (`sprints/sprint.md`, `sprints/pv-review-0.md`, `sprints/retrospective-0.md`).

---

## Diapositive 3 — Contexte, problématique & objectifs

- **Constat :** des livres scolaires et universitaires encore utilisables restent inutilisés alors que d'autres étudiants en ont besoin pour leurs cours.
- **Objectifs :**
  - Faciliter l'accès aux livres scolaires et universitaires.
  - Encourager le partage et la réutilisation des livres.
  - Permettre aux étudiants de publier, rechercher et consulter les livres.
  - Organiser les livres par catégories.
  - Faciliter la mise en relation et le suivi des demandes.

---

## Diapositive 4 — Périmètre du MVP

| Inclus dans le MVP | Exclu du MVP |
|---|---|
| Inscription, connexion, déconnexion | Paiement, prix de vente, commission |
| Catalogue public des livres disponibles | Livraison et suivi logistique |
| Recherche (titre/auteur) et filtre par catégorie | Messagerie instantanée (chat) |
| Détails, publication, modification et suppression de ses livres | Application mobile native |
| Demande de partage et suivi de son état | Avis, notation, recommandations automatiques |
| Administration (utilisateurs, catégories, modération) | Vérification automatique du statut étudiant |

---

## Diapositive 5 — Acteurs du système

- **A. Utilisateur (Étudiant)** — compte unique : créer un compte, se connecter/déconnecter, consulter les livres disponibles, rechercher un livre, consulter les détails, publier un livre, modifier/supprimer ses propres publications, effectuer une demande et consulter ses demandes et leur état.
- **B. Administrateur** : gérer les utilisateurs, ajouter/modifier/supprimer des catégories, consulter les publications et modérer les publications non conformes.

---

## Diapositive 6 — Product Backlog initial

5 Epics et **15 User Stories** priorisées (MoSCoW), totalisant **58 Story Points** initiaux :

- **EP-01 — Découverte des livres** (`US-01` à `US-04`, Must)
- **EP-02 — Gestion des comptes** (`US-05`, Must)
- **EP-03 — Publication et gestion des livres** (`US-06` à `US-08`, Must ; `US-15`, Could)
- **EP-04 — Gestion des demandes** (`US-09` à `US-10`, Must ; `US-11`, Should)
- **EP-05 — Administration** (`US-12` à `US-13`, Should ; `US-14`, Could)

---

## Diapositive 7 — Modèle de données (4 tables principales)

| Table | Attributs principaux |
|---|---|
| `Utilisateur` | `id`, `nom`, `prenom`, `email`, `mot_de_passe` (haché), `role`, `date_inscription` |
| `Article` | `id`, `titre`, `description`, `auteur`, `image`, `etat`, `date_publication`, `statut`, `utilisateur_id`, `categorie_id` |
| `Categorie` | `id`, `nom`, `description` (ex. Informatique, Mathématiques, Physique, Droit, Langues) |
| `Demande` | `id`, `utilisateur_id`, `article_id`, `message`, `statut`, `date_demande` *(4e table déduite du suivi des demandes, sans prix)* |

---

## Diapositive 8 — Analyse utilisateurs (Empathie & Personas)

- **Lina (Étudiante à la recherche d'un livre)** : consulte sur mobile, filtre par matière, veut des informations d'état et de disponibilité fiables.
- **Yassine (Étudiant qui partage ses livres)** : publie avec un seul compte, souhaite un formulaire simple et la gestion facile de ses annonces.
- **Samira (Administratrice)** : maintient la cohérence des catégories, gère les utilisateurs et modère les publications non conformes.

---

## Diapositive 9 — Conception fonctionnelle (User Flow)

1. Découvrir le catalogue (recherche titre/auteur ou filtre par catégorie).
2. Consulter les détails d'un livre (auteur, description, état, disponibilité).
3. Vérifier la connexion et que l'étudiant n'est pas propriétaire du livre.
4. Envoyer une demande avec message facultatif (statut initial : *En attente*).
5. Acceptation ou refus par le propriétaire et suivi dans **« Mes demandes »**.

---

## Diapositive 10 — UI Kit & Direction visuelle

- **Palette :** `paper` (`#F6F5F0`), `ink` (`#202820`), `moss` (`#365A43`), `limewash` (`#E5ECD9`), `tomato` (`#D66043`), `line` (`#E4E3DC`).
- **Typographie :** `Fraunces` (titres) et `DM Sans` (interface & lecture).
- **Composants :** navigation responsive, recherche, filtres en pilule, cartes livre `4:3`, dialogues natifs `<dialog>`.
- **Accessibilité :** contrastes élevés, statuts textuels, navigation clavier, `prefers-reduced-motion`, responsive dès `320px`.

---

## Diapositive 11 — Maquette HTML responsive

- Livrable principal : [`docs/conception/maquettes/index.html`](../docs/conception/maquettes/index.html) (copie miroir dans `maquette/index.html`).
- Interactions simulées en JavaScript : recherche instantanée, filtres par catégorie, tri (récents / titre A–Z / meilleur état), état vide, modales *Voir détails*, *Demander ce livre*, *Publier un livre*, *Se connecter* et favoris.
- Aucune notion de prix ni de vente.

---

## Diapositive 12 — Socle technique (Laravel, MySQL & PHPUnit)

- **Environnement vérifié :** PHP 8.3.33, Composer 2.10.3, MySQL 8.0 (`MySQL80` actif).
- **Framework :** Laravel 13 (`v13.11.0`, framework `v13.48.0`) installé dans `src/`.
- **Bases MySQL configurées :** `.env` (`partage_livres`) et `.env.testing` (`partage_livres_test`) — `DB_PASSWORD` local à renseigner.
- **Route `/hello` :** `HelloWorldController@index` + `resources/views/hello.blade.php`.
- **Test PHPUnit validé :** `php artisan test --filter=HelloWorldTest` → **1 passed, 4 assertions (514 ms)**.

---

## Diapositive 13 — Revue, rétrospective & décisions ouvertes

- **Ce qui a bien fonctionné :** réalignement intégral de tous les fichiers du dépôt sur le vrai sujet (*partage de livres entre étudiants*), modèle à 4 tables clair, maquette responsive interactive et test `HelloWorldTest.php` validé.
- **Points à améliorer :** audit des anciens fichiers contradictoires, harmonisation de l'arborescence maquette, configuration locale du mot de passe MySQL.
- **Décisions attendues du Product Owner :** don/prêt ou choix par annonce, nom définitif, email institutionnel, contact après acceptation et gestion des demandes concurrentes.

---

## Diapositive 14 — Bilan & Prochaines étapes

- **Sprint 0 :** cadrage, vision produit, backlog, empathie, personas, user flow, UI kit, maquette responsive, socle Laravel `/hello` + `HelloWorldTest.php`, PV de revue et rétrospective.
- **Sprint 1 (prévu) :** migrations & modèles (`Utilisateur`, `Categorie`, `Article`, `Demande`), authentification étudiant, catalogue public, recherche et filtres.
- **Sprint 2 (prévu) :** gestion des publications (CRUD propriétaire), demandes & suivi, espace d'administration (utilisateurs, catégories, modération).

---

*Présentation réalisée par **Tasnime Sahli** — Encadrée par **ESSARRAJ Fouad** (Formateur / Product Owner) — **OFPPT · SoliCode Tanger**.*
