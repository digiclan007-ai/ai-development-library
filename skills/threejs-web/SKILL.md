---
name: threejs-web
description: Build performant, responsive Three.js scenes and interactive 3D elements for modern websites.
---

# Three.js Web Skill

## When to use
Use for 3D hero visuals, interactive objects, WebGL backgrounds, 3D storytelling and camera-driven scenes.

## Setup
Install Three.js in the website project with `npm install three`.

## Implementation standards
- Keep scene logic in a dedicated module such as `src/scene.js`.
- Create and configure the scene, camera, renderer, lights and objects explicitly.
- Cap renderer pixel ratio (typically 1.5–2) to control GPU cost.
- Use one animation loop; pause or reduce work when the page is hidden or the scene is off-screen.
- Handle resize and update camera aspect and renderer dimensions.
- Dispose geometries, materials, textures and renderer resources during teardown.
- Prefer lightweight geometry and materials; avoid expensive post-processing unless it adds clear value.
- Keep essential text and controls in accessible HTML, not inside the canvas.
- Provide a static/CSS fallback if WebGL is unavailable.
- Respect `prefers-reduced-motion`; reduce scene complexity on mobile and low-power devices.

## Validation
- Test initial load, resize, mobile, reduced motion and WebGL fallback.
- Ensure canvas never blocks links, buttons or text selection.
- Check for console errors and properly dispose resources.

## Official references
- https://threejs.org/manual/
- https://threejs.org/docs/
- https://github.com/mrdoob/three.js
