# AsteroidRenderer.js

## Quick Summary
WebGL renderer that loads shaders, performs inline analysis, and renders the Zlusion rotation illusion.

## Purpose
Standalone renderer for `portable-demo.html`:
- Loads and compiles vertex/fragment shaders from files
- Performs inline image analysis (simpler version of ZlusionAnalyzer)
- Manages WebGL textures (albedo, data)
- Renders fullscreen quad with rotation illusion
- Updates uniforms for interactive controls

## Connections
- **Imports from**: None (standalone)
- **Uses shaders**: `asteroid.vert`, `asteroid.frag`
- **Used by**: `demo-ui.js`, `portable-demo.html`

## Key Concepts

### Inline Analysis (Lines 116-238)
Performs simplified per-column silhouette detection directly in renderer (similar to Zlusion.js but embedded).

**Note**: Has a bug at Line 146 - references undefined `top`/`height` variables. Should be:
```javascript
const top = first === -1 ? 0 : first;
const height = first === -1 ? 0 : (last - first + 1);
rows.push({ top, height, count, sumY });
```

### WebGL Setup (Lines 30-76)
- Loads shader source from files
- Compiles and links GLSL program
- Caches uniform/attribute locations

### Texture Management
- **Albedo** (Line 102-109): NEAREST filtering, REPEAT wrap on Y (for vertical wrapping)
- **Data** (Line 229-234): Float texture (1px tall), NEAREST filtering

## Code Walkthrough

### Lines 25-28: Async Init
Fetches shader files and sets up WebGL buffers.

### Lines 89-92: Parameter Updates
`setParams()` merges new state and triggers re-render.

### Lines 94-114: Albedo Loading
Loads image, resizes canvas to match, creates texture, runs analysis.

### Lines 240-278: Render Loop
Binds textures, sets all uniforms, draws fullscreen quad.

## Critical Values

### Line 109: `gl.TEXTURE_WRAP_T = gl.REPEAT`
**Critical**: Allows vertical texture wrapping for seamless rotation illusion.

### Line 232: Float Texture
Uses `gl.FLOAT` for high-precision data texture (requires OES_texture_float extension).

### Line 257: Angle Normalization
`angle / 360` converts degrees to 0-1 range for shader.

## Known Issues

### Line 146: Undefined Variables
Bug - `top` and `height` not defined before `rows.push()`. Likely causes runtime error or uses undefined values from outer scope.

## AI Navigation Tips

**When debugging rendering**:
1. Check Line 236: Is OES_texture_float supported?
2. Verify shader compilation (Lines 39-47): Check console for errors
3. Inspect data texture visually: Should show strip silhouettes

**When modifying**:
- Add uniforms: Update `locs` object (Lines 61-75) AND `render()` (Lines 257-265)
- Change analysis: Modify inline silhouette detection (Lines 129-216)

---

**Related Files**:
- [i_asteroid.frag.md](./i_shaders/i_asteroid.frag.md): Fragment shader it uses
- [i_Zlusion.js.md](./i_lib/i_Zlusion.js.md): Reference for analysis algorithm
- [i_demo-ui.js.md](./i_demo-ui.js.md): UI controls for this renderer
