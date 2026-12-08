# Site Web Hugo — Foyer Rural de Saint-Léon

## Installation et test local

1. Assurez-vous d'avoir installé **Hugo** (version Extended recommandée).
2. Ouvrez un terminal dans le dossier `/Users/philippe/git/fr-stl31560/src`.
3. Lancez le serveur de développement :
   ```bash
   hugo server -D
   ```
4. Ouvrez votre navigateur à l'adresse : `http://localhost:1313`

## Structure du projet

- `hugo.toml` : configuration générale du site (titre, slogan, adresse, lien d'adhésion).
- `layouts/index.html` : page d'accueil avec la fleur interactive en SVG (1 pétale par section) et les tarifs d'adhésion.
- `layouts/_default/single.html` : modèle de page dédiée pour chaque section.
- `assets/css/style.css` : feuille de style responsive.
- `content/_index.md` : texte d'introduction de la page d'accueil.
- `content/sections/*.md` : fiches individuelles de chaque section (chaque nouveau fichier ajouté ici génère automatiquement un pétale et une page dédiée).
- `static/images/` : dossier prêt pour accueillir le logo et les photos du Foyer Rural.
