---
name: threejs-skill
description: Build, debug, optimize, or review interactive 3D web experiences with Three.js (or React Three Fiber / react-globe.gl). Use for scenes, cameras, lighting, shaders, asset loading, WebGL performance, disposal, and accessible fallbacks.
---

# Three.js Skill

Build smooth, memory-safe, accessible 3D web experiences.

## 1. Establish Constraints

- Inspect whether the project uses raw `three`, `@react-three/fiber`, or a specialized wrapper (`react-globe.gl`).
- Define target FPS, mobile GPU budget, SSR boundary (`"use client"` + dynamic import with `ssr: false`), and fallback UI when WebGL is unavailable.

## 2. Resource Lifecycle & Memory Safety

WebGL objects are **not** garbage-collected automatically:

- Always `dispose()` geometries, materials, textures, and render targets on unmount or scene teardown.
- Cancel `requestAnimationFrame` loops and detach resize/pointer listeners on cleanup.
- Reuse shared geometries/materials across repeated meshes (`InstancedMesh` for large counts).

## 3. Performance & Rendering Checklist

- [ ] Cap pixel ratio (`Math.min(window.devicePixelRatio, 2)`) to avoid 4K mobile GPU stalls
- [ ] Lazy-load heavy 3D bundles (`next/dynamic` with `ssr: false`) with a meaningful skeleton/preview
- [ ] Compress assets (Draco/Meshopt meshes, KTX2/WebP textures) and minimize draw calls
- [ ] Respect `prefers-reduced-motion`: pause or dampen auto-rotation and heavy camera transitions
- [ ] Provide keyboard controls, ARIA labels, and non-3D fallback navigation for critical content
