# Golf de l'Estérel – le parcours avec Roger Pucci

Jeu de golf en plein écran pour téléphone, sur les **18 trous** du Golf de
l'Estérel (Saint-Raphaël).

Le joueur choisit sa boule :

- **boules rouges** : départ rouge, drive 140 m (réglage femme) ;
- **boules jaunes** : départ jaune, drive 180 m (réglage homme).

**Roger Pucci**, capitaine de l'équipe Senior, accompagne le joueur en le
vouvoyant et joue le par à chaque trou. L'accueil reprend le message de
bienvenue de l'équipe Senior. Les trous peuvent être joués par groupes de 3
(1-3, 4-6, … 16-18) ou en partie complète.

## Contenu

- `index.html` : écran d'accueil et interface de jeu.
- `config.js` : textes, clubs, choix des boules et groupes de trous.
- `game.js` : moteur de jeu (physique, vent, putting sur le relief réel).
- `data/` : plans des 18 trous, relief LiDAR et zones (fairway, green, bunkers…).
- `manifest.json`, `sw.js`, `pwa-install.js` : installation plein écran et
  fonctionnement hors ligne.

## Installation sur téléphone

Ouvrir le jeu dans Chrome, puis **menu ⋮ → Installer l'application** (ou
« Ajouter à l'écran d'accueil »). Le jeu s'ouvre ensuite en plein écran, même
sans réseau.

Jeu offert par l'équipe Senior du Golf de l'Estérel – Roger Pucci, capitaine.
