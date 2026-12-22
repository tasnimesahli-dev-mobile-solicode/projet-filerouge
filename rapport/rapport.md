# Rapport de Projet : ReBook — Plateforme de Vente et d'Échange de Livres entre Étudiants

> Document consolidé — Version initiale.
>
> Date de génération : 2026-12-22

---

# 1. Remerciements

Nous remercions SoliCode Tanger et notre encadrant ES-Sarraj Fouad pour leur accompagnement dans la préparation de ce projet.

Nous remercions également les personnes qui participeront à la recherche utilisateur et qui partageront leurs besoins et leurs remarques. Leurs retours seront importants pour améliorer ReBook et vérifier les choix de conception.

Enfin, nous remercions toutes les personnes qui consulteront et commenteront ce rapport.

---

# Table des matières

1. Remerciements
2. Introduction
3. Contexte du projet
4. Cahier des charges
5. Méthodologie de travail
6. Méthode Scrum
7. Design Thinking
8. Planification
9. Empathie
10. Définition du problème
11. Idéation
12. Diagramme de cas d’utilisation
13. Conception
14. Diagramme de classes
15. Maquettes
16. Réalisation
17. Interfaces
18. Conclusion

---

# 2. Introduction

Les étudiants ont souvent besoin de livres pour leurs études. Cependant, les livres scolaires et universitaires peuvent être coûteux. En même temps, certains étudiants possèdent des livres qu'ils n'utilisent plus.

Ce projet propose **ReBook**, une plateforme Web qui permet aux étudiants de vendre, d'acheter et d'échanger des livres entre eux dans tout le Maroc.

La plateforme vise trois besoins principaux : permettre aux étudiants de trouver des livres à des prix accessibles, donner une deuxième vie aux livres déjà utilisés et faciliter les échanges entre étudiants.

ReBook propose un catalogue de livres, une recherche par titre ou auteur et des filtres par catégorie, filière et ville.

Ce rapport présente le cadrage du projet, l'analyse des besoins, le Product Backlog, la planification du Sprint 0, les choix de conception et la maquette de la plateforme.

À ce stade, les documents décrivent principalement la préparation du projet et la conception de la maquette. Ils ne représentent pas encore une application connectée à un serveur ou à une base de données.

---

# 3. Contexte du projet

## Constat

Les étudiants ont besoin de livres pour leurs études, mais certains livres sont chers ou difficiles à trouver.

D'un autre côté, plusieurs étudiants possèdent des livres qu'ils n'utilisent plus. Ces livres peuvent encore être utiles à d'autres étudiants.

La recherche de livres peut aussi être difficile lorsque les annonces sont publiées dans différents groupes ou réseaux sociaux. Il n'est pas toujours facile de trouver un livre adapté à sa filière et disponible dans sa ville.

Ces éléments constituent les problèmes de départ du projet. Ils restent à vérifier et à enrichir avec des entretiens auprès des étudiants.

## Opportunité

Le projet consiste à créer une plateforme qui rassemble les annonces de livres et facilite les échanges entre étudiants dans tout le Maroc.

ReBook permet à un étudiant de publier un livre pour le vendre, l'échanger ou proposer les deux possibilités.

La plateforme aide également les étudiants à trouver des livres selon leurs besoins grâce à la recherche et aux filtres.

## Parties prenantes

- **Étudiants acheteurs :** recherchent des livres et souhaitent les acheter à un prix accessible.
- **Étudiants vendeurs :** publient les livres qu'ils souhaitent vendre.
- **Étudiants échangeurs :** proposent leurs livres en échange d'autres livres.
- **Administration :** gère les utilisateurs et modère les annonces selon les règles définies.

Un même étudiant peut avoir plusieurs rôles : acheteur, vendeur et échangeur.

---

# 4. Cahier des charges

## Objectif général

Concevoir une plateforme Web responsive permettant aux étudiants de vendre, d'acheter et d'échanger des livres entre eux dans tout le Maroc.

