# Floovia: Color Pipes

A Flow-Free-style color connection puzzle for Android, built with
Kotlin + Jetpack Compose. Drag a pipe from a colored dot to the matching
dot, connect every pair, and fill every cell of the board.

## Game structure

- **250 levels** in 5 difficulty packs × 50 levels
- Easy 5×5 / 4 colors · Medium 6×6 / 5 · Hard 7×7 / 6 · Expert 8×8 / 7 · Master 9×9 / 8
- Sequential unlocks, 1–3 stars per level, best times, hints, undo, reset
- Synthesized sound effects + vibration, no audio assets
- Works fully offline; progress is stored on-device
- Color-blind friendly: every color also has its own inner shape

## Levels

Levels are pre-generated and validated by `tools/generate_levels.py`
(every puzzle is solvable by construction: a Hamiltonian path is
scrambled with 2-opt reversals and cut into color segments).
Output: `app/src/main/assets/levels.json` (250 levels).
