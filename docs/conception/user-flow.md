# User Flow : Page d'Accueil de la Plateforme ReBook

Ce document décrit le parcours proposé depuis la page d'accueil de **ReBook**, une plateforme qui permet aux étudiants d'acheter, de vendre et d'échanger des livres entre eux dans toutes les villes du Maroc.

Les parcours et fonctionnalités ci-dessous constituent une proposition initiale à valider avec les étudiants.

## 1. Objectifs & Acteurs du Flux

### Acteurs Cibles

- **Étudiant (acheteur) :** souhaite trouver un livre, consulter ses informations et contacter son propriétaire pour l'acheter à un prix accessible.
- **Étudiant (vendeur) :** souhaite publier ses livres à vendre, recevoir des demandes et gérer ses annonces.
- **Étudiant (échangeur) :** souhaite proposer un livre et trouver un autre livre pour réaliser un échange.
- **Visiteur :** consulte la plateforme sans nécessairement être connecté et peut découvrir les livres publiés.

### Objectifs Majeurs du Parcours

1. Comprendre immédiatement que ReBook permet d'acheter, de vendre et d'échanger des livres entre étudiants.
2. Permettre à l'étudiant de rechercher un livre par son titre ou son auteur.
3. Aider l'étudiant à trouver un livre à l'aide de filtres par catégorie, filière et ville.
4. Afficher des livres avec des informations claires : titre, auteur, catégorie, filière, ville, état et prix si le livre est à vendre.
5. Permettre de consulter les détails d'un livre.
6. Permettre à l'étudiant de contacter le propriétaire pour proposer un achat ou un échange.
7. Donner aux étudiants un accès pour publier et gérer leurs annonces.

## 2. Modélisation Arborescente du Parcours Utilisateur

Le parcours principal commence sur la page d'accueil et mène l'étudiant vers un livre, puis vers une proposition d'achat ou d'échange.

```mermaid
flowchart TD
    A["1. Arrivée sur la page d'accueil (/)"] --> B["2. Découverte de ReBook et du catalogue"]
    B --> C["3. Rechercher un livre"]

    C --> D{"Choix de recherche"}
    D -->|Titre ou auteur| E["Saisir le titre ou le nom de l'auteur"]
    D -->|Catégorie| F["Choisir une catégorie"]
    D -->|Filière| F1["Choisir une filière"]
    D -->|Ville| F2["Choisir une ville"]

    E --> G["Afficher les résultats"]
    F --> G
    F1 --> G
    F2 --> G

    G --> H{"Des livres correspondent-ils ?"}
    H -->|Oui| I["4. Consulter les livres"]
    H -->|Non| J["Afficher aucun résultat et modifier les filtres"]
    J --> C

    I --> K{"Action de l'étudiant"}
    K -->|Modifier la recherche| C
    K -->|Consulter un livre| L["5. Voir les détails du livre"]

    L --> M{"Choisir une action"}
    M -->|Acheter| N["6. Contacter le vendeur"]
    M -->|Échanger| O["6. Proposer un échange"]

    N --> P["Discuter des conditions de vente"]
    O --> Q["Discuter des conditions d'échange"]

    P --> R["Accord entre les deux étudiants"]
    Q --> R

    B --> S["Accès : Publier un livre"]
    S --> T["Connexion / Inscription"]
    T --> U["Accéder au formulaire de publication"]
    U --> V["Ajouter les informations du livre"]
    V --> V1["Ajouter la filière concernée"]
    V1 --> V2["Ajouter la ville du propriétaire"]
    V2 --> W{"Type d'annonce"}
    W -->|Vente| X["Ajouter le prix"]
    W -->|Échange| Y["Publier comme livre à échanger"]
    W -->|Vente et échange| Z["Proposer les deux possibilités"]

    X --> AA["Publier l'annonce"]
    Y --> AA
    Z --> AA
```

## 3. Description Étape par Étape des Actions & Réponses Système

### Étape 1 : Arrivée & En-tête de Navigation (Navbar)