## Fonctionnalités envisagées pour le MVP

### Pour les étudiants

- Consulter les livres publiés.
- Rechercher un livre par titre ou auteur.
- Filtrer les livres par catégorie, filière et ville.
- Consulter les détails d'un livre.
- Voir les photos, la description et l'état du livre.
- Consulter le prix lorsqu'il s'agit d'une vente.
- Voir le type d'annonce : vente, échange ou vente et échange.
- Contacter l'étudiant qui a publié le livre selon les modalités qui seront définies.

### Pour les vendeurs et les échangeurs

- Créer un compte et se connecter.
- Publier une annonce de livre.
- Ajouter le titre, l'auteur, la catégorie et la description.
- Ajouter une ou plusieurs photos.
- Indiquer l'état du livre.
- Choisir le type d'annonce : vente, échange ou vente et échange.
- Indiquer le prix si le livre est proposé à la vente.
- Indiquer la filière et la ville.
- Modifier ou supprimer ses propres annonces.
- Consulter et gérer les propositions reçues selon les règles définies.

### Pour l'administration

- Gérer les comptes des utilisateurs.
- Gérer les catégories.
- Examiner et modérer les annonces.
- Retirer les annonces qui ne respectent pas les règles de la plateforme.

## Exigences de qualité et contraintes

- L'interface doit être simple et facile à utiliser.
- La plateforme doit être responsive sur ordinateur, tablette et mobile.
- Les informations des livres doivent être claires et complètes.
- La recherche doit être simple et rapide.
- Les filtres par filière et ville doivent faciliter la recherche.
- Les utilisateurs doivent pouvoir distinguer facilement les annonces de vente et d'échange.

## Hors périmètre de la première version

Le MVP exclut :

- Le paiement en ligne.
- Les commissions sur les ventes.
- La livraison intégrée.
- La messagerie instantanée intégrée.
- L'application mobile native.
- Les recommandations par intelligence artificielle.
- Le système de notes et d'avis.

Les modalités de contact et de remise des livres restent à définir avec le Product Owner.

---

# 5. Méthodologie de travail

La démarche associe deux approches complémentaires : Design Thinking et Scrum.

Le Design Thinking permet de comprendre les besoins des étudiants et de proposer une solution adaptée.

Scrum permet d'organiser le travail en sprints, de définir les priorités et de faire évoluer le produit progressivement.

Le travail commence par le cadrage, l'analyse des utilisateurs et la définition du MVP. Ensuite, les besoins sont transformés en parcours, maquettes et User Stories.

La réalisation technique devra ensuite se faire progressivement, avec des tests et des retours utilisateurs.

---

# 6. Méthode Scrum

Scrum est un cadre de travail agile qui permet d'organiser un projet en périodes de travail appelées sprints.

Le Product Backlog regroupe les fonctionnalités et les besoins du produit. Les User Stories sont classées selon leur priorité et estimées en Story Points.

## Application au projet

Le Product Backlog initial de ReBook est organisé autour de plusieurs Epics :

- Découverte et recherche des livres.
- Gestion des comptes.
- Gestion des publications.
- Gestion des ventes et des échanges.
- Administration.

Les priorités sont définies avec la méthode MoSCoW :

- **Must Have :** fonctionnalités indispensables.
- **Should Have :** fonctionnalités importantes.
- **Could Have :** fonctionnalités possibles.
- **Won't Have :** fonctionnalités exclues du MVP.

Les estimations en Story Points sont indicatives et ne représentent pas une durée de travail.

## Sprint 0

Le Sprint 0 est planifié sur dix jours ouvrés.

Son objectif est de préparer le projet avant le développement :

- Comprendre les besoins des étudiants.
- Définir la vision produit et le périmètre du MVP.
- Préparer les documents de cadrage.
- Construire le Product Backlog initial.
- Concevoir le User Flow.
- Définir le UI Kit.
- Préparer et améliorer la maquette existante.
- Identifier les choix techniques à confirmer.

