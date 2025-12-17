# Black Hole Lensing (Three.js)

![Preview of the simulation](example.png)

A minimal Three.js experiment that renders an accretion disk and background star field, then applies a post-processing shader to bend light around a central black hole. The fragment shader uses a simple Schwarzschild-like deflection to warp rays toward the black hole and blacks out the event horizon region.

## Features
- Fullscreen WebGL scene with orbit controls
- Procedural star sphere and animated accretion disk shader
- Post-process lensing pass that warps the rendered scene toward the black hole
- Responsive resize handling

## See in action
https://creotiv.github.io/three-js-black-hole-simulation/

## Controls
- Drag to orbit, scroll to zoom (via `OrbitControls`).
- The accretion disk animation runs automatically; the black hole remains centered in view while the lensing shader bends incoming rays.
