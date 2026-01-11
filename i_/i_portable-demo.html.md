# portable-demo.html

## Quick Summary
Standalone interactive demo showcasing A single HTML file containing all UI and logic for testing Zlusion rotation effects.

## Purpose
Complete self-contained demonstration:
- Interactive parameter controls (angle, warp, mirror, strip width)
- File upload for custom images
- Sample asteroid generator
- Debug visualization modes
- Real-time WebGL rendering

## Connections
- **Imports from**: `AsteroidRenderer.js`, `demo-ui.js`, shader files
- **Exports to**: Browser (viewable page)
- **Usage**: Open directly in browser, no build step required

## Key Sections

### HTML Structure
- Controls panel (sliders, buttons, file input)
- Canvas element for WebGL rendering
- Script imports (ES6 modules)

### Features
1. **Angle Control**: Manual rotation via slider
2. **Animation Speed**: Auto-rotation at adjustable speed
3. **Strip Density**: Adjusts analysis precision (1-16px)
4. **Warp Factor**: Spherical projection strength
5. **Mirror Shift**: Asymmetry wobble amount
6. **Debug Modes**: Grid overlay, axis visualization, profile distortion toggle

## AI Navigation Tips

**UI Layout**: Standard demo controls - good template for creating variations.

**Testing workflow**:
1. Load page
2. Click "Generate Sample" for quick test
3. Adjust parameters to see effects
4. Upload custom PNG for real assets

---

**Related Files**:
- [i_AsteroidRenderer.js.md](./i_src/i_AsteroidRenderer.js.md): Core WebGL logic
- [i_demo-ui.js.md](./i_src/i_demo-ui.js.md): Control handlers
- [i_asteroid.frag.md](./i_src/i_shaders/i_asteroid.frag.md): Fragment shader
