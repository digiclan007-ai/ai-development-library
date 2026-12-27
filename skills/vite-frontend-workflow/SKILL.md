---
name: vite-frontend-workflow
description: Set up and maintain modern frontend projects with Vite, npm scripts, ES modules and production builds.
---

# Vite Frontend Workflow Skill

## When to use
Use Vite as the development server and build tool for lightweight HTML, CSS and JavaScript projects using libraries such as Three.js, GSAP and Lenis.

## Setup
Create a project with `npm create vite@latest`, select the Vanilla JavaScript template, then install dependencies with `npm install`.

## Standards
- Keep the app modular with `src/main.js`, `src/style.css` and focused modules for scenes and animations.
- Add third-party libraries as npm dependencies, not by copying large minified bundles into the repository.
- Use npm scripts: `npm run dev`, `npm run build` and `npm run preview`.
- Keep static assets in `public/` when they need stable public paths.
- Do not commit `node_modules/` or build output unless the deployment workflow explicitly requires it.
- Use environment variables only for secrets or environment-specific configuration; never commit secrets.
- Verify the production build with `npm run build` before deployment.
- Configure the deployment platform's build command and output directory to match the Vite project.

## Official references
- https://vite.dev/guide/
- https://github.com/vitejs/vite
