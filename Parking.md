# Parking

> **Statut :** étape 6/6 livrée — le loueur suit ses locations acceptées dans « Mes locations » et indique si chacune a été payée (étape 6). Rappel des étapes précédentes : inscription au module Parking avec choix du rôle, activation depuis « Mon profil » pour un propriétaire ou un locataire (étape 1), publication, modification et retrait de ses places par le loueur depuis « Mes places » (étape 2), puis recherche d'une place par ville et par dates et consultation de son détail par le voyageur (étape 3), puis demande de réservation d'une place et suivi / annulation de ses demandes dans « Mes réservations » par le voyageur (étape 4). Étape 5 : le loueur consulte les demandes reçues et les accepte, les refuse ou annule une réservation acceptée. Le module est désormais complet pour son périmètre initial.

## Résumé
Le module Parking est une place de marché de places de parking en Tunisie, proposée à côté de la gestion locative, qui reste inchangée. Il met en relation des **loueurs de place** (particuliers ou professionnels qui possèdent une place) et des **voyageurs** qui cherchent une place. Un visiteur peut créer lui-même son compte Parking, sans attendre qu'on le lui crée ; un propriétaire ou un locataire déjà inscrit peut activer le module sur son compte existant.

## Acteurs
- **Visiteur** : crée un compte Parking depuis l'écran de connexion en choisissant son rôle (loueur de place ou voyageur).
- **Loueur de place** : publie, modifie et retire ses places de parking depuis « Mes places » ; retirer une place annule automatiquement ses demandes en attente. Il consulte dans « Demandes reçues » les demandes sur ses places, les accepte ou les refuse, et peut annuler une réservation acceptée avant l'arrivée. Il suit ses locations acceptées dans « Mes locations » et marque chacune comme payée ou non payée.
- **Voyageur** : recherche les places d'une ville pour ses dates d'arrivée et de départ, voit le prix total de son séjour et consulte le détail d'une place (sans son adresse exacte), en demande la réservation, puis suit et annule ses demandes dans « Mes réservations » ; une fois sa demande acceptée, il y découvre l'adresse exacte et le téléphone du loueur.
- **Propriétaire (OWNER)** : peut activer le module Parking depuis « Mon profil » en choisissant un rôle Parking ; sa gestion locative est inchangée.
- **Locataire (TENANT)** : mêmes possibilités que le propriétaire pour l'activation.

## Parcours utilisateur

### Créer un compte Parking
1. Sur l'écran de connexion, le visiteur clique sur « Créer un compte Parking ».
2. Il renseigne son nom, son prénom, son email, son téléphone, un identifiant, un mot de passe (saisi deux fois), choisit son rôle — « Loueur de place (je propose une place) » ou « Voyageur (je cherche une place) » — et accepte les conditions générales d'utilisation (le lien ouvre les mentions légales dans un nouvel onglet).
3. Si une saisie est invalide (champ obligatoire vide, rôle non choisi, conditions non acceptées, email mal formé, téléphone invalide, identifiant contenant un espace, mot de passe trop court, mots de passe différents, identifiant ou email déjà pris), la création est bloquée et un message explique pourquoi. Ses autres saisies sont conservées.
4. Si tout est correct, il est connecté aussitôt, sans confirmation par email, et arrive sur l'accueil Parking de son rôle.
5. Un lien « Déjà un compte ? Se connecter » ramène à l'écran de connexion.

### Activer le module Parking (propriétaire ou locataire)
1. Depuis « Mon profil », un propriétaire ou un locataire qui n'a pas encore de rôle Parking clique sur « Activer le module Parking ».
2. Il choisit son rôle Parking et accepte les conditions générales d'utilisation. Si son téléphone n'est pas renseigné, il doit le saisir.
3. Un texte lui rappelle que son identifiant, son email et son mot de passe restent inchangés.
4. Une fois l'activation validée, le message « Module Parking activé. Retrouvez-le dans la barre de navigation. » s'affiche et une entrée « Parking » apparaît aussitôt dans la barre de navigation, sans recharger l'application. Elle mène à l'accueil Parking de son rôle.
5. Sa gestion locative reste strictement identique.

