# index.js

## Quick Summary
Export aggregator for the Zlusion library - provides single import point for all modules.

## Purpose
Simplifies imports:
```javascript
import { Zlusion, ZlusionBaker, GLBPacker } from './lib/index.js';
```

Instead of:
```javascript
import { Zlusion } from './lib/Zlusion.js';
import { ZlusionBaker } from './lib/core/ZlusionBaker.js';
// etc...
```

## Connections
- **Imports from**: All library modules
- **Exports to**: Public API surface
- **Used by**: External consumers of the library

## AI Navigation Tips

**Simple barrel export** - modify when adding new public modules.

---

**Related Files**: All library components
