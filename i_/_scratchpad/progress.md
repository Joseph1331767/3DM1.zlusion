# SCRATCHPAD: Core Library Documentation Progress

## Completed Files
- [x] i_asteroid.frag.md - COMPREHENSIVE (line-by-line shader analysis)
- [x] i_asteroid.vert.md - Complete (simple passthrough)
- [x] i_Zlusion.js.md - COMPREHENSIVE (detailed algorithm walkthrough)

## Files to Document (Remaining)

### Core (`src/lib/core/`)
- [ ] ZlusionBaker.js - Orchestrator: analysis + normal gen + 16-bit packing + GLB export
- [ ] ZlusionAnalyzer.js - Nearly identical to Zlusion.js, may reference it

### Formatters (`src/lib/formatters/`)
- [ ] GLBPacker.js - Binary GLB packing logic

### Runtime (`src/lib/runtime/`)
- [ ] ZlusionRuntime.js - THREE.js integration wrapper

### Shaders (lib) (`src/lib/shaders/`)
- [ ] ZlusionShader.js - Shader string management

### Utils (`src/lib/utils/`)
- [ ] NormalGen.js - Normal map generation from albedo

### Root Files
- [ ] AsteroidRenderer.js - WebGL renderer, sets uniforms, manages textures
- [ ] demo-ui.js - UI controls for demos
- [ ] index.js - Export aggregator

### HTML Demos
- [ ] portable-demo.html - Standalone full demo
- [ ] portable_client_sim.html - Client simulator

## Key Insights

### ZlusionBaker.js (Lines 46-92)
**Purpose**: 16-bit precision data packing
- Row 0: TopHigh, TopLow, HeightHigh, 255
- Row 1: HeightLow, Bias, Deviation, 255
- Creates 2-pixel tall texture (double precision vs 8-bit)
- **Critical fix for "hairy edges"**

### ZlusionAnalyzer.js
- Almost IDENTICAL to Zlusion.js
- Appears to be refactored version (returns processedImage canvas)
- Can cross-reference Zlusion.js doc

### AsteroidRenderer.js (Line 146)
**BUG**: Line 146 references undefined variables (top, height not declared before use)
- Should be: `const top = first === -1 ? 0 : first;`
- Should be: `const height = first === -1 ? 0 : (last - first + 1);`

### Key Connections
Zlusion.js / ZlusionAnalyzer → ZlusionBaker → GLBPacker → GLB file
GLB file → ZlusionRuntime → THREE.js scene
Standalone: albedo image → AsteroidRenderer (inline analysis) → WebGL canvas

## Documentation Strategy
- **Full details**: ZlusionBaker (16-bit packing critical), GLBPacker (binary format)
- **Reference existing**: ZlusionAnalyzer → point to Zlusion.js
- **Concise**: demo-ui.js, index.js (simple utility files)
- **Important**: AsteroidRenderer (ties everything together in standalone mode)
