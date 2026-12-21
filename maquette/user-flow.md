# User Flow — Partage de livres entre étudiants (copie miroir)

Ce document est aligné sur [docs/conception/user-flow.md](../docs/conception/user-flow.md) et la maquette [index.html](./index.html).

## Acteurs

- **Visiteur :** parcourt, recherche et filtre les livres disponibles.
- **Étudiant (connecté) :** publie, modifie et supprime ses propres livres ; effectue des demandes et suit leur état.
- **Administrateur :** gère les utilisateurs, gère les catégories et modère les publications non conformes.

## Parcours principal

```mermaid
flowchart TD
    A([Arrivée sur la plateforme]) --> B[Accueil et catalogue disponible]
    B --> C{Rechercher ou filtrer}
    C -->|Mot-clé| D[Recherche titre / auteur]
    C -->|Catégorie| E[Filtre par catégorie]
    D --> F[Afficher les résultats]
    E --> F
    F --> G[Consulter les détails du livre]
    G --> H{Connecté et non-propriétaire ?}
    H -->|Non| I[Connexion ou retour à Mes publications]
    H -->|Oui| J[Envoyer une demande avec message facultatif]
    J --> K[Demande enregistrée : En attente]
    K --> L{Décision du propriétaire}
    L -->|Refuser| M[Statut Refusée]
    L -->|Accepter| N[Statut Acceptée et livre Réservé/Indisponible]
    N --> O([Partage convenu entre étudiants])
```

## Règles clés

- Un étudiant ne peut pas demander son propre livre.
- Seul le propriétaire peut modifier ou supprimer sa publication.
- Les publications masquées ou indisponibles n'apparaissent plus dans le catalogue public.
- Aucun prix ni paiement n'est géré dans le MVP.
