# Navigation

## Résumé
Ce domaine décrit comment l'utilisateur connecté se déplace dans l'application grâce à la barre de navigation affichée en haut de chaque écran protégé. Il couvre le retour à la page d'accueil et les rubriques proposées dans le menu, volontairement limitées à celles utilisées au quotidien.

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
- La page d'accueil est la même adresse pour le propriétaire et le locataire ; c'est son contenu qui s'adapte au rôle connecté. Pour un compte Parking seul, le logo mène à l'accueil Parking de son rôle (voir [[Parking|Parking]]).
- Le logo garde son apparence habituelle ; seuls le pointeur et l'infobulle signalent qu'il est cliquable.
- Aucune rubrique du menu n'est mise en évidence lorsque l'utilisateur est sur la page d'accueil.
- Le logo s'utilise au clavier (Tab puis Entrée) et est annoncé par les lecteurs d'écran comme un lien « Retour à l'accueil ».
- Cliquer sur le logo depuis la page d'accueil ne provoque ni erreur ni perte de ce qui est affiché.
- Si la session a expiré, l'utilisateur est renvoyé vers l'écran de connexion, comme pour toute autre rubrique du menu.
- La barre de navigation présente, dans cet ordre : le logo « Loc App » (retour à l'accueil), Biens, Locataires, Baux, puis la cloche de notifications (propriétaire), le rôle de l'utilisateur, la pastille de profil et Déconnexion.
- Biens, Locataires et Baux ne sont proposés qu'aux propriétaires et aux locataires : un compte Parking seul ne voit que le logo, l'entrée « Parking », la pastille de profil et Déconnexion.
- Une entrée « Parking » apparaît pour tout compte ayant un rôle Parking (inscription Parking ou activation depuis « Mon profil ») et mène à l'accueil Parking de son rôle. Après une activation, elle apparaît sans recharger l'application. Sans rôle Parking, la barre est inchangée.
- Le menu ne propose pas d'entrée « Paiements », pour aucun des deux rôles, ni sur ordinateur ni sur mobile. Les écrans de paiements restent accessibles par leurs chemins existants (depuis un bail, depuis le tableau de bord) et par adresse directe ; aucun repère de remplacement n'est ajouté au menu.
- Sur mobile, la barre est la même que sur ordinateur (pas de menu déroulant) : le logo y reste visible et fonctionnel.
- Le rôle de l'utilisateur connecté est affiché en français dans la barre, entre la cloche et la pastille de profil : « Propriétaire », « Locataire », « Loueur de place » ou « Voyageur ». Pour un locataire (sans cloche), il apparaît juste à gauche de la pastille.
- Un utilisateur ayant deux rôles les voit tous deux, séparés par une virgule, le rôle de gestion locative d'abord puis le rôle Parking (ex. « Propriétaire, Loueur de place »).
- Le rôle est un simple texte, non cliquable, lisible et discret ; il est annoncé « Rôle : … » par les lecteurs d'écran. Il est masqué sur écran étroit (moins de 600 px), sans effet sur la cloche, la pastille et Déconnexion.
- Le mot « Adservio » (A majuscule, le reste en minuscules) est affiché au centre de la barre, exactement au milieu, quels que soient le rôle et les liens affichés. C'est un simple texte, non cliquable, affiché en bleu pleinement visible (sans transparence) et bien lisible sur le fond blanc de la barre. Il est masqué sur écran de moins de 1024 px pour ne chevaucher aucun autre élément, et n'apparaît pas sur l'écran de connexion. Les autres éléments de la barre sont inchangés.
- Le rôle suit le compte connecté : il se met à jour avec la pastille (changement de compte, activation du Parking) et rien n'est affiché si personne n'est connecté.

## Hors périmètre
- Logo cliquable sur l'écran de connexion et les pages publiques.
- Refonte graphique de la barre de navigation ou du logo, icône de l'application installée.
- Menu déroulant ou menu « burger » sur mobile (le rôle n'y est pas affiché).
- Mot « Adservio » cliquable, logo ou image Adservio, nom configurable, affichage du mot sur mobile ou petite tablette.
- Rôle cliquable, étiquette colorée par rôle, notion de « rôle actif » ou changement de rôle.
- Mise en évidence d'une rubrique « page active » pour l'accueil.
- Réorganisation ou restylage du menu ; nouveau raccourci permanent vers la vue d'ensemble des paiements.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-28 | loc-17-logo-retour-accueil | front `0a0840a` | Le logo de la barre de navigation ramène à la page d'accueil propre au rôle ; l'entrée « Accueil » est retirée du menu. |
| 2026-09-28 | loc-18-retirer-paiements-navbar | front `1f3a75c` | L'entrée « Paiements » est retirée de la barre de navigation (ordinateur et mobile, tous rôles) ; les écrans de paiements restent accessibles depuis un bail, le tableau de bord ou par adresse directe. |
| 2026-09-29 | loc-22-parking-inscription | front `eefdb88` · back `6f934a5` | Entrée « Parking » pour les comptes ayant un rôle Parking ; rubriques de gestion locative masquées pour un compte Parking seul, dont le logo mène à son accueil Parking. |
| 2026-10-01 | loc-30-role-barre-navigation | front `8211ea3` | Le rôle de l'utilisateur (en français, plusieurs rôles séparés par une virgule) s'affiche dans la barre entre la cloche et la pastille ; masqué sur écran étroit, non cliquable. |
| 2026-10-01 | loc-32-nom-adservio-barre-navigation | front `33fb731` | Le mot « Adservio » s'affiche, en texte simple non cliquable, au centre de la barre de navigation des utilisateurs connectés ; masqué sous 1024 px et absent de l'écran de connexion. |
| 2026-10-01 | loc-33-adservio-bleu | front `7354830` | Le mot « Adservio » de la barre de navigation passe en bleu, pleinement visible et lisible sur le fond ; texte, position, taille, graisse, caractère non cliquable et masquage sous 1024 px inchangés. |
