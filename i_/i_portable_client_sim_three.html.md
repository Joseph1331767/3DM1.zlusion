# portable_client_sim_three.html

## Quick Summary
A feature-complete Three.js simulator demonstrating "Plug and Play" integration of Zlusion assets. It mirrors the functionality of the vanilla `portable_client_sim.html` but uses the Three.js rendering engine.

## Purpose
- **Validation**: Proves that Zlusion assets work correctly in a standard Three.js scene (lighting, shadows, PBR).
- **Reference Implementation**: Shows developers how to drag-and-drop assets and integrate them into their own games.
- **Debugging**: Isolate Three.js specific issues (like coordinate system flips).

## Key Implementation Details

1.  **Standard Material Integration**:
    *   The sim creates a `THREE.MeshStandardMaterial`.
    *   It loads textures (Albedo, Normal, Data).
    *   It calls `ZlusionThree.apply(material)` to inject the warp logic.

2.  **Coordinate Synchronization (Critical)**:
    *   **Texture Loading**: `texture.flipY = false`. We load textures "top-down" to match Zlusion's analytical data.
    *   **Shader Config**: `u_flipY: true` passed to `ZlusionThree.apply`. This tells the shader that the Three.js plane geometry UVs (V=0 at bottom) are inverted relative to our top-down textures.

3.  **Asset Loading**:
    *   Uses `ZlusionBaker` to bake raw images into GLB assets on the fly.
    *   Extracts `metadata` (strip width, max radius) from the GLB extras.
    *   Applies metadata via `material.userData.zlusion.applyMetadata()`.

## User Interface
- **Drop Zone**: Global drag-and-drop handler for custom sprites.
- **Controls**: 
    - Strip Width (Bake time)
    - Rotation (Runtime)
    - Light Intensity (Three.js PBR)

## Related Files
- [i_ZlusionThree.js.md](./src/lib/i_ZlusionThree.js.md): The integration helper used here.
