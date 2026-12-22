# UI Kit — ReBook

**Projet :** ReBook  
**Type :** Marketplace de livres entre étudiants  
**Style :** Modern & Friendly  
**Version :** 1.0

---

## 1. Identité visuelle

ReBook est une plateforme qui permet aux étudiants d'acheter, de vendre et d'échanger des livres entre eux.

L'identité visuelle doit être :

- Moderne et actuelle.
- Simple et facile à utiliser.
- Jeune et accueillante.
- Claire et organisée.
- Différente d'un blog ou d'une ancienne bibliothèque numérique.

**Objectif UX :** permettre à chaque étudiant de trouver, acheter, vendre ou échanger un livre facilement.

## 2. Palette de couleurs

| Nom | Code HEX | Utilisation |
|---|---|---|
| Vert profond | `#183D32` | Couleur principale, logo et boutons principaux |
| Vert lime | `#C7F36B` | Boutons d'action et éléments importants |
| Off-white | `#F7F8F5` | Fond principal |
| Blanc | `#FFFFFF` | Cards et formulaires |
| Charcoal | `#252A27` | Titres et textes principaux |
| Gris | `#747B76` | Textes secondaires et descriptions |
| Rouge | `#D94F4F` | Messages d'erreur |
| Vert succès | `#27845A` | Messages de réussite |

### Règles d'utilisation

- Utiliser le vert profond pour l'identité de ReBook.
- Utiliser le vert lime pour attirer l'attention sur les actions importantes.
- Utiliser l'off-white pour le fond général.
- Utiliser le blanc pour séparer les contenus dans des cartes.
- Utiliser le gris pour les informations secondaires.
- Garder un bon contraste entre le texte et le fond.

## 3. Typographie

**Police principale : Inter**

| Élément | Taille | Graisse |
|---|---:|---|
| H1 — Titre principal | 40 px | Bold 700 |
| H2 — Titre de section | 28 px | SemiBold 600 |
| H3 — Titre de carte | 18 px | SemiBold 600 |
| Texte normal | 16 px | Regular 400 |
| Texte secondaire | 14 px | Regular 400 |
| Petit label | 12 px | Medium 500 |

### Règles typographiques

- Utiliser des titres courts et clairs.
- Garder une hiérarchie entre les titres et les paragraphes.
- Éviter les longs blocs de texte.
- Utiliser la même police dans toutes les pages.

## 4. Boutons

### Bouton principal (Primary)

- Fond : `#183D32`
- Texte : `#FFFFFF`
- Rayon : 10 px
- Exemple : « Publier un livre »

### Bouton secondaire (Secondary)

- Fond : `#C7F36B`
- Texte : `#183D32`
- Rayon : 10 px
- Exemple : « Acheter »

### Bouton outline

- Fond : transparent
- Bordure : `#183D32`
- Texte : `#183D32`
- Rayon : 10 px
- Exemple : « Voir les détails »

### Bouton désactivé (Disabled)

- Fond : gris clair
- Texte : gris
- Action indisponible.

## 5. Champs de formulaire

Les champs doivent être simples, visibles et faciles à remplir.

| Champ | Exemple |
|---|---|
| Recherche | Rechercher un titre ou un auteur |
| Titre | Nom du livre |
| Auteur | Nom de l'auteur |
| Catégorie | Informatique, économie... |
| Prix | Prix en DH |
| Description | Décrire le livre |
| État | Comme neuf, bon état, état acceptable |
| Photo | Ajouter une photo du livre |

### Style des champs

- Fond blanc.
- Bordure : `#DDE2DD`.
- Texte : `#252A27`.
- Texte indicatif : `#747B76`.
- Rayon : 10 px.
- Hauteur : environ 46 px.
- Label visible au-dessus du champ.
- Message d'erreur sous le champ si nécessaire.

## 6. Cards des livres

La carte du livre est un composant principal de ReBook.

### Informations affichées

1. Image du livre.
2. Titre du livre.
3. Auteur.
4. Prix en DH si le livre est à vendre.
5. État du livre.
6. Type d'annonce.
7. Bouton « Voir les détails ».

### Style

