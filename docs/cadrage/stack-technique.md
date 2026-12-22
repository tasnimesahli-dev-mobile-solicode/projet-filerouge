# Outils Techniques du Projet (Stack Technique)

Voici les outils techniques utilisés dans le projet **Plateforme de Partage de Livres entre Étudiants** et leurs rôles :

- **PHP 8.3 & Laravel 13 :** Le moteur côté serveur. Laravel reçoit les requêtes des utilisateurs, applique les règles métier, gère les traitements et communique avec la base de données. Il permet également de retourner les pages HTML.

- **MySQL 8.0 :** La base de données. Elle sauvegarde les comptes utilisateurs, les livres, les catégories et les demandes de partage, tout en assurant la cohérence des relations entre ces données.

- **Blade :** Le moteur de templates de Laravel. Il permet de créer les pages HTML dynamiques de la plateforme, comme le catalogue des livres, les détails d'un livre et les formulaires.

- **Tailwind CSS :** L'outil de design du site. Il permet de créer les interfaces, de gérer les couleurs, les espacements et de rendre la plateforme responsive sur ordinateur et téléphone.

- **Alpine.js :** La bibliothèque JavaScript utilisée pour les petites interactions dans les pages, comme les menus déroulants, les fenêtres modales et certaines interactions des formulaires.

- **Sécurité Laravel :** Laravel fournit des outils pour sécuriser la plateforme, notamment le hachage des mots de passe, la validation des formulaires, la protection CSRF et la gestion des accès selon les rôles des utilisateurs.

- **PHPUnit / Tests Laravel :** Les outils de tests automatiques. Ils permettent de vérifier le fonctionnement des fonctionnalités, comme la connexion, la publication des livres et la gestion des demandes de partage.

- **Git & GitHub :** Les outils de gestion de versions. Git permet de sauvegarder l'historique du code et de suivre les modifications. GitHub permet d