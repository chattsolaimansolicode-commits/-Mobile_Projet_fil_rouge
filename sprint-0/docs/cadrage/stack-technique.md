# Stack technique — Talabyat

| Élément | Choix | Rôle dans le projet |
|---|---|---|
| Backend | Laravel (PHP) | Routes, contrôleurs, modèles, authentification, autorisations et logique métier en MVC |
| Frontend interactif | Alpine.js | Filtres, barre de progression, galerie de photos, fenêtres de validation et notifications |
| Design | Tailwind CSS | Interface responsive et composants visuels cohérents |
| Base de données | MySQL | Utilisateurs, commandes, métiers, étapes, devis, photos, notifications et avis |
| Versioning | Git et GitHub | Historique du code et sauvegarde du projet |

## Architecture
Le projet suit l'architecture **MVC** de Laravel :
- **Modèles :** relations entre utilisateurs, commandes, métiers et étapes.
- **Vues :** pages Blade stylées avec Tailwind CSS et interactions Alpine.js.
- **Contrôleurs :** validation des demandes, devis, étapes, notifications et statistiques.

## Sécurité et autorisations
- Authentification obligatoire pour les actions sensibles.
- Rôles distincts : client, artisan et admin.
- Un client ne voit que ses commandes.
- Un artisan ne modifie que les commandes qui lui sont attribuées.
- L'admin supervise l'ensemble de la plateforme.

## Choix volontairement simples
Le paiement réel, la carte en direct et l'application mobile native sont hors périmètre afin de livrer un MVP complet et démontrable dans le délai du projet.