Les dates exactes et les résultats des activités doivent être complétés selon le travail réellement effectué.

---

# 7. Design Thinking

Le Design Thinking est une méthode centrée sur les utilisateurs. Elle permet de comprendre leurs problèmes et de proposer des solutions adaptées.

La démarche comprend cinq étapes :

- **Empathie :** comprendre les besoins des étudiants.
- **Définition :** identifier le problème principal.
- **Idéation :** proposer plusieurs solutions.
- **Prototype :** créer une maquette pour présenter la solution.
- **Test :** présenter la maquette aux utilisateurs et recueillir leurs avis.

Dans ReBook, les profils étudiés sont les acheteurs, les vendeurs et les échangeurs.

Les cartes d'empathie et les personas constituent des propositions initiales. Les entretiens réels et les tests utilisateurs restent nécessaires pour confirmer les besoins.

---

# 8. Planification

Le Sprint 0 prévoit dix jours ouvrés pour préparer le projet avant le développement des fonctionnalités.

La répartition suivante est indicative :

- **Jours 1 et 2 — Organisation et cadrage :** préparer le dépôt, organiser les documents et identifier les premiers besoins.
- **Jours 3 et 4 — Analyse des utilisateurs :** préparer les cartes d'empathie, les personas, la note de cadrage et la vision produit.
- **Jour 5 — Définition des besoins :** organiser les Epics, rédiger les User Stories et prioriser le Product Backlog.
- **Jours 6 et 7 — Conception UX/UI :** préparer le User Flow et le UI Kit.
- **Jours 8 et 9 — Maquette et préparation technique :** améliorer la maquette existante et préparer les choix techniques.
- **Jour 10 — Revue et bilan :** vérifier les livrables et préparer les prochaines étapes.

## Livrables attendus

- Note de cadrage.
- Vision Produit.
- Cartes d'empathie.
- Personas.
- Product Backlog initial.
- Planification du Sprint 0.
- Rétrospective du Sprint 0.
- User Flow.
- UI Kit.
- Maquette de la page d'accueil.
- Préparation de l'environnement technique.

---

# 9. Empathie

## Objectif

L'étape d'empathie permet de comprendre les besoins des étudiants qui souhaitent acheter, vendre ou échanger des livres.

L'objectif est de connaître leurs habitudes, leurs difficultés et leurs attentes.

Les profils étudiés sont :

- **Acheteur :** cherche un livre pour ses études.
- **Vendeur :** possède des livres qu'il n'utilise plus et souhaite les vendre.
- **Échangeur :** souhaite échanger un livre avec un autre étudiant.

## Besoins identifiés ou hypothèses à vérifier

### Acheteur

- Trouver un livre adapté à sa filière.
- Trouver un livre dans sa ville.
- Acheter un livre à un prix accessible.
- Voir l'état du livre avant de prendre une décision.

### Vendeur

- Publier facilement un livre.
- Ajouter des photos et une description.
- Indiquer un prix.
- Trouver des étudiants intéressés.

### Échangeur

- Trouver un étudiant qui possède le livre recherché.
- Proposer un échange.
- Présenter clairement le livre qu'il souhaite échanger.

## Conséquences pour la conception

Ces besoins orientent la conception vers :

- Un catalogue de livres.
- Une recherche par titre ou auteur.
- Des filtres par catégorie, filière et ville.
- Des annonces avec photos et descriptions.
- Une distinction claire entre vente et échange.

Ces éléments sont des hypothèses de conception à confirmer auprès des étudiants.

---

# 10. Définition du problème

## Problème central

Les étudiants peuvent avoir des difficultés à trouver des livres adaptés à leurs études et à leur budget.

En même temps, certains étudiants possèdent des livres qu'ils n'utilisent plus, mais ils ne disposent pas toujours d'un espace organisé pour les vendre ou les échanger avec d'autres étudiants.

