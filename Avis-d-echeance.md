# Avis d'échéance

## Résumé
L'avis d'échéance est un document PDF formel qui informe un locataire du montant attendu pour un loyer non payé (à échoir ou en retard), afin de le lui transmettre et de le relancer si nécessaire. Le propriétaire peut le générer manuellement, et l'application le génère aussi automatiquement chaque mois pour les loyers impayés. Chaque avis généré est inscrit dans un historique par bail, et le propriétaire reçoit une notification en temps réel.

## Acteurs
- **Propriétaire (OWNER)** : génère les avis manuellement, consulte l'historique des avis par bail, est informé des avis générés automatiquement et reçoit une notification pour chaque nouvel avis.
- **Locataire (TENANT)** : consulte et télécharge uniquement les avis de ses propres loyers. Il ne reçoit aucune notification.

## Parcours utilisateur
1. **Génération manuelle** : depuis l'écran de suivi des loyers d'une location, le propriétaire clique sur « Avis » pour un loyer en attente ou en retard. Le PDF est généré et téléchargé, et l'avis est ajouté à l'historique du bail comme avis manuel.
2. **Génération automatique** : chaque 1er du mois à 8h, sans action du propriétaire, l'application produit un avis pour chaque bail actif dont le loyer du mois courant n'est pas payé. Ces avis sont ajoutés à l'historique comme avis automatiques.
3. **Information du propriétaire** : au prochain chargement de l'application, un bandeau du tableau de bord signale les avis générés automatiquement.
4. **Notification** : à chaque nouvel avis, manuel ou automatique, une notification arrive en temps réel dans la cloche de la barre de navigation. La cloche affiche le nombre de notifications non lues. Chaque notification indique le bail ou le locataire concerné et la date de génération. Ouvrir la liste de la cloche marque comme lues toutes les notifications affichées.
5. **Historique** : pour chaque bail, le propriétaire consulte la liste des avis déjà générés et peut retélécharger le document.
6. **Locataire** : le locataire télécharge l'avis de son propre loyer.

## Règles métier
- Un avis ne peut être généré que pour un loyer « en attente » ou « en retard ». La génération est refusée si le loyer de la période est déjà payé.
- La génération est possible dès que la période figure dans l'échéancier des loyers (jusqu'au mois courant), pas au-delà.
- Contenu du document (une page A4 portrait) :
  - un titre indiquant le bien et le mois de l'échéance (« Avis d'échéance — [Nom du bien] — [Mois Année] ») ;
  - un bloc bailleur : civilité, nom, prénom, email et téléphone du propriétaire ;
  - un bloc locataire : les informations du locataire disponibles dans l'application ;
  - le bien concerné, avec son adresse, et la période exacte couverte (dates de début et de fin) ;
  - le montant dû, mis en valeur visuellement ;
  - le statut (à échoir / en retard) sur une simple ligne, et la date d'émission.
- Le document est le même quelle que soit la relance (pas de distinction entre 1re et 2e relance). Il n'affiche ni montant déjà payé ni solde : ce vocabulaire est réservé au reçu.
- Le document est régénéré à chaque demande à partir de l'état actuel du loyer. Un PDF déjà téléchargé reste un fichier figé chez l'utilisateur.
- Génération automatique :
  - elle a lieu le 1er du mois à 8h, week-end compris (pas de notion de jour ouvré) ;
  - elle ne concerne que le mois courant et les baux actifs non payés, sans rattrapage des mois précédents ;
  - si un loyer reste impayé plusieurs mois de suite, un nouvel avis est produit chaque 1er du mois pour le mois en cours ;
  - un échec sur un bail n'empêche pas le traitement des autres baux, mais l'application ne prévient pas le propriétaire de cet échec.
- Historique des avis :
  - chaque avis généré, manuel ou automatique, est inscrit dans l'historique du bail avec son origine ;
  - une entrée n'est jamais supprimée ni modifiée, même si le loyer est payé ensuite (trace factuelle) ;
  - un avis manuel puis un avis automatique pour la même période donnent deux entrées distinctes (pas de dédoublonnage) ;
  - l'historique est conservé sans limite de durée (aucune purge).
- Notifications :
  - elles sont destinées au propriétaire uniquement ;
  - chaque avis généré donne une notification, sans regroupement ;
  - les avis générés avant la mise en service des notifications sont considérés comme déjà lus et ne donnent pas de notification ;
  - si la connexion temps réel est coupée, elle ne revient qu'à la prochaine navigation ou au rechargement de la page.

## Hors périmètre
- Envoi de l'avis par email, et toute notification au locataire.
- Distinction entre relances (1re / 2e relance).
- Mentions légales (pénalités, délai de règlement, base légale) et texte de mise en demeure pour les loyers en retard.
- Adresse postale du propriétaire ou du locataire, lieu d'émission (« Fait à »), numérotation des documents.
- Séparation loyer / charges et gestion du paiement partiel.
- Génération en une fois de tout l'échéancier d'un bail.
- Prise en compte des jours ouvrés et fériés pour la génération automatique.
- Information du propriétaire en cas d'échec d'un avis automatique.
- Marquage lu / non lu notification par notification, page dédiée à l'historique des notifications, notification par email ou push hors de l'application.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-21 | loc-6-avis-echeance | reprise | Génération manuelle d'un avis d'échéance PDF pour un loyer en attente ou en retard, accessible au propriétaire et au locataire concerné. |
| 2026-09-21 | loc-7-avis-echeance-enrichi | reprise | Document enrichi (titre avec le bien et le mois, blocs bailleur et locataire, période, montant dû mis en valeur). Génération automatique le 20 du mois, historique des avis par bail, bandeau d'information sur le tableau de bord. |
| 2026-09-21 | loc-8-notification-avis-echeance | reprise | Notification en temps réel du propriétaire à chaque nouvel avis, avec une cloche et un compteur de non-lus dans la barre de navigation. |
| 2026-09-23 | — | back `03a6a10` | Génération automatique déplacée au 1er du mois à 8h (au lieu du 20). |
