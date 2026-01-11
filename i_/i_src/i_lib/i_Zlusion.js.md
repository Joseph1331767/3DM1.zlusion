# Zlusion.js

## Quick Summary
CPU-side image analyzer that generates the data texture required for the Zlusion rotation shader to perform spherical projection.

## Purpose
This is the **baker** component of the Zlusion system. It:
1. Analyzes a 2D sprite image pixel-by-pixel
2. Detects vertical silhouette boundaries (top/bottom of opaque pixels per column)
3. Calculates strip metadata (position, height, asymmetry bias, radial deviation)
4. Generates a 1-pixel-tall data texture that the shader reads for rotation logic
5. Provides optional preprocessing (rotation, center-of-mass calculations)

## Connections
- **Imports from**: None (standalone ES6 class)
- **Exports to**: 
  - Data texture (Float32Array) → shader via WebGL
  - Helper method `uploadToTexture()` for GL integration
- **Used by**:
  - `ZlusionBaker.js` (wraps this with additional pipeline logic)
  - `portable-demo.html` (directly for standalone analysis)
  - Demo UIs that generate Zlusion assets

## Key Concepts

### Data Texture Format
The output is a **1xW texture** where W = image width. Each pixel encodes metadata for that vertical strip:
```
R: Top position (0-1 normalized)
G: Height (0-1 normalized)
B: Bias (0-1, where 0.5 = centered, deviation = asymmetry)
A: Radial deviation (0-1, where 0.5 = mean height, >0.5 = bulge, <0.5 = dip)
```

### Strip-Based Analysis
Instead of treating the image as a whole, this analyzer processes **vertical strips** (columns of pixels). Each strip's geometry is analyzed independently to support per-strip rotation effects in the shader.

### Box Filtering
To reduce jitter and create stable 3D volumes, columns are grouped into strips of `stripWidth` and their measurements are averaged (Lines 149-181).

### Asymmetry Detection
The analyzer calculates each strip's center-of-mass (CoM) vertically. Strips offset from the global center axis represent "lumpy" mass distribution, which drives the wobble effect in the shader.

### Radial Deviation
Measures how much each strip's height deviates from the mean. Used for flow distortion in the shader (thicker = slower rotation appearance).

## Code Walkthrough

### Lines 19-24: `analyze()` Parameters
```javascript
static analyze(imageSource, options = {}) {
    const stripWidth = options.stripWidth || 1;
    const alphaThreshold = options.alphaThreshold || 5;
    const rotationAngle = options.rotationAngle || 0;
    const centerOnGravity = options.centerOnGravity !== undefined ? options.centerOnGravity : false;
```
**Purpose**: Define analysis behavior.

- `stripWidth`: How many pixel columns to average together (1 = max precision, higher = more stable)
- `alphaThreshold`: Minimum alpha (0-255) to consider pixel "opaque" (5 = nearly transparent counts)
- `rotationAngle`: Optionally pre-rotate the image before analysis (degrees)
- `centerOnGravity`: If true, shift output to center the mass (not currently used in shader)

### Lines 30-52: Optional Rotation Preprocessing
```javascript
if (Math.abs(rotationAngle) > 0.1) {
    // Rotate image via canvas 2D transform
    ctx.translate(width / 2, height / 2);
    ctx.rotate(rad);
    ctx.drawImage(imageSource, -width / 2, -height / 2);
}
```
**Purpose**: Allow analyzing rotated views of the asset without modifying source.

**Use case**: If your sprite is at a diagonal, rotate it to vertical for optimal strip alignment.

**Why smooth?**: `imageSmoothingEnabled` prevents aliasing during rotation (Line 40-41).

### Lines 60-68: Extract Pixel Data
```javascript
const imgData = ctx.getImageData(0, 0, width, height);
const pixels = imgData.data; // Uint8ClampedArray: [R,G,B,A, R,G,B,A, ...]
const colData = new Float32Array(width * 4); // Output buffer
```
**Purpose**: Get raw RGBA pixel data from canvas.

**Layout**: `pixels[(y * width + x) * 4 + 3]` = alpha of pixel at (x, y)

### Lines 75-147: Per-Column Silhouette Detection
This is the **heart of the analyzer**.

#### Finding Largest Contiguous Segment (Lines 87-115)
```javascript
for (let y = 0; y < height; y++) {
    const alpha = pixels[(y * width + x) * 4 + 3];
    const isOpaque = alpha > alphaThreshold;
    
    if (isOpaque) {
        if (currentStart === -1) currentStart = y;
    } else {
        if (currentStart !== -1) {
            // Segment ended
            const h = y - currentStart;
            if (h > maxSegHeight) {
                maxSegHeight = h;
                bestStart = currentStart;
                bestEnd = y - 1;
            }
            currentStart = -1;
        }
    }
}
```
**Purpose**: Find the tallest vertical run of opaque pixels.

**Why largest segment?**: Some sprites have "floaties" (small disconnected pixels above/below main body). We want the main silhouette only.