### Accueil Parking
1. L'accueil du loueur de place est la rubrique « Mes places » (voir ci-dessous).
2. L'accueil « Espace Parking — Voyageur » est la recherche de places (voir « Rechercher une place » ci-dessous).

### Publier, modifier et retirer une place (loueur de place)
1. Le loueur arrive sur « Mes places ». Au départ la liste est vide et un message l'invite à publier sa première place ; ensuite ses places s'affichent, les plus récemment publiées en premier.
2. **Publier** : il renseigne la ville (à choisir dans une liste), le quartier et l'adresse, le type de place (couverte ou non couverte), le prix par jour en dinars tunisiens et, s'il le souhaite, une description. La place apparaît aussitôt dans sa liste et est en ligne dès sa publication.
3. Si une information obligatoire manque ou si le prix n'est pas strictement positif, la publication est bloquée, un message explique pourquoi et ses saisies sont conservées.
4. **Modifier** : il ouvre une place de sa liste ; le formulaire est pré-rempli avec les valeurs actuelles. Après enregistrement, les nouvelles valeurs s'affichent et sont conservées après rechargement.
5. **Retirer** : il retire une place après avoir confirmé ; elle disparaît de sa liste et ses demandes en attente sont annulées (« Annulée — place retirée » côté voyageur). Si la place a une réservation acceptée à venir, le retrait est refusé avec un message.

### Rechercher une place (voyageur)
1. Le voyageur connecté arrive sur « Espace Parking — Voyageur ». Il choisit une ville parmi les 24 chefs-lieux, une date d'arrivée et une date de départ, puis lance la recherche.
2. Si une saisie est invalide (ville ou date manquante, date d'arrivée passée, départ avant l'arrivée, période de plus de 60 jours), la recherche est bloquée, un message explique pourquoi et ses saisies sont conservées.
3. Les résultats indiquent le nombre de places trouvées, la ville, les dates et le nombre de jours. Chaque place montre son quartier, son type, son prix par jour et le prix total du séjour (par exemple « 37,500 DT »), de la moins chère à la plus chère.
4. Si aucune place ne correspond, un message l'invite à essayer une autre ville ou d'autres dates.

