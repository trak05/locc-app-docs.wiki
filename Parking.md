# Parking

> **Statut :** étape 1/6 livrée — inscription au module Parking avec choix du rôle, activation depuis « Mon profil » pour un propriétaire ou un locataire, accueils Parking (encore vides) propres à chaque rôle. Les étapes suivantes sont prévues : publier une place (loc-23), rechercher une place (loc-24), demander une réservation (loc-25), accepter ou refuser une demande (loc-26), suivre le paiement (loc-27).

## Résumé
Le module Parking est une place de marché de places de parking en Tunisie, proposée à côté de la gestion locative, qui reste inchangée. Il met en relation des **loueurs de place** (particuliers ou professionnels qui possèdent une place) et des **voyageurs** qui cherchent une place. Un visiteur peut créer lui-même son compte Parking, sans attendre qu'on le lui crée ; un propriétaire ou un locataire déjà inscrit peut activer le module sur son compte existant.

## Acteurs
- **Visiteur** : crée un compte Parking depuis l'écran de connexion en choisissant son rôle (loueur de place ou voyageur).
- **Loueur de place** : accède à l'espace Parking « Loueur de place » (publication des places et gestion des demandes à venir).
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
1. L'accueil « Espace Parking — Loueur de place » annonce qu'il pourra bientôt publier ses places et gérer les demandes de réservation.
2. L'accueil « Espace Parking — Voyageur » annonce qu'il pourra bientôt rechercher une place et envoyer ses demandes de réservation.
3. Les deux affichent un encart « Bientôt disponible » tant que les étapes suivantes ne sont pas livrées.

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

## Hors périmètre
- Publication de places, recherche, demande de réservation, acceptation ou refus, paiement (étapes loc-23 à loc-27).
- Double rôle Parking, changement de rôle, désactivation du module ; passage d'un compte Parking en propriétaire ou locataire.
- Vérification de l'email, anti-robot, limite de fréquence des inscriptions.
- Suivi des versions des conditions générales (seule la date d'acceptation est conservée) ; texte définitif des mentions légales.
- Messages de doublon distincts pour l'identifiant et l'email ; connexion insensible aux majuscules.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-29 | loc-22-parking-inscription | front `eefdb88` · back `6f934a5` | Création du module Parking (étape 1/6) : inscription publique avec choix du rôle loueur de place / voyageur, activation depuis « Mon profil » pour un propriétaire ou un locataire, accueils Parking vides propres à chaque rôle, cloisonnement entre gestion locative et Parking. |
