# ZlusionBaker.js

## Quick Summary
Orchestrator that analyzes images, generates normal maps, packs data with 16-bit precision, and exports as GLB files.

## Purpose
This is the **complete pipeline** for creating Zlusion assets. It:
1. Analyzes the albedo image (uses `ZlusionAnalyzer`)
2. Generates normal maps if not provided (uses `NormalGen`)
3. Encodes strip data with **16-bit precision** using a 2-row texture (eliminates "hairy edges")
4. Packs all textures into a binary GLB file (uses `GLBPacker`)
5. Embeds bake metadata (`stripWidth`, `alphaThreshold`, `axisOffset`, `rotationAngle`) in GLB for self-describing assets.

## Connections
- **Imports from**: 
  - `ZlusionAnalyzer` (pixel analysis)
  - `NormalGen` (normal map generation)
  - `GLBPacker` (binary GLB creation)
- **Exports to**: GLB ArrayBuffer ready for export/download
- **Used by**: 
  - Build tools, export workflows
  - Offline asset baking pipelines

## Key Concepts

### 16-Bit Precision Packing
**Problem**: 8-bit UNSIGNED_BYTE textures can only represent 256 discrete values for `top` and `height`. On large images (512px+), this causes jagged "hairy" silhouettes.

**Solution**: Use a 2-pixel-tall texture to store 16-bit values by splitting into high/low bytes:
```
Row 0: [TopHigh, TopLow, HeightHigh, 255]
Row 1: [HeightLow, Bias, Deviation, 255]
```
This gives 65,536 discrete values (256×256), providing smooth silhouettes even on large assets.

### Two-Row Encoding Layout
The data texture is **2 pixels tall × W pixels wide**:

**Row 0** (Top row):
- R: Top position (high byte)
- G: Top position (low byte)
- B: Height (high byte)
- A: 255 (fully opaque)

**Row 1** (Bottom row):
- R: Height (low byte)
- G: Bias (8-bit, 0-255)
- B: Deviation (8-bit, 0-255)
- A: 255 (fully opaque)

### Why This Layout?
- **Top & Height need precision**: These define silhouette edges, any rounding causes visible jaggies
- **Bias & Deviation are fine at 8-bit**: Visual wobble and flow effects don't need sub-pixel precision
- **2 rows instead of 1**: Allows storing 5 values using 8 RGBA channels total

## Code Walkthrough

### Lines 25-34: Analysis Phase
```javascript
const analysis = ZlusionAnalyzer.analyze(inputs.albedo, options);
const albedoCanvas = analysis.processedImage;
const width = analysis.width;
const height = analysis.height;
```
**Purpose**: Run pixel analysis to get strip metadata.

**Key detail**: Uses `processedImage` (potentially rotated) as the canonical albedo source, ensuring alignment between analysis and exported texture.

### Lines 36-44: Normal Map Generation
```javascript
let normalCanvas;
if (inputs.normal) {
    normalCanvas = NormalGen.generate(albedoCanvas);
} else {
    normalCanvas = NormalGen.generate(albedoCanvas);
}
```
**Note**: Both branches do the same thing (likely a remnant from refactoring).

**Purpose**: Always generate fresh normals from the rotated albedo to ensure pixel-perfect alignment. Even if user provides a normal map, it gets regenerated to match any rotation applied.

### Lines 46-60: Data Texture Setup
```javascript
dataCanvas.width = width;
dataCanvas.height = 2; // 2 Rows ← CRITICAL
const outPixels = new Uint8ClampedArray(width * 2 * 4); // 2 rows × 4 channels
```
**Purpose**: Create a 2-pixel-tall canvas for 16-bit precision encoding.

### Lines 62-92: 16-Bit Encoding Loop
```javascript
for (let i = 0; i < width; i++) {
    const top = Math.max(0, Math.min(1, rawData[i * 4 + 0]));
    const h = Math.max(0, Math.min(1, rawData[i * 4 + 1]));
    const bias = Math.max(0, Math.min(1, rawData[i * 4 + 2]));
    const dev = Math.max(0, Math.min(1, rawData[i * 4 + 3]));
    
    // 16-bit Encoding (Scale by 65535)
    const top16 = Math.floor(top * 65535);
    const h16 = Math.floor(h * 65535);
    
    // Split High/Low Bytes
    const topH = (top16 >> 8) & 0xFF;  // Upper 8 bits
    const topL = top16 & 0xFF;          // Lower 8 bits
    const hH = (h16 >> 8) & 0xFF;
    const hL = h16 & 0xFF;
```
**Purpose**: Convert 0-1 float values to 16-bit integers, then split into bytes.

**Math**:
- `top16 = floor(0.5 * 65535) = 32767`
- `topH = 32767 >> 8 = 127` (high byte)
- `topL = 32767 & 0xFF = 255` (low byte)
- Reconstruction: `(127 << 8) | 255 = 32767 / 65535 = 0.5`

### Lines 79-91: Pixel Writing
```javascript
// Row 0
const idx0 = i * 4;
outPixels[idx0 + 0] = topH;
outPixels[idx0 + 1] = topL;
outPixels[idx0 + 2] = hH;
outPixels[idx0 + 3] = 255; // Opaque

// Row 1
const idx1 = (width + i) * 4;
outPixels[idx1 + 0] = hL;
outPixels[idx1 + 1] = Math.floor(bias * 255);
outPixels[idx1 + 2] = Math.floor(dev * 255);
outPixels[idx1 + 3] = 255; // Opaque
```
**Purpose**: Write encoded values into correct pixel positions.

**Row calculation**: 
- Row 0: pixels 0 to width-1
- Row 1: pixels width to (2*width)-1

