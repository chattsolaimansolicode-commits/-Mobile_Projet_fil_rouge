# SKILL — Talabyat

Guide court pour travailler sur le projet **Talabyat** sans perdre le contexte. À lire avant toute tâche.

## Le projet en 30 secondes

Talabyat suit les commandes chez les artisans. Le client dépose une demande, valide un devis, suit les étapes avec des photos et récupère sa commande avec un code. L'artisan met à jour l'avancement. L'admin supervise.

Phrase à retenir : **« Le client sait où en est sa commande, sans appeler l'artisan. »**

## Utilisateurs

- **Client** : demande, devis, suivi, récupération, avis.
- **Artisan** : devis, étapes, photos, retard, clôture.
- **Admin** : validation des artisans, supervision, statistiques.

## Stack

Laravel MVC · Blade · Tailwind CSS · Preline UI · Alpine.js · MySQL · Git/GitHub.

## Design

Réutiliser le design system **Blog des Lauréats / Solicode** :

- Bleu `#0338AB`, accent `#2563EB`, blanc ou dark navy.
- Bordures fines, cartes arrondies 10–12 px, ombres discrètes.
- Manrope pour les titres publics, DM Sans pour l'interface, Inter pour les dashboards.
- Mode clair et sombre obligatoires.
- Ne pas inventer de nouvelles couleurs décoratives.

## Données

Tables principales : `Utilisateur`, `Commande`, `TypeMetier`, `EtapeCommande`.  
Tables complémentaires : `Devis`, `Photo`, `Notification`, `Avis`.

## Méthode de travail

1. Lire ce fichier et `RULES.md`.
2. Travailler sprint par sprint, une User Story à la fois.
3. Expliquer à Solaiman en arabe simple ce qui va être fait et pourquoi.
4. Vérifier le résultat avant de le livrer : fichiers présents, images non cassées, parcours testé.
5. Mettre à jour le rapport et le backlog quand une fonctionnalité change.

## État actuel

Sprint 0 terminé : analyse, cadrage, conception, maquette, présentation et rapport.  
Prochaine étape : validation du sujet par le formateur, puis Sprint 1.
