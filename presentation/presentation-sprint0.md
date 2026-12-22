---
marp: true
title: Plateforme de partage de livres — Présentation du Sprint 0
description: Présentation du projet, du cadrage, de l'analyse des besoins, de la conception et de la préparation technique.
lang: fr-FR
paginate: true
size: 16:9
theme: default
style: |
  :root {
    --green: #365A43;
    --green-dark: #243D2D;
    --green-soft: #E5ECD9;
    --orange: #D66043;
    --ink: #202820;
    --muted: #667268;
    --paper: #F6F5F0;
    --line: #E4E3DC;
  }

  section {
    background: var(--paper);
    color: var(--ink);
    font-family: "DM Sans", "Arial", sans-serif;
    font-size: 21px;
    padding: 45px 60px;
  }

  h1, h2, h3 {
    color: var(--green);
    font-family: "Fraunces", Georgia, serif;
  }

  h1 {
    font-size: 1.8em;
    line-height: 1.12;
    border-bottom: 3px solid var(--orange);
    padding-bottom: 10px;
  }

  h2 { font-size: 1.35em; }
  h3 { color: var(--orange); font-size: 1em; }
  p, li { line-height: 1.3; }
  strong { color: var(--green); }

  table {
    font-size: 0.72em;
    width: 100%;
    border-collapse: collapse;
  }

  th {
    background: var(--green);
    color: white;
  }

  td, th {
    padding: 8px 10px;
    border: 1px solid var(--line);
  }

  td { background: var(--green-soft); }

  blockquote {
    border-left: 6px solid var(--orange);
    background: white;
    padding: 12px 20px;
    color: var(--muted);
  }

  .cover {
    background: var(--green);
    color: var(--paper);
    text-align: center;
    justify-content: center;
  }

  .cover h1 {
    color: white;
    border: none;
    font-size: 2em;
  }

  .cover h2 { color: var(--green-soft); }
  .cover p { color: var(--paper); }

  .eyebrow {
    color: var(--orange);
    font-size: 0.65em;
    font-weight: bold;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  .subtitle { color: var(--muted); }
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }

  .card {
    background: white;
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 14px 17px;
  }

  .card h3 { margin-top: 0; }

  .tag {
    display: inline-block;
    background: var(--green-soft);
    color: var(--green);
    font-weight: bold;
    font-size: 0.65em;
    padding: 4px 10px;
    border-radius: 999px;
  }

  .small { font-size: 0.75em; }
  .tiny { font-size: 0.62em; }
  .muted { color: var(--muted); }
  .center { text-align: center; }
  .right { text-align: right; }

  .big-number {
    color: var(--green);
    font-size: 2.2em;
    font-weight: 800;
    line-height: 1;
  }

  .flow {
    display: flex;
    align-items: center;
    gap: 8px;
    margin: 18px 0;
  }

  .step {
    flex: 1;
    background: white;
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 12px 8px;
    text-align: center;
    font-size: 0.7em;
  }

  .arrow { color: var(--orange); font-weight: bold; }
  .rule { border-top: 3px solid var(--orange); width: 85px; margin: 18px 0; }

  .backlog table { font-size: 0.66em; }
  .backlog td, .backlog th { padding: 6px 7px; }

---

<!-- _class: cover -->

![width:110px](./assets/ofppt-logo.png) ![width:90px](./assets/solicode-logo.png)

# PLATEFORME DE PARTAGE
# DE LIVRES ENTRE ÉTUDIANTS

## Projet Fil Rouge
### Présentation du Sprint 0

<br>

**Réalisé par : Tasnime Sahli**

**Formateur : ESSARRAJ Fouad**

OFPPT — Centre SoliCode Tanger

---

<div class="eyebrow">Sommaire</div>

# Plan de la présentation

<div class="grid2">
  <div class="card"><span class="tag">01</span><h3>Introduction</h3><p class="small muted">Présentation et objectifs du produit.</p></div>
  <div class="card"><span class="tag">02</span><h3>Contexte du projet</h3><p class="small muted">Constat, problématique et solution.</p></div>
  <div class="card"><span class="tag">03</span><h3>Méthodologie</h3><p class="small muted">Design Thinking, Scrum et Sprint 0.</p></div>
  <div class="card"><span class="tag">04</span><h3>Analyse des besoins</h3><p class="small muted">Acteurs, fonctionnalités et Product Backlog.</p></div>
  <div class="card"><span class="tag">05</span><h3>Conception</h3><p class="small muted">Parcours utilisateur, UI Kit et maquette.</p></div>
  <div class="card"><span class="tag">06</span><h3>Préparation technique</h3><p class="small muted">Environnement, base de données et tests.</p></div>
</div>

---

<div class="eyebrow">01 · Introduction</div>

# Présentation du produit

## Une plateforme de partage entre étudiants

La **Plateforme de partage de livres** est une application web qui permet aux étudiants de partager leurs livres scolaires et universitaires déjà utilisés.

<div class="grid2">
  <div class="card">
    <h3>Pour l'étudiant qui partage</h3>
    <ul>
      <li>Publier un livre.</li>
      <li>Présenter les informations du livre.</li>
      <li>Gérer ses publications.</li>
      <li>Recevoir des demandes de partage.</li>
    </ul>
  </div>
  <div class="card">
    <h3>Pour l'étudiant qui recherche</h3>
    <ul>
      <li>Consulter le catalogue.</li>
      <li>Rechercher un livre.</li>
      <li>Voir les détails.</li>
      <li>Envoyer une demande de partage.</li>
    </ul>
  </div>
</div>

> Un livre inutilisé chez un étudiant peut être utile à un autre étudiant.

---

<div class="eyebrow">01 · Introduction</div>

# Fonctionnement général

