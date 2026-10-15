# loc-app — Documentation métier

**loc-app** est une application de gestion locative d'un ou plusieurs appartements. Elle permet au propriétaire de suivre ses biens, ses locataires, ses baux et les loyers associés, et au locataire de consulter les documents qui le concernent.

## Rôles

- **Propriétaire (OWNER)** : gère les biens, les locataires et les baux, suit les loyers, génère les documents (reçus, avis d'échéance) et reçoit les notifications.
- **Locataire (TENANT)** : consulte et télécharge les documents relatifs à ses propres loyers.
- **Loueur de place / Voyageur (module Parking)** : rôles du module [[Parking|Parking]], place de marché de places de parking en Tunisie ; obtenus par l'inscription Parking ou par activation du module depuis « Mon profil » (un seul rôle Parking par compte).

## Domaines documentés

| Domaine | Page | Specs couvertes | Dernière mise à jour |
|---|---|---|---|
| Baux | [[Baux|Baux]] | ajouter-un-bail, loc-19-modifier-supprimer-bail, loc-20-icone-paiements-baux, loc-37-baux-etat-vide | 2026-10-16 |
| Paiements et reçus | [[Paiements et reçus|Paiements-et-recus]] | loc-5-recu-paiement-pdf, loc-18-retirer-paiements-navbar, loc-19-modifier-supprimer-bail, loc-20-icone-paiements-baux | 2026-09-28 |
| Avis d'échéance | [[Avis d'échéance|Avis-d-echeance]] | loc-6-avis-echeance, loc-7-avis-echeance-enrichi, loc-8-notification-avis-echeance | 2026-09-23 |
| Compte et connexion | [[Compte et connexion|Compte-et-connexion]] | loc-10-derniere-connexion, loc-12-securite-compte-connecte, loc-13-mot-de-passe-oublie, loc-9-modifier-profil, loc-14-retirer-mot-de-passe-navigation, loc-22-parking-inscription | 2026-09-29 |
| Taux d'occupation | [[Taux d'occupation|Taux-d-occupation]] | loc-11-taux-occupation | 2026-09-24 |
| Mentions légales | [[Mentions légales|Mentions-legales]] | loc-16-mentions-legales | 2026-09-28 |
| Navigation | [[Navigation|Navigation]] | loc-17-logo-retour-accueil, loc-18-retirer-paiements-navbar, loc-22-parking-inscription, loc-30-role-barre-navigation, loc-32-nom-adservio-barre-navigation, loc-33-adservio-bleu | 2026-10-01 |
| Parking | [[Parking|Parking]] | loc-22-parking-inscription, loc-23-parking-publier-place, loc-24-parking-rechercher-place, loc-25-parking-demander-reservation, loc-26-parking-accepter-refuser, loc-27-parking-suivi-paiement | 2026-10-01 |
| Installation et mise à jour | [[Installation et mise à jour|Installation-et-mise-a-jour]] | loc-21-deploiement-docker-vm | 2026-09-28 |

## Évolutions sans impact métier

Les évolutions purement visuelles (sans règle métier) ne font pas l'objet d'une page : bouton « Ajouter » restylé (bouton-ajouter-style), passé en rouge (bouton-ajouter-rouge), puis revenu à sa couleur verte d'origine (loc-4-bouton-ajouter-vert).
