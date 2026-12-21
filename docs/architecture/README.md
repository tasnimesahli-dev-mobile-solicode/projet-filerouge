# Architecture et modèle de données

## 1. Vue fonctionnelle

Le système comporte deux acteurs principaux :
- **Utilisateur (Étudiant)** : un seul compte permettant à la fois de publier ses propres livres et d'effectuer des demandes concernant les livres d'autres étudiants.
- **Administrateur** : gère les utilisateurs, ajoute/modifie/supprime les catégories, consulte les publications et modère les publications non conformes.

## 2. Modèle relationnel initial

La documentation initiale détaille trois tables (`Utilisateur`, `Article`, `Categorie`) tout en annonçant quatre tables principales. La table **`Demande`** constitue la quatrième table principale, indispensable pour prendre en charge les fonctionnalités « Effectuer une demande concernant un livre » et « Consulter ses demandes et leur état ». Ce modèle devra être validé avant la création des migrations métier au Sprint 1.

```mermaid
erDiagram
    UTILISATEUR ||--o{ ARTICLE : publie
    CATEGORIE ||--o{ ARTICLE : classe
    UTILISATEUR ||--o{ DEMANDE : formule
    ARTICLE ||--o{ DEMANDE : concerne

    UTILISATEUR {
        bigint id PK
        string nom
        string prenom
        string email UK
        string mot_de_passe
        string role
        datetime date_inscription
    }
    ARTICLE {
        bigint id PK
        string titre
        text description
        string auteur
        string image
        string etat
        datetime date_publication
        string statut
        bigint utilisateur_id FK
        bigint categorie_id FK
    }
    CATEGORIE {
        bigint id PK
        string nom UK
        text description
    }
    DEMANDE {
        bigint id PK
        bigint utilisateur_id FK
        bigint article_id FK
        text message
        string statut
        datetime date_demande
    }
```

## 3. Description des tables principales

| Table | Rôle | Attributs principaux |
|---|---|---|
| `Utilisateur` | Stocker les comptes des étudiants inscrits et des administrateurs. | `id`, `nom`, `prenom`, `email`, `mot_de_passe` (haché), `role`, `date_inscription` |
| `Article` | Stocker les livres publiés sur la plateforme. | `id`, `titre`, `description`, `auteur`, `image`, `etat`, `date_publication`, `statut`, `utilisateur_id`, `categorie_id` |
| `Categorie` | Classer les livres selon leur domaine (ex. Informatique, Mathématiques). | `id`, `nom`, `description` |
| `Demande` | Enregistrer les demandes de partage effectuées par les étudiants et leur suivi. | `id`, `utilisateur_id`, `article_id`, `message`, `statut`, `date_demande` |

## 4. Définitions des valeurs et statuts

- `etat` (table `Article`) : état physique du livre (ex. *Comme neuf*, *Très bon état*, *Bon état*, *Usagé*).
- `statut` (table `Article`) : disponibilité et modération de la publication (*disponible*, *réservé*, *indisponible*, *masqué*).
- `statut` (table `Demande`) : état d'avancement de la demande (*en attente*, *acceptée*, *refusée*, *annulée*).
- `role` (table `Utilisateur`) : distingue `etudiant` et `admin`. Un étudiant peut à la fois publier et demander des livres.
- `image` (table `Article`) : chemin facultatif vers le fichier stocké sur le disque Laravel (l'image binaire n'est pas enregistrée en base).

## 5. Contraintes d'intégrité et sécurité

- `email` unique dans `Utilisateur` ; `mot_de_passe` systématiquement haché (`Hash::make` / bcrypt).
- Clés étrangères entre `Article` et `Utilisateur`, `Article` et `Categorie`, `Demande` et `Utilisateur`, `Demande` et `Article`.
- Un étudiant ne peut pas effectuer une demande sur sa propre publication.
- Seul le propriétaire (ou l'administrateur pour modération) peut modifier ou supprimer une publication.
- Une catégorie contenant des articles ne doit pas être supprimée sans règle explicite de réaffectation ou de blocage.
