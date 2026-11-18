# Architecture

Open Settlers is an engine for Die Siedler (1993) on Godot 4 with C#. It reads the files of an install you own and ships none of them. It ships one content set of its own, the basic set in `content/basic/`: graphics, stand-in rules, and walk steps. This page describes how the simulation is built, so that you know where new code belongs. Three terms recur. A `Job` is what a settler is employed as, such as carrier or woodcutter. An `Activity` is what a settler does at one moment, such as walking along a road. `RuleTables` holds the facts the rules read, such as sizes and costs, as typed values.

## Why the simulation is typed

The original kept its state in packed bytes because of its memory and speed limits. Open Settlers reproduces the original's rules, not its memory layout. The engine therefore holds its state in typed form: a settler has a job and an activity, a flag has six sides and eight waiting goods, and no rule reads a bit mask or a bare code. The original's bytes appear only where something outside needs them. These are the game's digest (a checksum of the game state in the original's encoding), the recorded events, and the raw-value readouts of the map view.

## The three layers

The simulation is three class-library assemblies. Each depends only inward, and the compiler refuses a reference that points outward. None of them uses a Godot type.

| Layer | Folder | Holds |
|---|---|---|
| Domain | `src/Domain/` | The typed model: map, flag table, road network, building and settler tables, `Job`, `Activity`, and `RuleTables`. It references no other project. |
| Application | `src/Application/` | `Game`, the coordinator, with a handler for each command, the command queue, the game history, and the rules as behaviors (carriers, goods, removal, walking home, woodcutting, forestry, stonecutting, sawmilling, building sites, the builder, and the digger). It references the domain. |
| Adapters | `src/Adapters/Simulation/` | The edge: importers that turn the original's bytes into the typed model (map generator output, and layouts, the JSONC files in `layouts/` that set up a game for the game view) and exporters that turn it back (the digest, a checksum of the game state in the original's encoding, and event snapshots). It references the domain, the application, and the install's source assembly, of which it names only the state names. |

## How game data enters

The engine reads game data only through import ports. A port is an interface in `src/Import/` that returns dedicated types, never a format type. There is a port for each kind of data: the rule tables, the walk steps, the assets, and the graphics source. A source assembly implements the ports it can fill:

| Source | Folder | Fills |
|---|---|---|
| The install | `src/Import.HistoryEdition/` | Every port. It holds the file readers, the asset kinds, the program tables importer, and the graphics reading. Only this assembly reads the install. |
| The content set | `src/Import.OpenSettlers/` | The graphics source, the rule tables port (stand-in rules), and the walk steps port, all from `content/basic/`. |

The ports exist so that the map view, the asset check, the asset browser, the domain, and the application never learn the original's file formats. The source types are internal to their assemblies, so the compiler refuses a use from outside. The Godot host builds a source and hands it to the views as a port.

The Godot views read the game and the typed model directly. They draw through the graphics source: the map view asks it for an image for each draw term (a terrain triangle, a map object, a settler figure), and it answers with RGBA pixels. The simulation references no graphics source, so the same seed and commands give the same game digest (the checksum of the game state) under both. The page [Graphics sources](https://github.com/Bomret/open-settlers/wiki/Graphics-sources) describes the sources.

## The content catalog

The goods, building types, and jobs a game knows are entries of one content catalog, each identified by a stable name such as `log`, `castle`, or `woodcutter`. The catalog orders its entries by stable name, so the order does not depend on the source that builds it. An entry keeps the number the original gives it as an optional original code, and holds the facts the rules read about it. An entry the original lacks has no code.

A rule tables source builds the catalog and hands it over as `RuleTables.Catalog`. The install's source assembly builds the original's entries, and the content set's source assembly builds the basic set's own. The rules, the adapters, and the map view read the catalog from the rule tables. No rule of the domain or the application reads an original code. Only the install's importer and the exporters read one, and the map view's readout asks only whether an entry has one, to decide whether it shows a raw value beside the name. The adapters take only the state names from the install's source assembly. Goods, building types, and jobs take their names from the catalog.

The reason is that a content set other than the original's can add a good, a building type, or a job without a number from the original. The decision is in `docs/adr/0020-content-is-a-catalog-of-named-entries-and-the-original-s-codes-stay-at-its-edge.md` in the repository.

## Where new code goes

- A rule of the game goes in the application.
- A type that states what a rule reads goes in the domain.
- A conversion from or to the original's bytes goes in the adapters.
- A reader of an install file, and anything that names an entry number or a palette index (a position in an image's table of colors), goes in the install's source assembly.
- A new kind of game data a view or a rule needs goes behind a port in `src/Import/`.

## Testing

A test of a rule asserts typed state. Only a test of an importer or an exporter asserts the original's bytes. Golden tests, which compare a run's output with a stored expected result (`tests/OpenSettlers.Tests/GoldenTests.cs`) run fixed scenarios, each a seed or a layout plus a command script, on made-up tables. They pin the digest and the event log at checkpoint ticks, so a refactor that changes the outcome of those scenarios fails them. Paths that depend on the real program tables of an install are not covered by them.

The test project references the six assemblies and the job generator, and compiles the Godot-free folders `src/Launch/`, `src/Assets/`, and `src/MapView/` directly, so the tests run without Godot. Boundary tests keep the ports honest: they check that the domain and the application reference no source assembly and that the map view and the asset code name no source type.

For the decisions behind this design, see the ADRs `docs/adr/0013-the-simulation-is-typed-and-the-original-s-bytes-stay-at-its-edge.md` and `docs/adr/0017-install-data-enters-through-import-ports.md` in the repository.
