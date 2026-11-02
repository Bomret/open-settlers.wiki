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
