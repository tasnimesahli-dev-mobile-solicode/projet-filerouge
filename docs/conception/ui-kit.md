# UI Kit — Plateforme de partage de livres entre étudiants (copie miroir)

Ce dossier est un miroir de référence. La source principale des livrables de conception demandés pour le Sprint 0 se trouve dans [docs/conception/ui-kit.md](../docs/conception/ui-kit.md) et la maquette principale dans [docs/conception/maquettes/index.html](../docs/conception/maquettes/index.html).

## Direction visuelle

Bibliothèque étudiante contemporaine : chaleureuse, éditoriale, simple et axée sur l'entraide (sans notion de prix ni de vente).

## Palette de couleurs

| Token | Valeur | Usage |
|---|---|---|
| `paper` | `#F6F5F0` | Fond principal et dialogues. |
| `ink` | `#202820` | Texte principal. |
| `moss` | `#365A43` | Actions principales, navigation et filtres sélectionnés. |
| `limewash` | `#E5ECD9` | Badges de disponibilité et retours de confirmation. |
| `tomato` | `#D66043` | Bouton « Publier un livre » et accents. |
| `line` | `#E4E3DC` | Bordures et séparateurs. |

## Typographie

- **Titres :** Fraunces
- **Interface & corps de texte :** DM Sans

## Composants principaux

- Barre de navigation responsive (`PartageLivres`, liens, « Publier un livre », « Se connecter »).
- Barre de recherche (titre, auteur, catégorie) et filtres en pilule (`Tout voir`, `Informatique`, `Mathématiques`, `Droit`, `Langues`, `Physique`).
- Cartes de livres (image `4:3`, état physique, badge `Disponible`, titre, auteur, catégorie, « Voir détails », « Demander ce livre »).
- Dialogues natifs `<dialog>` pour les détails, la demande de partage, la publication et la connexion (sans aucun champ de prix).
