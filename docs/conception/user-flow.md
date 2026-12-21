# User Flow — Partage de livres entre étudiants

**Projet :** Plateforme de partage de livres entre étudiants  
**Référence visuelle :** [maquettes/index.html](./maquettes/index.html)  
**Statut :** parcours aligné sur la documentation générale et le Product Backlog initial.

## Objectif

Décrire le parcours complet permettant à un étudiant de découvrir un livre disponible, d'envoyer une demande de partage au propriétaire et de suivre son état, ainsi que les parcours de publication et d'administration.

## Acteurs

| Acteur | Objectif |
|---|---|
| Visiteur | Parcourir, rechercher et filtrer les livres disponibles. |
| Étudiant (connecté) | Publier/modifier/supprimer ses livres, effectuer des demandes et suivre leur état. |
| Administrateur | Gérer les utilisateurs, gérer les catégories et modérer les publications non conformes. |

Un étudiant possède un seul compte lui permettant à la fois de publier ses livres et d'effectuer des demandes sur les livres d'autres étudiants.

## Parcours principal — Rechercher et demander un livre

```mermaid
flowchart TD
    A([Arrivée sur la plateforme]) --> B[Accueil et catalogue des livres disponibles]
    B --> C{Action de découverte}
    C -->|Mot-clé| D[Rechercher par titre ou auteur]
    C -->|Catégorie| E[Filtrer par catégorie]
    C -->|Parcourir| F[Afficher les livres disponibles]
    D --> G[Afficher les résultats]
    E --> G
    F --> G
    G --> H{Résultats trouvés ?}
    H -->|Non| I[Afficher l'état vide]
    I --> J[Modifier ou effacer les filtres]
    J --> B
    H -->|Oui| K[Consulter les détails du livre]
    K --> L{Livre disponible ?}
    L -->|Non| M[Afficher le statut réservé ou indisponible]
    M --> B
    L -->|Oui| N{Étudiant connecté ?}
    N -->|Non| O[Créer un compte ou se connecter]
    O --> P[Revenir aux détails du livre]
    N -->|Oui| P
    P --> Q{Propriétaire du livre ?}
    Q -->|Oui| R[Empêcher la demande sur son propre livre]
    R --> S[Ouvrir Mes publications]
    Q -->|Non| T[Rédiger une demande avec message facultatif]
    T --> U[Envoyer la demande]
    U --> V[Enregistrer la demande au statut En attente]
    V --> W[Le propriétaire consulte les demandes reçues]
    W --> X{Décision du propriétaire}
    X -->|Refuser| Y[Passer la demande au statut Refusée]
    Y --> Z[L'étudiant consulte l'état dans Mes demandes]
    X -->|Accepter| AA[Passer la demande au statut Acceptée]
    AA --> AB[Mettre à jour le statut du livre : Réservé ou Indisponible]
    AB --> AC[Mise en relation des deux étudiants]
    AC --> AD([Partage du livre convenu entre étudiants])
```

## Parcours complémentaires

### Publication et gestion de ses livres (Étudiant)

1. L'étudiant clique sur **« Publier un livre »**.
2. Il saisit le titre, l'auteur, la catégorie, l'état du livre, la description et ajoute éventuellement une image.
3. Il valide le formulaire : le livre est rattaché à son compte et visible dans le catalogue (`Disponible`).
4. Depuis **« Mes publications »**, il peut **modifier** ou **supprimer** uniquement ses propres publications.

### Suivi des demandes (Étudiant)

Dans **« Mes demandes »**, l'étudiant consulte uniquement les demandes qu'il a envoyées, avec le livre concerné, la date et l'état actuel (`En attente`, `Acceptée`, `Refusée`, `Annulée`).

### Administration (Administrateur)

L'administrateur dispose d'un espace protégé pour :
- **Gérer les utilisateurs** (consultation et gestion des comptes).
- **Ajouter, modifier et supprimer des catégories** (ex. Informatique, Mathématiques) en respectant les publications associées.
- **Consulter et modérer les publications non conformes** (masquage ou retrait du catalogue public).

## Règles et cas limites

- La création d'une demande nécessite d'être connecté.
- Un étudiant ne peut pas effectuer une demande pour son propre livre.
- Seul le propriétaire d'une publication peut la modifier ou la supprimer.
- Une publication indisponible ou masquée par l'administrateur n'apparaît plus dans le catalogue public.
- En cas de recherche sans résultat, l'interface affiche un état vide et un bouton pour effacer les filtres.
- Les formulaires valident les champs côté serveur et conservent les saisies en cas d'erreur.

## Décisions à confirmer

- Modalités exactes affichées sur les annonces : don, prêt, ou choix laissé au propriétaire.
- Traitement automatique des autres demandes en attente lorsqu'une demande est acceptée.
- Informations de contact échangées entre les deux étudiants après acceptation.
- Règles de modération détaillées (motif de masquage, notification au propriétaire).
