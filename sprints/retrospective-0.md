# Rétrospective — Sprint 0

**Projet :** Plateforme de partage de livres entre étudiants  
**Sprint :** Sprint 0 — Cadrage, conception et socle technique  
**Branche Git :** `sprint-0`  
**Statut :** bilan initial préparatoire à compléter avec l'équipe / le formateur.

## 1. Ce qui a bien fonctionné

- Réalignement complet de tous les documents, du backlog, de la maquette et des supports sur le vrai sujet : **Plateforme de partage de livres entre étudiants** (sans confusion avec la notion de vente ou de prix).
- Modèle relationnel initial clarifié autour des 4 tables principales : `Utilisateur`, `Article`, `Categorie` et `Demande`.
- Maquette HTML responsive interactive (`docs/conception/maquettes/index.html`) couvrant le catalogue, la recherche, les filtres par catégorie, les détails d'un livre, la demande de partage et la publication.
- Mise en place du socle Laravel 13 dans `src/` avec la route `/hello`, le contrôleur `HelloWorldController`, la vue Blade et le test `HelloWorldTest.php`.

## 2. Difficultés rencontrées et points à améliorer

- Les fichiers initiaux du dépôt mélangeaient deux cadrages différents (partage entre étudiants et vente entre particuliers) : un contrôle systématique de cohérence a été nécessaire dès le Sprint 0.
- L'arborescence initiale plaçait la maquette dans `maquette/` au lieu de `docs/conception/maquettes/` : les deux emplacements sont désormais synchronisés et documentés.
- La connexion MySQL locale (`MySQL80`) nécessite un mot de passe `root` local propre au poste, à renseigner dans `.env` et `.env.testing` (non versionnés).
- Les règles métier fines (don/prêt, vérification étudiante, demandes concurrentes) restent à trancher avant le Sprint 1.

## 3. Plan d'actions pour le Sprint 1

| Action | Responsable | Échéance | État |
|---|---|---|---|
| Valider les décisions métier ouvertes (don/prêt, contact, demandes multiples). | Product Owner / Équipe | Avant Sprint 1 | À faire |
| Renseigner `DB_PASSWORD` localement dans `src/.env` et `src/.env.testing` et créer les deux bases MySQL. | Développeur | Début Sprint 1 | À faire |
| Créer les migrations et modèles Eloquent (`Utilisateur`, `Categorie`, `Article`, `Demande`). | Développeur | Sprint 1 | À faire |
| Développer l'authentification étudiant, le catalogue public, la recherche et les filtres par catégorie. | Développeur | Sprint 1 | À faire |
| Conserver la cohérence stricte des termes et des tests PHPUnit à chaque User Story. | Équipe | Continu | En cours |
