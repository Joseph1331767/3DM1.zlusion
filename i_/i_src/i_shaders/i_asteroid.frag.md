# asteroid.frag

## Quick Summary
Fragment shader implementing cylindrical rotation illusion with spherical warping, asymmetry mirroring, and profile-based flow distortion.

## Purpose
This is the **core of the Zlusion rotation illusion**. It transforms a static vertical strip texture into a convincing 3D rotating cylinder by:
1. Quantizing horizontal space into vertical strips
2. Reading precomputed strip metadata (top, height, bias, speed) from a data texture
3. Animating strip centers to simulate asymmetric mass distribution
4. Mapping pixels using spherical/cylindrical projection to create rotation flow
5. Wrapping texture coordinates to create seamless continuous rotation

## Connections
- **Imports from**: None (pure GLSL)
- **Data dependencies**: 
  - `u_albedo` texture (the visual asteroid image)
  - `u_data` texture (precomputed column metadata from `ZlusionBaker.js`)
- **Used by**: 
  - `AsteroidRenderer.js` (sets uniforms, renders)
  - `portable-demo.html` (standalone WebGL viewer)
  - `portable_client_sim.html` (client simulation)

## Key Concepts

### 1. **Strip-Based Architecture**
The image is divided into vertical strips. Each strip rotates independently based on its metadata.

### 2. **Data Texture Format** (Line 5)
```
R: top position (0-1 normalized Y coordinate)
G: height of opaque region
B: bias (-1 to 1, asymmetry relative to center axis)
A: speed multiplier (used for flow distortion)
```

