# Contrôle travaux – version tablette

Appli de remplissage des fiches des annexes du PAQ BESS Ensio (FC-01 à FC-05, FLPA, RJC, FNC), hors ligne.

- `index.html` : l'appli (logo Ensio intégré)
- `pdf-lib.min.js` : génération des PDF (bibliothèque pdf-lib, licence MIT)
- `sw.js` : cache hors ligne – changer `VERSION` à chaque mise à jour
- `manifest.webmanifest`, `icon-*.png` : installation sur l'écran d'accueil

Données : stockées uniquement dans le navigateur de la tablette (IndexedDB). Sauvegarde / restauration en .json depuis le bouton « Chantier ».

Version 1.2 – 08/12/2026