<div class="flow">
  <div class="step"><strong>Étudiant A</strong><br>Possède un livre</div>
  <div class="arrow">→</div>
  <div class="step"><strong>Publication</strong><br>Publie le livre</div>
  <div class="arrow">→</div>
  <div class="step"><strong>Catalogue</strong><br>Affiche le livre</div>
  <div class="arrow">→</div>
  <div class="step"><strong>Étudiant B</strong><br>Envoie une demande</div>
</div>

### Exemple

Un étudiant possède un livre de mathématiques qu'il n'utilise plus.

1. Il publie le livre sur la plateforme.
2. Un autre étudiant recherche ce livre.
3. Il consulte les détails.
4. Il envoie une demande de partage.
5. Le propriétaire consulte la demande et peut l'accepter ou la refuser.

---

<div class="eyebrow">02 · Contexte du projet</div>

# Constat et problématique

<div class="grid2">
  <div class="card">
    <h3>Situation actuelle</h3>
    <ul>
      <li>Des étudiants gardent des livres qu'ils n'utilisent plus.</li>
      <li>D'autres étudiants recherchent les mêmes livres.</li>
      <li>Les offres de partage sont dispersées.</li>
      <li>Il est difficile de trouver rapidement un livre disponible.</li>
    </ul>
  </div>
  <div class="card">
    <h3>Problème à résoudre</h3>
    <p>Comment faciliter la recherche et le partage des livres entre étudiants dans un espace simple et organisé ?</p>
    <div class="rule"></div>
    <span class="tag">Opportunité</span>
    <p class="small">Créer un espace commun pour publier, consulter et demander des livres.</p>
  </div>
</div>

---

<div class="eyebrow">02 · Contexte du projet</div>

# Solution proposée

La plateforme centralise les offres de livres dans un catalogue accessible aux visiteurs.

<div class="grid3">
  <div class="card">
    <h3>Consulter</h3>
    <p class="small">Voir les livres disponibles et leurs informations.</p>
  </div>
  <div class="card">
    <h3>Partager</h3>
    <p class="small">Publier un livre et gérer ses propres publications.</p>
  </div>
  <div class="card">
    <h3>Demander</h3>
    <p class="small">Envoyer une demande et suivre son état.</p>
  </div>
</div>

### Objectif principal

> Faciliter la réutilisation des livres scolaires et universitaires entre étudiants.

---

<div class="eyebrow">02 · Contexte du projet</div>

# Objectifs du produit

| Objectif | Description |
|---|---|
| Accès | Faciliter l'accès aux livres scolaires et universitaires. |
| Partage | Encourager la réutilisation des livres. |
| Publication | Permettre aux étudiants de publier leurs livres. |
| Recherche | Rechercher par titre et auteur. |
| Organisation | Organiser les livres par catégories. |
| Suivi | Faciliter la gestion des demandes de partage. |

---

<div class="eyebrow">02 · Contexte du projet</div>

# Périmètre du MVP

## Fonctionnalités incluses

<div class="grid2">
  <div class="card">
    <h3>Compte et consultation</h3>
    <ul>
      <li>Inscription, connexion et déconnexion.</li>
      <li>Catalogue public.</li>
      <li>Recherche par titre et auteur.</li>
      <li>Filtrage par catégorie.</li>
      <li>Consultation des détails d'un livre.</li>
    </ul>
  </div>
  <div class="card">
    <h3>Partage et administration</h3>
    <ul>
      <li>Publication d'un livre.</li>
      <li>Modification de ses publications.</li>
      <li>Suppression de ses publications.</li>
      <li>Demandes de partage et suivi.</li>
      <li>Gestion des utilisateurs et catégories.</li>
      <li>Modération des publications non conformes.</li>
    </ul>
  </div>
</div>

---

<div class="eyebrow">02 · Contexte du projet</div>

# Fonctionnalités exclues du MVP

| Fonctionnalité | Décision |
|---|---|
| Paiement | Non prévu |
| Vente des livres et commission sur les ventes | Non prévue |
| Livraison | Non prévue |
| Messagerie instantanée | Non prévue |
| Application mobile native | Non prévue |
| Avis et notation | Non prévus |
| Recommandations automatiques | Non prévues |
| Vérification automatique du statut étudiant | Non prévue |

> Le MVP se concentre sur le partage et la gestion des demandes, sans système de vente.

---

<div class="eyebrow">03 · Méthodologie</div>

# Deux approches complémentaires

<div class="grid2">
  <div class="card">
    <span class="tag">Comprendre et concevoir</span>
    <h2>Design Thinking</h2>
    <div class="step">1. Empathie<br><span class="muted">Comprendre les utilisateurs</span></div>
    <div class="arrow center">↓</div>
    <div class="step">2. Définition<br><span class="muted">Identifier les problèmes</span></div>
    <div class="arrow center">↓</div>
    <div class="step">3. Idéation<br><span class="muted">Imaginer des solutions</span></div>
    <div class="arrow center">↓</div>
    <div class="step">4. Prototype<br><span class="muted">Créer une maquette</span></div>
    <div class="arrow center">↓</div>
    <div class="step">5. Test<br><span class="muted">Recueillir les retours</span></div>
  </div>
  <div class="card">
    <span class="tag">Organiser et livrer</span>
    <h2>Scrum</h2>
    <ul>
      <li><strong>Product Backlog :</strong> liste des besoins.</li>
      <li><strong>Sprint Planning :</strong> préparation du travail.</li>
      <li><strong>Sprint :</strong> réalisation des tâches.</li>
      <li><strong>Daily Scrum :</strong> suivi de l'équipe.</li>
      <li><strong>Sprint Review :</strong> présentation du résultat.</li>
      <li><strong>Retrospective :</strong> amélioration du travail.</li>
    </ul>
 