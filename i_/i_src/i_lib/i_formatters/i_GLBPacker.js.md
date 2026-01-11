# GLBPacker.js

## Quick Summary
Minimal dependency-free GLB binary writer that packs quad mesh + 3 textures (albedo, normal, data) into glTF 2.0 binary format.

## Purpose
Creates self-contained `.glb` files containing:
- Standard quad mesh (2 triangles, -0.5 to +0.5 size)
- UV coordinates (standard 0-1 mapping)
- Three embedded PNG textures (albedo, normal, emissive/data)
- Metadata stored in `asset.extras`

## Connections
- **Imports from**: None (pure JavaScript, no dependencies)
- **Exports to**: ArrayBuffer (GLB binary ready for download/export)
- **Used by**: `ZlusionBaker.js` (final export step)

## Key Concepts

###GLB Binary Format
GLB = Binary glTF container with JSON + binary data in single file:
```
[12-byte header: magic, version, length]
[JSON chunk: mesh, materials, textures metadata]
[BIN chunk: vertex data, indices, embedded PNG images]
```

### Quad Mesh Geometry
Standard 2-triangle billboard:
- Vertices: 4 corners at (-0.5,-0.5,0) to (0.5,0.5,0)
- UVs: Standard mapping (0,0)=top-left, (1,1)=bottom-right
- Indices: [0,1,2, 2,1,3] counter-clockwise winding

### Texture Assignments
- **Albedo** → `baseColorTexture` (PBR material)
- **Normal** → `normalTexture`  
- **Data** → `emissiveTexture` (repurposed for Zlusion data with NEAREST filtering)

## Code Walkthrough

### Lines 21-40: Mesh Data Definition
Standard quad geometry. UVs use (0,0)=top-left convention (glTF standard).

### Lines 49-69: `addBuffer()` Helper
Appends buffers to binary chunk with 4-byte alignment padding (glTF requirement).

### Lines 72-96: Accessors for Mesh Data
Defines how to interpret binary data:
- Accessor 0: Indices (UNSIGNED_SHORT, 6 elements)
- Accessor 1: Positions (FLOAT VEC3, 4 vertices)
- Accessor 2: UVs (FLOAT VEC2, 4 vertices)

### Lines 98-117: Image Embedding
Embeds PNG buffers directly in GLB. Each gets a bufferView → image → texture chain.

### Lines 135-140: Data Texture Special Handling  
```javascript
material.emissiveTexture = { index: texIndices[2] };
textures[texIndices[2]].sampler = 0; // NEAREST
```
**Critical**: Data texture must use NEAREST filtering (no interpolation). Assigned to emissive channel to make it accessible in shaders.

### Lines 145-171: JSON Structure
Creates complete glTF JSON with all metadata, materials, textures, and mesh definitions.

### Lines 178-214: Binary Assembly
Constructs final GLB by concatenating:
1. 12-byte header (magic "glTF", version 2, total size)
2. JSON chunk (padded to 4-byte alignment)
3. BIN chunk (all binary data sequentially)

## Critical Values

### Line 120: Sampler Settings
```javascript
{ magFilter: 9728, minFilter: 9728, wrapS: 33071, wrapT: 33071 }
```
- `9728` = `GL_NEAREST` (no interpolation)
- `33071` = `GL_CLAMP_TO_EDGE` (no wrapping)

**Why**: Data texture pixels must be read exactly, not blended.

### Line 149: `extras: payload.extras`
Embeds bake metadata (stripWidth, alphaThreshold, etc.) in GLB for self-describing assets.

## AI Navigation Tips

**When debugging exports**:
- Check Line 186: Magic number must be `0x46546C67` ("glTF" in ASCII)
- Verify padding (Line 200, 212): GLB spec requires 4-byte alignment
- Ensure PNG format: Data texture must be lossless

**When modifying**:
- Adding textures: Update `imgBuffers` array (Line 99) and material assignments
- Different mesh: Modify vertices/UVs (Lines 21-39)  
- Metadata: Add to`payload.extras` object

---

**Related Files**:
- [i_ZlusionBaker.js.md](../i_core/i_ZlusionBaker.js.md): Prepares data and calls this packer
