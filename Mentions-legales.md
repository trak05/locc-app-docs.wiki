# Mentions légales

## Résumé
L'application publie ses propres mentions légales pour informer tout visiteur sur qui l'édite, qui l'héberge et comment ses données personnelles sont traitées. Elles sont consultables depuis la page de connexion, sans avoir besoin d'être connecté, et répondent aux obligations légales de l'éditeur.

## Acteurs
- **Éditeur de l'application** : fournit le texte des mentions légales ; celui-ci est fixe et ne se modifie pas depuis l'application.
- **Visiteur non connecté** (futur propriétaire ou locataire) : consulte les mentions légales depuis la page de connexion.
- **Propriétaire (OWNER)** et **Locataire (TENANT)** : même accès que tout visiteur, depuis la page de connexion.

## Parcours utilisateur
1. Sur la page de connexion, le visiteur voit le lien « Mentions légales » en bas de page, sur ordinateur comme sur mobile, sans aucune action préalable.
2. Un clic ouvre la page des mentions légales dans le même onglet, sans demande de connexion.
3. Le visiteur lit les rubriques : éditeur de l'application, directeur de la publication, hébergement, contact, données personnelles, puis la date de dernière mise à jour en bas de page.
4. Le lien « Retour à la connexion » le ramène à la page de connexion en un clic ; l'identifiant et le mot de passe qu'il avait déjà saisis sont toujours là (le mot de passe reste masqué). Le bouton retour du navigateur donne le même résultat.

## Règles métier
- Il s'agit des mentions légales de l'application elle-même, pas de celles du bailleur.
- Page publique : aucune connexion n'est demandée pour la consulter.
- Contenu minimal : éditeur (nom ou raison sociale, adresse, e-mail), directeur de la publication, hébergeur (raison sociale, adresse, téléphone), moyen de contact par e-mail, et une section sur les données personnelles.
- Section données personnelles : responsable du traitement (l'éditeur) ; données traitées (identifiant et mot de passe stocké chiffré, civilité, nom, prénom, e-mail, téléphone, date de dernière connexion, biens, baux, paiements, avis d'échéance) ; finalités (gestion locative, authentification, e-mails de réinitialisation du mot de passe et d'avis d'échéance) ; base légale (exécution du contrat, intérêt légitime) ; destinataires (le propriétaire et l'hébergeur, aucune cession à des tiers) ; durée de conservation ; droits d'accès, de rectification, d'effacement, de limitation, d'opposition et de portabilité, exercés via l'e-mail de contact, et possibilité de réclamation auprès de la CNIL.
- Seules des informations strictement nécessaires au fonctionnement sont conservées sur l'appareil du visiteur (session de connexion, date de dernière connexion) : aucun cookie d'audience ni traceur tiers.
- La date de dernière mise à jour du texte est affichée en bas de page.
- La saisie du formulaire de connexion est conservée le temps de l'aller-retour vers les mentions légales, mais pas après un rechargement complet de la page (le mot de passe n'est jamais enregistré durablement).
- Consulter les mentions légales ne change rien au fonctionnement de la connexion.
- Tant que l'éditeur n'a pas fourni le texte définitif, la page affiche un bandeau « Texte provisoire – en attente de validation par l'éditeur » et les informations manquantes sont signalées « À COMPLÉTER » ; le texte définitif est un prérequis à la mise en production publique.
- Texte en français uniquement.

## Hors périmètre
- Bandeau ou gestion du consentement aux cookies.
- Modification du texte depuis l'application.
- Accès depuis les écrans connectés et les autres pages publiques.
- Politique de confidentialité séparée, CGU/CGV, page « Mes données », export ou suppression de ses données en libre-service.
- Traduction et historique des versions du texte.
- Conservation de la saisie de connexion après un rechargement complet de la page.
- Rédaction juridique définitive (elle revient à l'éditeur).

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-28 | loc-16-mentions-legales | front `d478202` | Page publique des mentions légales accessible depuis la page de connexion (texte provisoire en attente de l'éditeur), saisie de connexion conservée pendant l'aller-retour. |
