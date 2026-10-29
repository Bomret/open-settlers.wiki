# Changelog

What each milestone added, newest last. The milestones are listed on the [Roadmap](https://codeberg.org/bomret/open-settlers/wiki/Roadmap).

## M0 Analysis access

- The Settlers History Edition is the reference install. Its program `Siedler1.exe` opens directly in the
  analysis tool REA, and its game code is the original game code rebuilt for Windows.
- The repository records recovered rules under `docs/rules/`, each with an address in `Siedler1.exe`.
- Recorded findings: where the game code lies in `Siedler1.exe`; a 50 Hz timer drives a game clock of
  100 units per second at normal speed; the program generates each map from a 48-bit seed.
