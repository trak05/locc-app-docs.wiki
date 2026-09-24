# Compte et connexion

> **Statut : en revue (PR ouverte, pas encore sur develop).** Les trois évolutions décrites sur cette page (dernière connexion, changement de mot de passe, mot de passe oublié) sont développées mais pas encore livrées.

## Résumé
Ce domaine couvre l'accès de chaque utilisateur à son propre compte : se connecter, se déconnecter, repérer une connexion qu'il n'a pas faite lui-même, changer son mot de passe et en définir un nouveau s'il l'a oublié. Il concerne de la même façon le propriétaire et le locataire, chacun n'agissant que sur son propre compte.

## Acteurs
- **Propriétaire (OWNER)** : voit sa connexion précédente, change son mot de passe, se déconnecte, réinitialise son mot de passe oublié.
- **Locataire (TENANT)** : mêmes possibilités, uniquement pour son propre compte.

## Parcours utilisateur

### Voir sa connexion précédente (en revue : PR ouverte, pas encore sur develop)
1. L'utilisateur se connecte avec son identifiant et son mot de passe.
2. Son tableau de bord affiche « Dernière connexion : le JJ/MM/AAAA à HHhMM », c'est-à-dire la date de sa connexion **précédente**, pas celle en cours.
3. Lors de sa toute première connexion, le tableau de bord affiche « Première connexion ».

### Changer son mot de passe (en revue : PR ouverte, pas encore sur develop)
1. Depuis la barre de navigation, l'utilisateur connecté clique sur « Mot de passe » (entre sa pastille et « Déconnexion »). Une page dédiée s'ouvre, distincte de ses informations personnelles.
2. Il saisit son mot de passe actuel, puis deux fois le nouveau.
3. En cas d'erreur, un message précise laquelle : mot de passe actuel incorrect, saisies différentes, ou règle de robustesse non respectée.
4. Si tout est correct, un message confirme le changement et le formulaire est vidé. Il reste connecté sur cet appareil.

### Se déconnecter
1. Depuis n'importe quel écran, l'utilisateur clique sur « Déconnexion ».
2. Il revient à l'écran de connexion. Un retour arrière ou un lien direct ne rouvre aucun écran protégé.

### Mot de passe oublié (en revue : PR ouverte, pas encore sur develop)
1. Sur l'écran de connexion, sans être connecté, l'utilisateur clique sur « Mot de passe oublié ? ».
2. Il saisit son identifiant **ou** son email et valide.
3. Un message s'affiche, identique que le compte existe ou non. Il invite, si rien n'arrive, à vérifier les courriers indésirables ou à contacter son propriétaire.
4. S'il existe un compte, un email est envoyé à l'adresse de ses informations personnelles. Il contient un lien de réinitialisation et rappelle son identifiant.
5. En suivant le lien, il saisit deux fois son nouveau mot de passe.
6. Une fois le mot de passe enregistré, il revient à l'écran de connexion avec un message de confirmation. Il n'est pas connecté automatiquement. Un email de confirmation lui est aussi envoyé.
7. Si le lien est refusé (déjà utilisé, expiré ou remplacé par une demande plus récente), un message l'invite à refaire une demande, avec un lien pour le faire.

## Règles métier

### Dernière connexion (en revue : PR ouverte, pas encore sur develop)
- Seule une connexion réussie (identifiant et mot de passe saisis) compte. Une tentative avec un mauvais mot de passe ne change rien.
- Rouvrir l'application alors qu'on est encore connecté ne compte pas comme une connexion.
- Une seule date est conservée, sans historique : chaque connexion remplace la précédente.
- « Connexion précédente » = la dernière connexion réussie, tous appareils confondus, au moment où l'on se connecte. La date affichée ne change plus pendant la session.
- Affichage au format français (JJ/MM/AAAA, HHhMM, 24 h), dans le fuseau horaire de l'appareil de l'utilisateur.
- Chacun ne voit que sa propre date, y compris le propriétaire vis-à-vis de ses locataires.
- L'information n'apparaît que sur le tableau de bord.
- Comptes existants : ils verront « Première connexion » à leur prochaine connexion. Pour une session ouverte avant la mise en service, la ligne est masquée jusqu'à la prochaine connexion.

### Règle de robustesse du mot de passe (en revue : PR ouverte, pas encore sur develop)
- Commune au changement de mot de passe et au mot de passe oublié.
- Au moins 8 caractères, sans exigence de chiffre ni de caractère spécial. Les espaces comptent dans la longueur.
- Longueur maximale technique d'environ 72 caractères.
- Lors d'un changement de mot de passe, le nouveau doit être différent de l'actuel. Cette règle ne s'applique pas au mot de passe oublié.
- La règle ne s'applique qu'aux nouveaux mots de passe : les mots de passe existants plus courts restent valides, sans changement forcé.

### Changement de mot de passe (en revue : PR ouverte, pas encore sur develop)
- Un utilisateur ne peut changer que son propre mot de passe, et doit fournir son mot de passe actuel.
- Après le changement, l'ancien mot de passe est refusé et le nouveau accepté.
- Les autres appareils déjà connectés ne sont pas déconnectés : leur accès reste valable 24 h au plus.
- Aucune limite de tentatives, aucun email de notification : le message à l'écran suffit.

### Déconnexion
- Disponible sur tous les écrans de l'application une fois connecté (fonction existante, vérifiée dans le cadre de loc-12).

### Mot de passe oublié (en revue : PR ouverte, pas encore sur develop)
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

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-24 | loc-10-derniere-connexion | front `75d8162` · back `bc00c26` | *En revue (PR ouverte, pas encore sur develop).* Affichage de la connexion précédente sur le tableau de bord. |
| 2026-09-24 | loc-12-securite-compte-connecte | front `5a0fe33` · back `0c02894` | *En revue (PR ouverte, pas encore sur develop).* Changement de son mot de passe et règle de robustesse commune. Déconnexion : existante, vérifiée. |
| 2026-09-24 | loc-13-mot-de-passe-oublie | front `eda2325` · back `9bd910d` | *En revue (PR ouverte, pas encore sur develop).* Réinitialisation d'un mot de passe oublié par email depuis l'écran de connexion. |
