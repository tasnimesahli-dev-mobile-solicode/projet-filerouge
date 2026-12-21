# UI Kit — Plateforme de partage de livres entre étudiants

**Statut :** guide de conception associé à la maquette d'accueil [maquettes/index.html](./maquettes/index.html). Les composants et tokens constituent une base visuelle à valider avant l'intégration dans Laravel / Blade.

## Direction visuelle

La plateforme doit évoquer une bibliothèque étudiante contemporaine : chaleureuse, claire, accessible et tournée vers l'entraide. L'interface met les couvertures, la catégorie, l'état du livre, la disponibilité et l'action « Demander ce livre » au premier plan. Aucune notion de prix ou de vente n'apparaît dans l'interface.

## Couleurs

| Token | Valeur | Usage |
|---|---|---|
| `paper` | `#F6F5F0` | Fond principal et arrière-plan des dialogues. |
| `ink` | `#202820` | Texte principal et contraste fort. |
| `moss` | `#365A43` | Actions principales, navigation, accents et filtres sélectionnés. |
| `limewash` | `#E5ECD9` | Zones de confirmation légère et bandeaux d'accent. |
| `tomato` | `#D66043` | Action « Publier un livre » et accent éditorial. |
| `line` | `#E4E3DC` | Bordures et séparateurs. |
| Blanc | `#FFFFFF` | Champs, cartes d'information et surfaces de lecture. |

La couleur ne doit jamais être le seul vecteur d'information : chaque état (physique ou statut de publication/demande) est accompagné d'un libellé textuel explicite.

## Typographie

| Rôle | Famille | Usage |
|---|---|---|
| Titres et noms de livres | Fraunces | Titres de page, titres de section et titres des cartes. |
| Interface et lecture | DM Sans | Navigation, formulaires, boutons, filtres et textes courants. |

Les polices sont chargées via Google Fonts dans la maquette avec repli automatique vers les polices système (`serif` / `sans-serif`).

## Grille et espaces

- Contenu centré avec une largeur maximale de `80rem` (`max-w-7xl` dans Tailwind).
- Marges horizontales de `1rem` sur mobile et `1.75rem` à partir du breakpoint `sm`.
- Grille de catalogue : 1 colonne par défaut, 2 colonnes à `sm`, 4 colonnes à `lg`.
- Section d'introduction (hero) : 1 colonne sur mobile, 2 colonnes à `lg`.
- Coins modérés (`7–10px`) pour champs, cartes et dialogues ; forme pilule pour les filtres de catégorie et les boutons d'action principaux.

## Composants

### Navigation

Logo à gauche (**PartageLivres**), liens de navigation (« Les livres », « Comment ça marche ») sur écran large, action **« Publier un livre »** toujours visible et bouton icône **« Se connecter »** avec infobulle accessible. Sur petit écran, le libellé du bouton principal s'abrège en « Publier » pour éviter tout débordement.

### Recherche et filtres

- Champ de recherche avec icône, libellé accessible (`sr-only`) et placeholder indicatif (`Titre, auteur, catégorie...`).
- Filtres rapides par catégories : `Tout voir`, `Informatique`, `Mathématiques`, `Physique`, `Droit`, `Langues`, `Économie`.
- Catégorie sélectionnée avec fond `moss`, texte blanc et `aria-pressed="true"`.
- Tri des annonces : plus récents, titre A–Z, état du livre.
- État vide dédié avec bouton « Effacer les filtres ».

### Carte de livre

Chaque carte affiche :
- Une image au ratio `4:3` (avec visuel de remplacement possible en production).
- Le badge d'**état physique** (`Comme neuf`, `Très bon état`, `Bon état`).
- L'action **favori** (bouton icône accessible).
- La **catégorie**, le **titre**, l'**auteur** et le **statut de disponibilité** (`Disponible`).
- La **date de publication** et le **bouton « Demander ce livre »**.

### Boutons

- **Primaire (`moss`)** : chercher, envoyer une demande, confirmer.
- **Publication (`tomato`)** : « Publier un livre ».
- **Secondaire** : fond blanc ou transparent avec bordure `line` ou `ink`.
- **Icône seule** : zone cliquable d'au moins `36–40px` avec `aria-label` explicite.
- États `hover`, `focus-visible` et `disabled` clairement définis.

### Dialogues et formulaires

- Utilisation de l'élément natif HTML `<dialog>` pour :
  - **Demander un livre** (affichage du livre sélectionné + message facultatif au propriétaire, aucun champ de prix).
  - **Publier un livre** (titre, auteur, catégorie, état du livre, description et information sur la photo facultative).
  - **Consulter les détails d'un livre** (aperçu complet de l'ouvrage).
- Chaque dialogue comporte un titre explicite, des `<label>` associés aux champs, un bouton de fermeture nommé et un retour de confirmation (`role="status"`).
- Dans la maquette statique, les retours rappellent que les actions nécessiteront un compte connecté dans l'application Laravel.

## États métier à représenter

| Objet | États envisagés |
|---|---|
| Publication (`Article`) | Disponible, Réservé, Indisponible, Masqué (modération). |
| Demande (`Demande`) | En attente, Acceptée, Refusée, Annulée. |
| Formulaire | Repos, Erreur de validation, Envoi, Succès, Échec réseau. |

## Accessibilité et responsive

- Contraste texte/fond élevé et libellés textuels associés aux statuts.
- Navigation clavier, focus visible, labels de formulaire et attributs `alt` pertinents.
- Respect de `prefers-reduced-motion` et absence de défilement horizontal jusqu'à `320px`.
- Vérification sur mobile, tablette et bureau.

## Technologies de la maquette

HTML5 sémantique, Tailwind CSS (CDN pour le prototype), icônes Lucide et infobulle CSS accessible inspirée de Preline UI. Pour l'application finale dans `src/`, Tailwind CSS sera intégré via le build Vite/Laravel.
