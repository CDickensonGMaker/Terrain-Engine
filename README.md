# Terrain Engine

This is the earlier standalone terrain lab. The engine has since been reworked several times, and the current version is built into my games *Broken Provinces: Dark Shadows* and *Tour of Hell*, where it builds playable maps from real-world elevation (height map) data. This repository keeps the lab as it was in May 2026.

The lab is built in Godot 4.7 and GDScript. It generates large outdoor maps for a Vietnam War strategy game: chunked heightmaps, erosion-carved valleys, rivers and lakes, jungle vegetation, and terrain that units can clear, dig and blow craters into.

![Water test scene](docs/images/water_test.jpg)

## What it does

- **Heightmap generation** (`core/terrain_engine.gd`): layered noise with domain warping, ridged multifractal mountains, height-dependent detail and optional particle-based hydraulic erosion.
- **Chunk streaming** (`core/terrain_manager.gd`, `core/terrain_chunk.gd`): a 3 km map split into 256 m chunks with a 2 m height sample, loaded and unloaded around the camera. Each chunk builds its own mesh and collision.
- **Water** (`water/`): one hydrology pass computes flow accumulation, then finds rivers, ponds, lakes, swamps and coastline. Each water type has its own mesh builder and shader, and all water is batched into one mesh.
- **Vegetation** (`vegetation/`): grid-based placement by terrain type and density zone, Poisson disk sampling (Bridson's algorithm) for natural spacing, and billboard trees for the middle distance.
- **Terrain modification** (`systems/`): craters and scarring from explosions, staged jungle clearing, and an engineering system for flattening, trenches, roads, berms and foxholes, with construction markers and dust effects.
- **Gameplay grid** (`core/gameplay_grid.gd`): per-cell metadata so game logic can ask "is this water, jungle, road?" without touching the mesh.
- **Fog of war** (`systems/fog_of_war.gd`) and quality presets (`core/quality_settings.gd`).

## Tech

- Godot 4.7, Forward+ renderer
- GDScript, about 11,400 lines across 30 scripts, plus 5 shaders
- No plugins or third-party code

## How to run

1. Open `project.godot` in Godot 4.7.
2. Run the main scene, `scenes/terrain_lab.tscn`.
3. Controls: WASD to move, mouse wheel to zoom, R to regenerate, T for wireframe, left click to place damage, right click to start a clearing.

`scenes/water_test.tscn` is a small, fast-loading map for checking every water type.

## Status

A finished lab, kept for reference. Erosion is off by default because it is slow at full map size. Some third-party vegetation textures are not included in this repository, so a few plant types may show without their textures.

## Credits

Jungle floor textures from Poly Haven (CC0). Erosion follows Nick McDonald's particle-based method; domain warping and ridged noise follow the 3DWorld blog and The Book of Shaders.

## License

All rights reserved. The code is shared so people can read it.
