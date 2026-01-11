# asteroid.vert

## Quick Summary
Passthrough vertex shader that transforms 2D quad positions and forwards texture coordinates to fragment shader.

## Purpose
This is a minimal vertex shader that:
1. Positions a 2D billboard quad in clip space
2. Passes texture coordinates to the fragment shader unchanged
3. Provides no transformation logic (all rotation magic happens in fragment shader)

## Connections
- **Imports from**: None (pure GLSL)
- **Exports to**: Fragment shader via `varying vec2 v_texCoord`
- **Used by**:
  - `AsteroidRenderer.js` (provides vertex attributes)
  - `portable-demo.html` (WebGL setup)
  - `portable_client_sim.html` (client rendering)

## Key Concepts

### Vertex Attributes
- `a_position`: 2D quad corner positions (typically -1 to +1 in clip space)
- `a_texCoord`: UV coordinates (0-1 range) for texture mapping

### Varying Output
- `v_texCoord`: Interpolated per-fragment texture coordinate

### Billboard Rendering
This shader positions a simple 2D quad facing the camera. The quad acts as a "billboard" that always faces the viewer. All rotation effects are **illusions** created in the fragment shader.

## Code Walkthrough

### Line 1-3: Attribute Declarations
```glsl
attribute vec2 a_position;
attribute vec2 a_texCoord;
varying vec2 v_texCoord;
```
**Purpose**: Define inputs and outputs of the vertex shader.

- `a_position`: Provided by JavaScript (typically 4 corners: [-1,-1], [1,-1], [1,1], [-1,1])
- `a_texCoord`: Provided by JavaScript (typically 4 corners: [0,0], [1,0], [1,1], [0,1])
- `varying`: Keyword that automatically interpolates values across the triangle surface for fragment shader

### Line 4-7: Main Function
```glsl
void main() {
    gl_Position = vec4(a_position, 0.0, 1.0);
    v_texCoord = a_texCoord;
}
```
**Purpose**: Transform and forward data.

**Line 5**: `gl_Position = vec4(a_position, 0.0, 1.0);`
- Takes 2D position (X, Y)
- Extends to 4D clip space (X, Y, Z=0, W=1)
- Z=0 means "on the screen plane" (no depth)
- W=1 means "no perspective division needed"

**Line 6**: `v_texCoord = a_texCoord;`
- Simple passthrough of UV coordinates
- GPU interpolates these values across the quad surface
- Fragment shader receives interpolated coordinates for each pixel

## Visual Illusion Mechanics

### Why This is Simple
The vertex shader does **zero rotation** work. It's intentionally minimal because:

1. **Billboard design**: The quad is stationary in 3D space (always facing camera)
2. **Illusion-based**: Rotation is faked by manipulating texture sampling in fragment shader
3. **Performance**: Vertex shader runs only 4 times (quad corners), fragment shader runs millions of times

### The Trick
By keeping the geometry static and manipulating texture coordinates per-pixel, we can:
- Create convincing 3D rotation without 3D geometry
- Avoid expensive vertex transformations
- Support arbitrary rotation effects that would be impossible with geometry alone

## Critical Values & Why They Exist

### Line 5: Z = 0.0
**Why**: Positions the quad exactly on the "screen plane" in clip space. Makes it a perfect 2D overlay.

**Alternative**: If Z varied, we'd have actual 3D geometry, defeating the purpose of the illusion.

### Line 5: W = 1.0
**Why**: Disables perspective division. The quad appears the same size regardless of virtual "camera distance."

**Math**: In clip space, final position = (X/W, Y/W, Z/W). With W=1, no division occurs.

## Known Issues & Historical Fixes

### Non-Issue: No Matrix Transformations
**Expected?**: Many vertex shaders use model-view-projection matrices.

**Why not here?**: 
- The quad is a full-screen billboard (no need for camera transforms)
- Position attributes are already in clip space (-1 to +1)
- This simplicity is intentional, not a bug

## AI Navigation Tips

### When debugging rendering issues:
1. **Check attribute bindings**: Ensure JavaScript provides correct `a_position` and `a_texCoord`
2. **Verify quad coverage**: If nothing renders, check if positions span -1 to +1
3. **UV range**: Texture coordinates should be 0-1 (standard UV range)

### When modifying:
- **Need 3D rotation?**: Don't add it here. Keep illusion in fragment shader.
- **Need scaling?**: Better to do in JavaScript before binding attributes
- **Need multiple quads?**: Use instancing, not this shader

### Performance:
- **Vertex count**: 4 vertices (2 triangles per quad)
- **GPU load**: Negligible compared to fragment shader
- **Optimization**: Already optimal (can't simplify further)

### Common mistakes:
- Adding unnecessary matrix multiplications (defeats the purpose)
- Trying to do rotation here (breaks the illusion approach)
- Forgetting to interpolate `v_texCoord` (must be `varying`)

---

**Related Files**:
- [i_asteroid.frag.md](./i_asteroid.frag.md): Fragment shader (where the magic happens)
- [i_AsteroidRenderer.js.md](../i_AsteroidRenderer.js.md): Sets up vertex attributes
