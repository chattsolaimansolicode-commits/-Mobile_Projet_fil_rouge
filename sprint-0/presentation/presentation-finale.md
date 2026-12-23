---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Grotesk:wght@500;600;700&display=swap');
  :root { --ink: #10243e; --green: #0338AB; --aqua: #00a9b7; --orange: #2563EB; --paper: #f6f9fc; --muted: #64748b; }
  section { font-family: 'DM Sans', Arial, sans-serif; color: var(--ink); background: var(--paper); padding: 54px 70px 50px; font-size: 24px; line-height: 1.35; }
  h1, h2, h3 { font-family: 'Space Grotesk', Arial, sans-serif; color: var(--ink); }
  h1 { font-size: 58px; letter-spacing: -1.8px; margin: 0 0 12px; }
  h2 { font-size: 36px; letter-spacing: -1px; margin: 0 0 25px; }
  h3 { font-size: 23px; margin: 0 0 9px; color: var(--green); }
  h2::after { content: ''; display: block; width: 56px; height: 5px; margin-top: 11px; background: var(--orange); border-radius: 4px; }
  p, li { font-size: 23px; }
  ul { padding-left: 1.15em; }
  li { margin: 9px 0; }
  strong { color: var(--green); }
  table { width: 100%; border-collapse: separate; border-spacing: 0; overflow: hidden; border-radius: 12px; font-size: 20px; }
  th { background: var(--green); color: white; padding: 12px 16px; text-align: left; }
  td { padding: 13px 16px; background: white; border-bottom: 2px solid var(--paper); }
  tr:last-child td { border-bottom: 0; }
  code { font-size: 17px; }
  section::after { color: var(--green); font-weight: 700; }
  section.title { color: white; background: linear-gradient(125deg, #06264A 0%, #0338AB 58%, #2563EB 100%); }
  section.title h1, section.title h2, section.title strong { color: white; }
  section.title h2::after { background: var(--orange); }
  section.title::before { content: ''; position: absolute; width: 520px; height: 520px; border: 70px solid rgba(37,99,235,.24); border-radius: 50%; right: -210px; top: -260px; }
  section.title::after { color: white; }
  .logos { position: absolute; top: 42px; right: 65px; display: flex; gap: 18px; align-items: center; }
  .logos img { height: 88px; width: auto; max-width: 220px; object-fit: contain; }
  .identity { margin-top: 28px; }
  .identity p { margin: 5px 0; font-size: 20px; }
  .agenda { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .agenda div { padding: 17px 20px; border-radius: 12px; background: white; font-size: 22px; }
  .agenda strong { margin-right: 12px; color: var(--orange); font-size: 25px; }
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 34px; align-items: center; }
  .screens { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; align-items: start; }
  .screens img { width: 100%; height: 390px; object-fit: cover; object-position: top; border-radius: 12px; box-shadow: 0 8px 24px rgba(16,36,62,.16); }
  .screens p { grid-column: 1 / -1; margin: 0; color: var(--muted); font-size: 17px; }
  .uml-grid { display: grid; grid-template-columns: 1fr 1.25fr 1.25fr; gap: 14px; align-items: stretch; }
  .uml-panel { padding: 14px; border-radius: 12px; background: white; border-top: 5px solid var(--orange); }
  .uml-panel h3 { font-size: 19px; }
  .uml-chain { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 4px; margin: 12px 0; font-size: 14px; }
  .uml-node { padding: 4px 6px; border: 1px solid #9eb4c9; border-radius: 5px; background: #f6f9fc; font-weight: 700; }
  .uml-link { color: var(--green); white-space: nowrap; }
  .uml-note { margin-top: 14px; font-size: 17px; color: var(--muted); }
---

<!-- _class: title -->

<div class="logos">
  <img src="images/ofppt.png" alt="Logo OFPPT">
  <img src="images/solicode.png" alt="Logo SoliCode">
</div>

# TALABYAT
## Suivi des commandes chez les artisans

**Demander · Valider · Suivre · Récupérer**

<div class="identity">
  <p><strong>Réalisé par :</strong> Solaiman chatt</p>
  <p><strong>Encadré par :</strong> ES-SARRAJ Fouad</p>
  
</div>



---

## SOMMAIRE

<div class="agenda">
  <div><strong>01</strong> INTRODUCTION</div>
  <div><strong>02</strong> MÉTHODOLOGIE DE TRAVAIL</div>
  <div><strong>03</strong> BRANCHE FONCTIONNELLE</div>
  <div><strong>04</strong> BRANCHE TECHNIQUE</div>
  <div><strong>05</strong> CONCEPTION</div>
  <div><strong>06</strong> RÉALISATION</div>
  <div><strong>07</strong> CONCLUSION</div>
</div>

---

## 01 · INTRODUCTION

### Le constat

Quand un client laisse un travail chez un artisan, il ne sait pas où en est sa commande. Il appelle plusieurs fois, se déplace parfois pour rien et ne garde aucune preuve claire du prix et du délai convenus.

### La réponse

**Talabyat** centralise la demande, le devis, les étapes du travail, les photos, les retards et la notification de fin dans une seule plateforme web.

---

## TALABYAT · Objectifs du projet

- Rendre le prix et le délai clairs avant le début du travail.
- Permettre au client de suivre sa commande étape par étape, avec des photos.
- Réduire les appels répétés qui interrompent l'artisan.
- Donner à l'artisan et à l'administrateur des statistiques utiles.

Le projet vise un **MVP web de suivi de commandes**. Le paiement réel ne fait pas partie de cette première version.

---

## Périmètre du MVP

### Fonctionnalités prévues

- Comptes client, artisan et administrateur, rôles et autorisations.
- Recherche d'artisans par métier et par ville, filtres et pagination.
- Demande de service avec description et photos.
- Devis à accepter ou refuser, suivi par étapes, motif de retard.
- Code de récupération, notifications, avis et dashboards statistiques.

### Hors périmètre initial

Paiement réel par carte, carte interactive, géolocalisation, application mobile native et intelligence artificielle.

---

## 02 · MÉTHODOLOGIE DE TRAVAIL

### Scrum · organiser le développement

- Product Backlog : **14 User Stories** priorisées.
- Planification en sprints, du Sprint 0 de cadrage jusqu'aux tests et au polish.
- Revue de sprint pour vérifier le travail livré ; rétrospective pour améliorer la suite.
- Chaque story doit satisfaire ses critères d'acceptation.

Le Sprint 0 livre l'analyse, le cadrage, la conception et une maquette. Les sprints suivants livrent l'authentification, les demandes, les devis, le suivi, les notifications et les dashboards.

---

## DESIGN THINKING · TALABYAT

<div class="two-col">
  <div>
    <h3>Comprendre avant de coder</h3>
    <p>La carte d'empathie et les personas décrivent les frustrations du client et de l'artisan : appels répétés, prix incertain, retards non expliqués et commandes notées dans un carnet.</p>
  </div>
  <div>
    <ol>
      <li><strong>Empathize</strong> · comprendre clients et artisans</li>
      <li><strong>Define</strong> · formuler le problème de suivi</li>
      <li><strong>Ideate</strong> · devis, étapes, photos et notifications</li>
      <li><strong>Prototype</strong> · maquette HTML du parcours</li>
      <li><strong>Test</strong> · observer et améliorer</li>
    </ol>
  </div>
</div>

---

## 03 · BRANCHE FONCTIONNELLE

### Acteurs et responsabilités

| Acteur | Besoins couverts par le MVP |
|---|---|
| Client | Rechercher un artisan, déposer une demande, valider un devis, suivre les étapes, évaluer |
| Artisan | Envoyer un devis, mettre à jour les étapes et les photos, signaler un retard |
| Administrateur | Valider les artisans, superviser les commandes et consulter les statistiques |

---

## Parcours fonctionnels principaux

### Demander et valider

Rechercher un artisan → créer une demande avec photos → recevoir un devis → accepter ou refuser le prix et le délai.

### Suivre et récupérer

Suivre les étapes et les photos → lire le motif en cas de retard → recevoir la notification « commande prête » → récupérer avec un code → évaluer l'artisan.

### Administrer

Valider les comptes artisans → superviser commandes et avis → consulter les statistiques de la plateforme.

---

## Règles métier importantes

- Un client ne voit et ne modifie que ses propres commandes.
- Un artisan ne modifie que les commandes qui lui sont attribuées.
- Le travail ne commence qu'après l'acceptation du devis par le client.
- Chaque changement d'étape peut être accompagné d'une photo.
- Un retard doit être expliqué par un motif visible par le client.
- La récupération est confirmée par un code unique.

---

## 04 · BRANCHE TECHNIQUE

### Architecture cible

```text
Navigateur : Blade + Tailwind CSS + Alpine.js
                         ↓
              Routes et contrôleurs Laravel
                         ↓
          Form Requests · Services · Policies
                         ↓
                 Modèles Eloquent
                         ↓
                       MySQL
```

Une application web monolithique rendue côté serveur, selon l'architecture **MVC** de Laravel.

---

## Choix technologiques

| Domaine | Technologies prévues |
|---|---|
| Backend | PHP, Laravel, Blade |
| Données | MySQL, migrations versionnées |
| Interface | Tailwind CSS, Alpine.js |
| Authentification et accès | Laravel, rôles, Policies |
| Versioning | Git et GitHub |

Les contrôleurs restent minces, la validation est côté serveur et les autorisations sont définies dans les Policies.

---

## Modèle de données cible

### Les 4 tables principales

- **Utilisateur :** client, artisan ou administrateur.
- **Commande de service :** demande déposée par le client.
- **Type de métier :** couture, mécanique, menuiserie, plomberie, etc.
- **Étape de la commande :** réception, diagnostic, en cours, prête, récupérée.

### Tables complémentaires

Devis, photos, notifications et avis, pour garder l'historique complet de chaque commande.

---

## 05 · CONCEPTION · DIAGRAMME DE CLASSE

<div class="uml-grid">
  <div class="uml-panel">
    <h3>Commande</h3>
    <div class="uml-chain"><span class="uml-node">Utilisateur</span><span class="uml-link">1 → *</span><span class="uml-node">Commande</span></div>
    <div class="uml-chain"><span class="uml-node">TypeMetier</span><span class="uml-link">1 → *</span><span class="uml-node">Commande</span></div>
    <div class="uml-chain"><span class="uml-node">Commande</span><span class="uml-link">1 → *</span><span class="uml-node">EtapeCommande</span></div>
  </div>
  <div class="uml-panel">
    <h3>Devis et photos</h3>
    <div class="uml-chain"><span class="uml-node">Commande</span><span class="uml-link">1—*</span><span class="uml-node">Devis</span></div>
    <div class="uml-chain"><span class="uml-node">EtapeCommande</span><span class="uml-link">1—*</span><span class="uml-node">Photo</span></div>
    <div class="uml-chain"><span class="uml-node">Utilisateur</span><span class="uml-link">1—*</span><span class="uml-node">Notification</span></div>
  </div>
  <div class="uml-panel">
    <h3>Confiance</h3>
    <div class="uml-chain"><span class="uml-node">Client</span><span class="uml-link">1—*</span><span class="uml-node">Avis</span><span class="uml-link">*—1</span><span class="uml-node">Artisan</span></div>
    <div class="uml-chain"><span class="uml-node">Commande</span><span class="uml-link">1—1</span><span class="uml-node">Avis</span></div>
  </div>
</div>

<p class="uml-note">Schéma logique du modèle métier : le cœur du projet est la commande et son historique d'étapes.</p>

---

## Maquette interactive · aperçu de l'interface

<div class="screens">
  <img src="images/maquettes.png" alt="Maquette Talabyat">
  <img src="images/talabyat-suivi.png" alt="Suivi de commande Talabyat">
  <p>Maquette HTML du Sprint 0 : accueil, recherche d'artisans et suivi d'une commande chez le tailleur.</p>
</div>

---

## 06 · RÉALISATION

### Ce qui a été livré au Sprint 0

- Carte d'empathie et personas du client, de l'artisan et de l'admin.
- Note de cadrage, périmètre du MVP et stack technique.
- User flow, UI kit et liste des maquettes du Sprint 1.
- Maquette HTML du parcours principal.
- Product Backlog, PV de review et rétrospective du Sprint 0.

Aucun code Laravel au Sprint 0 : le socle technique démarre au Sprint 1.

---

## État d'avancement

| Domaine | Couverture |
|---|---|
| Analyse, empathie, personas et cadrage | Réalisés au Sprint 0 |
| Conception, user flow, UI kit et maquette | Réalisés au Sprint 0 |
| Socle Laravel et base MySQL | Sprint 1 |
| Authentification et rôles | Sprint 1 |
| Demandes, recherche et filtres | Sprint 1 |
| Devis, étapes et photos | Sprint 2 |
| Notifications, avis et dashboards | Sprint 3 |

---

## Suite des travaux

1. Valider le sujet avec le formateur et réserver le thème.
2. Créer le socle Laravel, les migrations et les rôles.
3. Livrer la recherche d'artisans et la création de demande.
4. Ajouter les devis, les étapes et les photos.
5. Terminer par les notifications, les avis, les dashboards et les tests.

---

## 07 · CONCLUSION

- Talabyat répond à un problème réel : **le client ne sait pas où en est sa commande**.
- Le prix et le délai sont validés avant le travail, les étapes sont visibles avec des photos.
- Le périmètre du MVP est planifié en **14 User Stories** et livré sprint par sprint.
- Le Sprint 0 a livré les fondations documentaires et une maquette du parcours.

### Une idée simple, logique et proche de la vie quotidienne au Maroc.

