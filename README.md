# Ozen

Carnet de bien-être quotidien : routine guidée, suivi, exercices, progrès, médecins.

Appli web installable (PWA). Tout est dans ce dossier, sans étape de compilation.
Les données restent sur l'appareil (stockage du navigateur) ; la carte « Sauvegarde »
des réglages permet de les exporter et de les réimporter.

## Mise en ligne sur GitHub Pages

1. Créer un dépôt public vide, par exemple `Ozen`.
2. Y déposer tout le contenu de ce dossier, à la racine (y compris `.nojekyll`).
3. Dans le dépôt : Settings > Pages > Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. Après une à deux minutes, l'appli est à l'adresse `https://<compte>.github.io/Ozen/`.

## Installation sur le téléphone

- Android (Chrome) : ouvrir l'adresse, menu ⋮, « Ajouter à l'écran d'accueil » ou « Installer l'application ».
- iPhone (Safari) : ouvrir l'adresse, bouton Partager, « Sur l'écran d'accueil ».

## Mise à jour

Remplacer les fichiers du dépôt. À l'ouverture suivante avec du réseau, l'appli charge la nouvelle version.

## Fichiers

- `index.html` : toute l'appli (page, styles, script)
- `manifest.webmanifest`, `icons/` : nom, couleurs et icônes de l'appli installée
- `sw.js` : fonctionnement hors connexion
- `fonts/`, `vendor/` : polices et bibliothèque PDF embarquées
