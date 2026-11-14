# Graphics sources

The map view and the game view get every image from a graphics source. The sources are `history-edition` and `open-settlers`. The split keeps the view's drawing code apart from where the art comes from. A source can change without a change to the rules or to the simulation. One seed and one command list give the same game under both.

## Choose a source

Pass `--graphics <history-edition|open-settlers>` with `--map`, `--game-view`, or `--layout`. It also works with `--play`. Without the flag the view uses `history-edition`.

- **`history-edition`** draws the art of the install you own, read at runtime from its graphics archive.
- **`open-settlers`** draws from the repository's own content set, `content/open-settlers/`. The set holds nothing derived from an install.

Both sources still need the install, because the game's rules come from `Siedler1.exe`.

A bad `--graphics` value exits with code 4 and names the known sources. These are bad: an unknown name, a missing value, a repeat, and use with the asset browser, `--check`, or `--seed-info`.

## What the Open Settlers set draws

The set draws these things: flat terrain and road strips, crude shapes for the flag, the map objects, the castle, the huts of the woodcutter, the stonecutter, and the forester, the sawmill, the building sites that have not started, the goods at flags, the four build markers of the build-site overlay, and one figure per job and kind of activity for the settlers. The player shows as a colored mark on a settler. It draws nothing for the water ripple and for shadows.

## The content set format

A content set is a folder under `content/` with a `manifest.json` and PNG images. The manifest maps draw terms (a terrain triangle, a map object, a good, a settler figure) to a PNG file and an anchor.

Each manifest key names one draw term, and its value is `{ "image": "<path>", "anchor": [x, y] }`. The path is relative to the set's folder. The anchor is the offset of the image's top left corner from the term's position, as two integers. The key forms are:

- `terrain/<code>/upper` and `terrain/<code>/lower`: the two triangles of each terrain code.
- `road/east`, `road/south-east`, and `road/south`: the road strips.
- `object/flag` and `object/<code>`: the flag and the map objects of the codes 8 to 127.
- `building/castle`, `building/woodcutter`, `building/stonecutter`, `building/forester`, and `building/sawmill`: the finished buildings.
- `building/site-small` and `building/site-large`: a building site that has not started. `building/stage-small` and `building/stage-large`: the scaffold a site grows as its progress rises.
- `good/<code>`: one for each of the 32 goods.
- `marker/flag`, `marker/mine`, `marker/small`, and `marker/large`: the build markers the game view's Build help shows. The game draws no shadow under them.
- `settler/<job>/<kind>`: one for each job and kind of activity of a settler.

The set needs every key, because a draw term with no image breaks it. The path to the keys is `src/MapView/OpenSettlersSource.cs`. The folder carries a `.gdignore`, so Godot does not import the PNGs: the view reads them at runtime. `tools/open-settlers-art.py` writes the manifest and the PNGs of the shipped set.

A broken set shows an error in the view that names `manifest.json` and the key, and draws no map. These break a set: a malformed manifest, a draw term with no image, a missing or undecodable PNG, a missing or non-integer anchor, a duplicate key, and a path that is absolute or leaves the set.

## Limits

The launch names its two sources in code. A folder added under `content/` is not selectable with `--graphics`, so a modder changes the shipped `content/open-settlers/` set and cannot add a third source without a code change.

A content set holds graphics only. Rule data comes from `Siedler1.exe` under every source, so a set cannot change a rule.
