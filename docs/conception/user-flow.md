# User Flow : Page d'Accueil de la Plateforme de Partage de Livres entre Étudiants

Ce document décrit le parcours proposé depuis la page d'accueil de la plateforme de partage de livres entre étudiants.

Le projet prévoit un premier lancement à Tanger. Les parcours et fonctionnalités ci-dessous constituent une proposition initiale à valider avec les étudiants.

## 1. Objectifs & Acteurs du Flux

### Acteurs Cibles

- **Étudiant (chercheur de livre) :** souhaite trouver un livre, consulter ses informations et envoyer une demande de partage à son propriétaire.
- **Étudiant (propriétaire de livre) :** souhaite publier ses livres, recevoir des demandes et accepter ou refuser les demandes de partage.
- **Visiteur :** consulte la plateforme sans nécessairement être connecté et peut découvrir les livres publiés.

### Objectifs Majeurs du Parcours

1. Comprendre immédiatement que la plateforme permet de découvrir et partager des livres entre étudiants.
2. Permettre à l'étudiant de rechercher un livre par son titre ou son auteur.
3. Aider l'étudiant à trouver un livre à l'aide de filtres par catégorie.
4. Afficher des livres avec des informations claires : titre, auteur, catégorie et état.
5. Permettre de consulter les détails d'un livre et d'envoyer une demande de partage.
6. Donner aux étudiants un accès identifiable pour publier et gérer leurs livres.

## 2. Modélisation Arborescente du Parcours Utilisateur

Le parcours principal commence sur la page d'accueil et mène l'étudiant vers un livre, puis vers l'envoi d'une demande de partage.

```mermaid
flowchart TD
    A["1. Arrivée sur la page d'accueil (/)"] --> B["2. Découverte de la plateforme et du catalogue"]
    B --> C["3. Rechercher un livre"]

    C --> D{"Choix de recherche"}
    D -->|Titre ou auteur| E["Saisir le titre ou le nom de l'auteur"]
    D -->|Catégorie| F["Choisir une catégorie"]

    E --> G["Afficher les résultats"]
    F --> G

    G --> H{"Des livres correspondent-ils ?"}
    H -->|Oui| I["4. Consulter les livres"]
    H -->|Non| J["Afficher aucun résultat et proposer de modifier la recherche"]
    J --> C

    I --> K{"Action de l'étudiant"}
    K -->|Modifier la recherche| C
    K -->|Consulter un livre| L["5. Voir les détails du livre"]

    L --> M{"L'étudiant est-il connecté ?"}
    M -->|Oui| N["6. Envoyer une demande de partage"]
    M -->|Non| O["Connexion / Inscription"]
    O --> N

    N --> P["Demande enregistrée avec le statut en attente"]

    B --> Q["Accès : Publier un livre"]
    Q --> R["Connexion / Inscription"]
    R --> S["Accéder au formulaire de publication"]
    S --> T["Enregistrer le livre"]

    T --> U["Le propriétaire consulte les demandes reçues"]
    U --> V{"Accepter ou refuser la demande"}
    V -->|Accepter| W["Statut : acceptée"]
    V -->|Refuser| X["Statut : refusée"]
```

## 3. Description Étape par Étape des Actions & Réponses Système

### Étape 1 : Arrivée & En-tête de Navigation (Navbar)

- **Point d'entrée :** URL racine du site `/`.
- **Composants proposés :** logo de la plateforme, lien «