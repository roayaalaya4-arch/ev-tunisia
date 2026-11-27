# EV Tunisia

**Application en ligne :** https://roayaalaya4-arch.github.io/ev-tunisia/

Application web de localisation et de gestion des bornes de recharge pour voitures électriques en Tunisie, développée avec React JS (Vite) et React-Leaflet.

## Fonctionnalités

- Page d'accueil et page principale
- Carte interactive des bornes (`map()`)
- Liste des bornes avec leurs caractéristiques (`map()`)
- Recherche par nom ou par ville et filtre de disponibilité (`filter()`)
- Détails techniques d'une borne : puissance, connecteur, tarif, horaires, état
- Statistiques du réseau (`reduce()`)

## Technologies

- React 18 et JavaScript (JSX)
- Vite
- Leaflet et React-Leaflet pour la carte
- GitHub Pages pour la publication

## Structure du projet

```
src/
  App.jsx               page principale et logique de filtrage
  main.jsx              point d'entrée
  data/bornes.js        données des bornes
  components/
    Accueil.jsx
    Recherche.jsx
    ListeBornes.jsx
    CarteBornes.jsx
    DetailsBorne.jsx
    Statistiques.jsx
```

## Lancer le projet en local

```
npm install
npm run dev
```

Puis ouvrir http://localhost:5173/ev-tunisia/

## Compiler le projet

```
npm run build
```

## Publication

Le site est publié automatiquement sur GitHub Pages à chaque `git push` sur la branche `main`.
