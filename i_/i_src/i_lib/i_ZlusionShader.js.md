# ZlusionShader.js

## Quick Summary
GLSL shader code library providing reusable Zlusion rotation logic as injectable fragments.

## Purpose
**Alternative shader approach** - instead of standalone files, thisProvides modular GLSL chunks that can be injected into existing THREE.js or custom shaders.

## Connections
- **Imports from**: None
- **Exports to**: String constants (GLSL code)
- **Used by**: THREE.js materials, custom shader integrations

## Key Concepts

This is an **alternative implementation** of the same rotation logic as `asteroid.frag`, but packaged for integration into larger shader systems.

### Unified Uniforms (Lines 13-23)
Standardized uniform interface for any shader system.

### Fragment Core (`zlusion_compute`) 
Lines 108-348: Nearly identical logic to `asteroid.frag`:
- Strip quantization
- Data texture sampling  
- Spherical mapping
- Rotation and wrapping

### Additional Features
- **Blend modes** (Lines 124-174): Step, Linear, Smoothstep strip interpolation
- **Loop modes** (Lines 329-342): Loop, PingPong, Clamp
- **Normal helper** (`zlusion_applyGeometricNormal`): Applies spherical curvature to normals
- **u_flipY**: Inverts Y-axis for compatibility with Bottom-Up coordinate systems (e.g., Three.js).
- **u_axisOffset**: Provides a vertical offset for the rotation axis.

## Differences from asteroid.frag

1. **Modular**: Returns `ZlusionResult` struct instead of directly setting `gl_FragColor`
2. **Extended features**: Blend modes, loop modes not in standalone shader
3. **Coordinate conversion** (Line 115): Supports `u_flipY` to handle Bottom-Up (Three.js) coordinates by inverting Y to match Zlusion's internal Top-Down analysis.
4. **Normal integration**: Includes geometric normal transformation

## Code Reference

For detailed rotation algorithm, see:  
**[i_asteroid.frag.md](../i_shaders/i_asteroid.frag.md)**

Core math is identical - this is a refactored, feature-extended version.

## AI Navigation Tips

**Choose this shader when**:
- Integrating into THREE.js materials
- Need blend/loop mode features
- Building custom shader pipelines

**Use asteroid.frag when**:
- Standalone WebGL implementation
- Simpler, direct approach needed

---

**Related Files**:
- [i_asteroid.frag.md](../i_shaders/i_asteroid.frag.md): Standalone shader version
