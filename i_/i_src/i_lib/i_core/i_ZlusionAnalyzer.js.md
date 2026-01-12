# ZlusionAnalyzer.js

## Quick Summary
Refactored version of Zlusion.js - performs identical pixel analysis but returns the processed canvas for pipeline integration.

## Purpose
Nearly identical to `Zlusion.js`, this analyzer:
- Scans image pixel-by-pixel to detect vertical silhouettes
- Calculates strip metadata (top, height, bias, deviation)
- Returns both Float32 data AND the processed (potentially rotated) canvas
- Used as a pipeline component in `ZlusionBaker` workflow

## Connections
- **Imports from**: None (standalone)
- **Exports to**: Float32Array data + canvas element
- **Used by**: `ZlusionBaker.js` (primary consumer)

## Key Differences from Zlusion.js

1. **Returns processedImage**: Includes the `tempCanvas` in return object (Line 263)
2. **No uploadToTexture helper**: Removed WebGL upload function (handled elsewhere)
3. **Structured return**: Uses typed return object with metadata separated
4. **Seam Correction**: Automatically pads detecting edges inwards by 1px (`first += 1`, `last -= 1`) to prevent transparent/black pixels at the seam.

## Code Reference

**For detailed algorithm walkthrough, see: [i_Zlusion.js.md](../i_Zlusion.js.md)**

The core analysis logic (Lines 91-238) is **identical** to Zlusion.js:
- Largest contiguous segment detection
- Box-filtered strip averaging
- Bias and radial deviation calculation
- Normalization to 0-1 range

## Critical Values

Same as Zlusion.js - see that documentation for line-by-line details.

## AI Navigation Tips

**When choosing between Zlusion vs ZlusionAnalyzer**:
- Use `ZlusionAnalyzer`: When you need the processed canvas for further pipeline steps
- Use `Zlusion.js`: For standalone/legacy code or direct WebGL upload

**When debugging**: Reference Zlusion.js documentation - all algorithm logic is identical.

---

**Related Files**:
- [i_Zlusion.js.md](../i_Zlusion.js.md): Detailed algorithm documentation
- [i_ZlusionBaker.js.md](./i_ZlusionBaker.js.md): Primary consumer of this analyzer
