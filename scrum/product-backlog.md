# Product Backlog Initial : Plateforme de Partage de Livres

**Version :** 1.0 — Backlog initial du Sprint 0  
**Zone pilote envisagée :** Tanger  
**Statut :** Proposition à valider avec les étudiants.

## 1. Règles du Backlog

Le backlog s'appuie sur la note de cadrage et la vision produit. Les besoins détaillés devront être confirmés après la recherche utilisateur.

- **Format User Story :** « En tant que [Persona], je veux [Action] afin de [Bénéfice] ».
- **Critères INVEST :** Indépendante, Négociable, Valeur, Estimable, Petite et Testable.
- **Priorisation MoSCoW :**
  - **Must Have :** indispensable pour le MVP.
  - **Should Have :** important, mais le MVP peut fonctionner sans.
  - **Could Have :** amélioration utile si le temps le permet.
  - **Won't Have (pour cette version) :** volontairement exclu du MVP actuel.
- **Estimation :** les points sont des Story Points indicatifs (échelle relative 1, 2, 3, 5, 8). Ils ne représentent pas des heures ou des jours.
- **Règle de validation :** chaque User Story devra avoir des critères d'acceptation avant son intégration dans un Sprint.

## 2. Grands Blocs (Epics)

- **Epic 1 — Découverte des livres :** consulter les livres publiés, rechercher un livre et filtrer les résultats par catégorie.
- **Epic 2 — Gestion des comptes :** permettre aux étudiants de créer un compte et de se connecter.
- **Epic 3 — Gestion des publications :** permettre aux étudiants de publier, modifier et supprimer leurs livres.
- **Epic 4 — Gestion des demandes de partage :** permettre aux étudiants d'envoyer des demandes et aux propriétaires de les gérer.
- **Epic 5 — Administration :** permettre à l'administrateur de gérer les utilisateurs, les catégories et les publications.

## 3. Liste des User Stories (MoSCoW)

### Must Have (Indispensable pour le MVP)

- **US-01 — Consulter les livres disponibles (Epic 1, 3 pts) :**

  En tant qu'étudiant, je veux consulter la liste des livres publiés afin de découvrir les livres disponibles.

  - **Critères d'acceptation :** seuls les livres publiés sont affichés ; chaque livre présente au minimum son titre, son auteur, son état et une image lorsqu'elle est disponible.

- **US-02 — Rechercher un livre (Epic 1, 5 pts) :**

  En tant qu'étudiant, je veux rechercher un livre par son titre ou son auteur afin de trouver rapidement le livre souhaité.

  - **Critères d'acceptation :** la recherche affiche les livres correspondants ; un message apparaît lorsqu'aucun livre ne correspond à la recherche.

- **US-03 — Filtrer les livres par catégorie (Epic 1, 3 pts) :**

  En tant qu'étudiant, je veux filtrer les livres par catégorie afin de trouver les livres d'un domaine précis.

  - **Critères d'acceptation :** les livres affichés correspondent à la catégorie choisie ; l'étudiant peut revenir à la liste complète.

- **US-04 — Consulter le détail d'un livre (Epic 1, 3 pts) :**

  En tant qu'étudiant, je veux consulter les détails d'un livre afin de connaître ses informations avant d'envoyer une demande.

  - **Critères d'acceptation :** la fiche présente le titre, l'auteur, la description, l'état, l'image lorsqu'elle existe et la catégorie du livre.

- **US-05 — Créer un compte et se connecter (Epic 2, 5 pts) :**

  En tant qu'étudiant, je veux créer un compte et me connecter afin d'utiliser les fonctionnalités de la plateforme.

  - **Critères d'acceptation :** l'étudiant peut créer un compte, se connecter et se déconnecter ; les mots de passe sont enregistrés de manière sécurisée ; les fonctionnalités réservées aux membres nécessitent une connexion.

- **US-06 — Publier un livre (Epic 3, 5 pts) :**

  En tant qu'étudiant, je veux publier un livre avec ses informations afin de le proposer aux autres étudiants.

  - **Critères d'acceptation :** le formulaire demande le titre, l'auteur, la description, l'état, la catégorie et une image si disponible ; les champs obligatoires sont contrôlés ; le livre est associé à son propriétaire.

- **US-07 — Modifier sa publication (Epic 3, 3 pts) :**

  En tant qu'étudiant, je veux modifier les informations de mon livre afin de garder ma publication à jour.

  - **Critères d'acceptation :** un étudiant peut modifier uniquement ses propres publications ; les modifications sont enregistrées.