Les annonces peuvent être dispersées sur plusieurs groupes et réseaux sociaux. Il devient donc difficile de rechercher un livre selon sa filière et sa ville.

## Question de conception

**Comment aider les étudiants au Maroc à trouver, acheter, vendre et échanger des livres facilement, selon leur filière et leur ville ?**

## Objectifs du projet

- Faciliter l'accès aux livres à des prix accessibles.
- Donner une deuxième vie aux livres utilisés.
- Faciliter les échanges entre étudiants.
- Centraliser les annonces dans une seule plateforme.
- Simplifier la recherche par titre, auteur, catégorie, filière et ville.

## Principes de réponse

- Proposer un catalogue simple.
- Afficher les informations importantes des livres.
- Faciliter la publication des annonces.
- Distinguer les annonces de vente et d'échange.
- Permettre une recherche adaptée aux besoins des étudiants.
- Concevoir une interface responsive.

---

# 11. Idéation

L'étape d'idéation permet de proposer des solutions pour répondre aux problèmes identifiés.

## Pistes de solution

- **Catalogue de livres :** afficher les livres disponibles sur la plateforme.
- **Recherche :** rechercher par titre ou auteur.
- **Filtrage :** filtrer par catégorie, filière et ville.
- **Annonce de vente :** publier un livre avec son prix.
- **Annonce d'échange :** proposer un livre en échange d'un autre.
- **Annonce mixte :** permettre de proposer un livre à la vente ou à l'échange.
- **Détail du livre :** afficher les photos, la description et l'état du livre.
- **Gestion des annonces :** permettre aux utilisateurs de modifier ou supprimer leurs publications.
- **Administration :** gérer les utilisateurs et modérer les annonces.

## Priorisation initiale

Le Product Backlog classe les fonctionnalités selon leur importance.

Les fonctionnalités principales du MVP sont la consultation des livres, la recherche, les filtres, les comptes, la publication des annonces, les demandes d'achat et les propositions d'échange.

Les favoris et certaines fonctions de modération avancée peuvent être ajoutés selon les priorités.

Le paiement en ligne, la livraison intégrée, la messagerie instantanée et l'application mobile native sont exclus du MVP initial.

---

# 12. Diagramme de cas d’utilisation

Le diagramme présente les principales fonctionnalités proposées pour ReBook.

## Acteurs

- **Étudiant :** peut acheter, vendre et échanger des livres.
- **Administrateur :** gère les comptes, les catégories et les annonces.

Un étudiant peut avoir plusieurs rôles selon ses besoins.

## Diagramme

```mermaid
flowchart LR
    Etudiant["Étudiant"]
    Admin["Administrateur"]

    subgraph ReBook["Plateforme ReBook"]
        Consulter(["Consulter les livres"])
        Rechercher(["Rechercher un livre"])
        Filtrer(["Filtrer par catégorie, filière et ville"])
        Detail(["Consulter le détail d'un livre"])
        Inscription(["Créer un compte / Se connecter"])
        Publier(["Publier un livre"])
        Modifier(["Modifier une annonce"])
        Supprimer(["Supprimer une annonce"])
        Acheter(["Demander l'achat d'un livre"])
        Echanger(["Proposer un échange"])
        Gerer(["Gérer les demandes"])
        Utilisateurs(["Gérer les utilisateurs"])
        Categories(["Gérer les catégories"])
        Moderer(["Modérer les annonces"])
    end

    Etudiant --> Consulter
    Etudiant --> Rechercher
    Etudiant --> Filtrer
    Etudiant --> Detail
    Etudiant --> Inscription
    Etudiant --> Publier
    Etudiant --> Modifier
    Etudiant --> Supprimer
    Etudiant --> Acheter
    Etudiant --> Echanger
    Etudiant --> Gerer

    Admin --> Utilisateurs
    Admin --> Categories
    Admin --> Moderer

    Rechercher --> Consulter
    Filtrer --> Consulter
    Consulter --> Detail
```

