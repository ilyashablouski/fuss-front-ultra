# FUSS Front-End

<p align="center">
  <a href="https://fuss-world.io">
    <img src="https://img.shields.io/badge/Live-fuss--world.io-111111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live site">
  </a>
  <a href="https://astro.build/">
    <img src="https://img.shields.io/badge/Astro-5-BC52EE?style=for-the-badge&logo=astro&logoColor=white" alt="Astro">
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  </a>
  <a href="https://sass-lang.com/">
    <img src="https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white" alt="Sass">
  </a>
  <a href="https://nodejs.org/">
    <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  </a>
  <a href="https://classic.yarnpkg.com/">
    <img src="https://img.shields.io/badge/Yarn-2C8EBB?style=for-the-badge&logo=yarn&logoColor=white" alt="Yarn">
  </a>
  <a href="https://eslint.org/">
    <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint">
  </a>
  <a href="https://prettier.io/">
    <img src="https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black" alt="Prettier">
  </a>
</p>

Landing page for [FUSS](https://fuss-world.io) — a London app that helps friends and dates pick a meetup spot and actually show up.

🌐 Live site: [https://fuss-world.io](https://fuss-world.io)

## 📄 Pages

| Route             | Description                                      |
| :---------------- | :----------------------------------------------- |
| `/`               | Main landing page                                |
| `/tell-me-more`   | Product details, mission, and who FUSS is for    |
| `/privacy-policy` | Privacy policy                                   |
| `/terms`          | Terms of use                                     |

## 🛠 Stack

<p>
  <img src="https://img.shields.io/badge/Astro-5-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Sass-CC6699?style=flat-square&logo=sass&logoColor=white" alt="Sass">
  <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint">
  <img src="https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black" alt="Prettier">
</p>

## ✅ Requirements

- <img src="https://img.shields.io/badge/Node.js-18.20.8%20%7C%2020.3%2B%20%7C%2022%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
- <img src="https://img.shields.io/badge/Yarn-1.x-2C8EBB?style=flat-square&logo=yarn&logoColor=white" alt="Yarn">

## 🚀 Getting Started

```sh
yarn install
yarn dev
```

The development server starts at [http://localhost:4321](http://localhost:4321).

## 🧞 Commands

Run these from the project root:

| Command        | Action                                           |
| :------------- | :----------------------------------------------- |
| `yarn install` | Install dependencies                             |
| `yarn dev`     | Start the local dev server at `localhost:4321`   |
| `yarn build`   | Build the production site to `./dist/`           |
| `yarn preview` | Preview the production build locally             |

ESLint and Prettier are configured in the repo. You can run them with:

```sh
yarn eslint .
yarn prettier --check .
```

## 📁 Project Structure

```text
src/
  pages/          Routes for the landing and legal pages
  components/     Page sections and shared UI
  layouts/        Shared HTML layout
  assets/         Images, icons, and styles
public/           Static files
```
