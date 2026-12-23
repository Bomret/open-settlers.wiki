# Graphics sources

This page describes the content sets. A content set is where a run gets all of its game data: the images the map view and the game view draw, the rules, and the settlers' walk steps. The graphics source is the part that supplies the images. Keeping the data in a set keeps the views' drawing code apart from where the art and the rules come from. It also lets a contributor without a copy of the game run the engine, and a modder run the engine on a set of their own.

## Open a content set

Pass `--content <folder>` with `--map`, `--game-view`, `--layout`, or `--seed-info`. It also works with `--play`. Every run that opens content needs the flag. A relative folder resolves against the working directory. The folder says what it is:

- **A folder that holds `Siedler1.exe`** is an install of the History Edition. The run draws the art of the install you own, read at runtime from its graphics archive. Its rules and the settlers' step offsets come from the install too.
- **A folder that holds `content.json`** is a content set in the content format. The run reads its art, its rules, and its walk steps from that folder. The repository's basic set, `content/basic/`, is one. It holds nothing derived from an install, and a run on it needs no install.

A folder that is missing, a file, a folder that cannot be read, a folder with neither marker or with both, and a `content.json` the engine refuses exit with code 2. The message names the folder and the reason. A launch without `--content`, with an empty value, or with the flag repeated exits with code 4. The asset browser and `--check` read only an install, and a content set in the content format exits with code 4 there. The engine reads no environment variable to find content.

## Stand-in rules

The basic set's rules are values the project invented: the rules of the buildings, goods, jobs, and world, and the walk steps, written as JSONC files in readable terms (`buildings.jsonc`, `goods.jsonc`, `jobs.jsonc`, `world.jsonc`, `walk-steps.jsonc`). They are not the original's rules. A seed gives another map and another game on the basic set than on the History Edition set, and a game on the basic set plays the original's loops (construction, wood, stone, food) with its own numbers and looks. A check against the original needs the install.

A broken rules file shows an error in the view that names the file and draws no map.

## What the basic set draws

The set draws these things: flat terrain and road strips, crude shapes for the flag, the map objects, the castle, the huts and buildings of the woodcutter, the stonecutter, the forester, the sawmill, the fisher, the farm, the mill, the baker, the pig farm, the butcher, and the storehouse. It also draws the guard hut, the watchtower, the large castle, the four mines, the two smelters, the toolmaker, the weaponsmith, and the charcoal burner. Further, it draws the building sites that have not started, the goods at flags, and the four build markers of the build-site overlay. It draws the border posts of the territory (a pole on land and a post in water, whatever the slope), the road markers of road mode, and flames over a burning building. It also draws one figure per job and kind of activity for the settlers. The player shows as a colored mark on a settler. It draws nothing for the water ripple and for shadows.

## The content set format

A content set in the content format is a folder with a content descriptor `content.json`, a `manifest.json`, PNG images, and the rule files under `rules/`. The folder can lie anywhere. The repository's `docs/content-format.md` is the full contract of the format: the descriptor, the manifest's keys, the rule files, and what a format version bump means.

The content descriptor is strict JSON that names the format, the format version, and the set's name, such as `{"format": "open-settlers", "version": 1, "name": "basic"}`. The engine reads format version 1. It refuses a descriptor with a missing field, a field of the wrong type, a duplicate key, or another format version, and names the version it found and the version it reads.

The manifest maps draw terms (a terrain triangle, a map object, a good, a settler figure) to a PNG file and an anchor. Each manifest key names one draw term, and its value is `{ "image": "<path>", "anchor": [x, y] }`. The path is relative to the set's folder. The anchor is the offset of the image's top left corner from the term's position, as two integers. The key forms are:

- `terrain/<code>/upper` and `terrain/<code>/lower`: the two triangles of each terrain code.
- `road/east`, `road/south-east`, and `road/south`: the road strips.
- `object/flag` and `object/<code>`: the flag and the map objects of the codes 8 to 127.
- `building/<name>`: the finished buildings, for the castle and the woodcutter, stonecutter, forester, sawmill, fisher, farm, mill, baker, pig farm, butcher, storehouse, guard hut, watchtower, large castle, the four mines, the two smelters, the toolmaker, the weaponsmith, and the charcoal burner.
- `building/site-small` and `building/site-large`: a building site that has not started. `building/stage-small` and `building/stage-large`: the scaffold a site grows as its progress rises.
- `good/<name>`: one for each good of the set, keyed by its stable name, such as `good/fish`.
- `marker/flag`, `marker/mine`, `marker/small`, and `marker/large`: the build markers the game view's build-site overlay shows. The game draws no shadow under them.
- `border/pole` and `border/water`: the border post on land and the one in water, drawn on each edge between two nodes whose owners differ and where no road lies.
- `road-marker/end`, `road-marker/blocked`, `road-marker/way-back`, and `road-marker/slope/<difference>` for each height difference from -4 to 4: the road markers the game view shows while a road is drawn. A slope beyond 4 either way draws nothing.
- `settler/<job>/<kind>`: one for each job and kind of activity of a settler.
- `flame/small/<phase>` and `flame/large/<phase>`: the image of a flame of each size at each phase 0 to 7. The phases follow one another as the building burns, and the flames flicker.
- `flames/small`, `flames/large`, and `flames/early-site`: where the flames of a burning building stand. These keys hold no image. Their value is `{ "flames": [{ "size": "small", "at": [x, y] }, …] }`. The flames stand in the order they are drawn. Each has a size, `small` or `large`, and an offset in pixels from the building's position. A finished small building takes `flames/small`, a finished large building takes `flames/large`, and a building site under construction whose progress is below 16000 takes `flames/early-site`, whichever building other than the castle it is. A site's progress is a number from 0 to 65535 that the builder's blows raise, and the building stands when it passes 65535, so 16000 is about a quarter of the way. A castle, finished or under construction, burns with no flames.

The set needs every key, because a draw term with no image breaks it. The basic set's folder carries a `.gdignore`, so Godot does not import the PNGs: the view reads them at runtime. `tools/basic-art.py` writes the manifest and the PNGs of the shipped set.

A broken set shows an error in the view that names `manifest.json` and the key, and draws no map. These break a set: a malformed manifest, a draw term with no image, a missing or undecodable PNG, a missing or non-integer anchor, a duplicate key, a path that is absolute or leaves the set, and a missing or malformed flame placement.
