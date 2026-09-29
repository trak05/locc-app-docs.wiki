# Compte et connexion

> **Statut :** la dernière connexion, la modification des informations personnelles, le changement de mot de passe (accessible uniquement depuis « Mon profil »), le mot de passe oublié et la déconnexion sont livrés. Depuis loc-22, l'écran de connexion propose aussi la création d'un compte Parking, et « Mon profil » l'activation du module Parking.

## Résumé
Ce domaine couvre l'accès de chaque utilisateur à son propre compte : se connecter, se déconnecter, repérer une connexion qu'il n'a pas faite lui-même, tenir à jour ses informations personnelles, changer son mot de passe et en définir un nouveau s'il l'a oublié. Il concerne de la même façon le propriétaire, le locataire et les comptes du module [[Parking|Parking]] (loueur de place, voyageur), chacun n'agissant que sur son propre compte.

## Acteurs
- **Propriétaire (OWNER)** : voit sa connexion précédente, modifie ses informations personnelles, change son mot de passe, se déconnecte, réinitialise son mot de passe oublié.
- **Locataire (TENANT)** : mêmes possibilités, uniquement pour son propre compte.
- **Compte Parking (loueur de place ou voyageur)** : se connecte, se déconnecte, modifie ses informations sur « Mon profil », change son mot de passe et peut le réinitialiser s'il l'a oublié.
- **Visiteur** : peut créer un compte Parking depuis l'écran de connexion (voir [[Parking|Parking]]).

## Parcours utilisateur

### Voir sa connexion précédente
1. L'utilisateur se connecte avec son identifiant et son mot de passe.
2. Son tableau de bord affiche « Dernière connexion : le JJ/MM/AAAA à HHhMM », c'est-à-dire la date de sa connexion **précédente**, pas celle en cours.
3. Lors de sa toute première connexion, le tableau de bord affiche « Première connexion ».

### Arriver sur son accueil après la connexion
1. Un propriétaire ou un locataire arrive sur son tableau de bord, comme avant, qu'il ait activé le module Parking ou non.
2. Un compte créé par l'inscription Parking arrive directement sur l'accueil Parking de son rôle (loueur de place ou voyageur).
3. Sur l'écran de connexion, un lien « Créer un compte Parking » ouvre l'inscription au module Parking (voir [[Parking|Parking]]). Une fois inscrit, l'utilisateur est connecté aussitôt.

### Modifier ses informations personnelles
1. Depuis la barre de navigation, l'utilisateur connecté clique sur sa pastille d'initiales. Une page « Mon profil » s'ouvre.
2. Elle affiche ses informations actuelles, déjà remplies : nom, prénom, email, téléphone, civilité. Son identifiant de connexion et son rôle (« Propriétaire » ou « Locataire », ligne absente pour un compte Parking seul) sont affichés sans pouvoir être modifiés. S'il a un rôle Parking, une ligne « Rôle Parking » (« Loueur de place » ou « Voyageur ») s'affiche aussi, en lecture seule.
3. Il modifie ce qu'il souhaite et enregistre.
4. Si une saisie est invalide (champ obligatoire vide, email mal formé, email déjà utilisé par un autre compte), l'enregistrement est bloqué et un message explique pourquoi. Ses autres saisies sont conservées.
5. Si tout est correct, le message « Vos informations ont été mises à jour. » s'affiche et il reste sur la page. Sa pastille et tous les affichages de son nom et prénom se mettent à jour aussitôt, sans recharger l'application.
6. Un lien « Changer mon mot de passe » mène à la page de changement de mot de passe.
7. Le lien « Retour » ramène à son accueil (tableau de bord, ou accueil Parking pour un compte Parking seul) sans rien enregistrer : ses informations d'origine restent inchangées.
8. Un propriétaire ou un locataire qui n'a pas encore de rôle Parking y trouve aussi « Activer le module Parking » (voir [[Parking|Parking]]).

