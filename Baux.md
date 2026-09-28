# Baux

## Résumé
Un bail relie un bien à un locataire pour une période donnée, avec un loyer et un dépôt de garantie. Le propriétaire consulte la liste de ses baux, en crée de nouveaux, et peut modifier ou supprimer un bail existant pour corriger une erreur de saisie ou retirer un bail qui n'a plus lieu d'être, sans intervention technique.

## Acteurs
- **Propriétaire (OWNER)** : consulte la liste des baux, crée, modifie et supprime un bail.
- **Locataire (TENANT)** : n'a accès à aucune action sur les baux (ni création, ni modification, ni suppression) ; la page Baux reste réservée au propriétaire.

## Parcours utilisateur
1. **Création** : le propriétaire ouvre la page Baux, clique sur « Ajouter un bail », renseigne le bail (bien concerné, locataire, dates, loyer, dépôt de garantie) et valide. Le nouveau bail apparaît dans la liste.
2. **Modification** : sur la ligne d'un bail, le propriétaire choisit « Modifier ». Le bail s'ouvre pré-rempli ; le bien et le locataire sont affichés sans pouvoir être changés. Il ajuste les dates, le loyer ou le dépôt de garantie et valide. Les nouvelles valeurs apparaissent dans la liste et sont conservées après rechargement.
3. **Suppression** : sur la ligne d'un bail, le propriétaire choisit « Supprimer ». Une confirmation lui rappelle le bien et le locataire concernés. S'il annule, rien n'est supprimé ; s'il confirme, le bail disparaît de la liste et le taux d'occupation ainsi que la vue d'ensemble des paiements sont mis à jour.
4. **Paiements d'un bail** : sur la ligne d'un bail, le propriétaire clique sur l'icône billet (infobulle « Voir les paiements de ce bail ») et arrive sur l'historique des paiements de ce bail. Sur chaque ligne, les actions se présentent dans l'ordre Paiements, Modifier, Supprimer, toutes sous forme d'icônes.

## Règles métier
- La création, la modification et la suppression d'un bail se font depuis l'application, sans intervention technique.
- Contrôles appliqués à la création comme à la modification :
  - la date de début, le loyer et le dépôt de garantie sont obligatoires ; la date de fin est facultative (sans date de fin, le bail est à durée indéterminée) ;
  - la date de fin ne peut pas précéder la date de début (une date de fin égale à la date de début est acceptée) ;
  - le loyer et le dépôt de garantie doivent être positifs ;
  - un bien ne peut pas être loué sur deux périodes qui se chevauchent ; en modification, le bail modifié n'est pas comparé à lui-même.
  - En cas d'erreur, un message clair est affiché et le bail reste inchangé.
- Modification :
  - seuls les dates, le loyer et le dépôt de garantie sont modifiables ; le bien et le locataire d'un bail sont fixes ;
  - la date de début peut être déplacée même si des paiements ont déjà été enregistrés ;
  - une modification ne touche ni les paiements, ni les reçus, ni les avis d'échéance déjà émis ; seul l'échéancier des loyers à venir suit les nouvelles dates et le nouveau loyer ;
  - les avis d'échéance émis pour des périodes situées au-delà d'une date de fin raccourcie sont conservés ;
  - le locataire n'est pas notifié de la modification.
- Suppression :
  - elle demande toujours une confirmation préalable ;
  - elle est refusée, avec un message explicatif, dès que le bail a au moins un paiement (et donc un reçu) ou un avis d'échéance ; le bail reste alors dans la liste ;
  - elle est définitive : un bail supprimé ne peut pas être récupéré ;
  - le bien est libéré immédiatement et peut faire l'objet d'un nouveau bail ;
  - le locataire n'est pas notifié de la suppression.
- Limite connue : un avis d'échéance passé est régénéré avec le loyer actuel du bail ; après un changement de loyer, retélécharger un ancien avis affiche le nouveau montant.

## Hors périmètre
- Archivage ou suppression logique d'un bail, historique des modifications d'un bail.
- Changement du bien ou du locataire d'un bail existant.
- Suppression en cascade des paiements, reçus ou avis d'un bail, ou purge des avis hors de la nouvelle période.
- Notification du locataire lors d'une modification ou d'une suppression.
- Consultation de ses baux par le locataire.
- Conservation du montant d'origine dans un avis d'échéance après un changement de loyer.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-17 | ajouter-un-bail | reprise | Création d'un bail depuis la page Baux. |
| 2026-09-28 | loc-19-modifier-supprimer-bail | front `f58f4ca` · back `0da2a49` | Modification d'un bail (dates, loyer, dépôt ; bien et locataire fixes) et suppression définitive après confirmation, refusée si le bail a des paiements ou des avis d'échéance. Chevauchement de périodes sur un même bien refusé. |
| 2026-09-28 | loc-20-icone-paiements-baux | front `87c5190` | L'accès aux paiements d'un bail depuis la liste devient une icône billet avec infobulle « Voir les paiements de ce bail », placée avant Modifier et Supprimer. |
