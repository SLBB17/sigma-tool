# Sigma Tools

Boîte à outils gratuite : générateur de mots de passe, compteur de texte, calculatrice, QR code et coffre de mots de passe. Site statique (HTML, CSS, JavaScript), installable comme une application, utilisable hors ligne. Un bouton mène à Sigma Chat : https://sigma-chat2.onrender.com

## Contenu

- `index.html` : la page de présentation (accueil)
- `app.html` : l'application elle-même
- `manifest.webmanifest` et `icons/` : installation sur PC et téléphone
- `sw.js` : mode hors ligne
- `render.yaml` : réglages Render

## 1. Envoyer sur GitHub

1. Sur github.com, crée un dépôt (par exemple `sigma-tools`).
2. Clique sur « uploading an existing file » et glisse **tout le contenu** du dossier (pas le dossier lui-même, `index.html` doit être à la racine). Valide avec « Commit changes ».

Ou en ligne de commande, depuis ce dossier :

```
git init
git add .
git commit -m "Sigma Tools"
git branch -M main
git remote add origin https://github.com/TON-COMPTE/sigma-tools.git
git push -u origin main
```

## 2. Déployer sur Render

Sur render.com, **New +**, puis **Static Site**, et choisis ton dépôt.

- Build Command : laisser vide
- Publish Directory : `.`

Valide avec « Create Static Site ». Tu obtiens une adresse en `https://sigma-tools.onrender.com` (ou proche si le nom est pris).
Option : **New +**, puis **Blueprint** utilise `render.yaml` à ta place.

## 3. Tester

1. Ouvre l'adresse (page de présentation), clique sur « Ouvrir Sigma Tools », essaie les cinq onglets et le bouton « Sigma Chat ↗ ».
2. Installation : bouton « Installer » (Chrome ou Edge sur PC, Chrome sur Android) ou, sur iPhone, Partager puis « Sur l'écran d'accueil ».
3. Hors ligne : recharge une fois la page, coupe le wifi, rouvre l'application.

## 4. Mettre à jour

Modifie les fichiers, puis dans `sw.js` change `sigma-tools-v2` en `sigma-tools-v3`, et envoie sur GitHub : Render redéploie tout seul.