_Figure — Principales fonctionnalités de la plateforme ReBook._

Ce diagramme représente les fonctionnalités envisagées. Il ne signifie pas qu'elles sont déjà développées.

---

# 13. Conception

La conception de ReBook s'appuie sur le User Flow, le UI Kit et les besoins des étudiants.

## Parcours utilisateur

Le parcours principal de l'acheteur est :

**Accueil → recherche → filtres → résultats → détail du livre → contact ou demande d'achat.**

Le parcours du vendeur est :

**Accueil → publier un livre → connexion ou inscription → formulaire de publication → annonce publiée.**

Le parcours de l'échangeur est :

**Accueil → recherche → détail du livre → proposition d'échange.**

## Principes d'interface

Le UI Kit de ReBook propose une identité visuelle moderne, simple et conviviale.

Les principaux éléments sont :

- Couleur principale : vert foncé `#183D32`.
- Couleur secondaire : vert clair `#C7F36B`.
- Fond : `#F7F8F5`.
- Texte principal : `#252A27`.
- Typographie : Inter.
- Cartes de livres avec photos et informations essentielles.
- Boutons et formulaires simples.
- Interface responsive.

## Informations d'un livre

Chaque annonce doit présenter :

- Titre.
- Auteur.
- Catégorie.
- Description.
- État du livre.
- Photos.
- Type d'annonce.
- Filière.
- Ville.
- Prix si le livre est proposé à la vente.

---

# 14. Diagramme de classes

Le diagramme présente une proposition de modèle conceptuel pour organiser les données de ReBook.

Il ne représente pas encore une base de données réellement créée.

```mermaid
classDiagram
    direction LR

    class Utilisateur {
        +int id
        +string nom
        +string email
        +string motDePasse
        +string ville
        +string filiere
        +inscrire()
        +seConnecter()
    }

    class Livre {
        +int id
        +string titre
        +string auteur
        +string description
        +string etat
    }

    class Annonce {
        +int id
        +string typeAnnonce
        +decimal prix
        +string statut
        +datetime datePublication
        +publier()
        +modifier()
        +supprimer()
    }

    class Categorie {
        +int id
        +string nom
    }

    class Photo {
        +int id
        +string chemin
    }

    class Demande {
        +int id
        +string typeDemande
        +string statut
        +datetime dateDemande
        +accepter()
        +refuser()
    }

    Utilisateur "1" --> "0..*" Annonce : publie
    Annonce "1" --> "1" Livre : concerne
    Categorie "1" --> "0..*" Livre : classe
    Livre "1" --> "0..*" Photo : possède
    Utilisateur "1" --> "0..*" Demande : effectue
    Demande "*" --> "1" Annonce : concerne
```

## Entités et relations

- **Utilisateur :** représente un étudiant ou un administrateur.
- **Livre :** contient les informations du livre.
- **Annonce :** représente une proposition de vente, d'échange ou de vente et échange.
- **Catégorie :** permet de classer les livres.
- **Photo :** contient les photos d'un livre.
- **Demande :** représente une demande d'achat ou une proposition d'échange.

Un utilisateur peut publier plusieurs annonces. Une annonce concerne un livre. Chaque livre appartient à une catégorie et peut posséder plusieurs photos.

Les règles détaillées des demandes d'achat et d'échange restent à préciser pendant la conception technique.

---

# 15. Maquettes

La maquette de ReBook est préparée dans le dossier `maquette/`.

Elle représente la page d'accueil de la plateforme et permet de visualiser les principaux éléments de l'interface.

## Éléments prévus

- Barre de navigation avec le nom ReBook.
- Présentation de la plateforme.
- Barre de recherche par titre ou auteur.
- Filtres par catégorie, filière et ville.
- Cartes de livres.
- Informations sur le prix et l'état du livre.
- Type d'annonce : vente, échange ou vente et échange.
- Accès à la publication d'un livre.
- Pied de page.

