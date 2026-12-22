---
marp: true
title: ReBook — Présentation du Sprint 0
description: Présentation du cadrage, de l'analyse des besoins, de la conception UX/UI et de la planification Scrum de ReBook.
lang: fr-FR
paginate: true
size: 16:9
theme: default
style: |
  :root {
    --forest: #183D32;
    --forest-dark: #122E26;
    --lime: #C7F36B;
    --lime-dark: #B6E653;
    --surface: #F7F8F5;
    --charcoal: #252A27;
    --muted: #747B76;
    --field: #DDE2DD;
    --border: #E5E9E5;
    --sand: #EFE8D6;
  }
  section {
    background: var(--surface);
    color: var(--charcoal);
    font-family: "Inter", "Aptos", "Arial", sans-serif;
    font-size: 21px;
    padding: 50px 64px;
  }
  h1, h2, h3 { color: var(--forest); }
  h1 { font-size: 2.05em; line-height: 1.08; }
  h2 { font-size: 1.48em; margin-bottom: 0.42em; }
  h3 { font-size: 1.04em; margin: 0 0 0.28em; }
  p, li { line-height: 1.26; }
  strong { color: var(--forest); }
  a { color: var(--forest); }
  table { font-size: 0.68em; width: 100%; border-collapse: collapse; }
  th { background: var(--forest); color: #fff; }
  td, th { padding: 7px 9px; border: 1px solid var(--border); }
  blockquote {
    border-left: 6px solid var(--lime);
    background: #fff;
    padding: 14px 20px;
    color: var(--forest);
    font-weight: 650;
  }
  header, footer { color: var(--muted); font-size: 12px; }
  section::after { color: var(--muted); font-size: 12px; }
  .eyebrow {
    color: var(--forest);
    font-size: 0.68em;
    font-weight: 800;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
  .subtitle { color: var(--muted); font-size: 1.02em; }
  .lead { background: linear-gradient(135deg, #eef4ed 0%, #f7f8f5 58%, #edf7d8 100%); }
  .lead h1 { font-size: 2.55em; max-width: 850px; }
  .lead strong { color: var(--forest); }
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
  .grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
  .grid4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; }
  .card {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 15px 17px;
  }
  .card h3 { margin-top: 0; }
  .tag {
    display: inline-block;
    background: var(--lime);
    color: var(--forest);
    font-weight: 800;
    font-size: 0.68em;
    padding: 4px 10px;
    border-radius: 999px;
  }
  .tag-dark { background: var(--forest); color: #fff; }
  .tag-sand { background: var(--sand); color: var(--forest); }
  .tag.tag-dark { background: var(--forest); color: #fff; }
  .tag.tag-sand { background: var(--sand); color: var(--forest); }
  .muted { color: var(--muted); }
  .small { font-size: 0.72em; }
  .tiny { font-size: 0.62em; }
  .big-number { color: var(--forest); font-size: 2em; font-weight: 850; line-height: 1; }
  .flow { display: flex; align-items: stretch; gap: 7px; margin: 16px 0; }
  .step {
    flex: 1;
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 11px 7px;
    text-align: center;
    font-size: 0.70em;
  }
  .arrow { align-self: center; color: var(--forest); font-weight: 850; }
  .rule { border-top: 4px solid var(--lime); width: 92px; margin: 16px 0; }
  .right { text-align: right; }
  .center { text-align: center; }
  .logos { display: flex; align-items: center; justify-content: flex-start; gap: 20px; }
  .logos img { height: 48px; width: auto; object-fit: contain; }
---

<!-- _class: lead -->
<div class="logos">
  <img src="./assets/ofppt-logo.png" alt="Logo OFPPT">
  <img src="./assets/solicode-logo.png" alt="Logo SoliCode Tanger">
</div>

<div class="eyebrow">Présentation du projet · Sprint 0</div>

# ReBook

**Achète, vends et échange tes livres entre étudiants.**

<div class="rule"></div>

<div class="grid2">
  <div>
    <span class="tag">Marketplace étudiante</span>
  </div>
  <div class="small" style="color:#000; text-align:left">
    Encadrant : Tasnime Sahli<br>
    Formateur : ESSARRAJ Fouad
  </div>
</div>

---

<div class="eyebrow">Sommaire</div>

# Plan de la présentation

<div class="grid2">
  <div class="card"><span class="tag-dark tag">01</span><h3>Introduction</h3><p class="small muted">Produit, cible et problème.</p></div>
  <div class="card"><span class="tag-dark tag">02</span><h3>Design Thinking</h3><p class="small muted">Empathie, définition et validation.</p></div>
  <div class="card"><span class="tag-dark tag">03</span><h3>Cadrage</h3><p class="small muted">Vision, objectifs et périmètre.</p></div>
  <div class="card"><span class="tag-dark tag">04</span><h3>UX / UI</h3><p class="small muted">Personas, parcours et maquette.</p></div>
  <div class="card"><span class="tag-dark tag">05</span><h3>Scrum</h3><p class="small muted">Backlog, Sprint 0 et revue.</p></div>
  <div class="card"><span class="tag-dark tag">06</span><h3>Technique et suite</h3><p class="small muted">Stack, bilan et prochaines étapes.</p></div>
</div>

---

<div class="eyebrow">01 · Introduction</div>

# ReBook en une phrase

<blockquote>
Une plateforme web pour acheter, vendre ou échanger des livres scolaires et universitaires entre étudiants partout au Maroc.
</blockquote>

<div class="grid3">
  <div class="card">
    <h3>Acheteur</h3>
    <p class="small">Recherche un livre adapté à sa filière, à sa ville et à son budget.</p>
  </div>
  <div class="card">
    <h3>Vendeur</h3>
    <p class="small">Publie ses anciens livres et garde le contrôle de ses annonces.</p>
  </div>
  <div class="card">
    <h3>Échangeur</h3>
    <p class="small">Propose un livre contre un autre livre dont il a besoin.</p>
  </div>
</div>

<div class="rule"></div>

**Principe :** donner une deuxième vie aux livres et réduire les dépenses des étudiants.

---

<div class="eyebrow">01 · Problématique</div>

# Quel problème devons-nous résoudre ?

<div class="grid2">
  <div class="card">
    <h3>Situation actuelle</h3>
    <ul>
      <li>Les livres neufs peuvent être chers.</li>
      <li>Les anciens livres restent inutilisés.</li>
      <li>Les annonces sont dispersées sur plusieurs réseaux.</li>
      <li>Il est difficile de trouver un livre selon la filière ou la ville.</li>
    </ul>
  </div>
  <div class="card">
    <h3>Question centrale</h3>
    <p>Comment permettre à un étudiant de trouver rapidement un livre adapté, puis de proposer un achat ou un échange ?</p>
    <div class="rule"></div>
    <span class="tag">Zone cible</span>
    <p><strong>Tout le Maroc</strong></p>
  </div>
</div>

---

<div class="eyebrow">02 · Design Thinking</div>

# Une approche centrée sur l'utilisateur

<div class="grid2">
  <div class="card">
    <h3>Design Thinking</h3>
    <div class="small">
      <p><strong>1. Empathie</strong><br><span class="muted">Comprendre les étudiants.</span></p>
      <p><strong>2. Définition</strong><br><span class="muted">Formuler les besoins.</span></p>
      <p><strong>3. Idéation</strong><br><span class="muted">Trouver les fonctionnalités utiles.</span></p>
      <p><strong>4. Prototype</strong><br><span class="muted">Construire une maquette.</span></p>
      <p><strong>5. Test</strong><br><span class="muted">Faire tester puis améliorer.</span></p>
    </div>
  </div>
  <div class="card">
    <h3>Scrum</h3>
    <ul>
      <li><strong>Product Backlog :</strong> liste priorisée des besoins.</li>
      <li><strong>Sprint :</strong> travail réalisé en une période courte.</li>
      <li><strong>Sprint Review :</strong> présentation du résultat.</li>
      <li><strong>Retrospective :</strong> amélioration de l'équipe.</li>
    </ul>
  </div>
</div>

---

<div class="eyebrow">02 · Empathie</div>

# Besoins potentiels des étudiants

<div class="grid3">
  <div class="card">
    <span class="tag">Acheteur</span>
    <h3>Pains</h3>
    <ul class="small"><li>Prix élevé</li><li>Livres difficiles à trouver</li><li>État du livre peu clair</li></ul>
  </div>
  <div class="card">
    <span class="tag">Vendeur</span>
    <h3>Pains</h3>
    <ul class="small"><li>Peu d'acheteurs</li><li>Annonces difficiles à publier</li><li>Questions répétées</li></ul>
  </div>
  <div class="card">
    <span class="tag">Échangeur</span>
    <h3>Pains</h3>
    <ul class="small"><li>Difficile de trouver un livre adapté</li><li>Échange compliqué à organiser</li><li>Ville éloignée</li></ul>
  </div>
</div>

<div class="card" style="margin-top:14px">
  <p class="small"><strong>Important :</strong> ces éléments sont des hypothèses du Sprint 0. Ils devront être confirmés par des interviews réelles avec 4 à 5 étudiants.</p>
</div>

---

<div class="eyebrow">02 · Empathie</div>

# Opportunités pour ReBook

| Besoin étudiant | Solution proposée |
|---|---|
| Trouver un livre | Catalogue consultable |
| Rechercher rapidement | Recherche par titre ou auteur |
| Livre adapté aux études | Filtre par filière |
| Trouver près de chez soi | Filtre par ville |
| Vérifier les conditions | Photos, état, description et prix |
| Acheter ou échanger | Proposition de vente ou d'échange |
| Vendre ses anciens livres | Formulaire de publication |

**Résultat du Sprint 0 :** les hypothèses ont été transformées en pistes de fonctionnalités à valider.

---

<div class="eyebrow">03 · Cadrage</div>

# Vision produit

<blockquote>
ReBook permet aux étudiants de tout le Maroc de publier, rechercher, acheter, vendre et échanger des livres scolaires et universitaires.
</blockquote>

<div class="grid3">
  <div class="card"><h3>Accessibilité</h3><p class="small">Trouver des livres à prix accessible.</p></div>
  <div class="card"><h3>Réutilisation</h3><p class="small">Donner une nouvelle vie aux livres.</p></div>
  <div class="card"><h3>Simplicité</h3><p class="small">Recherche claire sur mobile et ordinateur.</p></div>
</div>

<div class="grid3" style="margin-top:14px">
  <div class="card"><h3>Économie</h3><p class="small">Réduire les dépenses des études.</p></div>
  <div class="card"><h3>Échange</h3><p class="small">Obtenir un livre sans nouvel achat.</p></div>
  <div class="card"><h3>Communauté</h3><p class="small">Mettre les étudiants en relation.</p></div>
</div>

---

<div class="eyebrow">03 · Cadrage</div>

# Périmètre du MVP

<div class="grid2">
  <div class="card">
    <span class="tag">Inclus</span>
    <ul class="small">
      <li>Créer un compte et se connecter.</li>
      <li>Consulter et rechercher le catalogue.</li>
      <li>Filtrer par catégorie, filière et ville.</li>
      <li>Publier, modifier et supprimer une annonce.</li>
      <li>Proposer une vente ou un échange.</li>
      <li>Gérer les demandes reçues.</li>
    </ul>
  </div>
  <div class="card">
    <span class="tag-sand tag">Non inclus dans le MVP</span>
    <ul class="small">
      <li>Paiement en ligne.</li>
      <li>Livraison intégrée.</li>
      <li>Messagerie instantanée.</li>
      <li>Application mobile native.</li>
      <li>Notation ou recommandation automatique.</li>
    </ul>
  </div>
</div>

---

<div class="eyebrow">04 · Personas</div>

# Quatre profils utilisateurs provisoires

| Persona | Rôle | Besoin principal |
|---|---|---|
| **Israe** | Acheteuse | Acheter un livre adapté et accessible |
| **Sara** | Vendeuse | Vendre ses anciens livres facilement |
| **Jannat** | Échangeuse | Trouver un livre grâce à l'échange |
| **Romaissae** | Acheteuse et vendeuse | Acheter et vendre selon ses besoins |

<div class="card" style="margin-top:14px">
  <p class="small"><strong>À valider :</strong> ces personas sont des profils provisoires. Ils ne sont pas issus d'interviews réels.</p>
</div>

---

<div class="eyebrow">04 · User Flow</div>

# Parcours principal de l'étudiant

<div class="flow">
  <div class="step"><strong>1</strong><br>Accueil</div><div class="arrow">→</div>
  <div class="step"><strong>2</strong><br>Recherche</div><div class="arrow">→</div>
  <div class="step"><strong>3</strong><br>Filtres</div><div class="arrow">→</div>
  <div class="step"><strong>4</strong><br>Détails</div><div class="arrow">→</div>
  <div class="step"><strong>5</strong><br>Vente ou échange</div>
</div>

<div class="grid2">
  <div class="card">
    <h3>Critères de recherche</h3>
    <ul class="small"><li>Titre ou auteur</li><li>Catégorie</li><li>Filière</li><li>Ville</li><li>Type d'annonce</li></ul>
  </div>
  <div class="card">
    <h3>Informations du livre</h3>
    <ul class="small"><li>Photo et description</li><li>État du livre</li><li>Prix en DH</li><li>Filière et ville</li><li>Vente ou échange</li></ul>
  </div>
</div>

---

<div class="eyebrow">04 · UI Kit</div>

# Identité visuelle ReBook

<div class="grid2">
  <div class="card">
    <h3>Palette de la maquette</h3>
    <div style="display:flex;gap:9px;margin:14px 0">
      <div style="background:#183D32;width:58px;height:58px;border-radius:10px"></div>
      <div style="background:#C7F36B;width:58px;height:58px;border-radius:10px;border:1px solid #B6E653"></div>
      <div style="background:#F7F8F5;width:58px;height:58px;border-radius:10px;border:1px solid #E5E9E5"></div>
      <div style="background:#252A27;width:58px;height:58px;border-radius:10px"></div>
      <div style="background:#EFE8D6;width:58px;height:58px;border-radius:10px;border:1px solid #E5E9E5"></div>
    </div>
    <p class="tiny muted">Vert profond · Vert lime · Off-white · Charcoal · Beige</p>
  </div>
  <div class="card">
    <h3>Composants principaux</h3>
    <ul class="small"><li>Police Inter</li><li>Boutons de rayon 10 px</li><li>Cartes de rayon 14 px</li><li>Badges vente et échange</li><li>Navigation responsive</li></ul>
  </div>
</div>

---

<div class="eyebrow">04 · Maquette</div>

# Interface proposée

<div class="grid3">
  <div class="card"><span class="tag">Accueil</span><h3>Recherche</h3><p class="small">Titre, auteur, filière, ville et type d'annonce.</p></div>
  <div class="card"><span class="tag">Catalogue</span><h3>Livres</h3><p class="small">Cartes avec prix, état, ville, filière et disponibilité.</p></div>
  <div class="card"><span class="tag">Annonce</span><h3>Informations</h3><p class="small">Description, photos, prix ou proposition d'échange.</p></div>
  <div class="card"><span class="tag-sand tag">Vente</span><h3>Prix en DH</h3><p class="small">Annonce claire avec un prix accessible.</p></div>
  <div class="card"><span class="tag">Échange</span><h3>Proposition</h3><p class="small">Proposer un autre livre sans acheter.</p></div>
  <div class="card"><span class="tag-sand tag">Responsive</span><h3>Tous écrans</h3><p class="small">Ordinateur, tablette et mobile.</p></div>
</div>

<div class="card" style="margin-top:14px">
  <p class="small"><strong>Limite actuelle :</strong> la maquette présente les écrans. Elle ne possède pas encore de backend réel.</p>
</div>

---

<div class="eyebrow">05 · Scrum</div>

# Sprint 0 : objectif et organisation

<div class="grid2">
  <div class="card">
    <div class="big-number">10</div>
    <p><strong>jours ouvrés prévus</strong></p>
    <p class="small muted">Sprint de cadrage avant le développement métier.</p>
  </div>
  <div class="card">
    <h3>Sprint Goal</h3>
    <p class="small">Obtenir une base claire : besoins identifiés, MVP défini, parcours conçu, maquette créée et backlog organisé.</p>
  </div>
</div>

| Période | Travaux | Résultat |
|---|---|---|
| J1–J2 | Organisation et préparation des interviews | Questions et dépôt organisés |
| J3–J4 | Empathie, cadrage, vision | Besoins et hypothèses documentés |
| J5 | Epics, User Stories, MoSCoW | Backlog initial |
| J6–J7 | User Flow et UI Kit | Parcours et identité visuelle |
| J8–J9 | Maquette responsive | Première interface |
| J10 | Review et retrospective | Bilan et prochaines priorités |

---

<div class="eyebrow">05 · Product Backlog</div>

# Organisation des fonctionnalités

| Epic | Contenu principal |
|---|---|
| Découverte des livres | Catalogue, recherche et filtres |
| Gestion des comptes | Inscription, connexion et déconnexion |
| Gestion des publications | Publier, modifier et supprimer |
| Vente et échange | Envoyer une demande et gérer les propositions |
| Administration | Utilisateurs, catégories et modération |

<div class="grid3" style="margin-top:14px">
  <div class="card"><span class="tag">Must Have</span><p class="small">Fonctionnalités indispensables au MVP.</p></div>
  <div class="card"><span class="tag tag-sand">Should Have</span><p class="small">Fonctionnalités importantes après les priorités.</p></div>
  <div class="card"><span class="tag">Could / Won't</span><p class="small">Améliorations ou exclusions du MVP.</p></div>
</div>

---

<div class="eyebrow">05 · Revue du Sprint 0</div>

# Résultats et décision

<div class="grid2">
  <div class="card">
    <h3>Livrables disponibles</h3>
    <ul class="small"><li>Note de cadrage et Vision Produit</li><li>Empathie provisoire et Personas</li><li>User Flow et UI Kit</li><li>Maquette responsive</li><li>Product Backlog initial</li></ul>
  </div>
  <div class="card">
    <h3>Décision proposée</h3>
    <p><span class="tag">GO conditionnel</span></p>
    <p class="small">Commencer le Sprint 1 après avoir complété les interviews, validé le MVP et préparé l'environnement technique.</p>
  </div>
</div>

**Sprint 1 proposé :** préparation Laravel, base de données et première fonctionnalité du catalogue.

---

<div class="eyebrow">06 · Stack technique</div>

# Technologies retenues

<div class="grid2">
  <div class="card">
    <span class="tag">Backend</span>
    <ul class="small"><li><strong>PHP 8.3</strong></li><li><strong>Laravel 13</strong></li><li><strong>MySQL 8.0</strong>
  </div>
  <div class="card">
    <span class="tag">Frontend</span>
    <ul class="small"><li><strong>Tailwind CSS</strong></li><li><strong>Preline UI</strong></li><li><strong>Alpine.js</strong>
  </div>
</div>

<div class="card" style="margin-top:14px">
  <h3>Qualité et sécurité</h3>
  <p class="small">Laravel fournit l'authentification, la validation des données, le hachage des mots de passe et la protection CSRF. PHPUnit permet de tester les fonctionnalités importantes.</p>
</div>

---

<div class="eyebrow">06 · Bilan</div>

# Ce qui reste à valider

<div class="grid2">
  <div class="card">
    <h3>Avant le développement</h3>
    <ul class="small"><li>Réponses réelles de 4 à 5 étudiants</li><li>Validation des personas</li><li>Validation du MVP</li><li>Modalités de contact et de remise</li><li>Tests responsive de la maquette</li></ul>
  </div>
  <div class="card">
    <h3>Prochaines actions</h3>
    <ul class="small"><li>Préparer le socle Laravel</li><li>Créer la base de données</li><li>Développer le catalogue</li><li>Ajouter la recherche et les filtres</li><li>Tester chaque fonctionnalité</li></ul>
  </div>
</div>

<div class="rule"></div>

**ReBook :** un projet simple, utile et accessible pour donner une nouvelle vie aux livres.

---

<!-- _class: lead -->
<div class="center">
  <span class="tag">ReBook</span>
  <h1>Merci pour votre attention</h1>
  <p class="subtitle">Achète · vends · échange</p>
  <div class="rule" style="margin:20px auto"></div>
  <p class="small muted">Questions et échanges</p>
</div>
