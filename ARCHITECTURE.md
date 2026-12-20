# Vertical City Sim — Architecture

## Product direction
A playable 3D city-building vertical slice built around a procedural hilly island, curved road planning, semantic buildings, underground X-Ray mode, municipal services, layered mobility, and a live city economy.

## Runtime stack
- Vite + React + TypeScript
- Three.js (direct renderer for predictable scene lifecycle and interaction)
- Zustand for simulation state
- Recharts for live population/finance telemetry
- Tailwind CSS for the glass HUD

## Modules
```
src/
  app/             App shell and HUD composition
  scene/           Three.js renderer, terrain, buildings, roads, picking and camera
  simulation/      Economy tick, city progression, service coverage and traffic
  state/           Zustand state and domain actions
  types/           Shared domain types
  styles/          Tailwind entry and global visual system
```

## Simulation boundaries
- The scene is a view of domain state; it does not own the authoritative city data.
- Zustand actions perform construction and upgrades; the renderer reconciles meshes from state.
- Economy ticks are deterministic and scaled by the selected simulation speed.
- Terrain uses layered trigonometric value fields as a fast deterministic FBM-like height function. The river is a carved valley ribbon.
- Roads are sampled Catmull-Rom curves. Slope/river crossings select surface, elevated or tunnel geometry.
- Buildings are semantic assemblies: plinth, podium, repeated floor modules and roof.
- Underground mode applies X-Ray materials to surface assets and reveals subway infrastructure.
- Service merging is based on adjacency; vertical stacking and park fusion are explicit domain actions.
- Traffic and citizen movement are lightweight agents on a multi-layer navigation abstraction. This first implementation uses a small local agent pool; it is ready to move path searches to a Worker when scale requires it.

## Controls
- Left click: select a building / place the selected tool.
- Right drag: orbit; middle drag: pan; wheel: zoom.
- WASD: move camera target.
- HUD: choose construction tools, X-Ray, heat layers and simulation speed.

## Development
```bash
npm install
npm run dev
npm run build
```

## Extension seams
1. Replace the deterministic height field with seeded Simplex/FBM and chunked LOD.
2. Replace local navigation with HPA* clusters and a Web Worker.
3. Add polygon parcel extraction from planar road graph faces.
4. Add physically based Sobel post-processing and custom GLSL terrain cutaway.
5. Persist cities with versioned save-game schemas.