### Lines 98-112: Canvas to Buffer Conversion
```javascript
const getBuffer = async (canv) => {
    return new Promise(resolve => {
        canv.toBlob(blob => {
            const reader = new FileReader();
            reader.onloadend = () => resolve(reader.result);
            reader.readAsArrayBuffer(blob);
        }, 'image/png');
    });
};

const [albedoBuf, normalBuf, dataBuf] = await Promise.all([...]);
```
** Purpose**: Convert canvases to PNG ArrayBuffers for GLB embedding.

**Why PNG**: Lossless compression, preserves exact pixel values (critical for data texture).

**Parallel loading**: `Promise.all` converts all 3 textures simultaneously for speed.

### Lines 114-128: Metadata & GLB Packing
```javascript
const fullMetadata = {
    ...analysis.metadata,
    stripWidth: options.stripWidth || 1,
    alphaThreshold: options.alphaThreshold || 10,
    rotationAngle: options.rotationAngle || 0
};

const glb = GLBPacker.pack({
    albedo: albedoBuf,
    normal: normalBuf,
    data: dataBuf,
    extras: fullMetadata
});
```
**Purpose**: Combine analysis results with bake options, pack into GLB.

**Metadata includes**:
- `stripWidth`: How columns were grouped
- `alphaThreshold`: Opacity cutoff used
- `rotationAngle`: Pre-rotation applied
- `globalMaxRadius`, `centerOffset`: From analysis

**Why store metadata?**: GLB becomes **self-describing** - runtime can extract bake settings without manual configuration.

## Critical Values & Why They Exist

### Line 57: `dataCanvas.height = 2`
**Critical**: Must be exactly 2 rows for the dual-row encoding scheme.

**Shader dependency**: Shader must sample from row 0 (Y=0.25) and row 1 (Y=0.75) to reconstruct 16-bit values.

### Line 70: `* 65535`
**Why 65535?**: Maximum value of 16-bit unsigned integer (2^16 - 1).

**Precision**: Gives 65,536 discrete levels vs 256 with 8-bit.

**On 512px image**: 8-bit = 2px precision, 16-bit = 0.0078px precision (256x better).

### Line 74-77: Bit Shifting
```javascript
const topH = (top16 >> 8) & 0xFF;  // Shift right 8, keep lower 8 bits
const topL = top16 & 0xFF;          // Mask to get lower 8 bits
```
**Why `>> 8`?**: Shifts bits right by 8 positions, moving upper byte to lower byte position.

**Why `& 0xFF`?**: Masks to keep only the lowest 8 bits (255 in binary = 11111111).

### Line 84: `outPixels[idx0 + 3] = 255`
**Why always 255?**: Data texture must be fully opaque. Alpha=0 would cause texture sampling to blend with background/neighbors.

## Known Issues & Historical Fixes

### Issue: "Hairy" Silhouette Edges
**Symptom**: Jagged, stepped edges on rotated asteroids, especially on smooth curves.

**Root cause**: 8-bit UNSIGNED_BYTE precision insufficient for `top` and `height` values on large images.

**Fix**: This entire 16-bit encoding system (Lines 69-91). **This is the primary purpose of ZlusionBaker.**

**Alternative considered**: Float textures (`OES_texture_float`), but:
- Not universally supported (older mobile browsers)
- PNG export doesn't preserve float precision
- 16-bit strikes perfect balance (precision + compatibility)

### Issue: Normal Map Misalignment
**Symptom**: Lighting appears offset or rotated relative to color.

**Root cause**: User-provided normal map didn't match rotated albedo.

**Fix**: Line 41 - Always regenerate normals from the rotated `albedoCanvas`, ignoring user input.

**Tradeoff**: Can't use custom-authored normal maps, but guarantees alignment.

### Issue: Metadata Loss on Export
**Symptom**: Exported GLB assets lost their `stripWidth` setting, required manual re-configuration.

**Root cause**: Original version didn't embed metadata.

**Fix**: Lines 116-121 - Store all bake settings in GLB `extras` field, making assets self-contained.

## AI Navigation Tips

### When debugging precision issues:
1. Check Line 57: Is height exactly 2?
2. Verify Line 74-77: Bit operations correct?
3. Check shader: Is it reconstructing 16-bit values correctly?

### When modifying encoding:
- **Adding new metadata**: Update `fullMetadata` (Lines 116-121)
- **Changing precision**: Modify multiplier at Line 70 (currently 65535)
- **Different layout**: Would require shader changes too (coordinate sampling)

### When debugging export issues:
1. Check Line 100-104: Canvas to Blob conversion working?
2. Verify PNG format (lossless required for data texture)
3. Check GLBPacker: Is it correctly embedding all 3 textures?

### Performance notes:
- **Bottleneck**: `toBlob()` calls (Lines 100-105) - async and somewhat slow
- **Optimization**: Could use ImageData directly instead of canvas → blob → buffer
- **Tradeoff**: PNG compression reduces GLB file size significantly

### Common mistakes:
- Forgetting to provide rotated albedo to normal generator
- Using JPEG format (lossy, breaks data texture)
- Shader not updated to read 2-row texture format

---

**Related Files**:
- [i_ZlusionAnalyzer.js.md](./i_ZlusionAnalyzer.js.md): Performs the pixel analysis
- [i_NormalGen.js.md](../i_utils/i_NormalGen.js.md): Generates normal maps
- [i_GLBPacker.js.md](../i_formatters/i_GLBPacker.js.md): Creates binary GLB
- [i_Zlusion.js.md](./i_Zlusion.js.md): Original analyzer (similar algorithm)
