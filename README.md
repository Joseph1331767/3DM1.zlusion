# Zlusion

**Cylindrical Billboard Rotation Illusion System**

Zlusion is a lightweight WebGL library that creates convincing 3D rotation effects on 2D billboard sprites using advanced shader techniques. Perfect for game engines, interactive demos, and real-time rendering where you need the appearance of 3D rotation without the overhead of actual 3D geometry.

## 🎯 What Does It Do?

Zlusion analyzes a 2D sprite image and generates metadata that allows a fragment shader to create a **cylindrical rotation illusion**. The sprite appears to rotate smoothly in 3D space while remaining a simple 2D quad.

### Key Features

- **Strip-based vertex analysis** - Per-column silhouette detection
- **Spherical projection mapping** - Proper depth illusion without stretching
- **Asymmetry wobbling** - Realistic mass distribution effects
- **16-bit precision encoding** - Eliminates jagged "hairy" edges
- **GLB export pipeline** - Self-contained assets with embedded metadata
- **Zero dependencies** - Pure JavaScript + WebGL GLSL

## 🚀 Quick Start

### Try the Demo

Open `portable-demo.html` in a browser - no build step required!

1. Click "Generate Sample Asteroid" 
2. Drag the angle slider or set auto-rotation
3. Toggle debug modes to see the magic

### Basic Integration

```javascript
import { Zlusion } from './src/lib/Zlusion.js';
import { AsteroidRenderer } from './src/AsteroidRenderer.js';

// Analyze your sprite
const analysis = Zlusion.analyze(imageElement, {
  stripWidth: 4,        // Column grouping (higher = more stable)
  alphaThreshold: 10    // Opacity cutoff
});

// Create renderer
const renderer = new AsteroidRenderer(canvasElement);
await renderer.init();
renderer.loadAlbedo(imageElement);

// Animate
renderer.setParams({ angle: rotationAngle });
```

## 📁 Project Structure

```
zlusion/
├── src/
│   ├── lib/                    # Core library
│   │   ├── Zlusion.js         # Main analyzer
│   │   ├── ZlusionShader.js   # Modular GLSL chunks
│   │   ├── core/
│   │   │   ├── ZlusionBaker.js    # 16-bit precision pipeline
│   │   │   └── ZlusionAnalyzer.js # Refactored analyzer
│   │   ├── formatters/
│   │   │   └── GLBPacker.js       # Binary GLB export
│   │   └── utils/
│   │       └── NormalGen.js       # Normal map generator
│   ├── shaders/
│   │   ├── asteroid.frag      # Fragment shader (rotation logic)
│   │   └── asteroid.vert      # Vertex shader (passthrough)
│   ├── AsteroidRenderer.js    # WebGL renderer
│   └── demo-ui.js             # UI controller
├── i_/                        # AI-optimized documentation layer
│   ├── agent_readme.md        # System explanation
│   ├── i_index.json          # Quick navigation
│   └── i_src/                # Mirrored structure with .md docs
├── portable-demo.html         # Full-featured demo
└── portable_client_sim.html   # Minimal integration example
```

## 🧠 Intelligence Layer (`i_/`)

Zlusion includes a comprehensive **AI-optimized documentation system**:

- **13 detailed `.md` files** with line-by-line code analysis
- **JSON navigation index** for quick AI reference
- **Historical bug tracking** and solutions
- **Cross-referenced connections** between files

Perfect for AI-assisted development, onboarding, and deep codebase understanding.

[Read i_/agent_readme.md](./i_/agent_readme.md) for details.

## 🎨 How It Works

### 1. Analysis Phase

The analyzer scans your sprite pixel-by-pixel:
- Detects vertical silhouette boundaries per column
- Calculates center-of-mass (asymmetry bias)
- Measures height deviation (lumpy mass distribution)
- Groups columns into strips with box filtering

### 2. Data Encoding

Metadata packed into a **2-pixel-tall data texture** (16-bit precision):
```
Row 0: [TopHigh, TopLow, HeightHigh, 255]
Row 1: [HeightLow, Bias, Deviation, 255]
```

### 3. Shader Magic

Fragment shader reads metadata and:
- Quantizes horizontal position into discrete strips
- Maps vertical pixels using spherical projection
- Applies rotation angle to create flow effect
- Wraps coordinates seamlessly (conveyor belt)
- Oscillates strip centers for wobble effect

**Result**: Convincing 3D rotation on a 2D quad!

## 🔧 Configuration Options

### Analyzer Options
```javascript
{
  stripWidth: 4,          // Column averaging (1=max detail, 8=stable)
  alphaThreshold: 10,     // Opacity cutoff (0-255)
  rotationAngle: 0,       // Pre-rotate input image (degrees)
  centerOnGravity: false  // Offset to center mass
}
```

### Shader Uniforms
```glsl
uniform float u_angle;       // Rotation (0-1 = full rotation)
uniform float u_stripW;      // Strip width in pixels
uniform float u_warp;        // Spherical warp strength
uniform float u_mirror;      // Asymmetry wobble amount
uniform bool u_useProfiles;  // Flow distortion toggle
```

## 🐛 Known Issues & Fixes

### "Hairy Edges" (SOLVED ✅)
**Problem**: Jagged silhouettes on 8-bit textures  
**Solution**: 16-bit encoding in `ZlusionBaker.js` (dual-row texture)

### AsteroidRenderer.js Line 146 Bug
**Issue**: Undefined variables in `rows.push()`  
**Status**: Documented in `i_/i_src/i_AsteroidRenderer.js.md`

## 📦 Export Pipeline

Create self-contained GLB assets:

```javascript
import { ZlusionBaker } from './src/lib/core/ZlusionBaker.js';

const result = await ZlusionBaker.bake(
  { albedo: imageElement },
  { stripWidth: 4 }
);

// result.glb = ArrayBuffer ready for download
// Includes: albedo, auto-generated normals, data texture, metadata
```

## 🎓 Learning Resources

**Start here:**
1. `portable-demo.html` - See it in action
2. `i_/i_src/i_shaders/i_asteroid.frag.md` - Shader deep-dive
3. `i_/i_src/i_lib/i_Zlusion.js.md` - Algorithm walkthrough
4. `i_/i_index.json` - Navigate all docs

**Key concepts:**
- Strip quantization
- Spherical vs cylindrical mapping
- Asymmetry mirroring
- Box filtering for stability
- 16-bit precision encoding

## 🤝 Contributing

This is a research/demo project. Feel free to:
- Report bugs in the issue tracker
- Submit improvements via PR
- Use in your own projects (see LICENSE)

## 📜 License

[MIT License](./LICENSE) - Use freely in commercial or personal projects.

## 🙏 Credits

Created as part of advanced shader research for real-time rendering optimization.

---

**Questions? Check the `i_/` documentation layer or open an issue!**
