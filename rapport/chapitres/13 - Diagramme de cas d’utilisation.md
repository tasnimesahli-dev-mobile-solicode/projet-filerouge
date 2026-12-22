
# Diagramme de cas d’utilisation

Le diagramme présente les fonctionnalités principales de ReBook et les interactions entre les acteurs et la plateforme.

## Acteurs

- **Visiteur** : consulte les livres, recherche et filtre les annonces.
- **Étudiant connecté** : peut acheter, vendre et échanger des livres.
- **Administrateur** : gère les utilisateurs, les catégories et les annonces.

## Diagramme

```mermaid
flowchart TB

    V["Visiteur"]
    E["Étudiant connecté"]
    A["Administrateur"]

    subgraph RB["PLATEFORME REBOOK"]
        direction TB

        subgraph C["1. CONSULTATION DES LIVRES"]
            direction TB
            C1(["Consulter les livres"])
            C2(["Rechercher par titre ou auteur"])
            C3(["Filtrer par catégorie, filière et ville"])
            C4(["Consulter les détails d'un livre"])
            C2 --> C1
            C3 --> C1
            C1 --> C4
        end

        subgraph U["2. GESTION DU COMPTE"]
            direction TB
            U1(["Créer un compte"])
            U2(["Se connecter"])
        end

        subgraph T["3. ACHAT ET ÉCHANGE"]
            direction TB
            T1(["Envoyer une demande d'achat"])
            T2(["Proposer un échange"])
            T3(["Gérer les demandes reçues"])
        end

        subgraph P["4. GESTION DES ANNONCES"]
            direction TB
            P1(["Publier une annonce"])
            P2(["Modifier une annonce"])
            P3(["Supprimer une annonce"])
        end

        subgraph AD["5. ADMINISTRATION"]
            direction TB
            AD1(["Gérer les comptes"])
            AD2(["Gérer les catégories"])
            AD3(["Modérer les annonces"])
        end
    end

    V --> C1
    V --> C2
    V --> C3
    V --> C4
    V --> U1
    V --> U2

    E --> C1
    E --> U2
    E --> T1
    E --> T2
    E --> T3
    E --> P1
    E --> P2
    E --> P3

    A --> AD1
    A --> AD2
    A --> AD3

    classDef actor fill:#E8F0E9,stroke:#183D32,color:#183D32
    classDef usecase fill:#FFFFFF,stroke:#477B62,color:#183D32

    class V,E,A actor
    class C1,C2,C3,C4,U1,U2,T1,T2,T3,P1,P2,P3,AD1,AD2,AD3 usecase
```

_Figure — Organisation fonctionnelle de la plateforme ReBook._

## Règles d'accès

- Le visiteur peut consulter, rechercher et filtrer les livres.
- Il doit créer un compte ou se connecter pour effectuer une demande d'achat ou proposer un échange.
- L'étudiant connecté peut publier et gérer ses propres annonces.
- L'administrateur gère les comptes, les catégories et la modération.
