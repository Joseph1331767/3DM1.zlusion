# Intelligence Layer (`i_`) Documentation System

## What is This?

The `i_` folder is an **AI-optimized documentation layer** that mirrors the Zlusion library codebase structure. It's designed specifically for AI agents to quickly understand, navigate, and work with the codebase.

## Purpose

- **Parallel Documentation**: Each source file has a corresponding `.md` file with the same name (prefixed with `i_`)
- **Deep Context**: Explains purpose, connections, complex logic, historical issues, and fixes
- **AI Navigation**: Optimized for AI consumption with clear structure and quick references
- **Knowledge Preservation**: Captures the "why" behind code decisions, not just the "what"

## Structure

```
i_/
├── agent_readme.md          # This file
├── i_index.json             # Quick navigation index for AI
├── _scratchpad/             # Working notes during analysis
├── i_portable-demo.html.md
├── i_portable_client_sim.html.md
└── i_src/
    ├── i_AsteroidRenderer.js.md
    ├── i_demo-ui.js.md
    ├── i_lib/
    │   ├── i_Zlusion.js.md
    │   ├── i_ZlusionShader.js.md
    │   └── ... (mirrors src/lib structure)
    └── i_shaders/
        ├── i_asteroid.frag.md   # Critical: rotation illusion logic
        └── i_asteroid.vert.md
```

## File Naming Convention

- **Folders**: `i_foldername/` (e.g., `i_src/`, `i_lib/`)
- **Files**: `i_filename.ext.md` (e.g., `i_Zlusion.js.md`, `i_asteroid.frag.md`)
- **Why `i_`?**: Short, unique, stands for "Intelligence/Index/Insight" layer

## Documentation Template

Each `.md` file follows this structure:

```markdown
# [Filename]

## Quick Summary
[One-line description]

## Purpose
[What this file does]

## Connections
- Imports from: [dependencies]
- Exports to: [what it provides]
- Used by: [consumers]

## Key Concepts
[Important algorithms, patterns]

## Code Walkthrough
[Complex logic only - skip boilerplate]

## Known Issues & Historical Fixes
[Past problems and solutions]

## AI Navigation Tips
[Gotchas, important details]
```

**Shader files** get additional sections:
- **Visual Illusion Mechanics**: How code creates the rotation effect
- **Critical Values & Why They Exist**: Line-by-line value explanations
- **Line-by-Line Analysis**: Deep dive into complex math

## Quick Navigation: i_index.json

The `i_index.json` provides a high-level map before diving into specific files:

```json
{
  "files": {
    "path/to/i_file.md": {
      "summary": "Brief description",
      "complexity": "low|medium|high|critical",
      "connects_to": ["other", "files"],
      "key_concepts": ["important", "topics"],
      "has_deep_dive": true
    }
  }
}
```

**AI Workflow**:
1. Read `i_index.json` to identify relevant files
2. Read targeted `.md` files for context
3. View actual source code with full understanding
4. Use scratchpad for working notes

## When to Update This Layer

Update documentation when:
- **New files added**: Create corresponding `i_*.md`
- **Major refactors**: Update connections and walkthrough sections
- **Bug fixes**: Document in "Known Issues & Historical Fixes"
- **Architecture changes**: Update connection graphs
- **Complex logic added**: Expand code walkthrough sections

## Why This Exists

Traditional documentation often:
- Gets out of sync with code
- Lives far from the source
- Lacks the "why" behind decisions
- Isn't optimized for AI navigation

The `i_` layer solves this by:
- Mirroring structure (easy to find docs)
- Focusing on context and connections
- Capturing historical knowledge
- Providing AI-friendly quick references

## For Human Developers

While optimized for AI, this documentation is also valuable for:
- Onboarding new developers
- Understanding complex shader logic
- Reviewing architectural decisions
- Debugging historical issues

## Key Files to Start With

1. **i_index.json**: Overview of entire system
2. **i_src/i_shaders/i_asteroid.frag.md**: Core rotation illusion logic (most complex)
3. **i_src/i_lib/i_Zlusion.js.md**: Main analyzer/baker entry point
4. **i_portable-demo.html.md**: See it all working together

---

**Version**: 1.0  
**Created**: 2026-01-11  
**Last Updated**: 2026-01-11
