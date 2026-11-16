# Graphics images

The graphics archives of the install hold palettes, raw images, transparent sprites, masks, and textures. Every
graphics entry starts with a 10-byte header that gives its width, its height, and two offsets. The repository's rule
note `docs/rules/graphics-images.md` is the source of this page. It describes each kind of entry and gives the
program's addresses as evidence.

## Terrain drawing

The terrain is drawn as triangles. A tile has an upper triangle, with its apex on the tile's node and its base on the
nodes south and south-east of it, and a lower triangle, with its apex on the node south-east of the tile and its top
on the tile's node and the node east of it. Each triangle is a mask filled with a texture.

The original picks the mask and the texture from the heights of the triangle's three nodes, each cut to its five low
bits. The two height differences, each plus 4, form an index of `slope1 + 9 x slope2`. The mask is 60 plus the index
for an upper triangle and 141 plus the index for a lower one. A table of 81 values, one for each triangle shape, gives
a texture variant or none. The terrain code of the triangle then picks the texture from a row of eight.

The original checks no slope's range. Where two nodes differ in height by more than four, the index lands in another
row of the table, and the triangle is drawn with that row's entry. The engine draws the same entry. Where the index
falls outside the 81 values, the original reads a byte before the table or past it. The engine draws no texture there, a stand-in for a
case the original leaves undefined.
