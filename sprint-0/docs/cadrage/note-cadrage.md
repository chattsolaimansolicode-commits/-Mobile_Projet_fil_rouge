# Note de cadrage — Talabyat

## Nom du projet
**Talabyat** — plateforme de suivi des commandes chez les artisans.

## Contexte
Au Maroc, de nombreux clients confient un travail à un artisan local : tailleur, mécanicien, menuisier, plombier ou technicien. Le suivi se fait souvent par appels et messages, sans preuve claire du prix, du délai ou de l'avancement.

## Problématique
Comment permettre au client de suivre sa commande en toute transparence, tout en aidant l'artisan à organiser son travail sans être interrompu par des appels répétés ?

## Solution proposée
Le client envoie une demande de service avec une description et des photos. L'artisan propose un prix et un délai. Après validation, le client suit les étapes du travail avec des photos et reçoit une notification lorsque la commande est prête à récupérer avec un code.

## Utilisateurs et rôles
- **Client :** créer une demande, valider un devis, suivre les étapes, évaluer l'artisan.
- **Artisan :** envoyer un devis, mettre à jour les étapes, ajouter des photos, signaler un retard.
- **Admin :** valider les artisans, superviser les commandes et consulter les statistiques.

## Tables principales
1. **Utilisateur** — client, artisan ou admin.
2. **Commande de service** — demande déposée par le client.
3. **Type de métier** — couture, mécanique, menuiserie, plomberie, etc.
4. **Étape de la commande** — réception, diagnostic, en cours, prêt, récupéré.

Tables complémentaires prévues : devis, photos, notifications et avis.

## Fonctionnalités du MVP
- Authentification et autorisations par rôle.
- Recherche et filtres par métier et par ville, avec pagination.
- Création d'une demande avec photos.
- Devis à accepter ou refuser.
- Suivi par étapes adaptées au métier.
- Motif de retard visible par le client.
- Code de suivi et code de récupération.
- Notifications dans l'application.
- Avis après récupération.
- Dashboard statistique pour l'artisan et l'admin.

## Hors périmètre
- Paiement réel par carte bancaire.
- Carte en direct et géolocalisation.
- Application mobile native.
- Intelligence artificielle.

## Critères de réussite
- Un client peut créer et suivre une commande de bout en bout.
- Un artisan peut envoyer un devis et mettre à jour les étapes.
- Chaque utilisateur ne voit que les données autorisées par son rôle.
- La démonstration présente un parcours complet et des statistiques.
