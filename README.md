# Sidewalk — Cube Hopper (60m Parkour Tower)

A crisp, zero-dependency 3D parkour platformer built with pure vanilla WebGL2 (with WebGL1 fallback). Collect all **16 gems** — 8 golden arena gems, 7 radiant tower gems spiraling up the 60-meter 3D trash tower sculpture, and the **60m Summit Crown Gem** at the very top!

**Play live:** https://mmmmmmtface-cloud.github.io/Sidewalk/

## Controls

- **Move:** `WASD` or Arrow keys (mobile: bottom-left virtual joystick)
- **Jump / Double Jump:** `Space` (mobile: `JUMP` button)
- **Warp to Checkpoint:** `C` (or tap the flag button in the HUD)
- **Camera Orbit:** Click and drag (or `Q` / `E`)
- **Camera Zoom:** Mouse wheel
- **Restart:** `R`
- **Toggle Sound:** `M`

## Technical Highlights

- **Pure Vanilla WebGL (No Three.js / No CDNs):** Unified single-canvas native-DPR WebGL2/WebGL1 renderer with hardware MSAA, ACES filmic tone mapping, and real depth testing.
- **Full 60m Climbable Parkour Tower:** 1,382 multi-level 3D colliders extracted directly from the 241k-triangle trash tower mesh with height-bucketed spatial queries, forgiving thin-ledge jump-up pass-through (straws, lids, cardboard plates), smooth step-up over bottle caps/paper, automatic climbing checkpoints, and a live altitude meter.
- **Baked 2048×2048 PCF Soft Shadow Map:** Real silhouette shadows cast by the entire trash tower and beveled platforms using normal-offset bias plus dynamic player drop shadows.
- **Cleaned 3D Tower Asset:** 263 coplanar CAD decal/stripe Z-fighting overlaps resolved, 2,232 inverted triangles fixed, 35° crease-aware normals recomputed, and compressed to 2.45 MB (`assets/tower.twz`).
