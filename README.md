# Sidewalk — Cube Hopper

A crisp, zero-dependency 3D platformer built with pure vanilla WebGL2 (with WebGL1 fallback). Collect all 8 floating golden gems across beveled parkour blocks beneath a 60-unit 3D trash tower sculpture.

**Play live:** https://mmmmmmtface-cloud.github.io/Sidewalk/

## Controls

- **Move:** `WASD` or Arrow keys (mobile: bottom-left virtual joystick)
- **Jump / Double Jump:** `Space` (mobile: `JUMP` button)
- **Camera Orbit:** Click and drag (or `Q` / `E`)
- **Camera Zoom:** Mouse wheel
- **Restart:** `R`
- **Toggle Sound:** `M`

## Technical Highlights

- **Pure Vanilla WebGL (No Three.js / No CDNs):** Unified single-canvas native-DPR WebGL2/WebGL1 renderer with hardware MSAA, ACES filmic tone mapping, and real depth testing.
- **Baked 2048×2048 PCF Soft Shadow Map:** Real silhouette shadows cast by the entire 241k-triangle trash tower and beveled platforms with normal-offset bias and dynamic player drop shadows.
- **Cleaned 3D Tower Asset:** 263 coplanar CAD decal/stripe Z-fighting overlaps resolved, 2,232 inverted triangles fixed, 35° crease-aware normals recomputed, and compressed from 7.95 MB inline JSON to 2.45 MB (`assets/tower.twz`) with accurate mesh-derived base colliders (`assets/tower-colliders.json`).
- **Crisp Procedural Assets:** 512×512 mipmapped/anisotropic expressive face textures (5 animations), derivative-antialiased architectural tiles/panels, and procedural Web Audio SFX.