**Algorithm**:
1. Scan top to bottom
2. Track start/end of each contiguous opaque region
3. Keep whichever region is tallest

#### Computing Strip Metadata (Lines 122-146)
```javascript
for (let y = first; y <= last; y++) {
    const a = pixels[(y * width + x) * 4 + 3];
    if (a > alphaThreshold) {
        sumY += y;
        segPixels++;
    }
}
pixelCount = segPixels;
```
**Purpose**: Calculate:
- `pixelCount`: Number of opaque pixels in segment
- `sumY`: Sum of Y coordinates (for CoM calculation later)

**Stored temporarily**:
- `colData[x*4+0]` = raw top (pixels)
- `colData[x*4+1]` = raw height (pixels)
- `colData[x*4+2]` = pixelCount
- `colData[x*4+3]` = sumY

### Lines 149-181: Box-Filtered Averaging
```javascript
for (let s = 0; s < width; s += stripWidth) {
    let avgTop = 0;
    let avgH = 0;
    // ... accumulate
    if (validInStrip > 0) {
        avgTop /= validInStrip;
        avgH /= validInStrip;
        // Write average back to all columns in strip
        for (let x = s; x < end; x++) {
            colData[x * 4 + 0] = avgTop;
            colData[x * 4 + 1] = avgH;
        }
    }
}
```
**Purpose**: Smooth out single-pixel variations that would cause jitter in the shader.

**Why?**: If stripWidth=4, all 4 columns in a group get the same top/height. This creates a stable 3D volume.

**Effect**: Reduces "breathing" artifacts where thin strips would wobble during rotation.

### Lines 183-192: Mean Height Calculation
```javascript
for (let x = 0; x < width; x++) {
    if (colData[x * 4 + 1] > 0) {
        totalHeight += colData[x * 4 + 1];
        validColumns++;
    }
}
const meanHeight = validColumns > 0 ? totalHeight / validColumns : 1;
```
**Purpose**: Calculate average strip height across the entire image.

**Used for**: Radial deviation encoding (Line 210) to detect "lumps" and "dips".

### Lines 194-223: Final Normalization Pass
```javascript
const topNorm = rawTop / height;          // Normalize to 0-1
const heightNorm = rawH / height;
const avgY = sY / pCount;                 // Center of mass (Y coord)
const biasNorm = ((avgY - globalCenter) / height) + 0.5; // Asymmetry
```
**Purpose**: Convert raw pixel values to 0-1 normalized range for shader consumption.

**Bias encoding** (Line 204):
- `avgY`: Average Y coordinate of opaque pixels in this strip
- `globalCenter`: Image vertical center
- If `avgY` is above center → bias < 0.5 → strip pulls upward
- If `avgY` is below center → bias > 0.5 → strip pulls downward

#### Radial Deviation (Lines 210-211)
```javascript
const radialRatio = rawH / meanHeight;
const encodedDeviation = Math.max(0, Math.min(1, (radialRatio - 1.0) * 1.0 + 0.5));
```
**Purpose**: Encode how much this strip's height deviates from average.

**Mapping**:
- `radialRatio = 1.0` (strip = mean height) → `encodedDeviation = 0.5`
- `radialRatio = 1.5` (strip 50% taller) → `encodedDeviation = 1.0`
- `radialRatio = 0.5` (strip 50% shorter) → `encodedDeviation = 0.0`

**Used for**: Flow distortion in shader (thicker strips appear to rotate slower).

### Lines 225-235: Global Max Radius
```javascript
for (let x = 0; x < width; x++) {
    const rawTop = colData[x * 4 + 0] * height;
    const rawH = colData[x * 4 + 1] * height;
    const distTop = Math.abs(rawTop - globalCenter);
    const distBot = Math.abs((rawTop + rawH) - globalCenter);
    globalMaxRadius = Math.max(globalMaxRadius, distTop, distBot);
}
```
**Purpose**: Find the furthest opaque pixel from the image center across all strips.

**Used for**: Metadata only (returned but not currently used by shader).

**Potential use**: Could scale spherical projection globally instead of per-strip.

### Lines 237-241: Center-of-Mass Offset (Optional)
```javascript
if (centerOnGravity && comPixelCount > 0) {
    const globalCoM = comSumY / comPixelCount;
    centerOffset = -1.0 * (globalCoM - globalCenter) / height;
}
```
**Purpose**: Calculate how much to vertically shift rendering to center the perceived mass.

**Currently**: Not actively used by shader, but available for future enhancements.

### Lines 252-277: `uploadToTexture()` Helper
```javascript
uploadToTexture: (gl) => {
    const tex = gl.createTexture();
    const ext = gl.getExtension('OES_texture_float');
    
    if (ext) {
        gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, width, 1, 0, gl.RGBA, gl.FLOAT, colData);
    } else {
        // Fallback to 8-bit (loses precision)
        const byteData = new Uint8Array(width * 4);
        for (let i = 0; i < byteData.length; i++) {
            byteData[i] = Math.floor(colData[i] * 255);
        }
        gl.texImage2D(..., gl.UNSIGNED_BYTE, byteData);
    }
    
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
    // ...
}
```
**Purpose**: Convenience method to upload the data texture to WebGL.

