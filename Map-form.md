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

The map holds a layer each for height, terrain, lake, object, and resource. The engine reads objects through `Map.Objects`
and resource deposits through `Map.Deposits`. See [Map objects](Map-objects) for how objects are drawn and [Map start](Map-start) for the seed.
