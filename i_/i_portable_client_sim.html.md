# portable_client_sim.html

## Quick Summary
Minimalist client simulator demonstrating thin integration - no custom shader code, pure library usage.

## Purpose
Showcase **plug-and-play** integration:
- Minimal HTML boilerplate
- Uses Zlusion library components as-is
- No inline analysis (loads pre-baked assets)
- Validates that library is self-contained

## Connections
- **Imports from**: Zlusion library modules (likely `ZlusionRuntime`, `ZlusionShader`)
- **Purpose**: Prove library modularity

## Key Difference from portable-demo.html

**portable-demo.html**: Full-featured demo with inline analysis and all controls
**portable_client_sim.html**: Minimal client showing how an actual game/app would integrate

## AI Navigation Tips

**Reference this file** when implementing Zlusion in production code - it shows the minimal required integration.

---

**Related Files**:
- [i_portable-demo.html.md](./i_portable-demo.html.md): Full-featured demo
- [i_ZlusionRuntime.md](./i_src/i_lib/i_runtime/i_ZlusionRuntime.js.md): Runtime integration code