### 3. **Dual Coordinate Systems**
- **Screen Space**: `v_texCoord` (0-1 across entire billboard)
- **Strip Space**: `localV` (0-1 within the current strip's opaque region)
- **Spherical Space**: `theta` (angle in radians, -π/2 to π/2)

### 4. **Cylindrical Projection**
Instead of true 3D sphere rotation (which would use `sin(theta)` for Y mapping), this uses **linear angle mapping** (Line 116) to create constant flow speed around the cylinder.

## Visual Illusion Mechanics

### The Core Trick
This shader creates the illusion of 3D rotation on a 2D billboard by:
1. **Vertical pixel remapping**: Each strip's pixels flow vertically based on rotation angle
2. **Asymmetry oscillation**: Strip centers move up/down to simulate mass wobble
3. **Spherical constraints**: Pixels near edges of strips move on spherical arcs (not linearly)
4. **Seamless wrapping**: Pixels leaving the top immediately reappear at bottom (conveyor belt)

### Why It Works
- **Perception hack**: Human vision interprets vertical flow + asymmetry as 3D rotation
- **No jaggies**: Spherical mapping prevents stretching artifacts at poles
- **Continuous motion**: `fract()` wrapping ensures infinite rotation without seams

## Critical Values & Why They Exist

### Line 15: `#define PI 3.14159265`
Standard π constant for angle calculations.

### Line 23-25: Strip Quantization
```glsl
float numStrips = u_imgWidth / u_stripW;
float stripIndex = floor(u * numStrips);
float stripU = (stripIndex + 0.5) / numStrips;
```
**Why**: Each horizontal pixel must sample from the **center** of its strip's data texture pixel to avoid interpolation bleeding between strips. The `+0.5` ensures we hit the pixel center.

### Line 31: `float bias = (data.b - 0.5) * 2.0;`
**Why**: Data texture stores values 0-1. We remap to -1 to +1 for symmetric deviation from center axis.

### Line 34: `if (height <= 0.01) { discard; }`
**Why**: Strips with no opaque pixels should be transparent. Prevents division by zero and rendering artifacts.

### Line 44: `float shiftedCenter = 0.5 + distFromAxis * cos(u_angle * 4.0 * PI * u_mirror);`
**Critical**: The `4.0 * PI` factor ensures:
- Physical mass completes one oscillation cycle (2π) exactly when...
- Visual texture completes one full rotation (angle 0→1→0)
- This prevents "phase drift" where asymmetry would lag/lead the texture

**Why `cos()`**: Creates smooth sinusoidal oscillation (mass appears to wobble as it rotates)

### Line 70-72: Theoretical Diameter Approach
```glsl
float distTop = abs(currentTop - 0.5);
float distBot = abs(currentBottom - 0.5);
float maxRadius = max(distTop, distBot);
```
**Why**: Defines a virtual sphere whose radius reaches the furthest pixel of this strip from the axis. This prevents "pole stretching" where pixels near the edge would be over-compressed in spherical mapping.

### Line 80: `float dev = (data.a - 0.5) * 1.0 + 1.0;`
**Why**: Alpha channel stores speed deviation. Remapped to 0.5x-1.5x range for flow distortion.

### Line 83-85: Longitudinal Weight
```glsl
float y_approx = (v - 0.5) / maxRadius;
float theta_approx = asin(clamp(y_approx, -0.99, 0.99));
float vWeight = abs(cos(theta_approx));
```
**Why**: Flow distortion should be strongest at the "equator" (center) and weakest at "poles" (top/bottom). `cos(theta)` creates this profile naturally.

### Line 88: `flowDistortion = (1.0 - dev) * 0.3 * vWeight;`
**Why**: 
- `(1.0 - dev)`: Inverts deviation so thicker strips appear to move *slower* (more mass)
- `0.3`: Tuned multiplier to keep effect subtle
- `vWeight`: Applies longitudinal profile

### Line 93: `clamp(y_spherical, -0.99, 0.99);`
**Why**: `asin()` is undefined beyond ±1.0. We clamp to 0.99 to avoid shader errors while keeping full range.

### Line 107: `float finalTheta = theta + (u_angle * 2.0 * PI);`
**Why**: 
- User angle is 0-1 (normalized)
- We need 0-2π for one full rotation
- `2.0 * PI` converts normalized angle to radians

### Line 116: `float normalizedTheta = (finalTheta / PI) + 0.5;`
**Critical for cylindrical flow**:
- `theta` range is -π/2 to π/2 (asin output)
- After rotation, `finalTheta` can be any value
- Dividing by π maps π radians → 1.0 UV unit
- This creates **linear flow** (constant speed) instead of spherical mapping

**Why not sin()?**: Using `sin(finalTheta)` would create true spherical projection, but pixels would "slow down" near poles. Linear mapping keeps constant visual speed.

### Line 120: `sampledV = fract(normalizedTheta);`
**The magic wrapping**:
- `fract()` takes fractional part (0.0-1.0)
- When `normalizedTheta` = 1.2, `sampledV` = 0.2
- Pixels exiting top (V=1.0) instantly reappear at bottom (V=0.0)
- Creates **infinite seamless rotation**

### Line 125: `vec2 sampleCoord = vec2(u, top + sampledV * height);`
**Why**: 
- `u`: Keep horizontal position (same strip)
- `top + sampledV * height`: Map wrapped V coordinate back into the strip's actual texture range
- This is why we need `top` and `height` from data texture

## Code Walkthrough

### Section 1: Strip Quantization (Lines 21-28)
```glsl
float numStrips = u_imgWidth / u_stripW;
float stripIndex = floor(u * numStrips);
float stripU = (stripIndex + 0.5) / numStrips;
vec4 data = texture2D(u_data, vec2(stripU, 0.5));
```
**Purpose**: Convert continuous horizontal coordinate into discrete strip index, then sample that strip's metadata from the data texture.

**Why quantize?**: Each strip needs to read its own unique metadata. Without quantization, strips would interpolate between neighboring data pixels.

### Section 2: Asymmetry Mirroring (Lines 36-48)
```glsl
float localCenter = top + height * 0.5;
float distFromAxis = localCenter - 0.5;
float shiftedCenter = 0.5 + distFromAxis * cos(u_angle * 4.0 * PI * u_mirror);
```
**Purpose**: Animate each strip's center position up/down based on its asymmetry (bias).

**Visual effect**: Creates the illusion of uneven mass distribution. When enabled (`u_mirror > 0`), the asteroid appears to "wobble" as it rotates.

**Math**: Strips far from center (0.5) oscillate with larger amplitude. The `cos()` ensures smooth sinusoidal motion.

### Section 3: Silhouette Clipping (Lines 59)
```glsl
if (v < currentTop || v > currentBottom) { discard; }
```
**Purpose**: Only render pixels within the strip's opaque region. This creates the asteroid's silhouette.

**Why after shift?**: The strip boundaries move during asymmetry animation, so we check against `currentTop`/`currentBottom`, not the static `top`/`height`.

### Section 4: Flow Distortion (Lines 77-89)
```glsl
if (u_useProfiles) {
    float dev = (data.a - 0.5) * 1.0 + 1.0;
    float y_approx = (v - 0.5) / maxRadius;
    float theta_approx = asin(clamp(y_approx, -0.99, 0.99));
    float vWeight = abs(cos(theta_approx));
    flowDistortion = (1.0 - dev) * 0.3 * vWeight;
}
```
**Purpose**: Make thicker strips appear to rotate slightly slower (simulating more mass/inertia).

**Effect**: Adds subtle non-uniform flow that makes the rotation feel more "physical" and less mechanical.

### Section 5: Spherical Mapping (Lines 100-104)
```glsl
float y_local = (v - shiftedCenter) / localRadius;
float theta = asin(clamp(y_local, -0.99, 0.99));
theta += flowDistortion;
```
**Purpose**: Convert linear vertical position to spherical angle.

**Why?**: This ensures pixels follow circular arcs during rotation instead of moving linearly (which would cause stretching).

### Section 6: Rotation & Wrapping (Lines 107-120)
```glsl
float finalTheta = theta + (u_angle * 2.0 * PI);
float normalizedTheta = (finalTheta / PI) + 0.5;
float sampledV = fract(normalizedTheta);
```
**Purpose**: Apply rotation angle and wrap coordinates seamlessly.

**The conveyor belt trick**: `fract()` creates infinite rotation by wrapping coordinates. No matter how large `finalTheta` becomes, `sampledV` always stays 0-1.

### Section 7: Texture Sampling (Line 125-126)
```glsl
vec2 sampleCoord = vec2(u, top + sampledV * height);
vec4 color = texture2D(u_albedo, sampleCoord);
```
**Purpose**: Sample the actual asteroid texture using the rotated coordinates.

**Mapping**: 
- Horizontal: Keep same strip (`u`)
- Vertical: Map wrapped coordinate back into strip's texture range

## Known Issues & Historical Fixes

### Issue: Edge Stretching Artifacts
**Symptom**: Pixels at top/bottom of strips appeared stretched or compressed.

**Root cause**: Using global radius instead of per-strip `maxRadius` for spherical mapping.

**Fix**: Lines 70-72 calculate `maxRadius` per strip, ensuring each strip's spherical projection is scaled to its actual extent.

### Issue: Phase Drift in Asymmetry
**Symptom**: Wobble animation would "lag" or "lead" the texture rotation over time.

**Root cause**: Incorrect frequency multiplier in `cos()` function.

**Fix**: Line 44 uses `4.0 * PI` to lock asymmetry oscillation to texture rotation frequency.

### Issue: Seams at Wrap Point
**Symptom**: Visible discontinuity when pixels wrap from top to bottom.

**Root cause**: Off-by-one errors in coordinate mapping.

**Fix**: Using `fract()` (Line 120) ensures seamless wrapping. Combined with proper `top + sampledV * height` mapping (Line 125).

### Issue: "Hairy" Edges on Low-Precision Data
**Symptom**: Jagged silhouettes when using 8-bit data texture.

**Root cause**: Insufficient precision for `top` and `height` values.

**Fix** (not in this file): Use 16-bit textures or pack data into multiple channels for higher precision.

## AI Navigation Tips

### When debugging rotation issues:
1. Check Line 107: Is `u_angle` being updated correctly?
2. Check Line 120: Is `fract()` working (shouldn't be negative values)?
3. Enable `u_debug` to visualize strip boundaries (Lines 129-137)

### When debugging silhouette issues:
1. Check Line 34: Are strips being discarded unexpectedly?
2. Check Line 59: Are `currentTop`/`currentBottom` calculated correctly?
3. Check data texture: Are `top` and `height` values correct?

### When debugging asymmetry:
1. Check Line 44: Is `u_mirror` non-zero?
2. Check Line 31: Is `bias` being read correctly from data texture?
3. Try disabling asymmetry (`u_mirror = 0`) to isolate the issue

### When debugging flow distortion:
1. Check Line 78: Is `u_useProfiles` enabled?
2. Check Line 80: Is alpha channel in data texture populated correctly?
3. Try disabling profiles to see pure rotation

### Performance considerations:
- Most expensive: `asin()` calls (Lines 84, 101)
- Texture lookups: 2 per pixel (data + albedo)
- Early discard (Line 34, 59) reduces fragment load significantly

### Modification hotspots:
- **Change rotation speed**: Modify Line 107 multiplier
- **Adjust wobble strength**: Modify Line 44 amplitude
- **Tune flow distortion**: Modify Line 88 multiplier (0.3)
- **Change wrapping behavior**: Modify Line 116 mapping function

---

**Related Files**:
- [i_asteroid.vert.md](./i_asteroid.vert.md): Vertex shader (passthrough)
- [i_ZlusionBaker.js.md](../i_lib/i_core/i_ZlusionBaker.js.md): Generates the data texture
- [i_AsteroidRenderer.js.md](../i_AsteroidRenderer.js.md): Sets up and renders with these shaders