La maquette utilise HTML, Tailwind CSS et Preline UI.

Elle sert à présenter la proposition d'interface. Les annonces et les interactions de démonstration ne représentent pas encore des données réelles.

La maquette doit être vérifiée sur ordinateur, tablette et mobile. Des tests auprès des étudiants seront nécessaires pour valider les choix de conception.

---

# 16. Réalisation

## État des réalisations documentées

Le projet contient plusieurs documents de préparation :

- Note de cadrage.
- Vision Produit.
- Cartes d'empathie.
- Personas.
- Product Backlog initial.
- Planification du Sprint 0.
- Rétrospective du Sprint 0.
- User Flow.
- UI Kit.
- Maquette de la page d'accueil.

La réalisation technique complète de ReBook reste à planifier.

La maquette ne constitue pas une application connectée à un serveur ou à une base de données. Les annonces, les comptes et les demandes ne sont pas encore gérés par un backend.

## Technologies envisagées

Les technologies définitives doivent être confirmées avec le Product Owner.

La maquette utilise :

- **HTML5 :** structure de la page.
- **Tailwind CSS :** mise en forme.
- **Preline UI :** composants d'interface.

La stack backend et la base de données restent à confirmer avant le développement.

## Architecture cible

La future application pourra être organisée en trois parties :

- **Présentation :** interface Web pour consulter et publier les livres.
- **Logique applicative :** traitement des comptes, annonces, recherches et demandes.
- **Données :** stockage des utilisateurs, livres, annonces, catégories et demandes.

Cette architecture est une proposition de conception et non une réalisation déjà terminée.

## Étapes suivantes

- Confirmer la stack technique.
- Préparer l'environnement de développement.
- Concevoir la base de données.
- Mettre en place la gestion des utilisateurs.
- Développer le catalogue des livres.
- Ajouter la recherche et les filtres.
- Développer la publication des annonces.
- Ajouter les demandes d'achat et les propositions d'échange.
- Préparer et exécuter les tests.

---

# 17. Interfaces

La maquette ReBook propose une interface moderne et simple, destinée aux étudiants.

La direction visuelle utilise un vert foncé, un vert clair et des fonds clairs. Les cartes permettent de présenter les livres avec leurs informations principales.

## Éléments de l'interface

- **Accueil :** présentation de ReBook et accès à la recherche.
- **Recherche :** recherche par titre ou auteur.
- **Filtres :** sélection par catégorie, filière et ville.
- **Catalogue :** affichage des livres disponibles.
- **Carte de livre :** photo, titre, auteur, prix, état et type d'annonce.
- **Publication :** formulaire pour proposer un livre à la vente ou à l'échange.

L'interface doit être adaptée aux écrans d'ordinateur, de tablette et de téléphone.

Les fonctionnalités réelles, comme la connexion, la publication et les demandes, devront être développées et testées pendant les prochains sprints.

---

# 18. Conclusion

Le projet ReBook propose une plateforme qui facilite la vente et l'échange de livres entre étudiants dans tout le Maroc.

L'objectif est de permettre aux étudiants d'accéder à des livres à des prix accessibles, de donner une deuxième vie aux livres utilisés et de faciliter les échanges entre eux.

Le Sprint 0 a pour objectif de préparer le projet : cadrage, analyse des utilisateurs, définition du MVP, Product Backlog, User Flow, UI Kit et maquette.

Les documents préparés constituent une première base de conception. Cependant, les besoins doivent encore être vérifiés auprès des étudiants et les choix techniques doivent être confirmés.

Les prochaines étapes consistent à compléter la recherche utilisateur, valider le MVP avec le Product Owner, préparer l'environnement technique et commencer le développement des premières fonctionnalités.

ReBook pourra ainsi évoluer progressivement grâce aux retours des étudiants et aux validations réalisées pendant les prochains sprints.