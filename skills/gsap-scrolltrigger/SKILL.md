---
name: gsap-scrolltrigger
description: Build accessible, responsive GSAP and ScrollTrigger animations for web experiences.
---

# GSAP ScrollTrigger Skill

Use this skill when creating scroll-driven animation, pinned storytelling, staggered reveals or scrubbed timelines.

## Setup
Install GSAP in the website project with `npm install gsap`.

```js
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger);
```

## Rules
- Use timelines for coordinated sequences.
- Use pinning sparingly; never trap scrolling.
- Use `gsap.matchMedia()` for responsive animation variants.
- Respect `prefers-reduced-motion`.
- Prefer transform and opacity animations.
- Scope selectors to the component being animated.
- Kill or revert triggers during teardown and refresh after layout changes.
- Keep essential content visible if JavaScript or animation fails.
- Test fast scrolling in both directions, mobile and keyboard access.

## References
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/
- https://github.com/greensock/GSAP
