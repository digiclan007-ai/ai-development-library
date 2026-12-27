---
name: lenis-smooth-scroll
description: Integrate Lenis smooth scrolling with native scrolling and GSAP ScrollTrigger accessibly.
---

# Lenis Smooth Scroll Skill

## When to use
Use Lenis only when smooth scrolling improves the experience. It is optional, not a requirement for every site.

## Setup
Install with `npm install lenis`. For GSAP synchronization, use one animation loop:

```js
import Lenis from 'lenis';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);
const lenis = new Lenis({ autoRaf: false });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000));
gsap.ticker.lagSmoothing(0);
```

## Implementation standards
- Do not run Lenis autoRaf and a second manual RAF loop together.
- Synchronize Lenis scroll events with `ScrollTrigger.update`.
- Keep native anchor navigation, keyboard scrolling and browser history functional.
- Respect reduced-motion preferences by disabling Lenis or using native scrolling.
- Avoid settings that make scrolling feel delayed or disorienting.
- Clean up ticker listeners and destroy the Lenis instance on teardown.
- Test touch devices and nested scrollable areas.
- Never use smooth scrolling to trap users or prevent access to content.

## Official references
- https://github.com/darkroomengineering/lenis
- https://www.npmjs.com/package/lenis
