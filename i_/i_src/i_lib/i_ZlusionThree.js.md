# ZlusionThree.js

## Quick Summary
Three.js integration helper that automates "vUv shadowing" and uniform injection.

## Purpose
Enables "Plug and Play" support for Three.js:
- Injects Zlusion uniforms into standard Three.js materials
- Hijacks the `vUv` varying used by internal Three.js chunks (albedo, normals, lighting)
- Automates `onBeforeCompile` boilerplate
- Provides a helper for metadata-driven uniform setup

## Connections
- **Imports from**: `ZlusionShader.js`
- **Used by**: External Three.js applications
- **Applies to**: `THREE.MeshStandardMaterial`, `THREE.MeshBasicMaterial`, etc.

## Key Concepts

### vUv Shadowing (Line 42-65)
Three.js shaders are composed of many "chunks". Most sample textures using `vUv`. To make these chunks use the warped Zlusion coordinates:
1.  We define `vUv` as a macro: `#define vUv vWRP` inside the `main()` function.
2.  `vWRP` is a local variable holding the result of `zlusion_compute()`.
3.  We also shadow `vMapUv`, `vNormalMapUv`, `vEmissiveMapUv` etc. because newer Three.js versions use distinct varyings for different maps.
4.  This ensures **all** standard material features (albedo, normal, roughness, metalness) automatically use the warped coordinates.

### Varying Synchronization
To ensure the fragment shader has access to the original UVs before Three.js messes with them:
-   We inject `varying vec2 v_zlusionUV;` into both Vertex and Fragment shaders.
-   Vertex: `v_zlusionUV = uv;` (Capture original UV)
-   Fragment: `zlusion_compute(v_zlusionUV)` (Calculate warp)

### Automated Metadata Mapping (Line 80-87)
`applyMetadata(metadata)` takes the object returned by `ZlusionRuntime.load()` and automatically sets:
- `u_stripWidth`
- `u_axisOffset`
- `u_globalMaxRadius`

## Code Walkthrough

### Lines 22-26: Uniform Injection
Merges `ZlusionShader.uniforms` into the Three.js shader object. Adds `u_flipY` and `u_axisOffset`.

### Lines 30-38: Vertex Injection
Adds `varying vec2 v_zlusionUV` and passes `uv` from attributes.

### Lines 45-65: Fragment Proxy
```glsl
void main() {
    ZlusionResult zRes = zlusion_compute(v_zlusionUV);
    vec2 vWRP = zRes.uv;
    #define vUv vWRP
    #define vMapUv vWRP
    // ... shadows for all maps
    if (zRes.discardPixel) discard;
```
Calculates rotation warped UVs *once* and stores them in `vWRP`. The defines then forcedly redirect all Three.js texture lookups to use `vWRP`.

## AI Navigation Tips

**When using in Three.js**:
```javascript
import { ZlusionThree } from './src/lib/index.js';
ZlusionThree.apply(myMaterial);
// After loading GLB:
myMaterial.userData.zlusion.applyMetadata(asset.metadata);
```

---

**Related Files**:
- [i_ZlusionShader.js.md](./shaders/i_ZlusionShader.js.md): Core logic injected here
- [i_ZlusionRuntime.js.md](./runtime/i_ZlusionRuntime.js.md): Provides metadata for this helper
