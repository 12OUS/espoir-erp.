# ESPOIR ERP V2

Application web mobile pour Espoir du Petit Homme.

## Fichiers
- `index.html` : application
- `manifest.webmanifest` : configuration d'installation sur téléphone
- `sw.js` : cache hors ligne de l'application
- `icon.svg` : icône

## Publication avec GitHub Pages
1. Ouvrir le dépôt GitHub `espoir-erp`.
2. Ajouter ces quatre fichiers à la racine du dépôt (remplacer l'ancien `index.html` si nécessaire).
3. Dans GitHub : Settings → Pages.
4. Choisir Deploy from a branch, branche `main`, dossier `/ (root)`, puis Save.
5. Attendre la publication et ouvrir l'adresse Pages fournie par GitHub en HTTPS.
6. Sur Android/Chrome : menu ⋮ → Ajouter à l'écran d'accueil / Installer l'application.

## Important sur les données
Cette version conserve les données dans le stockage local du navigateur de l'appareil. Les données ne sont pas automatiquement synchronisées entre plusieurs téléphones ou utilisateurs. Exporter régulièrement une sauvegarde JSON depuis l'application.

## Suivi mensuel
Le module « Bilans » présente les recettes, dépenses et soldes du mois choisi ainsi que les cumuls depuis mars 2026. Les ventes saisies dans le module Ventes génèrent automatiquement une recette correspondant au montant encaissé. Les recettes historiques non classées doivent être vérifiées et reclassées manuellement.

## Limite comptable
Cette version est un outil de gestion interne et de suivi de trésorerie. Elle ne constitue pas encore une comptabilité complète certifiée conforme au SYSCOHADA. La reprise des opérations historiques depuis mars 2026 doit se faire à partir de justificatifs ou d'un journal validé, sans inventer de montants.