### Consulter une place (voyageur)
1. Depuis les résultats, le voyageur ouvre une place : il voit la ville, le quartier, le type, le prix par jour, le prix total (avec le nombre de jours et les dates) et la description (« Aucune description. » si le loueur n'en a pas mis).
2. Une mention lui indique que l'adresse exacte et le téléphone du loueur lui seront communiqués après acceptation de sa demande. Si les dates recherchées chevauchent une réservation déjà acceptée, la place n'apparaît pas dans les résultats. Un bouton « Demander la réservation » lui permet de lancer une demande (voir ci-dessous).
3. Si la place a été retirée entre-temps, le message « Cette place n'est plus disponible. » s'affiche.
4. « Retour aux résultats » (ou le retour du navigateur) ramène à la recherche avec ses critères et ses résultats conservés ; recharger la page redonne le même affichage.

### Demander une réservation (voyageur)
1. Depuis le détail d'une place, le voyageur clique sur « Demander la réservation ».
2. Un récapitulatif s'affiche : ville, quartier, type, dates, nombre de jours, prix total en DT, rappel que le paiement se fait directement auprès du loueur et que l'adresse et le téléphone seront communiqués après acceptation.
3. Il peut renseigner deux informations facultatives : son véhicule et un message au loueur.
4. Il confirme ou abandonne. Après confirmation, il est redirigé vers « Mes réservations » avec un message de confirmation ; sa demande y apparaît à l'état « En attente », paiement « Non payée ».
5. La demande est bloquée avec un message clair si les dates sont invalides (mêmes règles que la recherche), si la place a été retirée entre-temps (« Cette place n'est plus disponible. »), s'il a déjà une demande en attente sur cette place pour une période qui se chevauche, ou s'il n'est pas voyageur.

### Suivre et annuler mes réservations (voyageur)
1. « Mes réservations » est accessible depuis l'en-tête de la recherche ; un lien « Rechercher une place » ramène à la recherche.
2. Chaque demande affiche la ville, le quartier, les dates, le nombre de jours, le prix total figé, son état et l'état du paiement, ainsi que le véhicule et le message saisis (en lecture seule). L'adresse n'est affichée que si la demande est « Acceptée ».
3. Les demandes les plus récentes apparaissent en premier ; tout l'historique est conservé. Si la liste est vide, un message l'invite à rechercher une place.
4. Tant qu'une demande est « En attente » et que la veille de l'arrivée n'est pas dépassée, il peut l'annuler après confirmation ; elle passe à « Annulée par vous ».
5. Si le loueur retire la place entre-temps, la demande en attente passe à « Annulée — place retirée ».
6. Quand le loueur accepte, la demande passe à « Acceptée » et un bloc « Coordonnées du loueur » affiche l'adresse exacte et le téléphone du loueur. S'il refuse ou annule, l'état devient « Refusée » ou « Annulée par le loueur » avec le motif éventuel ; une demande en attente dont l'arrivée est passée devient « Expirée ».
7. Le voyageur ne peut pas annuler lui-même une réservation acceptée : il contacte le loueur.
8. Il voit aussi si chaque réservation est « Payée » ou « Non payée » ; il ne peut pas modifier cet état.

### Traiter les demandes reçues (loueur de place)
1. Depuis « Mes places », le lien « Demandes reçues » ouvre la liste des demandes sur ses seules places ; un lien « Mes places » y ramène.
2. Chaque demande montre la place, les dates, le nombre de jours, le prix total, le nom du voyageur, son véhicule et son message éventuels, l'état de la demande et du paiement, et la date de la demande. Les demandes « En attente » sont regroupées en premier (arrivée la plus proche d'abord), puis l'historique (le plus récent d'abord).
3. **Accepter** : sur une demande en attente, après confirmation. Elle passe à « Acceptée », le téléphone du voyageur devient visible pour le loueur, et les autres demandes en attente qui chevauchent les mêmes dates sur cette place passent automatiquement à « Refusée » (motif : « Une autre demande a été acceptée pour ces dates. »).
4. **Refuser** : sur une demande en attente, après confirmation, avec un motif facultatif (300 caractères au plus) visible du voyageur.
5. **Annuler une réservation acceptée** : avant le jour de l'arrivée, après confirmation, avec un motif facultatif ; le voyageur en est informé dans « Mes réservations » et la place redevient disponible sur ces dates.
6. Si l'action est impossible (dates déjà réservées, demande expirée, demande déjà traitée, demande introuvable), un message clair s'affiche et la liste est rechargée.

