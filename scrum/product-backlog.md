# Product Backlog Initial — ReBook

**Version :** 2.0 — Backlog initial du Sprint 0  
**Zone cible :** Tout le Maroc  
**Statut :** Proposition initiale à valider avec le Product Owner.

## 1. Règles du Backlog

Le backlog s'appuie sur la Vision Produit et la Note de Cadrage de ReBook.

- **Format User Story :** « En tant que [Persona], je veux [Action] afin de [Bénéfice] ».
- **Critères INVEST :** Indépendante, Négociable, Valeur, Estimable, Petite et Testable.
- **Priorisation MoSCoW :**
  - Must Have : indispensable pour le MVP.
  - Should Have : important.
  - Could Have : amélioration utile.
  - Won't Have : exclu du MVP actuel.
- **Estimation :** Story Points indicatifs (1, 2, 3, 5, 8). Ils ne représentent pas des heures ou des jours.
- Chaque User Story devra avoir des critères d'acceptation avant son intégration dans un Sprint.

## 2. Grands Blocs (Epics)

- **Epic 1 — Découverte des livres :** consulter, rechercher et filtrer les livres par catégorie, filière et ville.
- **Epic 2 — Gestion des comptes :** créer un compte et se connecter.
- **Epic 3 — Gestion des publications :** publier, modifier et supprimer une annonce de vente ou d'échange.
- **Epic 4 — Gestion des ventes et échanges :** envoyer une demande d'achat ou proposer un échange et gérer les demandes.
- **Epic 5 — Administration :** gérer les utilisateurs, les catégories et les publications.

## 3. Liste des User Stories (MoSCoW)

### Must Have — Indispensable pour le MVP

**US-01 — Consulter les livres disponibles (Epic 1, 3 pts)**

En tant qu'étudiant, je veux consulter les livres publiés afin de découvrir les livres disponibles.

Critères d'acceptation :
- Seules les annonces disponibles sont affichées.
- Chaque annonce présente le titre, l'auteur, l'image si disponible et le type d'annonce.

**US-02 — Rechercher un livre (Epic 1, 5 pts)**

En tant qu'étudiant, je veux rechercher un livre par titre ou auteur afin de trouver rapidement le livre souhaité.

Critères d'acceptation :
- Les résultats correspondent à la recherche.
- Un message apparaît si aucun résultat n'est trouvé.

**US-03 — Filtrer les livres par catégorie (Epic 1, 3 pts)**

En tant qu'étudiant, je veux filtrer les livres par catégorie afin de trouver les ouvrages d'un domaine précis.

Critères d'acceptation :
- Les résultats correspondent à la catégorie choisie.
- Je peux réinitialiser le filtre.

**US-04 — Filtrer les livres par filière (Epic 1, 3 pts)**

En tant qu'étudiant, je veux filtrer les livres par filière afin de trouver les ouvrages adaptés à mes études.

Critères d'acceptation :
- Chaque annonce possède une filière concernée.
- Les résultats correspondent à la filière choisie.

**US-05 — Filtrer les livres par ville (Epic 1, 3 pts)**

En tant qu'étudiant, je veux filtrer les livres par ville afin de trouver des livres proposés dans une ville qui me convient.

Critères d'acceptation :
- Chaque annonce indique la ville du propriétaire.
- Les résultats correspondent à la ville choisie.

**US-06 — Consulter le détail d'un livre (Epic 1, 3 pts)**

En tant qu'étudiant, je veux consulter les détails d'un livre afin de connaître son état et ses conditions de vente ou d'échange.

Critères d'acceptation :
- La fiche affiche le titre, l'auteur, la description, la catégorie, la filière, la ville et l'état.
- Le prix est affiché si le livre est à vendre.
- Le type d'annonce est visible.

**US-07 — Créer un compte et se connecter (Epic 2, 5 pts)**

En tant qu'étudiant, je veux créer un compte et me connecter afin d'utiliser les fonctionnalités réservées aux membres.

