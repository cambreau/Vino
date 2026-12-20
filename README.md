<img src="./.github/assets/banner.svg" alt="Vino — Gestion de cellier à vin · Projet Web 2" width="100%" />

<p align="center">
  <a href="https://cambreau.github.io/fr/projects/vino/"><img alt="Voir sur mon portfolio" src="https://img.shields.io/badge/Voir%20sur%20mon%20portfolio-f2b632?labelColor=17566a&style=for-the-badge" /></a>
</p>

<p align="center">
  <a href="https://cambreau.github.io/fr/projects/vino/"><img src="https://cambreau.github.io/videos/vino.jpg" alt="Aperçu de Vino" width="85%" /></a>
  <br /><sub>▶ La vidéo de démo est sur <a href="https://cambreau.github.io/fr/projects/vino/">la page du projet</a>.</sub>
</p>

## À propos

Application web de gestion de cellier à vin, réalisée en équipe de cinq : celliers, bouteilles du catalogue SAQ, notes de dégustation et liste d'achat. Projet Web 2 de l'AEC, développé avec des conventions de code communes.

## Fonctionnalités

- Inscription et connexion des utilisateurs
- Importation du catalogue de la SAQ par script
- Plusieurs celliers par utilisateur : ajout, quantités, retrait de bouteilles
- Notes de dégustation
- Liste d'achat

## Technologies

<img alt="React" src="https://img.shields.io/badge/React-17566a?style=flat-square&logo=react&logoColor=f2b632" /> <img alt="Vite" src="https://img.shields.io/badge/Vite-17566a?style=flat-square&logo=vite&logoColor=f2b632" /> <img alt="React Router" src="https://img.shields.io/badge/React%20Router-17566a?style=flat-square&logo=reactrouter&logoColor=f2b632" /> <img alt="Zustand" src="https://img.shields.io/badge/Zustand-17566a?style=flat-square&logo=react&logoColor=f2b632" /> <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-17566a?style=flat-square&logo=tailwindcss&logoColor=f2b632" /> <img alt="Node.js" src="https://img.shields.io/badge/Node.js-17566a?style=flat-square&logo=nodedotjs&logoColor=f2b632" /> <img alt="Express" src="https://img.shields.io/badge/Express-17566a?style=flat-square&logo=express&logoColor=f2b632" /> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-17566a?style=flat-square&logo=mysql&logoColor=f2b632" />

## Équipe

Chad Vézina, Camille Breau, Meriem El kouarir, Gabriel Labrie, Danilo Nunes Costa e Costa.

## Lancer le projet

Prérequis : Node.js et une base de données MySQL.

```bash
# API (backend/)
cd backend
cp .env.example .env   # renseigner les accès à la base MySQL
npm install
npm run fetch          # importe le catalogue de la SAQ
npm run dev

# Interface (frontend/), dans un second terminal
cd frontend
npm install
npm run dev
```

---

<sub>Projet réalisé dans le cadre de l'AEC Conception et programmation de sites Web du Collège de Maisonneuve (nov.–déc. 2025).<br />Camille Breau · <a href="https://cambreau.github.io">Portfolio</a> · <a href="https://www.linkedin.com/in/camille-breau/">LinkedIn</a></sub>
