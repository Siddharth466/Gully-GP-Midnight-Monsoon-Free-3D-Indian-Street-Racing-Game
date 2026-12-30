# Gully-GP-Midnight-Monsoon-Free-3D-Indian-Street-Racing-Game
Race Maruti 800, Maruti Suzuki Swift, Mahindra Scorpio-N &amp;amp; Mahindra Thar through rain-soaked Indian gullies at night. Free 3D browser racing game with missions, unlocks &amp;amp; mobile touch controls.

# Gully GP — Midnight Monsoon

A single-file 3D Indian street racing game built with **Three.js**, set in neon-lit, rain-soaked Indian gullies at night.

## Play

Open `index.html` directly in any modern desktop or mobile browser (or serve it with any static HTTP server).

## Controls

- **Desktop**: `W` / `↑` (Accelerate), `S` / `↓` (Brake / Reverse), `A` / `←` and `D` / `→` (Steer)
- **Mobile / Touch**: On-screen Left/Right steering and Gas/Brake pedals (auto-enabled on touch devices and narrow viewports)
- **HUD Actions**:
  - **Garage**: Switch between unlocked vehicles and levels
  - **FX: Auto / ON / OFF**: Automatically disables heavy post-processing effects if frame rate drops below 34 FPS on mobile
  - **Restart**: Reset the current race

## Vehicles & Unlock Missions

| Vehicle | Role | How to Use / Unlock |
| --- | --- | --- |
| **Maruti 800** | Starter | Unlocked by default |
| **Maruti Suzuki Swift** | Starter | Unlocked by default |
| **Tata Nano** | AI Rival | Competes on the grid |
| **Tata Indica** | AI Rival | Competes on the grid |
| **Mahindra Scorpio-N** | Unlockable | Finish **Top 3** in **Level 1: Monsoon Gully Sprint** |
| **Mahindra Thar** | Unlockable | Finish **P1 (1st)** in **Level 2: Midnight Bazaar Dash** |

Unlock progress and selected vehicle/level are saved locally in `localStorage`.

## Technical & Visual Features

1. **High-Poly Lofted Meshes**: Rounded superellipse-lofted bodies tailored per vehicle, curved windshields, chrome bumpers, and multi-part steering/spinning alloy wheels.
2. **Procedural Canvas Textures**: Cracked wet asphalt, red-and-white corner kerbs, and weathered painted gully walls with peeling plaster.
3. **GPU Instancing**: Overhead string lights, street-side stalls, and spectators (`THREE.InstancedMesh`).
4. **Night HDRI & Lighting**: Procedural moonlit sky dome with stars and clouds baked into `scene.environment` via `PMREMGenerator`, paired with blue night hemisphere light and moon shadow mapping.
5. **PBR Materials**: Clearcoated glossy car paint, metallic chrome bumpers, and wet road surfaces.
6. **Emissive Maps & Bloom**: Neon shop signs, lit building windows, headlights, and red tail lights with screen-space bloom.
7. **Volumetric Headlight Beams**: Additive Fresnel light cones visible in the night fog.
8. **Planar Reflections**: Mirrored reflection pass (`reflectionRT`) blended onto the wet road shader.
9. **Particle System**: Falling monsoon rain streaks and cornering tyre smoke.
10. **Selective Motion Blur**: Speed-driven background motion blur masked by `carMaskRT` so the player's vehicle stays sharp.

## SEO & Deployment

`index.html` includes meta description, keywords, Open Graph tags, Twitter/X card tags, and `Schema.org` `VideoGame` JSON-LD structured data. When hosting on a live domain, add your `<link rel="canonical" ... />` and `og:image` preview URL.
