# CLAUDE.md

Cahier DALF C1·C2 : application web statique (sans build) pour préparer le DALF, publiée sur GitHub Pages :
https://tbrapor-arch.github.io/cahier-dalf/. Suivi du travail : `PROJECT_NOTES.md`.

## À préserver
- Les clés `localStorage` : ne pas les renommer sans migration, sinon les utilisateurs perdent leur progression.
- Le fonctionnement hors ligne et l'installation sur l'écran d'accueil.
- Les fonctions existantes des structures, du vocabulaire, de l'écoute (transcription synchronisée, pause), des quiz et
  de l'onglet Examen.
- Les exercices sont originaux, au format du sujet de démonstration officiel. Ne pas copier de sujets officiels.

## Lors des modifications
- Toute l'application est dans `index.html`, par choix : modifications ciblées, sans le réécrire en entier ni le découper
  en plusieurs fichiers sans demande explicite.
- Après toute modification de l'app (`index.html`, `manifest.webmanifest`, icônes), incrémenter `VERSION` dans `sw.js`,
  sinon les téléphones gardent l'ancienne version en cache.
- Ajouter à la liste `SHELL` de `sw.js` tout nouveau fichier nécessaire hors ligne.
- Tester avec un serveur local (`python -m http.server`) : le service worker ne marche pas en `file://`. Il n'y a pas de
  tests automatisés : vérifier chaque onglet touché.
- Ne pas installer, déployer ni publier sur GitHub (commit, push) sans demande explicite.
- Contenu en français, avec la typographie et les accents corrects.

## Préférences de l'utilisateur
- Il débute en programmation : expliquer chaque changement simplement, en français, sans jargon inutile (ce qui a changé,
  pourquoi, comment le vérifier).
- Présenter les changements importants avant de les appliquer.
