# Monnaies

Application de téléphone pour identifier et répertorier les monnaies trouvées, avec ou sans réseau.

- Catalogue hors ligne de 193 types de monnaies, jetons et objets proches, dont 95 plausibles dans le Midi. Il a été rédigé sans relecture par un numismate. Chaque fiche indique ce qui a été recoupé sur une source et ce qui a été écrit de mémoire ; la fréquence est une estimation.
- Médaillier, photos, positions et clés restent dans le téléphone.
- Recherche facultative dans le catalogue [Numista](https://fr.numista.com), une demande à la fois, avec la clé de la personne.
- Photos du catalogue : Wikimedia Commons, auteur et licence indiqués sous chaque image.
- Carte : Leaflet, fond IGN, contours IGN et INSEE.

À chaque nouvelle version, augmenter `V` dans `sw.js`.

`arrivees/` : monnaies déjà validées, que l'appli range seule dans le médaillier. Ajouter `<id>.json` puis `<id>` dans `liste.json`. Ces fichiers sont publics : n'y mettre ni position, ni commune, ni nom de personne.
