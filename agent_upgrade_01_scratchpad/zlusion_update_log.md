# 🚀 Zlusion Library: Three.js Compatibility Update Log

This document outlines the technical hurdles encountered when integrating the Zlusion library into a **Three.js** environment and the architectural changes required to achieve true "Plug and Play" functionality.

## 1. The Core Conflict: Three.js "Chunk" System
Standard WebGL libraries usually expect a single, monolithic fragment shader. However, Three.js uses a **Chunk-Based Assembly** system.

### 🚩 The Issue
Internal Three.js chunks (like `map_fragment` for albedo and `normal_fragment` for bump maps) are hardcoded to use a varying named `vUv`.

### 📉 The Result
When Zlusion computes a "Warped UV" in the middle of a shader, any Three.js chunk that ran *before* or *independently* of the Zlusion call will sample the texture using the original, unwarped coordinates. This causes the "Static Albedo" effect where lighting rolls correctly but the texture remains frozen.

---

## 2. Required Library Enhancements

### 📐 A. Automated "vUv Shadowing"
To support Three.js without requiring the user to manually edit shader strings, the library should provide a **Material Wrapper** or **Macro Injection** helper.

**Proposed Feature:** `ZlusionThree.inject(material)`
This helper should automatically perform the following in `onBeforeCompile`:
1.  **Rename the Varying**: Rename the internal `varying vec2 vUv;` to `varying vec2 vUnwarpedUv;`.
2.  **Define a Proxy**: Redefine `vUv` as a mutable local variable:
    ```glsl
    // Start of fragment main()
    vec2 vWarpedUv = vUnwarpedUv;
    #if IS_ZLUSION == 1
       vWarpedUv = zlusion_compute(vZOriginalUv).uv;
    #endif
    #define vUv vWarpedUv
    ```
3.  **Why?**: By using a `#define`, every internal Three.js chunk encountered *afterwards* will automatically use the warped coordinates without knowing they were hijacked.

### 🔄 B. Native Coordinate Inversion (flipY)
Three.js defaults to `flipY = true` and uses Bottom-Up UVs (0 at bottom). Zlusion currently expects Top-Down data (0 at top).
- **Required Change**: Add a `u_flipY` uniform or a library setting to automatically handle the `1.0 - uv.y` inversion inside the Zlusion GLSL functions.

### 📦 C. Self-Describing GLB Assets
Currently, the user must manually map uniforms like `u_stripWidth` and `u_axisOffset` from the metadata.
- **Required Change**: Store these bake-time constants in the GLB `extras` field.
- **Goal**: Enable the `ZlusionRuntime` to automatically populate these uniforms when an asset is loaded, reducing the user's manual boilerplate to zero.

---

## 3. Recommended Architectural Pattern

### The "Material Plugin" Design
Instead of raw GLSL code, the library should provide a "Plugin" that hooks into the Three.js material lifecycle:

```javascript
import { ZlusionThree } from 'zlusion-lib';

const mat = new THREE.MeshStandardMaterial({ map: albedoTex });
// Plug and Play:
ZlusionThree.apply(mat, {
   asset: myZlusionAsset,
   loopMode: 'pingpong'
});
```

### Implementation Checklist for Lib Update:
- [ ] Add `ZlusionThree` namespace with `apply(material)` method.
- [ ] Implement robust `onBeforeCompile` string replacement logic for `vUv` shadowing.
- [ ] Update `ZlusionBaker` to include `stripWidth` and `axisOffset` in GLB `extras`.
- [ ] Update `ZlusionShader` to support internal Y-axis flipping.
- [ ] Update `ZlusionRuntime` to handle automated uniform mapping from `extras`.
