# Navigation

## Résumé
Ce domaine décrit comment l'utilisateur connecté se déplace dans l'application grâce à la barre de navigation affichée en haut de chaque écran protégé. Il couvre le retour à la page d'accueil et les rubriques proposées dans le menu.

## Acteurs
- **Propriétaire (OWNER)** : revient à son accueil en cliquant sur le logo, accède à ses rubriques de gestion depuis le menu.
- **Locataire (TENANT)** : revient à son accueil en cliquant sur le logo, de la même façon.

## Parcours utilisateur

### Revenir à l'accueil
1. Depuis n'importe quel écran de l'application, l'utilisateur connecté clique (ou appuie, sur mobile) sur le logo « Loc App » de la barre de navigation.
2. Il arrive sur sa page d'accueil, celle qu'il voit juste après sa connexion. Son contenu est adapté à son rôle (propriétaire ou locataire).
3. Sur ordinateur, au survol du logo, le pointeur change et une infobulle « Retour à l'accueil » s'affiche.

## Règles métier
- Le logo de la barre de navigation est le seul accès à la page d'accueil depuis le menu : l'entrée « Accueil » n'existe plus, ni sur ordinateur ni sur mobile.
- La page d'accueil est la même adresse pour les deux rôles ; c'est son contenu qui s'adapte au rôle connecté.
- Le logo garde son apparence habituelle ; seuls le pointeur et l'infobulle signalent qu'il est cliquable.
- Aucune rubrique du menu n'est mise en évidence lorsque l'utilisateur est sur la page d'accueil.
- Le logo s'utilise au clavier (Tab puis Entrée) et est annoncé par les lecteurs d'écran comme un lien « Retour à l'accueil ».
- Cliquer sur le logo depuis la page d'accueil ne provoque ni erreur ni perte de ce qui est affiché.
- Si la session a expiré, l'utilisateur est renvoyé vers l'écran de connexion, comme pour toute autre rubrique du menu.
- Les autres éléments de la barre restent inchangés, dans cet ordre : Biens, Locataires, Baux, Paiements (propriétaire), cloche de notifications (propriétaire), pastille de profil, Déconnexion.
- Sur mobile, la barre est la même que sur ordinateur (pas de menu déroulant) : le logo y reste visible et fonctionnel.

## Hors périmètre
- Logo cliquable sur l'écran de connexion et les pages publiques.
- Refonte graphique de la barre de navigation ou du logo, icône de l'application installée.
- Menu déroulant ou menu « burger » sur mobile.
- Mise en évidence d'une rubrique « page active » pour l'accueil.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-28 | loc-17-logo-retour-accueil | front `0a0840a` | Le logo de la barre de navigation ramène à la page d'accueil propre au rôle ; l'entrée « Accueil » est retirée du menu. |
