# NEON VAULT

**NEON VAULT** est un runner arcade en 3D jouable directement dans le navigateur. Le jeu est construit avec Three.js et ne nécessite ni installation, ni compilation, ni serveur applicatif.

## Jouer

- **Gauche / droite :** flèches directionnelles ou A / D
- **Saut :** Espace, flèche Haut ou W
- **Pause :** P ou Échap
- **Tactile :** boutons à l'écran ou balayage horizontal / vers le haut

Change de voie pour éviter les barrières roses et récupère les fragments dorés. La vitesse augmente au fil de la partie. Le meilleur score est conservé localement dans le navigateur.

## Lancer en local

Ouvre simplement index.html dans un navigateur moderne avec une connexion Internet (Three.js est chargé depuis jsDelivr). Pour un serveur local :

```bash
python -m http.server 8000
```

Puis ouvre http://localhost:8000.

## Publication

Le workflow GitHub Actions dans .github/workflows/pages.yml publie automatiquement le site sur GitHub Pages à chaque push sur main. Avant le premier déploiement, ouvre **Settings → Pages → Build and deployment** et choisis **GitHub Actions** comme source. Cette activation initiale doit être faite par le propriétaire du dépôt. Ensuite, chaque push sur main déclenche la publication et l'URL apparaît dans le workflow Actions.

## Technologies

- Three.js / WebGL
- JavaScript natif (ES modules)
- CSS responsive
- Géométrie procédurale : personnage, piste, obstacles, fragments et décor
