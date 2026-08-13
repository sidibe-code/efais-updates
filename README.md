# EFAIS — Installeurs de l'application bureau

Ce dépôt ne contient **que les installeurs** de l'application de gestion
scolaire de l'École Franco Arabe Imam Salihou (Bobo-Dioulasso, Burkina Faso).

Il existe pour une seule raison : les applications déjà installées vérifient
ici s'il existe une version plus récente, et cette vérification exige un dépôt
accessible publiquement. Le code source reste dans un dépôt séparé et privé.

## Télécharger

La dernière version se trouve dans l'onglet
[Releases](https://github.com/sidibe-code/efais-updates/releases/latest).

## Publier une nouvelle version

Depuis le dossier `desktop/` du dépôt source :

1. Incrémenter `version` dans `package.json`
2. `npm run build`
3. Créer une Release ici, portant le même numéro de version, en y joignant les
   trois fichiers produits dans `dist/` : l'installeur `.exe`, son `.blockmap`
   et `latest.yml`.

Les noms des fichiers joints doivent correspondre exactement à ceux inscrits
dans `latest.yml` (les espaces y sont remplacés par des tirets), sans quoi les
postes installés ne trouveront pas la mise à jour.
