# Working in backrooms

First-person browser RPG in liminal-space aesthetic. Canvas-based rendering, three.js for 3D elements, procedural maze generation, player-directed narrative growth.

## How to Work Here

**Architecture:**
- `src/` — game engine and systems (procedural generation, rendering, state management)
- `context/goal.md` — living design doc (reflect changes here as you build)
- `assets/` — art, audio, maps (if present)

**Before starting:**
- Read `context/goal.md` to understand current design direction
- Game runs in browser; test in Chrome/Firefox after changes
- Use browser console for debugging (no external tools required)

**Common tasks:**
- Adding a new liminal space: update procedural generator + goal.md
- Changing narrative flow: modify dialogue/quest system + goal.md
- Tweaking atmosphere: adjust rendering parameters + document in comments

**Testing:** Open game in browser after changes; verify maze generation, navigation, and atmosphere persist across sessions.

**Avoid:** Don't commit goal.md changes without corresponding code; document design intent before implementing.
