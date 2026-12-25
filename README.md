# Portfolio

Mon portfolio de développeur Full-Stack : mes projets, mon parcours et ce qui m'anime, au travail comme en dehors.

- **Site** : [adriengeorge.fr](https://adriengeorge.fr)
- **GitHub Pages** : [adriengeoorge.github.io](https://adriengeoorge.github.io)

## Stack

- [Vue 3](https://vuejs.org/)
- [Vue CLI 4](https://cli.vuejs.org/) (webpack 4)
- SCSS
- ESLint (config Standard)

## Lancer le projet

Prérequis : Node.js et npm (ou Yarn).

```sh
npm install
npm run serve   # serveur de développement sur http://localhost:8080
npm run build   # build de production dans dist/
npm run lint    # vérification ESLint
npm start       # sert le dossier dist/ avec Express (server.js)
```

## Déploiement

`deploy.sh` construit le site puis pousse le contenu de `dist/` sur la branche `main` du dépôt `adriengeoorge.github.io`, qui est servi par GitHub Pages.

```sh
sh deploy.sh
```