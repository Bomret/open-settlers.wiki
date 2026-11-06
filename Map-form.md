# Map form

The map sizes, the map's layout in the original's memory, the canonical form used to compare the engine with the
original, and the generation passes. Source note: `docs/rules/map-form.md` in the repository, which holds the addresses.

## Map sizes

A size value of 1, 2, or 3 gives 32 by 32, 64 by 32, or 64 by 64 tiles. The original offers exactly these sizes (inferred
from the start screen). The engine refuses any other value and generates nothing.

## The passes

Generation starts from the map seed, copies it into the random generator, and runs these passes in order: clear the map,
seed the heights on every 16th column of every 16th row, subdivide the heights, then the terrain, terrain detail, objects,
and resource passes. Each pass was run on the original's code in an emulator for three sizes and three seeds, and the
engine's output matches the digests of every pass.

## Layers

The map holds six layers: flags, height, terrain, lake, object, and resource. The flags layer carries the lake mark in bit 6. The engine reads objects through `Map.Objects`
and resource deposits through `Map.Deposits`. See [Map objects](Map-objects) for how objects are drawn and [Map start](Map-start) for the seed.


## A hand-drawn map

The original has no hand-drawn maps. A layout is a JSONC file that sets up a game by hand, and the game view starts on one with `--layout <file>` (ADR 0009, `docs/rules/layouts.md`). A layout file draws the height, terrain, and object layers of a map as grids of characters, one string for each row and one character for each tile, and the engine derives the remaining bytes the way the generator does: bit 7 of the object byte, which marks each tile with a water triangle, and the lake flag, bit 6 of the flag byte. An optional `lakes` grid of `.` and `L` sets the lake flag by hand and matches the generator exactly. Without it the engine marks every tile the generator marks and also some tiles at height 0 that the generator leaves unmarked. A hand-drawn map draws nothing from the random generator and has no resource deposits. The layout's `seed` sets the game's random generator as the generator does. The letters for the 16 terrain codes, the height characters, and the addresses are in `docs/rules/map-form.md`, section "A hand-drawn map".
