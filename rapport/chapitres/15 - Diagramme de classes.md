
# Diagramme de classes

Le diagramme présente le modèle conceptuel de ReBook. Il décrit les principales entités nécessaires à la gestion des utilisateurs, des livres, des annonces, des demandes d'achat et des propositions d'échange.

Il s'agit d'un modèle conceptuel proposé pour le MVP, et non d'une base de données déjà implémentée.

## Diagramme

```mermaid
classDiagram
    direction TB

    class Utilisateur {
        +int id
        +string nom
        +string email
        +string motDePasse
        +string role
        +string filiere
        +string ville
    }

    class Livre {
        +int id
        +string titre
        +string auteur
    }

    class Categorie {
        +int id
        +string nom
    }

    class Annonce {
        +int id
        +string description
        +string etat
        +string typeAnnonce
        +decimal prix
        +string filiere
        +string ville
        +string statutPublication
        +datetime datePublication
    }

    class Photo {
        +int id
        +string url
        +string texteAlternatif
    }

    class DemandeAchat {
        +int id
        +string statut
        +datetime dateDemande
    }

    class PropositionEchange {
        +int id
        +string message
        +string statut
        +datetime dateProposition
    }

    Utilisateur "1" --> "0..*" Annonce : publie
    Livre "1" --> "0..*" Annonce : concerne
    Categorie "1" --> "0..*" Livre : classe
    Annonce "1" *-- "0..*" Photo : contient

    Utilisateur "1" --> "0..*" DemandeAchat : effectue
    Annonce "1" --> "0..*" DemandeAchat : reçoit

    Utilisateur "1" --> "0..*" PropositionEchange : propose
    Annonce "1" --> "0..*" PropositionEchange : annonce cible
    PropositionEchange "0..*" --> "1" Annonce : livre proposé

    Utilisateur "0..1" --> "0..*" Annonce : valide
```

## Description des classes et des relations

- **Utilisateur** : représente un étudiant ou un administrateur. Un étudiant peut acheter, vendre et échanger des livres. Le rôle permet de distinguer les droits d'administration.
- **Livre** : contient les informations du livre, notamment son titre et son auteur.
- **Categorie** : permet de classer les livres et de faciliter la recherche.
- **Annonce** : représente la publication d'un livre. Elle contient sa description, son état, son type (vente, échange ou vente et échange), son prix éventuel, la filière et la ville, ainsi que son statut de publication.
- **Photo** : contient les images associées à une annonce.
- **DemandeAchat** : représente une demande d'achat envoyée par un étudiant pour une annonce.
- **PropositionEchange** : représente une proposition d'échange. Elle relie l'annonce recherchée au livre proposé par l'étudiant.

## Explication des relations

- Un utilisateur peut publier plusieurs annonces, mais chaque annonce appartient à un seul utilisateur.
- Un livre peut être concerné par plusieurs annonces, et chaque annonce concerne un seul livre.
- Une catégorie peut regrouper plusieurs livres, mais chaque livre appartient à une seule catégorie.
- Une annonce peut contenir plusieurs photos.
- Un utilisateur peut envoyer plusieurs demandes d'achat, et chaque demande concerne une seule annonce.
- Un utilisateur peut envoyer plusieurs propositions d'échange. Chaque proposition concerne une annonce cible et une annonce contenant le livre proposé.
- Un administrateur peut valider plusieurs annonces. Une annonce peut être validée par un seul administrateur ou ne pas encore avoir de validateur.

**Règles de gestion :**

- Le prix est obligatoire pour une annonce de vente ou de vente et échange. Il