### Changer son mot de passe
1. Depuis la page « Mon profil » (pastille d'initiales), l'utilisateur connecté clique sur « Changer mon mot de passe ». Une page dédiée s'ouvre, distincte de ses informations personnelles. La barre de navigation ne propose plus de lien « Mot de passe ».
2. Il saisit son mot de passe actuel, puis deux fois le nouveau.
3. En cas d'erreur, un message précise laquelle : mot de passe actuel incorrect, saisies différentes, ou règle de robustesse non respectée.
4. Si tout est correct, un message confirme le changement et le formulaire est vidé. Il reste sur la page et reste connecté sur cet appareil.
5. Le lien « Retour au profil » le ramène à la page « Mon profil ».

### Se déconnecter
1. Depuis n'importe quel écran, l'utilisateur clique sur « Déconnexion ».
2. Il revient à l'écran de connexion. Un retour arrière ou un lien direct ne rouvre aucun écran protégé.

### Mot de passe oublié
1. Sur l'écran de connexion, sans être connecté, l'utilisateur clique sur « Mot de passe oublié ? ».
2. Il saisit son identifiant **ou** son email et valide.
3. Un message s'affiche, identique que le compte existe ou non. Il invite, si rien n'arrive, à vérifier les courriers indésirables ou à contacter son propriétaire.
4. S'il existe un compte, un email est envoyé à l'adresse de ses informations personnelles. Il contient un lien de réinitialisation et rappelle son identifiant.
5. En suivant le lien, il saisit deux fois son nouveau mot de passe.
6. Une fois le mot de passe enregistré, il revient à l'écran de connexion avec un message de confirmation. Il n'est pas connecté automatiquement. Un email de confirmation lui est aussi envoyé.
7. Si le lien est refusé (déjà utilisé, expiré ou remplacé par une demande plus récente), un message l'invite à refaire une demande, avec un lien pour le faire.

## Règles métier

### Dernière connexion
- Seule une connexion réussie (identifiant et mot de passe saisis) compte. Une tentative avec un mauvais mot de passe ne change rien.
- Rouvrir l'application alors qu'on est encore connecté ne compte pas comme une connexion.
- Une seule date est conservée, sans historique : chaque connexion remplace la précédente.
- « Connexion précédente » = la dernière connexion réussie, tous appareils confondus, au moment où l'on se connecte. La date affichée ne change plus pendant la session.
- Affichage au format français (JJ/MM/AAAA, HHhMM, 24 h), dans le fuseau horaire de l'appareil de l'utilisateur.
- Chacun ne voit que sa propre date, y compris le propriétaire vis-à-vis de ses locataires.
- L'information n'apparaît que sur le tableau de bord.
- Comptes existants : ils verront « Première connexion » à leur prochaine connexion. Pour une session ouverte avant la mise en service, la ligne est masquée jusqu'à la prochaine connexion.

### Informations personnelles
- Chacun ne peut modifier que ses propres informations depuis la page « Mon profil », quel que soit son rôle. Le propriétaire continue de gérer les informations de ses locataires depuis la gestion des locataires.
- Informations modifiables : nom et prénom (obligatoires), email (obligatoire, au format valide), téléphone (facultatif, saisie libre), civilité (facultative : M ou Mme).
- Exception : pour un compte ayant un rôle Parking, le téléphone est obligatoire et doit être un numéro valide (numéros étrangers acceptés).
- L'identifiant de connexion, le rôle et le rôle Parking ne sont pas modifiables. Changer son email ne change pas son identifiant : on continue à se connecter de la même façon.
- Un email déjà utilisé par un autre compte est refusé (« Cet email est déjà utilisé »), **sans tenir compte des majuscules** : `A@x.fr` et `a@x.fr` sont considérés comme le même email.
- Le téléphone n'a pas à être unique.
- Changer son email **ne redemande pas** le mot de passe actuel (choix assumé pour cette version). Le nouvel email devient l'adresse utilisée pour le mot de passe oublié.
- Rien n'est enregistré tant que l'utilisateur ne valide pas.
- Aucune notification n'est envoyée : le message à l'écran suffit.

### Règle de robustesse du mot de passe
- Commune au changement de mot de passe et au mot de passe oublié.
- Au moins 8 caractères, sans exigence de chiffre ni de caractère spécial. Les espaces comptent dans la longueur.
- Longueur maximale technique d'environ 72 caractères.
- Lors d'un changement de mot de passe, le nouveau doit être différent de l'actuel. Cette règle ne s'applique pas au mot de passe oublié.
- La règle ne s'applique qu'aux nouveaux mots de passe : les mots de passe existants plus courts restent valides, sans changement forcé.

### Changement de mot de passe
- Un utilisateur ne peut changer que son propre mot de passe, et doit fournir son mot de passe actuel.
- Après le changement, l'ancien mot de passe est refusé et le nouveau accepté.
- Les autres appareils déjà connectés ne sont pas déconnectés : leur accès reste valable 24 h au plus.
- Aucune limite de tentatives, aucun email de notification : le message à l'écran suffit.
- Dans l'application, le seul accès est le lien « Changer mon mot de passe » de la page « Mon profil », pour les deux rôles. L'adresse directe de la page reste utilisable (favoris). Sur cette page, aucune rubrique de la barre de navigation n'est mise en évidence.
- Sur l'application installée, l'ancienne barre de navigation (lien « Mot de passe » encore fonctionnel) peut rester visible jusqu'à la mise à jour automatique de l'application.
- Les utilisateurs ne sont pas prévenus du nouvel emplacement.

### Accès selon le rôle
- Après la connexion, chacun arrive sur son accueil : tableau de bord pour un propriétaire ou un locataire, accueil Parking de son rôle pour un compte Parking seul.
- Les écrans de gestion locative (tableau de bord, biens, locataires, baux, paiements) sont réservés aux propriétaires et aux locataires. Un compte Parking seul qui en ouvre un par son adresse est renvoyé vers son accueil Parking.
- **Changement d'accès (loc-22)** : la liste des biens est désormais réservée aux propriétaires et aux locataires ; un compte sans rôle de gestion locative n'y a plus accès.
- « Mon profil », le changement de mot de passe, le mot de passe oublié et la déconnexion restent accessibles à tous les comptes.

### Déconnexion
- Disponible sur tous les écrans de l'application une fois connecté (fonction existante, vérifiée dans le cadre de loc-12).

### Mot de passe oublié
- Le lien de réinitialisation est envoyé uniquement par email, à l'adresse des informations personnelles du compte.
- La recherche se fait sur l'identifiant exact, puis sur l'email sans tenir compte des majuscules. Si plusieurs comptes correspondent à l'email, rien n'est envoyé.
- Le message affiché est toujours le même, que le compte existe ou non, et même si l'envoi de l'email échoue.
- Un lien est valable **1 heure**, ne sert qu'une fois, et seul le lien de la demande la plus récente est valable.
- Au plus **3 demandes par heure et par compte** : au-delà, rien n'est envoyé, sans message différent.
- Après la réinitialisation, l'utilisateur est déconnecté sur l'appareil courant. Les autres appareils déjà connectés le restent (24 h au plus).
- Un locataire dont le bail est terminé peut réinitialiser son mot de passe comme tout autre compte.

## Hors périmètre
- Action « ce n'était pas moi », déconnexion à distance des autres appareils.
- Affichage de l'appareil ou du lieu de la connexion, historique des connexions.
- Compteur de connexions échouées, limite de tentatives au changement de mot de passe.
- Réinitialisation par SMS ou téléphone.
- Parcours dédié « identifiant oublié » (l'identifiant est rappelé dans l'email de réinitialisation).
- Propriétaire qui n'a plus accès à son email : traité manuellement par le support.
- Modification des informations d'un locataire par le propriétaire depuis la page « Mon profil » (cela reste dans la gestion des locataires).
- Demande du mot de passe actuel lors d'un changement d'email.
- Historique des modifications des informations personnelles, notification lors d'un changement de profil.
- Unicité du numéro de téléphone.
- Formulaire de mot de passe intégré directement dans la page « Mon profil » (il reste une page séparée).
- Retour automatique au profil après un changement de mot de passe réussi.
- Mise en évidence de la pastille de profil sur les pages du compte.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-24 | loc-10-derniere-connexion | front `75d8162` · back `bc00c26` | Affichage de la connexion précédente sur le tableau de bord. |
| 2026-09-24 | loc-12-securite-compte-connecte | front `5a0fe33` · back `0c02894` | Changement de son mot de passe et règle de robustesse commune. Déconnexion : existante, vérifiée. |
| 2026-09-24 | loc-13-mot-de-passe-oublie | front `eda2325` · back `9bd910d` | Réinitialisation d'un mot de passe oublié par email depuis l'écran de connexion. |
| 2026-09-24 | loc-9-modifier-profil | front `153ab65` · back `ddc6c57` | Modification de ses informations personnelles depuis la pastille de profil, email unique sans tenir compte des majuscules, lien vers le changement de mot de passe. |
| 2026-09-24 | loc-14-retirer-mot-de-passe-navigation | front `b0e90c0` | Retrait du lien « Mot de passe » de la barre de navigation : le changement de mot de passe s'ouvre depuis « Mon profil », et la page de mot de passe ramène au profil (« Retour au profil »). |
| 2026-09-29 | loc-22-parking-inscription | front `eefdb88` · back `6f934a5` | Lien « Créer un compte Parking » sur l'écran de connexion ; arrivée après connexion sur l'accueil propre au rôle ; rôle Parking en lecture seule et activation du module sur « Mon profil » ; téléphone obligatoire pour un compte Parking ; écrans de gestion locative, dont la liste des biens, réservés aux propriétaires et locataires. |
