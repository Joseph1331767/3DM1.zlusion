# demo-ui.js

## Quick Summary
UI controller for portable demo - handles sliders, file upload, buttons, and animation loop.

## Purpose
Bridges HTML controls to `AsteroidRenderer`:
- Slider inputs → renderer parameters
- File upload → albedo loading
- Toggle buttons → debug modes
- Animation loop → automatic rotation

## Connections
- **Imports from**: `AsteroidRenderer.js`
- **Exports to**: Window globals (button onclick handlers)
- **Used by**: `portable-demo.html` (via script tag)

## Code Walkthrough

### Lines 16-44: Slider Handlers
Each control updates renderer state and UI label display.

### Lines 46-56: Image Upload
FileReader → Image → renderer.loadAlbedo()

### Lines 58-71: Toggle Functions
Exposed as `window.toggleDebug()` etc. for onclick handlers.

### Lines 97-122: Sample Asteroid Generator
Procedurally creates a test asteroid with random noise texture. Useful for testing without loading external images.

### Lines 124-138: Animation Loop
Uses `requestAnimationFrame` to smoothly increment angle based on `animSpeed`.

## AI Navigation Tips

**When adding controls**:
1. Add HTML input in demo file
2. Add oninput handler here (follow pattern Lines 16-44)
3. Call `renderer.setParams()` with new parameter

**Simple utility file** - mostly DOM event handlers.

---

**Related Files**:
- [i_AsteroidRenderer.js.md](./i_AsteroidRenderer.js.md): Renderer it controls
- [i_portable-demo.html.md](../i_portable-demo.html.md): HTML UI layout
