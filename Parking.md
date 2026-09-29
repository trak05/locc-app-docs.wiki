# Parking

> **Statut :** étape 2/6 livrée — inscription au module Parking avec choix du rôle, activation depuis « Mon profil » pour un propriétaire ou un locataire (étape 1), puis publication, modification et retrait de ses places par le loueur depuis « Mes places » (étape 2). L'accueil voyageur reste vide pour l'instant. Les étapes suivantes sont prévues : rechercher une place (loc-24), demander une réservation (loc-25), accepter ou refuser une demande (loc-26), suivre le paiement (loc-27).

## Résumé
Le module Parking est une place de marché de places de parking en Tunisie, proposée à côté de la gestion locative, qui reste inchangée. Il met en relation des **loueurs de place** (particuliers ou professionnels qui possèdent une place) et des **voyageurs** qui cherchent une place. Un visiteur peut créer lui-même son compte Parking, sans attendre qu'on le lui crée ; un propriétaire ou un locataire déjà inscrit peut activer le module sur son compte existant.

## Acteurs
- **Visiteur** : crée un compte Parking depuis l'écran de connexion en choisissant son rôle (loueur de place ou voyageur).
- **Loueur de place** : publie, modifie et retire ses places de parking depuis « Mes places » ; la gestion des demandes de réservation est à venir.
- **Voyageur** : accède à l'espace Parking « Voyageur » (recherche et demandes de réservation à venir).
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
2. L'accueil « Espace Parking — Voyageur » annonce qu'il pourra bientôt rechercher une place et envoyer ses demandes de réservation, avec un encart « Bientôt disponible » tant que les étapes suivantes ne sont pas livrées.

### Publier, modifier et retirer une place (loueur de place)
1. Le loueur arrive sur « Mes places ». Au départ la liste est vide et un message l'invite à publier sa première place ; ensuite ses places s'affichent, les plus récemment publiées en premier.
2. **Publier** : il renseigne la ville (à choisir dans une liste), le quartier et l'adresse, le type de place (couverte ou non couverte), le prix par jour en dinars tunisiens et, s'il le souhaite, une description. La place apparaît aussitôt dans sa liste et est en ligne dès sa publication.
3. Si une information obligatoire manque ou si le prix n'est pas strictement positif, la publication est bloquée, un message explique pourquoi et ses saisies sont conservées.
4. **Modifier** : il ouvre une place de sa liste ; le formulaire est pré-rempli avec les valeurs actuelles. Après enregistrement, les nouvelles valeurs s'affichent et sont conservées après rechargement.
5. **Retirer** : il retire une place après avoir confirmé ; elle disparaît de sa liste. Si la place a une réservation acceptée à venir, le retrait est refusé avec un message (cas qui ne pourra se produire qu'une fois les réservations livrées).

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
- L'adresse exacte n'est visible que par le loueur : elle ne sera communiquée au voyageur qu'après acceptation de sa réservation (la recherche ne montrera que la ville et le quartier).
- Une place est visible dès sa publication, sans modération. Pas de suspension temporaire ni de dates bloquées.
- Modifier le prix ne change pas les réservations déjà demandées (le prix est figé au moment de la demande) ; aucun avertissement n'est affiché lors de la modification.
- Pas de limite du nombre de places par loueur ; plusieurs places peuvent partager la même adresse.
- Le retrait est définitif : une place retirée ne peut pas être restaurée, n'apparaît plus nulle part et ne sera jamais proposée en recherche, mais son historique est conservé. Le retrait est refusé si la place a une réservation acceptée à venir ; il reste permis si elle n'a que des demandes en attente, qui seront alors annulées (règle finalisée avec les réservations).
- Un loueur ne voit, ne modifie et ne retire que ses propres places ; les places d'un autre loueur lui sont inaccessibles comme si elles n'existaient pas.

## Hors périmètre
- Recherche de places, demande de réservation, acceptation ou refus, paiement (étapes loc-24 à loc-27).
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
