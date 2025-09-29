Mon Budget — mini‑app PWA
================================

Petit gestionnaire de budget (Nourriture, Sorties, Autre) qui fonctionne hors ligne et
enregistre les dépenses dans le stockage local du navigateur.


🚀 Déploiement gratuit (GitHub Pages)
------------------------------------
1) Créez un compte GitHub (gratuit) si nécessaire.
2) Créez un nouveau dépôt public, par ex. `budget-app`.
3) Téléversez tous les fichiers de ce dossier (index.html, sw.js, manifest.webmanifest, dossier icons/).
4) Dans **Settings → Pages**, choisissez "Deploy from a branch", puis "main" et "/" (root).
5) Ouvrez l'URL générée par GitHub Pages depuis Safari sur votre iPhone.
6) Dans Safari, bouton **Partager** → **Ajouter à l’écran d’accueil**.

💾 Sauvegarde des données
-------------------------
Les données sont stockées uniquement en local (localStorage). Pour changer d’iPhone, ouvrez l’app
sur l’ancien et exportez manuellement si besoin (non inclus).

🧰 Fonctionnalités
------------------
- 3 catégories fixes : Nourriture, Sorties, Autre
- Ajout manuel d’un montant + note
- Totaux mensuels par catégorie + total global
- Historique du mois, annulation de la dernière dépense, réinitialisation du mois
- Fonctionne hors ligne (PWA + service worker)