Critères d'acceptation :
- L'étudiant peut créer un compte, se connecter et se déconnecter.
- Le mot de passe est enregistré de manière sécurisée.
- Les fonctionnalités réservées aux membres nécessitent une connexion.

**US-08 — Publier une annonce (Epic 3, 8 pts)**

En tant qu'étudiant, je veux publier un livre afin de le vendre, l'échanger ou proposer les deux possibilités.

Critères d'acceptation :
- Le formulaire contient le titre, l'auteur, la description, la catégorie, la filière, la ville, l'état et les photos.
- L'étudiant choisit le type d'annonce : Vente, Échange ou Vente et Échange.
- Le prix est obligatoire pour une annonce de vente.
- L'annonce est associée à son propriétaire.

**US-09 — Modifier sa publication (Epic 3, 3 pts)**

En tant qu'étudiant, je veux modifier mon annonce afin de garder ses informations à jour.

Critères d'acceptation :
- L'étudiant peut modifier uniquement ses propres annonces.
- Les modifications sont enregistrées.

**US-10 — Supprimer sa publication (Epic 3, 3 pts)**

En tant qu'étudiant, je veux supprimer mon annonce afin de retirer un livre que je ne propose plus.

Critères d'acceptation :
- Seul le propriétaire peut supprimer son annonce.
- Une confirmation est demandée avant la suppression.

**US-11 — Envoyer une demande d'achat (Epic 4, 5 pts)**

En tant qu'étudiant, je veux contacter le propriétaire d'un livre à vendre afin de manifester mon intérêt pour l'achat.

Critères d'acceptation :
- L'étudiant connecté peut envoyer une demande.
- La demande concerne un livre proposé à la vente.
- Le propriétaire ne peut pas demander son propre livre.

**US-12 — Proposer un échange (Epic 4, 5 pts)**

En tant qu'étudiant, je veux proposer un échange contre un livre afin d'échanger mes livres avec un autre étudiant.

Critères d'acceptation :
- L'étudiant peut proposer un échange sur une annonce compatible.
- Il peut préciser le livre qu'il propose.
- Le propriétaire peut consulter la proposition.

### Should Have — Important

**US-13 — Gérer les demandes (Epic 4, 5 pts)**

En tant que propriétaire, je veux accepter ou refuser les demandes reçues afin de gérer mes annonces.

Critères d'acceptation :
- Le propriétaire consulte ses demandes.
- Il peut accepter ou refuser une demande.
- Le statut est mis à jour.

**US-14 — Gérer les comptes utilisateurs (Epic 5, 5 pts)**

En tant qu'administrateur, je veux gérer les comptes afin de maintenir une plateforme organisée.

**US-15 — Gérer les catégories (Epic 5, 3 pts)**

En tant qu'administrateur, je veux gérer les catégories afin d'organiser les livres.

### Could Have — Améliorations

**US-16 — Ajouter un livre aux favoris (Epic 1, 3 pts)**

En tant qu'étudiant, je veux ajouter un livre à mes favoris afin de le retrouver facilement.

**US-17 — Modérer les publications (Epic 5, 3 pts)**

En tant qu'administrateur, je veux modérer les annonces non conformes afin de maintenir un catalogue organisé.

### Won't Have — Exclu du MVP actuel

- WO-01 — Paiement en ligne.
- WO-02 — Livraison intégrée.
- WO-03 — Messagerie instantanée.
- WO-04 — Application mobile native.
- WO-05 — Système de notation.
- WO-06 — Recommandations automatiques par intelligence artificielle.

## 4. Remarques

Ce backlog est une proposition initiale. Les priorités et les estimations seront validées avec le Product Owner et pourront évoluer après les retours des étudiants.

Les modalités pratiques de contact et de remise des livres restent à définir.

Les Story Points sont indicatifs et devront être réestimés par l'équipe.