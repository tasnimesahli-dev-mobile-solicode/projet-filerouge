# Note de cadrage — Sprint 0

**Projet :** Plateforme de partage de livres entre étudiants  
**Phase :** Sprint 0 — Cadrage, conception et socle technique  
**Branche Git :** `sprint-0`  
**Statut :** cadrage initial à faire valider par le Product Owner.

## 1. Contexte et mission

Le projet consiste à développer une plateforme web destinée aux étudiants, permettant de mettre en relation les personnes qui possèdent des livres scolaires ou universitaires avec celles qui souhaitent en obtenir.

L'objectif est de donner une deuxième vie aux livres déjà utilisés, de faciliter leur accès aux étudiants et de créer une communauté de partage entre étudiants. Le projet doit rester simple, pratique et réalisable dans le cadre d'un projet de formation.

## 2. Objectifs du projet

- Faciliter l'accès aux livres scolaires et universitaires.
- Encourager le partage et la réutilisation des livres.
- Permettre aux étudiants de créer un compte et de se connecter de manière sécurisée.
- Permettre aux étudiants de publier, modifier et supprimer leurs propres publications.
- Permettre aux autres étudiants de rechercher, filtrer par catégorie et consulter les détails des livres disponibles.
- Permettre aux étudiants d'effectuer une demande concernant un livre et de consulter l'état de leurs demandes.
- Fournir à l'administrateur des outils pour gérer les utilisateurs, gérer les catégories et modérer les publications non conformes.

## 3. Périmètre du MVP

| Inclus dans le MVP | Exclu du MVP |
|---|---|
| Inscription, connexion et déconnexion | Paiement et commission |
| Catalogue public des livres disponibles | Livraison ou suivi logistique |
| Recherche par titre et auteur, filtre par catégorie | Messagerie instantanée (chat) |
| Détail d'une annonce (titre, auteur, état, description, image) | Application mobile native |
| Publication, modification et suppression de ses propres livres | Avis, notation et recommandations automatiques |
| Demande concernant un livre et suivi de son état | Vérification automatique du statut étudiant |
| Gestion des utilisateurs, des catégories et modération (Admin) | Publication sur les réseaux sociaux |

## 4. Acteurs du système

- **Utilisateur (Étudiant) :** possède un seul compte et peut à la fois proposer ses livres et consulter/demander ceux des autres étudiants.
- **Administrateur :** assure la gestion de la plateforme (utilisateurs, catégories, consultation et modération des publications).

## 5. Règles métier initiales

1. Un compte étudiant peut à la fois publier des livres et effectuer des demandes sur les livres des autres étudiants.
2. Seul le propriétaire d'une publication peut la modifier ou la supprimer.
3. Chaque livre (`Article`) appartient à une catégorie (`Categorie`) et à un utilisateur propriétaire (`Utilisateur`).
4. Une demande (`Demande`) concerne un seul livre et est créée par un étudiant connecté.
5. Un étudiant ne peut pas effectuer une demande pour son propre livre.
6. Le propriétaire peut accepter ou refuser une demande ; l'annonce peut alors passer au statut réservé ou indisponible.
7. Les mots de passe ne sont jamais stockés en clair (hachage obligatoire).
8. L'administrateur peut gérer les utilisateurs, ajouter/modifier/supprimer des catégories et modérer les publications non conformes.
9. Les modalités exactes de don ou de prêt sont à confirmer avant le développement complet du flux de demande.

## 6. Objectifs SMART

- **Spécifique :** livrer une application web responsive de catalogue et de mise en relation pour le partage de livres entre étudiants.
- **Mesurable :** vérifier chaque parcours essentiel grâce à des tests automatisés PHPUnit et une recette fonctionnelle.
- **Atteignable :** limiter la première version à l'authentification, aux articles, aux catégories, aux demandes et à l'administration simple.
- **Réaliste :** s'appuyer sur une architecture web monolithique Laravel / MySQL adaptée au cadre pédagogique.
- **Temporel :** Sprint 0 pour cadrage, conception et socle technique (`/hello` + test PHPUnit) ; sprints suivants pour le catalogue, la gestion des publications, les demandes et l'administration.

## 7. Risques et questions ouvertes

| Sujet | Risque ou question | Décision attendue |
|---|---|---|
| Modalité de partage | Le don et le prêt n'impliquent pas les mêmes statuts ni le même suivi. | Définir les modes autorisés (don, prêt ou choix par annonce). |
| Contact | L'exposition d'un email peut affecter la vie privée. | Choisir le canal et limiter les données visibles avant acceptation. |
| Accès étudiant | Le besoin cible les étudiants sans définir de preuve d'éligibilité. | Décider si une adresse email institutionnelle est requise. |
| Demandes multiples | Plusieurs étudiants peuvent demander le même livre. | Décider si l'acceptation d'une demande clôture les autres. |
| Modération | Les critères de conformité ne sont pas encore formalisés. | Établir une charte et un mécanisme de modération (masquage/suppression). |