### Suivre mes locations et marquer le paiement (loueur de place)
1. Depuis « Mes places », le lien « Mes locations » ouvre la liste de ses réservations acceptées (à venir, en cours et passées), de l'arrivée la plus récente à la plus ancienne ; un lien « Mes places » y ramène.
2. Chaque réservation montre la place, les dates, le nombre de jours, le voyageur (nom et téléphone), le prix total en DT, la période (« À venir », « En cours », « Passée ») et l'état du paiement ; si elle est payée, le moyen et la date du paiement s'affichent.
3. Un filtre « Non payées » n'affiche que les réservations pas encore réglées.
4. **Marquer payée** : sur une réservation non payée, le loueur choisit le moyen de paiement (espèces ou virement) et la date du paiement (aujourd'hui par défaut, jamais dans le futur), puis valide.
5. **Repasser à non payée** : sur une réservation payée, après confirmation, en cas d'erreur ; le moyen et la date sont effacés.
6. Sans réservation acceptée, le message « Vous n'avez aucune réservation acceptée pour le moment. » s'affiche. Si l'action est impossible (réservation plus acceptée, introuvable, date invalide), un message clair s'affiche.
7. Dans « Demandes reçues », le moyen et la date de paiement sont aussi visibles pour une réservation payée.

## Règles métier
- Deux rôles Parking : loueur de place et voyageur. Un compte a **au plus un** rôle Parking.
- Le rôle Parking ne peut pas être changé par l'utilisateur (demande au support) et le module ne peut pas être désactivé.
- Un compte créé par l'inscription Parking n'a accès qu'au module Parking : il ne voit aucune rubrique de gestion locative (biens, locataires, baux, notifications) et ne devient jamais propriétaire ni locataire. S'il tente d'ouvrir un écran de gestion locative par son adresse, il est renvoyé vers son accueil Parking.
- Chaque rôle n'accède qu'à son propre espace Parking : un loueur qui ouvre l'espace voyageur (ou l'inverse) est renvoyé vers son propre accueil.
- Un propriétaire ou un locataire qui active le module garde le même compte (même identifiant, même email, même mot de passe) et cumule sa gestion locative et son rôle Parking. Sans activation, rien ne change pour lui.
- Seuls un propriétaire ou un locataire peuvent activer le module ; un compte déjà doté d'un rôle Parking ne peut pas l'activer une seconde fois (« Le module Parking est déjà activé sur ce compte. »).
- Un compte Parking conserve la déconnexion, « Mon profil », le changement de mot de passe et le mot de passe oublié, comme tout autre compte.
- Pas de vérification de l'email à l'inscription, pas de contrôle anti-robot ; module en français uniquement.
- Acceptation des conditions générales d'utilisation obligatoire à l'inscription comme à l'activation ; la date d'acceptation est conservée.
- Téléphone obligatoire pour tout compte ayant un rôle Parking (inscription, activation s'il manque, et « Mon profil » ensuite) ; les numéros étrangers sont acceptés.
- Identifiant sans espace, 50 caractères au plus. Mot de passe d'au moins 8 caractères (règle de robustesse commune, voir [[Compte et connexion|Compte-et-connexion]]).
- Identifiant et email doivent être uniques **sans tenir compte des majuscules** ; en cas de doublon, un message unique s'affiche : « Cet identifiant ou cet email est déjà utilisé. » La connexion, elle, reste sensible aux majuscules de l'identifiant.
- La liste des biens est désormais réservée aux propriétaires et aux locataires : un compte Parking seul n'y a pas accès.

### Places de parking
- Place de marché en Tunisie, pour de la location courte durée à la journée. Seul le loueur de place publie des places ; aucune commission n'est prélevée.
- Ville à choisir dans une liste fermée : les 24 chefs-lieux de gouvernorat de Tunisie. Le quartier et l'adresse sont libres ; une saisie faite uniquement d'espaces est refusée.
- Type de place : couverte ou non couverte. Une place accueille un seul véhicule.
- Un seul prix par jour, en dinars tunisiens, strictement positif ; les millimes sont acceptés (3 décimales au plus) et le prix s'affiche sous la forme « 12,500 DT ».
- Description facultative, 1 000 caractères au plus. Pas de photos.
- L'adresse exacte n'est visible que par le loueur : elle n'est communiquée au voyageur qu'après acceptation de sa réservation (la recherche et le détail ne montrent que la ville et le quartier).
- Une place est visible dès sa publication, sans modération. Pas de suspension temporaire ni de dates bloquées.
- Modifier le prix ne change pas les réservations déjà demandées (le prix est figé au moment de la demande) ; aucun avertissement n'est affiché lors de la modification.
- Pas de limite du nombre de places par loueur ; plusieurs places peuvent partager la même adresse.
- Le retrait est définitif : une place retirée ne peut pas être restaurée, n'apparaît plus nulle part et ne sera jamais proposée en recherche, mais son historique est conservé. Le retrait est refusé si la place a une réservation acceptée à venir ; il reste permis si elle n'a que des demandes en attente, qui passent alors à « Annulée — place retirée ».
- Un loueur ne voit, ne modifie et ne retire que ses propres places ; les places d'un autre loueur lui sont inaccessibles comme si elles n'existaient pas.

### Recherche de places
- La recherche et le détail d'une place sont réservés au voyageur connecté (compte Parking voyageur, ou propriétaire / locataire ayant activé le rôle voyageur). Un visiteur non connecté est renvoyé vers la connexion ; un loueur est renvoyé vers « Mes places ».
- Recherche par ville uniquement, avec une date d'arrivée et une date de départ ; pas de filtre (type, prix), pas de pagination.
- Les jours d'arrivée et de départ sont inclus : du 1er au 3, le séjour compte 3 jours ; arrivée et départ le même jour = 1 jour. Réserver pour le jour même est possible.
- Période de 60 jours au plus ; aucune limite sur l'éloignement de la date d'arrivée.
- « Aujourd'hui » s'entend à l'heure de Tunisie : une date d'arrivée antérieure est refusée.
- Prix total = prix par jour × nombre de jours, en dinars tunisiens, sans commission.
- Tri unique : prix par jour croissant ; à prix égal, la place la plus récemment publiée d'abord.
- Ni l'adresse exacte, ni le téléphone du loueur ne sont montrés au voyageur dans la recherche et le détail ; ils ne lui sont communiqués qu'après acceptation de sa demande, dans « Mes réservations ».
- Une place « disponible » est une place publiée et non retirée dans la ville choisie, sans réservation acceptée qui chevauche les dates recherchées. Une demande seulement en attente ne bloque jamais une place.
- Une place retirée n'apparaît plus dans les résultats ; ouverte pendant sa consultation, elle affiche « Cette place n'est plus disponible. » (pas de rafraîchissement automatique d'un détail déjà affiché).

### Demandes de réservation
- Seul un voyageur connecté peut demander une réservation ; il ne voit que ses propres demandes (celles d'un autre voyageur lui sont inaccessibles comme si elles n'existaient pas).
- Mêmes règles de dates que la recherche : jours inclus, 60 jours maximum, arrivée au plus tôt aujourd'hui (heure de Tunisie). Prix en DT sans commission ; le paiement se fait hors application, directement au loueur.
- Le prix par jour, le nombre de jours et le prix total sont figés au moment de la demande : une modification ultérieure du prix de la place ne les change pas.
- Pas de doublon : un même voyageur ne peut pas avoir deux demandes en attente sur la même place pour des périodes qui se chevauchent. Des voyageurs différents, ou des places différentes, restent autorisés.
- Une demande en attente ne bloque jamais la place : d'autres voyageurs peuvent la demander sur les mêmes dates.
- Véhicule facultatif (50 caractères au plus), message au loueur facultatif (500 caractères au plus).
- États visibles par le voyageur : « En attente », « Acceptée », « Refusée », « Expirée », « Annulée par vous », « Annulée par le loueur », « Annulée — place retirée ». Paiement « Non payée » tant que le loueur ne l'a pas marqué « Payée ».
- Annulation gratuite par le voyageur d'une demande en attente jusqu'à la veille de l'arrivée, à l'heure de Tunisie ; le jour de l'arrivée ou après, elle n'est plus possible (le voyageur contacte le loueur). Une demande faite pour le jour même n'est donc jamais annulable.
- Une demande en attente dont la date d'arrivée est passée devient « Expirée » (constaté à l'ouverture des listes et à chaque action du loueur, sans traitement planifié) ; accepter reste possible le jour même de l'arrivée.
- Les dates d'une demande ne sont pas modifiables : il faut l'annuler et en refaire une.
- Quand le loueur retire une place, toutes ses demandes en attente passent aussitôt à « Annulée — place retirée » ; le retrait reste refusé si la place a une réservation acceptée à venir.
- Aucune notification n'est envoyée (ni au loueur ni au voyageur) : chacun consulte ses écrans.

### Traitement des demandes par le loueur
- Seul le loueur de place traite les demandes, et uniquement celles de ses propres places ; une demande d'un autre loueur lui est inaccessible comme si elle n'existait pas. Les autres rôles n'ont aucun accès.
- Le Parking est une place de marché : le paiement se fait hors application, directement auprès du loueur ; l'application enregistre seulement l'état payé / non payé (voir « Suivi du paiement »).
- Pas de réservation instantanée : chaque demande doit être acceptée par le loueur.
- Accepter n'est possible que sur une demande en attente dont l'arrivée n'est pas passée, et jamais si la période chevauche une réservation déjà acceptée de la même place (y compris en cas d'acceptations simultanées : une seule aboutit). Une demande simplement adjacente n'est pas concernée.
- À l'acceptation, les autres demandes en attente qui chevauchent passent automatiquement à « Refusée » avec un motif explicatif.
- Refuser n'est possible que sur une demande en attente ; le motif est facultatif, 300 caractères au plus, visible du voyageur.
- Le loueur peut annuler une réservation acceptée strictement avant le jour de l'arrivée, après confirmation ; motif facultatif ; la place redevient disponible.
- Confidentialité des coordonnées : l'adresse exacte et le téléphone du loueur ne sont visibles du voyageur qu'une fois la demande acceptée ; le téléphone du voyageur n'est visible du loueur qu'une fois acceptée (jamais avant, jamais l'email).
- Le retrait d'une place ayant une réservation acceptée à venir reste refusé.

### Suivi du paiement
- Le paiement se fait hors application, directement auprès du loueur (espèces ou virement) ; l'application enregistre seulement l'état « Payée » / « Non payée ». Montants en dinars tunisiens, sans commission.
- Toute réservation acceptée est « Non payée » tant que le loueur ne l'a pas marquée « Payée ».
- Seul le loueur de la place change l'état de paiement ; le voyageur le consulte sans pouvoir le modifier. Une réservation d'un autre loueur lui est inaccessible comme si elle n'existait pas.
- Seule une réservation acceptée peut changer d'état de paiement : en attente, refusée, expirée ou annulée, l'action est refusée avec un message.
- Moyen de paiement obligatoire (espèces ou virement) ; date de paiement obligatoire, au plus tard aujourd'hui (heure de Tunisie).
- Marquer « Payée » une réservation déjà payée est permis (moyen et date remplacés) ; repasser à « Non payée » efface le moyen et la date.
- Le montant concerné est toujours le prix total figé de la réservation ; pas d'acompte.
- « Mes locations » ne liste que les réservations acceptées. La période se calcule à l'heure de Tunisie : à venir avant l'arrivée, passée après le départ, en cours entre les deux (jours inclus).
- Une réservation payée puis annulée garde son état « Payée », son moyen et sa date ; elle disparaît de « Mes locations » mais reste dans l'historique de « Demandes reçues ».

## Hors périmètre
- Acompte ou paiement partiel, montant encaissé différent du prix total ; reçu téléchargeable ; totaux encaissés et statistiques du loueur ; déclaration de paiement par le voyageur ; notification au voyageur ; remboursement dans l'application ; historique des changements d'état ; moyens de paiement autres qu'espèces et virement ; filtre côté serveur et pagination.
- Annulation par le voyageur d'une réservation acceptée ; délai maximum de réponse du loueur ; motif obligatoire ; modification des dates ; filtres, pagination et archivage des demandes reçues ; badge de compteur de demandes.
- Modification des dates d'une demande ; messagerie avec le loueur ; notifications (email ou dans l'application) ; archivage des demandes.
- Filtres de recherche (type, prix), autres tris, carte, pagination ; recherche sans ville, sur plusieurs villes ou par quartier ; accès à la recherche sans être connecté.
- Limite sur l'éloignement de la date d'arrivée ; rafraîchissement automatique d'un détail ouvert.
- Photos des places, modération avant mise en ligne, suspension temporaire d'une place, dates bloquées ou calendrier de disponibilité.
- Plusieurs tarifs (à l'heure, à la semaine, au mois) ; commission de la plateforme.
- Restauration d'une place retirée.
- Double rôle Parking, changement de rôle, désactivation du module ; passage d'un compte Parking en propriétaire ou locataire.
- Vérification de l'email, anti-robot, limite de fréquence des inscriptions.
- Suivi des versions des conditions générales (seule la date d'acceptation est conservée) ; texte définitif des mentions légales.
- Messages de doublon distincts pour l'identifiant et l'email ; connexion insensible aux majuscules.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-29 | loc-22-parking-inscription | front `eefdb88` · back `6f934a5` | Création du module Parking (étape 1/6) : inscription publique avec choix du rôle loueur de place / voyageur, activation depuis « Mon profil » pour un propriétaire ou un locataire, accueils Parking vides propres à chaque rôle, cloisonnement entre gestion locative et Parking. |
| 2026-09-29 | loc-23-parking-publier-place | front `7f9c94b`, `7494dfe` · back `e09c7f9` | Étape 2/6 : l'accueil du loueur devient « Mes places » ; publication, modification et retrait définitif de ses places (ville parmi les 24 chefs-lieux, quartier, adresse cachée aux voyageurs jusqu'à acceptation, couverte ou non, prix par jour en DT avec millimes, description facultative), sans photos ni modération. |
| 2026-09-29 | loc-24-parking-rechercher-place | front `acce5b4` · back `3edab75` | Étape 3/6 : l'accueil voyageur devient la recherche de places par ville et par dates (jours inclus, 60 jours maximum, aujourd'hui à l'heure de Tunisie), avec prix total, tri par prix puis la plus récente, et détail d'une place sans adresse ni téléphone du loueur ; « disponible » = publiée et non retirée, l'exclusion des places réservées viendra avec loc-26. |
| 2026-09-29 | loc-25-parking-demander-reservation | front `0ef2682` · back `2c45cae` | Étape 4/6 : le voyageur demande la réservation d'une place depuis son détail (récapitulatif, véhicule et message facultatifs, prix figé, pas de doublon en attente sur la même place pour des dates qui se chevauchent) et suit ses demandes dans « Mes réservations » (En attente, Annulée par vous, Annulée — place retirée ; paiement « Non payé ») ; annulation jusqu'à la veille de l'arrivée à l'heure de Tunisie ; le retrait d'une place par le loueur annule ses demandes en attente. |
| 2026-09-30 | loc-26-parking-accepter-refuser | front `019cd81` · back `5101895` | Étape 5/6 : rubrique « Demandes reçues » du loueur (en attente d'abord, puis historique) ; acceptation, refus avec motif facultatif et annulation d'une réservation acceptée avant l'arrivée ; refus automatique des demandes chevauchantes, aucune double acceptation ; place exclue de la recherche sur les dates acceptées ; expiration des demandes dont l'arrivée est passée ; adresse et téléphone du loueur visibles du voyageur, et téléphone du voyageur visible du loueur, seulement après acceptation. |
| 2026-10-01 | loc-27-parking-suivi-paiement | front `48ac525` · back `4d2b79e` | Étape 6/6 : rubrique « Mes locations » du loueur (réservations acceptées à venir, en cours et passées, filtre « Non payées ») ; marquage « Payée » avec moyen (espèces ou virement) et date (pas dans le futur), retour possible à « Non payée » ; seul le loueur modifie, le voyageur voit l'état dans « Mes réservations » ; paiement hors application, sans commission ; une réservation payée puis annulée garde son état. |
