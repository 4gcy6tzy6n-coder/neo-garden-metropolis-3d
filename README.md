# 山巅星城 · Neo-Garden Metropolis 3D

A single-file procedural 3D night-city overlook scene built with [Three.js](https://threejs.org/) (`r164`), featuring custom GLSL shaders, PMREM twilight environment reflections, and merged-geometry PBR skyscraper modeling.

## Scene Highlights

- **Mountain Overlook Foreground**: Sculpted irregular stone trail, warm bollard lanterns, timber post-and-rail fence, mossy boulders, instanced wild grass, fireflies, multi-tiered pine slopes, and an overhanging framing tree.
- **Bridges, Viaduct & Waterfront**: Multi-span arched river bridges with parabolic ribs, spandrel columns, cutwater piers, openwork railings, cantilever streetlamps, sloped approach ramps, a curved east-bank waterfront viaduct with flush T-junctions, stone quay walls, riverboats, and multi-part 3D traffic.
- **Landmarks**:
  - **Golden Citadel**: Multi-tiered fluted spire with 16 vertical ribs, gallery decks, buttress arches, companion obelisk spires, and an upper orbital halo ring.
  - **Botanical Sakura Conservatory**: Translucent geodesic glass dome with top oculus ring, glazed entrance vestibule, and an instanced cherry-blossom canopy tree.
  - **Terraced Waterfalls & Waterfront Pavilion**: Animated GLSL waterfall curtains fed by rooftop reflecting basins, plus an integrated octagonal stepped waterfront dome pavilion.
  - **Sculpted Holographic Whale & Sky-Shuttles**: Animated lathe-sculpted holographic whale and spline-flying aerocars.
- **7 Skyscraper Archetypes (Merged-Geometry PBR)**: `artdeco`, `ecotower`, `diagrid`, `twin`, `curved`, `cantilever`, and `atrium` (with animated external glass elevators), using 4-map procedural PBR curtain-wall textures (`map`, `emissiveMap`, `bumpMap`, `roughnessMap`) and a procedural twilight PMREM reflection map.

## Run Locally

```bash
python3 -m http.server 8766
```

Then open <http://localhost:8766/index.html> in your browser.

## Controls

- **Mouse**: Left-drag to orbit, scroll to zoom, right-drag to pan.
- **Camera Presets (`1`–`6`)**:
  - `1` 山径全景 (Mountain Overlook Vista)
  - `2` 石阶灯影 (Trail & Lanterns)
  - `3` 樱花温室 (Sakura Conservatory)
  - `4` 金色穹塔 (Golden Citadel)
  - `5` 江桥夜泊 (River Bridges & Boats)
  - `6` 云端飞梭 (Aerial Skyline)
- **`H`**: Toggle HUD visibility.
