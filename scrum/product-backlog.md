# Product Backlog initial

**Projet :** Plateforme de partage de livres entre étudiants  
**Statut :** Proposition initiale à estimer et valider avec le Product Owner.

## 1. Epics

| ID | Epic | Résultat attendu |
|---|---|---|
| EP-01 | Découverte des livres | Consulter, rechercher, filtrer par catégorie et voir les détails des livres disponibles. |
| EP-02 | Gestion des comptes | Créer un compte étudiant, se connecter et se déconnecter en toute sécurité. |
| EP-03 | Publication et gestion des livres | Publier un livre, modifier et supprimer ses propres publications. |
| EP-04 | Gestion des demandes | Effectuer une demande concernant un livre, la traiter et consulter son état. |
| EP-05 | Administration | Gérer les utilisateurs, gérer les catégories et modérer les publications non conformes. |

## 2. User Stories prioritaires

| ID | User Story | Critères d'acceptation synthétiques | Priorité | SP |
|---|---|---|---|---:|
| US-01 | En tant qu'étudiant (ou visiteur), je veux consulter les livres disponibles afin de découvrir les publications. | Seules les publications disponibles et non masquées apparaissent ; état vide clair si aucun livre. | Must | 2 |
| US-02 | En tant qu'étudiant, je veux rechercher un livre par titre ou auteur afin de retrouver rapidement un ouvrage. | Recherche insensible à la casse ; résultats cohérents ; recherche sans résultat gérée avec réinitialisation. | Must | 3 |
| US-03 | En tant qu'étudiant, je veux filtrer les livres par catégorie afin de parcourir mon domaine d'études. | Filtre actif clairement identifié (ex. Informatique, Mathématiques) ; retour à « Tout voir » possible. | Must | 2 |
| US-04 | En tant qu'étudiant, je veux consulter les détails d'un livre afin de vérifier s'il correspond à mes besoins. | Affichage du titre, auteur, description, état, catégorie, date de publication, image (ou visuel par défaut) et statut. | Must | 2 |
| US-05 | En tant qu'étudiant, je veux créer un compte, me connecter et me déconnecter afin d'accéder aux fonctionnalités de partage. | Email unique ; mot de passe haché ; un seul compte permet de publier et de demander des livres ; session sécurisée. | Must | 5 |
| US-06 | En tant qu'étudiant, je veux publier un livre afin de le partager avec d'autres étudiants. | Champs requis validés (titre, auteur, description, état, catégorie) ; image facultative ; livre associé au propriétaire. | Must | 5 |
| US-07 | En tant qu'étudiant, je veux modifier mes propres publications afin de tenir les informations et la disponibilité à jour. | Seul le propriétaire peut modifier sa publication ; tout autre utilisateur reçoit un refus d'accès (403). | Must | 3 |
| US-08 | En tant qu'étudiant, je veux supprimer mes propres publications afin de retirer un livre qui n'est plus proposé. | Seul le propriétaire peut supprimer sa publication ; confirmation requise ; refus d'accès pour un tiers. | Must | 3 |
| US-09 | En tant qu'étudiant, je veux effectuer une demande concernant un livre afin d'entrer en relation avec son propriétaire. | Connexion requise ; interdiction de demander son propre livre ; message facultatif ; statut initial « En attente ». | Must | 5 |
| US-10 | En tant qu'étudiant, je veux consulter mes demandes et leur état afin de suivre l'avancement de mes démarches. | L'utilisateur voit uniquement ses propres demandes (livre concerné, date, statut : en attente, acceptée, refusée, annulée). | Must | 3 |
| US-11 | En tant que propriétaire, je veux accepter ou refuser les demandes reçues afin de choisir à qui partager mon livre. | Seul le propriétaire peut statuer ; la mise à jour du statut de l'article (réservé/indisponible) reste cohérente. | Should | 5 |
| US-12 | En tant qu'administrateur, je veux ajouter, modifier et supprimer des catégories afin d'organiser le catalogue. | Accès réservé au rôle administrateur ; gestion propre des articles rattachés avant suppression d'une catégorie. | Should | 5 |
| US-13 | En tant qu'administrateur, je veux consulter et modérer les publications non conformes afin d'assurer la qualité de la plateforme. | Action réservée à l'administrateur ; une publication masquée ou retirée n'apparaît plus dans le catalogue public. | Should | 5 |
| US-14 | En tant qu'administrateur, je veux gérer les utilisateurs afin de maintenir un environnement sain et fiable. | Accès réservé à l'administrateur ; consultation de la liste des comptes et actions de gestion autorisées. | Could | 5 |
| US-15 | En tant qu'étudiant, je veux ajouter une image à ma publication afin d'illustrer l'état réel du livre. | Formats d'image autorisés et taille limitée ; image facultative avec visuel de remplacement. | Could | 3 |

## 3. Règles de gestion

- Un utilisateur (étudiant) possède un seul compte et peut à la fois publier et demander des livres.
- Chaque publication (`Article`) appartient à un seul propriétaire (`Utilisateur`) et à une seule catégorie (`Categorie`).
- Seul le propriétaire peut modifier ou supprimer ses propres publications.
- Un étudiant ne peut pas effectuer une demande pour son propre livre.
- Chaque demande (`Demande`) relie un étudiant demandeur à un livre et possède un statut de suivi.
- Les publications indisponibles ou masquées par modération n'apparaissent plus dans le catalogue public.
- Seul l'administrateur peut gérer les utilisateurs, gérer les catégories et modérer les publications.
- Les mots de passe sont stockés sous forme hachée et jamais en clair.

## 4. Hors périmètre du MVP

- Paiement en ligne, prix de vente et commission.
- Livraison intégrée et suivi logistique.
- Messagerie instantanée (chat en direct).
- Application mobile native.
- Système d'avis, de notation ou de recommandations automatisées.

## 5. Tables principales envisagées

| Table | Rôle |
|---|---|
| `Utilisateur` | Stocker les informations des étudiants inscrits et des administrateurs. |
| `Article` | Stocker les livres publiés sur la plateforme (`titre`, `description`, `auteur`, `image`, `etat`, `date_publication`, `statut`, `utilisateur_id`, `categorie_id`). |
| `Categorie` | Organiser les livres selon leur domaine (`id`, `nom`, `description`). |
| `Demande` | Enregistrer les demandes de partage concernant un livre et leur statut (`id`, `utilisateur_id`, `article_id`, `message`, `statut`, `date_demande`). |

## 6. Estimation

Les Story Points (SP) indiqués sont des estimations initiales basées sur la complexité relative. Ils seront affinés et validés avec le Product Owner lors du Backlog Refinement.