- **US-08 — Supprimer sa publication (Epic 3, 3 pts) :**

  En tant qu'étudiant, je veux supprimer ma publication afin de retirer un livre que je ne souhaite plus partager.

  - **Critères d'acceptation :** un étudiant peut supprimer uniquement ses propres publications ; une confirmation est demandée avant la suppression.

- **US-09 — Envoyer une demande de partage (Epic 4, 5 pts) :**

  En tant qu'étudiant, je veux envoyer une demande au propriétaire d'un livre afin de demander son partage.

  - **Critères d'acceptation :** l'étudiant connecté peut envoyer une demande depuis la fiche du livre ; la demande est enregistrée avec le statut « en attente » ; le propriétaire du livre ne peut pas demander son propre livre.

- **US-10 — Consulter les demandes reçues (Epic 4, 3 pts) :**

  En tant que propriétaire d'un livre, je veux consulter les demandes reçues afin de savoir quels étudiants souhaitent partager mes livres.

  - **Critères d'acceptation :** le propriétaire voit les demandes concernant ses publications ; chaque demande présente le livre concerné, l'étudiant demandeur, le message et le statut.

### Should Have (Important)

- **US-11 — Accepter ou refuser une demande (Epic 4, 5 pts) :**

  En tant que propriétaire d'un livre, je veux accepter ou refuser une demande afin de gérer le partage de mes livres.

  - **Critères d'acceptation :** le propriétaire peut accepter ou refuser une demande concernant son livre ; le statut de la demande est mis à jour ; seul le propriétaire concerné peut effectuer cette action.

- **US-12 — Gérer les comptes utilisateurs (Epic 5, 5 pts) :**

  En tant qu'administrateur, je veux consulter et gérer les comptes utilisateurs afin de maintenir une plateforme organisée.

  - **Critères d'acceptation :** l'administrateur peut consulter la liste des utilisateurs et effectuer les actions de gestion autorisées ; un étudiant ne peut pas accéder à cette partie.

- **US-13 — Gérer les catégories (Epic 5, 3 pts) :**

  En tant qu'administrateur, je veux ajouter, modifier et supprimer les catégories afin d'organiser les livres publiés.

  - **Critères d'acceptation :** l'administrateur peut ajouter une catégorie, modifier son nom ou sa description et supprimer une catégorie selon les règles définies.

### Could Have (Confort / Évolution)

- **US-14 — Modérer les publications (Epic 5, 4 pts) :**

  En tant qu'administrateur, je veux examiner les publications non conformes afin de garder un catalogue de livres organisé et adapté aux étudiants.

  - **Critères d'acceptation :** l'administrateur peut consulter les publications à examiner et effectuer une action de modération ; une publication modérée ne doit plus être affichée publiquement si elle est retirée.

- **US-15 — Ajouter un livre aux favoris (Epic 3, 3 pts) :**

  En tant qu'étudiant, je veux ajouter un livre à mes favoris afin de le retrouver facilement plus tard.

  - **Critères d'acceptation :** un étudiant connecté peut ajouter ou retirer un livre de ses favoris ; il peut consulter sa liste de favoris.

### Won't Have (Exclu du MVP actuel)

Les fonctionnalités suivantes ne sont pas prévues dans la première version. Elles pourront être réévaluées après les retours des utilisateurs :

- **WO-01 — Paiement en ligne :** payer pour emprunter ou partager un livre directement sur la plateforme.
- **WO-02 — Livraison :** organiser automatiquement la livraison des livres entre étudiants.
- **WO-03 — Messagerie instantanée intégrée :** discuter en temps réel sur la plateforme.
- **WO-04 — Application mobile native :** développer une application Android ou iOS distincte du site Web.
- **WO-05 — Système de notation :** noter les étudiants ou les livres après un partage.
- **WO-06 — Recommandations automatiques :** proposer des livres automatiquement selon les préférences de chaque étudiant.

## 4. Résumé du Backlog

| Epic | Nombre de User Stories | Story Points |
|---|---:|---:|
| Epic 1 — Découverte des livres | 4 | 14 |
| Epic 2 — Gestion des comptes | 1 | 5 |
| Epic 3 — Gestion des publications | 4 | 14 |
| Epic 4 — Gestion des demandes | 3 | 13 |
| Epic 5 — Administration | 3 | 12 |
| **Total** | **15** | **58** |

**Remarque :** ce backlog est une première proposition. Les priorités et les estimations pourront changer après la validation des besoins avec les étudiants.