- **Point d'entrée :** URL racine du site `/`.
- **Composants proposés :**
  - Logo ReBook.
  - Lien « Accueil ».
  - Lien « Catalogue ».
  - Lien « Publier un livre ».
  - Bouton « Connexion ».
  - Bouton « Inscription ».

- **Action utilisateur :** le visiteur arrive sur la plateforme et découvre les principales possibilités.
- **Réponse système :** le système affiche l'en-tête et les accès principaux.

### Étape 2 : Découverte de la Page d'Accueil

- **Action utilisateur :** le visiteur consulte la présentation de ReBook et découvre les livres disponibles.
- **Réponse système :** le système affiche une présentation courte de la plateforme et une sélection de livres publiés.

### Étape 3 : Recherche d'un Livre

- **Action utilisateur :** l'étudiant peut :
  - Saisir le titre du livre.
  - Saisir le nom de l'auteur.
  - Choisir une catégorie.
  - Choisir une filière.
  - Choisir une ville.

- **Réponse système :** le système affiche les livres qui correspondent aux critères sélectionnés.

**Filtres proposés :**

- **Filtrage par filière :** permet de trouver des livres adaptés à la filière de l'étudiant (exemples : Développement Digital, Gestion, Économie, etc.).
- **Filtrage par ville :** permet de trouver des livres publiés dans une ville précise du Maroc (exemples : Tanger, Rabat, Casablanca, Fès, etc.).
- **Filtrage par catégorie :** permet de rechercher un type de livre.

L'étudiant peut utiliser un seul filtre ou combiner plusieurs filtres pour affiner sa recherche.

### Étape 4 : Consultation du Catalogue

- **Action utilisateur :** l'étudiant parcourt les résultats et peut modifier les filtres.
- **Informations affichées :**
  - Image du livre.
  - Titre.
  - Auteur.
  - Catégorie.
  - Filière concernée.
  - Ville du propriétaire.
  - État du livre.
  - Prix si le livre est à vendre.
  - Type d'annonce : vente ou échange.

- **Réponse système :** le système affiche les informations de chaque livre selon les critères de recherche.

### Étape 5 : Consultation des Détails du Livre

- **Action utilisateur :** l'étudiant sélectionne un livre.
- **Réponse système :** le système affiche une fiche détaillée avec les informations du livre et les possibilités proposées par son propriétaire.

### Étape 6 : Achat ou Proposition d'Échange

- **Action utilisateur :** l'étudiant choisit d'acheter le livre ou de proposer un échange.
- **Condition :** l'étudiant doit être connecté pour contacter le propriétaire.
- **Réponse système :** le système permet de contacter le propriétaire pour discuter de la proposition.

### Étape 7 : Publication d'un Livre

- **Action utilisateur :** l'étudiant clique sur « Publier un livre ».
- **Condition :** l'étudiant doit être connecté.
- **Réponse système :** le système affiche un formulaire contenant :
  - Titre du livre.
  - Auteur.
  - Catégorie.
  - Filière concernée.
  - Ville du propriétaire.
  - Description.
  - État du livre.
  - Photo du livre.
  - Type d'annonce : vente, échange ou les deux.
  - Prix si le livre est à vendre.

- **Action finale :** l'étudiant remplit le formulaire et publie son annonce.
- **Réponse système :** le système enregistre le livre et l'affiche dans le catalogue.

## 4. Résultat Attendu

À la fin de ce parcours, le visiteur peut découvrir les livres disponibles, l'acheteur peut rechercher un livre par titre, auteur, catégorie, filière ou ville, le vendeur peut publier une annonce et l'étudiant qui souhaite échanger peut proposer son livre.

**ReBook facilite l'accès aux livres entre étudiants partout au Maroc en proposant une alternative à l'achat de livres neufs souvent coûteux.**

*Remarque : ce User Flow est une proposition initiale. Les modalités de contact, de paiement et de remise des livres restent à définir pendant le cadrage du projet.*