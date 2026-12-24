# Halo Launcher — site de présentation

Page de présentation et de téléchargement de Halo (launcher Android), servie par GitHub Pages depuis `main` (workflow `pages.yml`), à l'adresse https://halolauncher.eu1z.com (fichier CNAME).
Le code du launcher est dans le dépôt `djoneb/Halo-launcher-`. Réponses à l'utilisateur : en français.

## Fichiers
- `index.html` : toute la page (CSS et JS inline) : îlot interactif, barre latérale, musique, fonctions, FAQ, Halo Lite.
  Français / anglais : chaque texte a sa version anglaise dans `data-en` ; choix gardé dans localStorage `halo-lang`.
  Le numéro de version est lu dans les Releases de `djoneb/halo-releases` et, pendant la transition, de l'ancien `djoneb/cyberdeck-releases` (tags `halo-N`, `halolite-N`, la plus grande gagne).
- `confidentialite/` : politique de confidentialité de Halo (FR / EN, même choix de langue `halo-lang`), lien à donner dans la Play Console. À tenir à jour si Halo change ses autorisations ou ses accès à Internet.
- `telecharger/` : redirige vers l'APK de la dernière version de Halo ; `lite/` : idem pour Halo Lite.
- `og.jpg` : image d'aperçu des liens (1200×630), générée depuis `sources/og-image.html` (capture Playwright 1200×630).
  Après un changement d'image, changer `?v=` dans la balise og:image pour que les messageries la rechargent.
- `icon.svg` : logo.
- `sources/` et ces fichiers de travail ne sont pas mis en ligne (voir `.github/workflows/pages.yml`).

## Règles
- Publier sur `main` (donc en ligne) seulement avec l'accord de l'utilisateur.
- Vérifier en local (`python3 -m http.server`) sur PC et téléphone (Pixel 7), FR et EN, sans erreur ni débordement.
- Les crédits du pied de page restent tels quels.
