# mythicalplazu

**Ruins of Ilvaran**: a small 3D computer graphics project. A hooded wanderer explores a mythical city of ruined temples, arches, obelisks and statues, and collects seven relics to awaken a crystal shrine.

Open `index.html` in a browser. It needs internet access to load Three.js r128 from a CDN.

## Controls
- WASD or arrow keys: walk (hold Shift to run)
- Space: jump
- Drag the mouse: look around; scroll to zoom
- Touch: left thumb to walk, right thumb to look, Jump button

## CG concepts used
- Scene graph and hierarchical transforms (the character's arms, staff and walk cycle)
- Procedural modelling with seeded randomness (temples, broken columns, walls, trees)
- Lighting: hemisphere, directional with soft shadow maps, flickering point lights
- Custom GLSL sky shader, exponential fog, emissive materials
- Instanced rendering (grass, rocks, paving) and static mesh merging to cut draw calls
- Third-person orbit camera, circle collision, platform heights, gravity and jumping
- 2D canvas minimap
