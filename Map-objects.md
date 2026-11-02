# Map objects

How the original draws the objects of a map. The codes come from generation ([Map form](Map-form)); the sprites are
entries of the graphics archive. Source note: `docs/rules/map-objects.md` in the repository.

## Code to sprite

- Code 0 draws nothing. Codes 1 to 7 take other routines that generation never uses, and the engine draws none of them.
- From code 8 the index is `code - 8`. From index 24 on the sprite entry is `1250 + index`, a still sprite.
- Indexes 0 to 15 animate over eight frames (entries 1250 to 1265) and indexes 16 to 23 over four frames (1266 to 1273).
  The engine draws the frame of counter 0.

## Where the sprite sits

An object is drawn at its tile node plus 16 pixels east and 8 south, then moved by the signed offsets in the sprite's
own header. The original also draws a shadow mask first; the engine draws no shadow.

## Transparency

A sprite is a stream of runs. A pixel no run covers keeps what is beneath it, and a covered pixel is copied as its
palette index, 0 included. There is no color key.
