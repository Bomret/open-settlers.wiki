
# Roadmap

Open Settlers grows in milestones. The first goal is the **free-play release**: a free game against the
computer opponent on a generated map, playable to a win or a loss, with saving, loading, and sound
effects. Missions, music, and the extensions follow it.

## How the milestones are ordered

The foundation milestones come first. After them, the game grows one production chain at a time,
starting from the smallest playable loop: a castle, a road with flags, carriers, and a woodcutter. Every
milestone ends in a mode that a person can run and check by hand. The transport network carries real
load from the first playable milestone, so faults between systems surface early.

The engine reproduces the rules of the original program, each with its address as evidence. The program
is `Siedler1.exe` of The Settlers History Edition. It does not prove that its game state equals the
original's tick for tick. Only the random generator and the map generator are checked bit for bit, so a
map seed gives the same map as in the original. The engine does not load the save games of either
release of the original and has its own save format.

## Milestones to the free-play release

| Milestone | Goal |
| --- | --- |
| M0 Analysis access | Make the game code of `Siedler1.exe` analyzable and record where it lies. |
| M1 Assets | Read the data files of an install through the engine's own readers. |
| M2 Map | Generate the map of a seed and show its terrain. |
| M3 First loop | Run the smallest playable loop on the fixed-tick simulation. |
| M4 Construction | Let workers build buildings from materials. |
| M5 Food | Add the food chains. |
| M6 Mining and metal | Add the mines, the smelters, and the tools. |
| M7 Military and territory | Add knights, military buildings, and territory. |
| M8 Computer opponent | Add a computer opponent that builds and fights. |
| M9 Free-play release | Add the free-game start menu, saving, loading, and sound effects. |

## After the release

- M10 Missions: the original missions.
- M11 Music: the original music.
- Extensions: features and rule changes that the original lacks.

The roadmap defers the two-player split-screen mode and gives it no milestone.

## Where the plan lives

The full milestone plan lives in the repository, in
[`docs/roadmap.md`](https://codeberg.org/bomret/open-settlers/src/branch/main/docs/roadmap.md). Each
milestone there states its goal, the mode a person can run at its end, the check that marks it done, the
milestones it depends on, and the parts of the original program it investigates. The roadmap carries no
progress status and no dates. The pull requests and the issue tracker show the progress of each
milestone.

The reasons behind the order are in ADR 0002, ADR 0003, and ADR 0004 under `docs/adr/` in [the repository](https://codeberg.org/bomret/open-settlers/src/branch/main/docs/adr).
