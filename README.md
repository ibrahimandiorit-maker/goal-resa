# Diam City Foot — maquette

Maquette d'un site de réservation de terrains de foot à Dakar (Dougar Lossa, Diamniadio Sud, Stade municipal, Multifonction), installable comme application (PWA), avec un mini-jeu de tirs au but en 3D (three.js r128) juste pour le fun.

## Lancer en local

```bash
python3 -m http.server 8000   # puis http://localhost:8000
```

Le service worker (hors ligne, installation) ne marche que servi en `http://localhost` ou en HTTPS, pas en ouvrant `index.html` directement.

## Pousser sur GitHub

```bash
git branch -M main
git remote add origin git@github.com:<ton-compte>/goal-resa.git
git push -u origin main
```

Pour la mettre en ligne gratuitement : Settings → Pages → branche `main`, dossier `/ (root)`.

## Fichiers

- `index.html` : tout le site (HTML, CSS, JS)
- `manifest.webmanifest`, `sw.js`, `icons/` : la partie PWA
- `images/` : photos du carrousel et des terrains (provisoires, à remplacer par vos propres photos avant la mise en ligne)

## Où modifier

- Terrains (nom, format, prix, joueurs, photo) : tableau `const T=[...]`
- Terrains de la section « Nos terrains » : tableau `const L=[...]`
- Heures et durées : `const HOURS` et `const DURS`
- Heures déjà prises : fonction `busyAt` (simulées, à remplacer par un appel API)
- Gardiens du mini-jeu (vitesse, points) : tableau `const KEEP=[...]`
- Images du carrousel : tableau `const SL=[...]`
- Couleurs : variables CSS `--paper`, `--ink`, `--acc` en haut du fichier
- Après avoir modifié des fichiers mis en cache, changer `VERSION` dans `sw.js`

Les prix, disponibilités, contacts et l'envoi de SMS sont fictifs.

## Droits

© 2026 Ibrahima Ndior. Tous droits réservés. Voir [LICENSE](LICENSE). Les photos restent la propriété de leurs auteurs (CC BY-SA, crédits en pied de page).
