# Paiements et reçus

## Résumé
Ce domaine couvre l'historique des paiements de loyer et la production de reçus. Pour chaque paiement enregistré, l'utilisateur peut obtenir un reçu PDF reprenant le bien, le locataire, la période et le montant.

## Acteurs
- **Propriétaire (OWNER)** : consulte l'historique des paiements et télécharge le reçu d'un paiement.
- **Locataire (TENANT)** : consulte l'historique de ses paiements et télécharge ses reçus.

## Parcours utilisateur
1. L'utilisateur consulte l'historique des paiements.
2. Sur un paiement, il demande le reçu.
3. Un reçu PDF est généré et téléchargé.

## Règles métier
- Un reçu est généré pour un seul paiement à la fois.
- Le reçu mentionne le bien, le locataire, la période et le montant.
- La mise en page du reçu est simple et lisible, sans personnalisation (pas de logo ni de couleurs spécifiques).
- Les paiements ne figurent pas dans la barre de navigation. On y accède par les chemins existants : l'icône billet de la ligne d'un bail dans la liste des baux, dont l'infobulle indique « Voir les paiements de ce bail » (historique des paiements du bail, où l'on enregistre, modifie ou annule un paiement) et, pour le propriétaire, le lien « Voir le détail » du tableau de bord vers la vue d'ensemble des paiements, affiché uniquement lorsque des avis d'échéance ont été générés récemment.
- La vue d'ensemble des paiements reste ouverte au propriétaire par son adresse directe (par exemple depuis un favori) ; elle n'est pas accessible au locataire.
- Les paiements et reçus d'un bail ne sont jamais modifiés par une modification du bail (dates, loyer, dépôt) ; seul l'échéancier des loyers à venir suit. Un bail qui a au moins un paiement ne peut pas être supprimé, ce qui préserve ses paiements et ses reçus.

## Hors périmètre
- Génération en masse (tous les reçus d'un bail en une fois).
- Envoi du reçu par email.
- Personnalisation visuelle poussée du reçu (logo, couleurs).
- Raccourci permanent vers la vue d'ensemble des paiements (tableau de bord, notifications…).

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-21 | loc-5-recu-paiement-pdf | reprise | Reçu PDF téléchargeable pour un paiement de l'historique. |
| 2026-09-28 | loc-18-retirer-paiements-navbar | front `1f3a75c` | Plus d'entrée « Paiements » dans la barre de navigation : les écrans de paiements restent accessibles depuis un bail, le tableau de bord ou par adresse directe. |
| 2026-09-28 | loc-19-modifier-supprimer-bail | front `f58f4ca` · back `0da2a49` | Paiements et reçus préservés : une modification de bail ne les touche pas, et un bail avec paiements ne peut pas être supprimé. |
| 2026-09-28 | loc-20-icone-paiements-baux | front `87c5190` | Depuis la liste des baux, les paiements d'un bail s'ouvrent par une icône billet (infobulle « Voir les paiements de ce bail ») au lieu du lien texte « Paiements ». |
