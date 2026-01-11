# NormalGen.js

## Quick Summary
Generates normal maps from albedo images using Sobel-like edge detection filter.

## Purpose
Creates tangent-space normal maps for lighting by detecting height gradients in the source image.

## Connections
- **Imports from**: None
- **Exports to**: HTMLCanvasElement with generated normal map
- **Used by**: `ZlusionBaker.js` (auto-generates normals)

## Key Concepts

### Sobel Filter
Uses neighboring pixel brightness to calculate surface gradients (slopes) in X and Y directions.

### Normal Encoding
Normals range -1 to +1, encoded as 0-255 RGB:
- R: X gradient (left-right slopes)
- G: Y gradient (up-down slopes) 
- B: Z component (surface depth, typically positive)

## Code Walkthrough

### Lines 34-37: Grayscale Conversion
Averages RGB to get brightness (height proxy).

### Lines 44-51: Gradient Calculation
```javascript
const dx = (hL - hR) * 2.0; // Horizontal gradient
const dy = (hU - hD) * 2.0; // Vertical gradient
const dz = 1.0 / 2.0;       // Fixed Z depth
```
**Strength factor `* 2.0`**: Makes normals more pronounced.

### Lines 54-58: Normalization
Converts gradient vector to unit length (required for proper lighting).

### Lines 62-64: Encoding
Maps -1..1 to 0..255 for storage in RGB channels.

## AI Navigation Tips

**Tuning**: Adjust Line 50-52 multipliers to control normal strength.

---

**Related Files**:
- [i_ZlusionBaker.js.md](../i_core/i_ZlusionBaker.js.md): Uses this for auto-generation
