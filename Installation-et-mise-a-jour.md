# Installation et mise à jour

## Résumé
L'application complète (interface, serveur et données) peut être installée sur une machine virtuelle Linux du réseau local, en dehors du poste de développement. Chaque version validée y est mise à disposition par une mise à jour en une seule opération, sans perte de données. Les utilisateurs y accèdent depuis le navigateur de leur PC, à l'adresse de la machine virtuelle.

## Acteurs
- **Éditeur de l'application** : installe l'application sur la machine virtuelle, fournit sur place les mots de passe et réglages (compte propriétaire de départ, envoi des e-mails), puis la met à jour à chaque version validée.
- **Propriétaire (OWNER)** : se connecte à l'application installée avec le compte de départ et l'utilise comme sur le poste de développement (biens, baux, paiements, avis d'échéance, e-mails).
- **Locataire (TENANT)** : utilise l'application installée de la même manière, depuis le réseau local.

## Parcours utilisateur
1. L'éditeur prépare la machine virtuelle et y renseigne les réglages propres à cette installation : mot de passe et adresse e-mail du compte propriétaire de départ, adresse de la machine virtuelle, paramètres d'envoi des e-mails, secrets de sécurité.
2. Il démarre l'application complète en une seule commande.
3. Au premier démarrage, le compte propriétaire de départ est créé avec le mot de passe fourni sur la machine virtuelle.
4. Les utilisateurs ouvrent l'adresse de la machine virtuelle dans leur navigateur, se connectent et utilisent l'application normalement.
5. Pour publier une nouvelle version validée, l'éditeur lance la mise à jour en une seule commande : l'application est brièvement indisponible puis redémarre avec la nouvelle version, toutes les données étant conservées.

## Règles métier
- **Où tourne l'application** : sur une machine virtuelle Linux du réseau local ; elle est accessible uniquement depuis ce réseau, en HTTP simple, via l'adresse IP de la machine virtuelle (pas de nom de domaine, pas de connexion sécurisée HTTPS, pas d'accès depuis Internet).
- **Compte propriétaire de départ** : créé automatiquement au premier démarrage, uniquement si aucun compte n'existe encore. Son mot de passe et son adresse e-mail sont fournis sur la machine virtuelle, jamais dans le code publié. Modifier ensuite ce mot de passe dans les réglages de la machine virtuelle n'a aucun effet : il n'est lu qu'au tout premier démarrage.
- **Pas de données d'exemple** : contrairement au poste de développement, aucun bien d'exemple n'est créé sur la machine virtuelle ; l'application démarre avec le seul compte propriétaire.
- **Données conservées** : les données saisies sont conservées après un redémarrage de l'application ou de la machine virtuelle, et après chaque mise à jour.
- **E-mails** : les e-mails (réinitialisation du mot de passe, avis d'échéance) fonctionnent comme sur le poste de développement, avec les paramètres d'envoi fournis sur la machine virtuelle. Les liens qu'ils contiennent pointent vers l'adresse de la machine virtuelle.
- **Pas de mode hors-ligne sur la machine virtuelle** : faute de connexion sécurisée, l'application n'y est pas installable ni utilisable hors-ligne ; elle nécessite d'être connecté au réseau local.
- **Secrets** : aucun mot de passe ni secret ne figure dans le code publié ; ils sont fournis uniquement sur la machine virtuelle.
- **Mise à jour** : en une seule opération, avec une courte coupure acceptée pendant son déroulement.
- **Poste de développement inchangé** : l'application continue de fonctionner comme avant sur le poste de développement, sans réglage supplémentaire (avec son compte propriétaire et son bien d'exemple habituels).

## Hors périmètre
- Sauvegarde et restauration des données.
- Accès sécurisé (HTTPS), nom de domaine, accès depuis Internet, hébergement dans le cloud.
- Installation de l'application sur l'appareil et usage hors-ligne sur la machine virtuelle.
- Retour automatique à la version précédente en cas de problème.
- Changement du mot de passe du compte propriétaire de départ via les réglages de la machine virtuelle après le premier démarrage.
- Données de démonstration supplémentaires.
- Rétablissement automatique des notifications en temps réel après une coupure.

## Historique des évolutions
| Date | Spec | Commits | Évolution |
|---|---|---|---|
| 2026-09-28 | loc-21-deploiement-docker-vm | front `4f21039` · back `4cde958` | Installation et mise à jour en une commande de l'application complète sur une machine virtuelle locale, accessible en HTTP par son adresse IP ; compte propriétaire de départ créé au premier démarrage avec un mot de passe fourni sur la machine virtuelle ; pas de bien d'exemple ; données conservées ; e-mails opérationnels ; pas de mode hors-ligne. |
