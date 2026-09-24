# Taux d'occupation

> **Statut : en revue (PR ouverte, pas encore sur develop).** Cette évolution est développée mais pas encore livrée.

## Résumé
Le taux d'occupation indique, en pourcentage, la part du temps pendant laquelle un bien a été loué sur les 12 derniers mois. Le propriétaire le voit pour chacun de ses biens et pour tout son parc, afin de mesurer sa rentabilité et de repérer les biens qui restent trop longtemps vacants.

## Acteurs
- **Propriétaire (OWNER)** : consulte le taux global sur son tableau de bord et le taux de chaque bien dans la liste des biens.
- **Locataire (TENANT)** : ne voit cette information nulle part.

## Parcours utilisateur
1. Le propriétaire ouvre son tableau de bord : une carte « Taux d'occupation » affiche le taux global du parc, avec la période de référence (date de début et de fin) en dessous.
2. Il ouvre la liste des biens : une colonne « Occupation » affiche le taux de chaque bien, avec la période de référence sous le titre.
3. S'il n'a aucun bien, la carte et la liste affichent « Aucun bien enregistré ».

## Règles métier
- **Période de référence** : les 12 derniers mois glissants, jusqu'à aujourd'hui inclus (365 jours, 366 si la période contient un 29 février). Elle n'est pas modifiable.
- Le calcul se fait **en jours** : un jour est occupé dès qu'un bail le couvre, que le loyer soit payé ou non.
- Un bien couvert par un bail sur toute la période est à 100 %, un bien sans bail sur la période à 0 %. Un bail qui commence ou se termine pendant la période ne compte que pour les jours couverts (6 mois sur 12 → 50 %).
- Le dernier jour d'un bail compte comme occupé. Un bail sans date de fin couvre jusqu'à aujourd'hui. Les jours à venir ne sont jamais comptés (un bail qui commence demain compte 0 jour).
- Si plusieurs baux couvrent le même jour pour un bien, ce jour ne compte qu'une fois : un taux ne dépasse jamais 100 %.
- **Taux global** : moyenne des taux des biens, chaque bien ayant le même poids (un bien à 100 % et un autre à 0 % → 50 %).
- Les taux sont affichés arrondis à l'entier.
- Chaque bien compte sur toute la période, même s'il a été ajouté récemment : un bien récent sans bail apparaît vacant sur les mois précédents.
- « Ses biens » = tous les biens de l'application (l'application ne gère qu'un seul propriétaire).
- Parc vide : « Aucun bien enregistré » s'affiche au lieu d'un taux vide ou de 0 %.

## Hors périmètre
- Choix d'une autre période de référence.
- Évolution du taux mois par mois.
- Pondération du taux global par le loyer.
- Date d'entrée d'un bien dans le parc et notion de bien retiré du parc.
- Gestion de plusieurs propriétaires.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-24 | loc-11-taux-occupation | front `45f1158` · back `300cc5c` | *En revue (PR ouverte, pas encore sur develop).* Taux d'occupation par bien et global sur les 12 derniers mois. |
