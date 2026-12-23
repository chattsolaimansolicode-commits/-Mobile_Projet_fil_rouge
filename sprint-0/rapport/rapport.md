---
layout: default
title: Rapport — Talabyat
---

# Rapport — Talabyat

**Plateforme de suivi des commandes chez les artisans**

Réalisé par : Solaiman  
Filière : Développement Full-Stack — Solicode  
Encadré par : [Nom de l'encadrant]

#### Table des matières

- [Remerciements](#remerciements)
- [Introduction](#introduction)
- [Contexte du projet](#contexte-du-projet)
- [Cahier des charges](#cahier-des-charges)
- [Méthodologie de travail](#méthodologie-de-travail)
  - [Méthodologie Scrum](#méthodologie-scrum)
  - [Processus 2TUP](#processus-2tup)
  - [Design Thinking](#design-thinking)
- [Planification](#planification)
- [Branche fonctionnelle](#branche-fonctionnelle)
  - [Carte d'empathie](#carte-dempathie)
  - [Définition du problème](#définition-du-problème)
  - [Idéation](#idéation)
  - [Diagramme de cas d'utilisation](#diagramme-de-cas-dutilisation)
- [Branche technique](#branche-technique)
  - [Stack technologique](#stack-technologique)
  - [Architecture logicielle](#architecture-logicielle)
  - [Prototype (fonctionnalités, classes)](#prototype-fonctionnalités-classes)
- [Conception](#conception)
  - [Diagramme de classes](#diagramme-de-classes)
  - [Maquettes](#maquettes)
- [Réalisation](#réalisation)
  - [Interfaces](#interfaces)
- [Conclusion](#conclusion)

## Remerciements

Je remercie l'équipe pédagogique de Solicode et mon formateur pour l'encadrement de ce projet File Rouge, ainsi que les artisans et clients dont les situations quotidiennes ont inspiré le sujet.

## Introduction

**Talabyat** est une plateforme web de suivi des commandes chez les artisans. Le client dépose une demande auprès d'un artisan — tailleur, mécanicien, menuisier, plombier ou technicien —, valide un devis, puis suit l'avancement de sa commande étape par étape, avec des photos. Il reçoit une notification lorsque la commande est prête à récupérer.

L'objectif est simple : remplacer les appels répétés « Où en est ma commande ? » par une information claire, partagée et traçable.

## Contexte du projet

Au Maroc, une grande partie des services artisanaux fonctionne par confiance, appels et messages. Le client laisse un travail à l'atelier sans toujours connaître le prix final, le délai réel ou l'étape en cours. L'artisan, de son côté, note les commandes dans un carnet ou de mémoire et perd du temps à répondre aux mêmes questions.

Talabyat répond à ce contexte local avec un outil simple, adapté aux artisans peu à l'aise avec le numérique et aux clients qui veulent être rassurés.

## Cahier des charges

### Acteurs

- **Client** : recherche un artisan, dépose une demande, valide un devis, suit les étapes, récupère la commande et évalue l'artisan.
- **Artisan** : envoie un devis, met à jour les étapes et les photos, signale un retard et clôture la commande.
- **Administrateur** : valide les artisans, supervise les commandes et consulte les statistiques.

### Fonctionnalités du MVP

- Authentification et autorisations par rôle.
- Recherche et filtres par métier et par ville, avec pagination.
- Demande de service avec description et photos.
- Devis à accepter ou refuser avant le début du travail.
- Suivi par étapes adaptées au métier, avec photos avant, pendant et après.
- Motif de retard visible par le client.
- Code de suivi et code de récupération.
- Notifications dans l'application.
- Avis après récupération.
- Dashboards statistiques pour l'artisan et l'administrateur.

### Hors périmètre

Paiement réel par carte, carte interactive, géolocalisation, application mobile native et intelligence artificielle.

## Méthodologie de travail

### Méthodologie Scrum

Scrum organise le travail en sprints courts avec livraison progressive. Le Product Backlog contient 14 User Stories priorisées.

- **Transparence** : avancement visible dans le backlog et les revues de sprint.
- **Inspection** : revue à la fin de chaque sprint.
- **Adaptation** : ajustement du plan selon les retours du formateur.

#### Organisation en sprints

- **Sprint 0** : analyse, cadrage, conception, maquette et présentation.
- **Sprint 1** : socle Laravel, authentification, rôles, recherche d'artisans et création de demande.
- **Sprint 2** : devis, étapes, photos et motif de retard.
- **Sprint 3** : notifications, code de récupération, avis, dashboards et tests.

### Processus 2TUP

La méthode **2TUP** sépare deux branches qui avancent en parallèle :

- **Branche fonctionnelle** : utilisateurs, besoins, parcours et règles métier.
- **Branche technique** : architecture, technologies, sécurité et données.

Les deux branches se rejoignent dans la phase de réalisation : conception, codage, tests et déploiement.

```mermaid
flowchart LR
    F[Branche fonctionnelle<br/>besoins et parcours] --> R[Réalisation]
    T[Branche technique<br/>architecture et stack] --> R
    R --> L[Livraison progressive<br/>sprint par sprint]
```

*Figure 1 — Processus 2TUP appliqué à Talabyat.*

### Design Thinking

Le Design Thinking place l'utilisateur au centre :

1. **Empathize** : comprendre les frustrations du client et de l'artisan.
2. **Define** : formuler le problème de suivi et de confiance.
3. **Ideate** : devis validé, étapes visibles, photos et notifications.
4. **Prototype** : maquette HTML du parcours principal.
5. **Test** : observer, recueillir les retours et améliorer.

## Planification

| Sprint | Objectif | Livrables |
|---|---|---|
| Sprint 0 | Comprendre et cadrer | Empathie, personas, note de cadrage, maquette, backlog |
| Sprint 1 | Fondations | Laravel, MySQL, rôles, recherche, demande |
| Sprint 2 | Cœur métier | Devis, étapes, photos, retards |
| Sprint 3 | Finition | Notifications, avis, dashboards, tests, présentation |

## Branche fonctionnelle

### Carte d'empathie

**Le client** dit « Où en est ma commande ? », craint un retard sans explication et un prix qui change. Il appelle plusieurs fois et se déplace parfois pour rien.

**L'artisan** veut organiser ses commandes sans être interrompu. Il craint les malentendus sur le prix et veut montrer la qualité de son travail.

### Définition du problème

Comment permettre au client de suivre sa commande en toute transparence, tout en aidant l'artisan à organiser son travail sans appels répétés ?

### Idéation

La solution retenue combine quatre idées : un devis validé avant le travail, des étapes visibles, des photos de progression et une notification de fin avec code de récupération.

### Diagramme de cas d'utilisation

```mermaid
flowchart LR
    Client((Client)) --> A[Rechercher un artisan]
    Client --> B[Créer une demande]
    Client --> C[Valider un devis]
    Client --> D[Suivre les étapes]
    Client --> E[Récupérer avec un code]
    Client --> F[Évaluer l'artisan]
    Artisan((Artisan)) --> G[Envoyer un devis]
    Artisan --> H[Mettre à jour les étapes]
    Artisan --> I[Signaler un retard]
    Admin((Administrateur)) --> J[Valider les artisans]
    Admin --> K[Superviser les statistiques]
```

*Figure 2 — Cas d'utilisation principaux de Talabyat.*

## Branche technique

### Stack technologique

| Domaine | Technologies |
|---|---|
| Backend | PHP, Laravel, architecture MVC |
| Frontend | Blade, Tailwind CSS, Preline UI, Alpine.js |
| Base de données | MySQL, migrations versionnées |
| Authentification | Laravel, rôles et Policies |
| Versioning | Git et GitHub |
| Diagrammes | Mermaid |

Le design réutilise le système visuel du projet **Blog des Lauréats** : bleu profond `#0338AB`, accent `#2563EB`, surfaces blanches ou dark navy, bordures fines, cartes arrondies, DM Sans pour l'interface, Manrope pour les titres publics et Inter pour les dashboards.

### Architecture logicielle

```mermaid
flowchart LR
    U[Utilisateur] --> V[Vue Blade<br/>Tailwind · Preline · Alpine]
    V --> C[Contrôleur Laravel]
    C --> P[Policies et validation]
    C --> M[Modèles Eloquent]
    M --> D[(MySQL)]
    D --> M --> C --> V --> U
```

*Figure 3 — Architecture MVC de Talabyat.*

Règles de sécurité : un client ne voit que ses commandes, un artisan ne modifie que les siennes et l'administrateur supervise l'ensemble.

### Prototype (fonctionnalités, classes)

Le prototype du Sprint 0 est une maquette HTML du parcours principal. Les classes métier prévues sont :

- **Utilisateur** : nom, email, mot de passe, rôle, ville, téléphone.
- **TypeMetier** : nom, description, icône.
- **Commande** : titre, description, statut, date souhaitée, code de suivi, client, artisan, métier.
- **EtapeCommande** : nom, ordre, statut, commentaire, date.
- **Devis** : prix, délai, statut, commande.
- **Photo** : chemin, étape ou commande.
- **Notification** : titre, message, lu, utilisateur.
- **Avis** : note, commentaire, client, artisan, commande.

## Conception

### Diagramme de classes

```mermaid
classDiagram
    Utilisateur "1" --> "*" Commande : dépose / reçoit
    TypeMetier "1" --> "*" Commande : classe
    Commande "1" --> "*" EtapeCommande : contient
    Commande "1" --> "*" Devis : reçoit
    EtapeCommande "1" --> "*" Photo : illustre
    Utilisateur "1" --> "*" Notification : reçoit
    Commande "1" --> "0..1" Avis : évaluée par
    class Utilisateur { nom; email; role; ville }
    class Commande { titre; description; statut; codeSuivi }
    class EtapeCommande { nom; ordre; statut; commentaire }
    class Devis { prix; delai; statut }
```

*Figure 4 — Diagramme de classes simplifié de Talabyat.*

### Maquettes

La maquette suit le design system Blog des Lauréats adapté à Talabyat : header clair, recherche, cartes artisans, carte de suivi avec étapes et dashboard artisan, en mode clair et sombre.

![Maquette Talabyat](images/maquettes.png)

*Figure 5 — Maquette de la page d'accueil et des artisans.*

## Réalisation

Au Sprint 0, la réalisation concerne l'analyse, le cadrage, la conception et la maquette. Le code Laravel démarre au Sprint 1 après validation du sujet par le formateur.

### Interfaces

![Suivi de commande Talabyat](images/talabyat-suivi.png)

*Figure 6 — Interface de suivi d'une commande chez le tailleur.*

## Conclusion

Talabyat répond à un problème réel et quotidien au Maroc : le client ne sait pas où en est sa commande et l'artisan perd du temps dans les appels. La plateforme rend le prix clair dès le début, les étapes visibles avec des photos et la récupération simple grâce à un code. Le périmètre est réaliste, la stack est maîtrisée et le projet démontre des compétences Full-Stack complètes : rôles, relations MySQL, recherche, filtres, notifications et dashboards.
