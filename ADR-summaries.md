## ADR 0002: Milestones grow by the playable loop

After the analysis, asset, and map milestones, the roadmap adds one production chain at a time, starting
from the smallest playable loop: a castle, a road with flags, carriers, and a woodcutter. Every milestone
ends in a mode a person can run. The transport network carries real load from the first playable
milestone, so faults between systems surface early.

## ADR 0003: Rule fidelity, not proven state identity

The engine reproduces the rules and constants of the original program, each with its address as
evidence, in a deterministic simulation with fixed ticks. Where the program shows an order or a timing,
the engine follows it. The engine does not prove that its game state equals the original's tick for tick.
Only the random generator and the map generator are checked bit for bit, so a map seed gives the same map
as in the original. Save games of the DOS original are not loaded.

## ADR 0004: The History Edition is the reference install

The project recovers the game's rules from `Siedler1.exe`, the program of The Settlers History Edition
(Ubisoft, 2018). Its game code is the original DOS game code rebuilt for Windows, and the analysis tool
REA opens it directly. The DOS program `SIED.EXE` is not evidence. Contributors who recover rules need
the History Edition. A finding that lives only in the new Windows platform layer, such as the timer, is
marked as such.
