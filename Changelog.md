# Changelog

What each milestone added, newest last. The milestones are listed on the [Roadmap](https://github.com/Bomret/open-settlers/wiki/Roadmap).

## M0 Analysis access

- The Settlers History Edition is the reference install. Its program `Siedler1.exe` opens directly in the
  analysis tool REA, and its game code is the original game code rebuilt for Windows.
- The repository records recovered rules under `docs/rules/`, each with an address in `Siedler1.exe`.
- Recorded findings: where the game code lies in `Siedler1.exe`; a 50 Hz timer drives a game clock of
  100 units per second at normal speed; the program generates each map from a 48-bit seed.

## Map view

`mise run map` opens a window that draws a generated map. A seed field takes 16 digits from 1 to 8 and a size picker
offers the three sizes. Enter applies a valid seed, an invalid seed shows its reason and keeps the last map, and the arrow
keys or a mouse drag move the view, which wraps at the edges. The map generator reproduces the original's passes for
height, terrain, objects, and resources. The map view needs an install, as the asset check and the asset browser do.

## Game view play runs

A play script runs on the game view as it runs on the map view: start Godot under Movie Maker with `--game-view --play <script>`. Two steps click without screen pixels. `click-tile <column> <row>` clicks a map tile where it shows on screen, and `button <name>` clicks a game-view button by its label. A `dump` in the game view also writes the tick count and the castle's log count, and `expect` checks both. This lets a script reproduce a game situation, such as building a road and a woodcutter's hut, and check what the game did. The README's "Run a play script" lists every step.

## First loop

The game view (`--game-view`) runs a game on the shown map at the original's normal speed. The player draws roads between flags and takes flags, roads, and buildings down. A carrier walks from the castle to each new road and moves goods between flags. A woodcutter walks to a finished hut, cuts a tree, and carries the log home to the castle. The view shows the tick count and the castle's log count. Each rule follows the original program's code, and a rule the program does not confirm is marked inferred or a stand-in in `docs/rules/`.

## Settlers drawn with their bodies

In the game view the carrier and the woodcutter walk as whole figures, with the body in the player's colour. Each figure 1850 + i takes its colour overlay from entry 2500 + i. Its second figure (a head, a tool) moves by the figure's header bytes 0 and 1. A settler draws its figure, then its overlay, then its second figure. The original program's routine `0x406610` confirms all three rules.

## Transport priorities

When several goods wait at one flag for the same road, the good with the highest transport priority goes next. A new game gives each good the original's default rank, and the game reads these ranks from the install's `Siedler1.exe`. Before this, a second log at a woodcutter's flag could stay there for good. A good that gets a road where another good already waits takes that place only when its rank is higher. An install whose program does not hold the ranks where expected is refused with a message. The routines are `0x445570` (the default ranks), `0x43b054` (the carrier's exchange), and `0x46501a` (the direction step); `docs/rules/goods.md` describes the rules.

## Play scripts check what stands on the map

Open Settlers now names the original's bare codes: map object codes, settler jobs and states, and building types get a name wherever the project holds evidence for one, and the raw value always shows beside it. Play scripts use the names. The `list` step writes every thing on the map (map objects in the map view; map objects, settlers, buildings, flags, and road nodes in the game view) to a file, and the `expect-at` and `expect-count` steps check that a node holds a thing, or how many things match a kind or a name. `tools/play-run.sh` takes `--game-view` to run a script on the game view. Developers who write play scripts find the steps in the README's "Run a play script".
