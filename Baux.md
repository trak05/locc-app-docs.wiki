# Baux

## Résumé
Un bail relie un bien à un locataire pour une période donnée, avec un loyer et un dépôt de garantie. Le propriétaire peut consulter la liste de ses baux et en créer de nouveaux directement depuis l'application, comme il le fait déjà pour les biens et les locataires.

## Acteurs
- **Propriétaire (OWNER)** : consulte la liste des baux et crée un nouveau bail.
- **Locataire (TENANT)** : non concerné par la création de bail.

## Parcours utilisateur
1. Le propriétaire ouvre la page Baux.
2. Il clique sur « Ajouter un bail ».
3. Il renseigne le bail (bien concerné, locataire, dates, loyer, dépôt de garantie) et valide.
4. Le nouveau bail apparaît dans la liste des baux.

## Règles métier
- La création d'un bail se fait depuis l'application, sans intervention technique.
- Seule la création est possible : un bail créé ne peut pas encore être modifié ni supprimé.

## Hors périmètre
- Modification et suppression d'un bail.
- Vérification qu'un bien n'a qu'un seul bail actif à la fois (plusieurs baux actifs sur un même bien ne sont pas bloqués).

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-17 | ajouter-un-bail | reprise | Création d'un bail depuis la page Baux. |