- Fond blanc : `#FFFFFF`.
- Bordure : `#E5E9E5`.
- Rayon : 14 px.
- Image avec un ratio adapté et constant.
- Espacement intérieur : 16 px.
- Effet léger au survol.
- Informations bien organisées.

## 7. Badges

Les badges permettent d'identifier rapidement le type et la disponibilité d'une annonce.

| Badge | Style |
|---|---|
| À vendre | Fond vert profond, texte blanc |
| À échanger | Fond vert lime, texte vert profond |
| Vente et échange | Fond beige, texte vert profond |
| Disponible | Vert succès |
| Non disponible | Gris |

## 8. Navigation (Navbar)

La barre de navigation doit rester simple et visible.

### Éléments

- Logo ReBook.
- Accueil.
- Catalogue.
- Publier un livre.
- Connexion.
- Inscription.

Après connexion, les boutons de connexion et d'inscription sont remplacés par un accès au compte utilisateur.

### Règles

- Navigation claire.
- Liens faciles à identifier.
- Menu adapté aux écrans mobiles.
- Bouton « Publier un livre » bien visible.

## 9. Icônes

Utiliser **Lucide Icons** pour garder un style cohérent.

| Icône | Utilisation |
|---|---|
| Search | Recherche |
| BookOpen | Catalogue |
| Plus | Publication |
| UserRound | Compte utilisateur |
| Heart | Favoris, si retenus |
| ArrowRight | Navigation |
| SlidersHorizontal | Filtres |
| Menu | Menu mobile |

Les icônes doivent être simples et accompagnées d'un texte lorsque leur fonction n'est pas évidente.

## 10. Espacements et dimensions

| Élément | Valeur |
|---|---:|
| Espacement XS | 4 px |
| Espacement S | 8 px |
| Espacement M | 16 px |
| Espacement L | 24 px |
| Espacement XL | 32 px |
| Espacement entre sections | 48 à 64 px |
| Rayon des boutons | 10 px |
| Rayon des cards | 14 px |
| Largeur maximale du contenu | 1200 px |

## 11. Responsive Design

L'interface doit s'adapter aux différents écrans.

### Desktop
- Catalogue en 3 ou 4 colonnes selon la largeur.
- Navbar complète.
- Contenu centré avec une largeur maximale de 1200 px.

### Tablette
- Catalogue en 2 colonnes.
- Navigation adaptée à l'espace disponible.

### Mobile
- Catalogue en 1 ou 2 colonnes selon la largeur.
- Navigation mobile simple.
- Recherche accessible.
- Boutons faciles à toucher.
- Textes lisibles sans zoom.

## 12. États et messages système

| Situation | Présentation |
|---|---|
| Succès | Message vert |
| Erreur | Message rouge |
| Chargement | Indicateur de chargement |
| Aucun résultat | Message explicatif et possibilité de modifier la recherche |
| Champ obligatoire | Indication claire sous le champ |
| Annonce indisponible | Badge gris et information claire |

## 13. Règles UX (Expérience utilisateur)

- Afficher la barre de recherche de manière visible.
- Ne pas surcharger la page d'accueil.
- Utiliser des mots simples : Acheter, Échanger, Publier.
- Afficher clairement les prix en DH.
- Mettre les informations importantes en évidence.
- Garder les mêmes composants sur toutes les pages.
- Faciliter l'accès au catalogue.
- Éviter les étapes inutiles dans les parcours.
- Demander une confirmation avant une action importante.
- Afficher un message clair après chaque action.

## 14. Cohérence avec la problématique

Certains étudiants ont des difficultés à acheter des livres neufs à cause de leurs prix élevés.

ReBook propose une alternative en permettant aux étudiants de trouver des livres d'occasion à des prix accessibles ou de les échanger avec d'autres étudiants.

Le UI Kit répond à cette problématique grâce à :

- Une recherche simple et rapide.
- Une bonne visibilité des prix.
- Des annonces faciles à consulter.
- Une publication simple des livres.
- Une identification claire des livres à vendre et à échanger.

## 15. Conclusion

Ce UI Kit définit l'identité visuelle et les règles d'interface de ReBook.

Il servira de référence pour créer la maquette de la page d'accueil et les autres interfaces de la plateforme.

**Direction retenue : Modern & Friendly — une marketplace étudiante moderne, simple, claire et accessible.**