**Critical settings**:
- `gl.NEAREST`: No interpolation (each strip must read exact data pixel)
- `gl.CLAMP_TO_EDGE`: Prevent wrapping at image edges
- `gl.FLOAT` (preferred): Full precision for top/height values
- `gl.UNSIGNED_BYTE` (fallback): 8-bit precision (can cause "hairy" edges)

**Precision issue**: 8-bit textures can only encode 256 discrete values for `top` and `height`. On large images, this causes jaggies. Float textures solve this.

## Critical Values & Why They Exist

### Line 5: `alphaThreshold = 5`
**Why 5 and not 0?**: Allows nearly transparent pixels (anti-aliasing edges) to be excluded from silhouette while keeping fully opaque pixels. Prevents "halo" effects.

### Line 20: `stripWidth = 1`
**Default**: Maximum precision (one data pixel per image column).
**Higher values**: More stable volume, less responsive to detail.
**Tradeoff**: 1 = sharpest but may jitter, 4-8 = smoother but loses detail.

### Line 69: `globalCenter = height / 2`
**Why**: Defines the rotation axis as horizontal centerline of image.
**Effect**: Strips above/below this line contribute to asymmetry bias.

### Line 211: `* 1.0 + 0.5`
**Why `1.0` multiplier?**: Controls sensitivity of radial deviation encoding. Higher = more aggressive deviation detection.
**Why `+ 0.5`?**: Centers the encoding so 0.5 = neutral (average height).

### Line 272: `gl.NEAREST`
**Critical**: Must not interpolate between strip data pixels. Each strip must read its own exact metadata, not a blend of neighbors.

## Known Issues & Historical Fixes

### Issue: "Hairy" Edges / Jagged Silhouettes
**Symptom**: Visible steps in the rendered silhouette, especially on smooth curves.

**Root cause**: 8-bit UNSIGNED_BYTE precision limits `top` and `height` to 256 discrete values. On a 512px tall image, that's only 2-pixel precision.

**Fix**: Use `OES_texture_float` extension (Line 257) for full precision. Modern browsers support this.

**Fallback**: If extension unavailable, use smaller images or accept reduced quality.

### Issue: "Breathing" Artifacts
**Symptom**: Strips appear to expand/contract rhythmically during rotation.

**Root cause**: Single-pixel variations in strip height caused by jagged silhouettes.

**Fix**: Box-filtered averaging (Lines 149-181) smooths out variations across `stripWidth` columns.

### Issue: Disconnected "Floaties"
**Symptom**: Small detached pixels above/below main sprite would create incorrect strip heights.

**Root cause**: Original code used first/last opaque pixel regardless of gaps.

**Fix**: Lines 87-115 find the **largest contiguous segment** only, ignoring small disconnected regions.

### Issue: Off-Center Rotation
**Symptom**: Sprite appears to orbit around a point instead of rotating in place.

**Root cause**: Sprite's center-of-mass doesn't align with image center.

**Partial fix**: `centerOnGravity` option (Lines 237-241) calculates offset, but shader doesn't currently use it.

**Workaround**: Pre-process sprite to center it before analysis.

## AI Navigation Tips

### When debugging silhouette issues:
1. Check `alphaThreshold` (Line 21): Too high excludes soft edges, too low includes noise
2. Inspect data texture visually: Green channel = height, should show clear vertical profile
3. Check for "floaties": Small disconnected pixels breaking segment detection

### When debugging jitter/breathing:
1. Increase `stripWidth` (Line 20): 4-8 usually eliminates jitter
2. Verify box-filtering is executing (Lines 149-181)
3. Check if image has single-pixel horizontal variations

### When modifying for new features:
- **Add new metadata channel**: Only 4 channels available (RGBA), consider packing multiple values
- **Change axis orientation**: Modify `globalCenter` (Line 69) and bias calculations
- **Support horizontal strips**: Would require major refactor (currently hardcoded vertical)

### Performance notes:
- **Time complexity**: O(width * height) - linear scan of all pixels
- **Bottleneck**: Canvas `getImageData()` (Line 60) is slowest operation
- **Optimization**: Could downsample image before analysis for faster processing

### Common mistakes:
- Forgetting to set `u_stripW` uniform in shader to match `stripWidth` option
- Using interpolated texture sampling (`gl.LINEAR`) instead of `gl.NEAREST`
- Expecting changes to work without regenerating data texture

---

**Related Files**:
- [i_asteroid.frag.md](../i_shaders/i_asteroid.frag.md): Consumes the data texture this generates
- [i_ZlusionBaker.js.md](./i_core/i_ZlusionBaker.js.md): Wraps this with pipeline automation
- [i_portable-demo.html.md](../../i_portable-demo.html.md): Usage example
