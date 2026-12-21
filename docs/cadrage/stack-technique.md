# Stack technique

**Projet :** Plateforme de partage de livres entre étudiants  
**Statut :** socle installé dans `src/` pendant le Sprint 0.

## 1. Principes

Le MVP est une application web responsive construite selon une architecture monolithique MVC (routes, contrôleurs, modèles Eloquent, vues Blade). Ce choix limite la complexité d'un projet de formation tout en respectant une séparation claire des responsabilités.

## 2. Technologies retenues

| Domaine | Technologie | Rôle |
|---|---|---|
| Langage serveur | PHP 8.3 | Logique applicative côté serveur |
| Framework | Laravel 13 (`src/`) | Routage, Eloquent ORM, validation, sessions, sécurité |
| Base de données | MySQL 8 (`.env` et `.env.testing`) | Stockage des comptes, articles, catégories et demandes |
| Vues | Blade | Rendu HTML côté serveur (`resources/views/`) |
| CSS | Tailwind CSS | Interface responsive |
| Tests automatisés | PHPUnit (`php artisan test`) | Tests unitaires et fonctionnels (`HelloWorldTest.php`) |
| Versioning | Git (branche `sprint-0`) | Historique, branches et collaboration |

## 3. Architecture applicative

- **Présentation :** vues Blade et composants d'interface responsive alignés sur `docs/conception/ui-kit.md`.
- **Application :** routes (`routes/web.php`), contrôleurs (`app/Http/Controllers/`), validation des entrées et contrôle d'accès (Policies).
- **Données :** modèles Eloquent et schéma relationnel MySQL (`Utilisateur`, `Article`, `Categorie`, `Demande`).
- **Fichiers :** images de couverture facultatives stockées via le système de fichiers Laravel (`storage/`), la base ne conservant que le chemin du fichier.

## 4. Bases de données et environnements

- `.env` : base de données principale MySQL (`partage_livres`).
- `.env.testing` : base de données MySQL dédiée aux tests automatisés (`partage_livres_test`).

Les identifiants locaux (`DB_USERNAME`, `DB_PASSWORD`) doivent être renseignés dans chaque environnement sans jamais être versionnés dans Git.

## 5. Sécurité et qualité

- Hachage systématique des mots de passe (`Hash::make` / bcrypt).
- Protection CSRF intégrée aux formulaires Blade.
- Policies Laravel pour réserver la modification/suppression d'un article à son propriétaire et l'administration au rôle `admin`.
- Validation des fichiers téléversés (type MIME, taille maximale).
- Tests automatisés PHPUnit exécutés via `php artisan test`.
