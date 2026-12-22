# Réalisation

## État des réalisations documentées

Le projet ReBook dispose actuellement de documents de cadrage, d'un Product Backlog initial, d'une planification du Sprint 0 et de documents d'analyse et de conception.

Une maquette web est également disponible dans `maquette/index.html`. Elle présente une interface de démonstration permettant de visualiser les principaux parcours de la plateforme : consultation du catalogue, recherche de livres par titre ou auteur, filtres par catégorie, filière et ville, consultation des détails d'un livre et présentation des possibilités de vente et d'échange.

La maquette utilise HTML, Tailwind CSS et JavaScript côté client. Elle contient des données fictives et simule certaines interactions. Elle ne constitue pas encore une application opérationnelle.

À ce stade, aucune application backend, base de données connectée ou suite de tests automatisés n'est documentée dans les fichiers source disponibles.

## Technologies envisagées pour le produit

Les technologies envisagées pour le développement de ReBook sont :

- **PHP :** langage prévu pour la logique côté serveur.
- **Laravel :** framework envisagé pour organiser le développement de l'application web.
- **MySQL :** système de gestion de base de données prévu pour stocker les utilisateurs, les livres, les annonces et les demandes.
- **HTML et Tailwind CSS :** technologies utilisées pour construire et styliser l'interface.
- **Preline UI :** bibliothèque de composants d'interface envisagée.
- **JavaScript :** utilisé dans la maquette pour simuler certaines interactions côté client.

Ces technologies constituent une proposition de stack technique. Leur installation et leur intégration dans une application complète restent à réaliser et à vérifier.

## Architecture cible

L'architecture envisagée pour ReBook repose sur trois parties principales :

- **Présentation :** interface web responsive permettant aux étudiants de consulter, rechercher, publier et gérer les annonces de livres.
- **Logique applicative :** traitement des règles métier, de l'authentification, des demandes d'achat, des propositions d'échange et de la modération.
- **Données :** stockage des utilisateurs, des livres, des catégories, des annonces, des photos et des demandes.

Cette architecture représente une proposition de conception. Elle ne décrit pas un système déjà développé ou déployé.

## Étapes suivantes

Les prochaines étapes du développement consistent à :

1. Confirmer la stack technique avec le Product Owner.
2. Initialiser le projet et organiser le code source.
3. Concevoir et créer la base de données.
4. Développer l'authentification et la gestion des comptes.
5. Développer le catalogue, la recherche et les filtres.
6. Développer la publication et la gestion des annonces.
7. Ajouter les demandes d'achat et les propositions d'échange.
8. Développer les fonctionnalités d'administration.
9. Tester les fonctionnalités et vérifier les règles d'accès.