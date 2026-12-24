# Architecture

Open Settlers is an engine for Die Siedler (1993) on Godot 4 with C#. It ships no game content of the original. A run reads either the files of an install you own or a content set in the content format (`docs/content-format.md` in the repository). The `--content <folder>` flag names the folder, and a marker file in it picks the source. The repository holds one content set of its own, the basic set in `content/basic/`: graphics, stand-in rules, and walk steps.

This page describes how the simulation is built, so that you know where new code belongs. Three terms recur. A `Job` is what a settler is employed as, such as carrier or woodcutter. An `Activity` is what a settler does at one moment, such as walking along a road. `RuleTables` holds the facts the rules read, such as sizes and costs, as typed values.

## Why the simulation is typed

The original kept its state in packed bytes because of its memory and speed limits. Open Settlers reproduces the original's rules, not its memory layout. The engine therefore holds its state in typed form. For example, a settler has a job and an activity, and a flag has six sides and eight waiting goods. Some state keeps the original's form where a rule depends on it. Examples are the fill counters of a building and the counters of the computer opponent. Apart from such state, the original's bytes appear only where something outside needs them. These are the game's digest (a checksum of the game state in the original's encoding), the recorded events, and the raw-value readouts of the map view.

## The three layers

The simulation is three class-library assemblies. Each depends only inward, and the compiler refuses a reference that points outward. None of them uses a Godot type.

| Layer | Folder | Holds |
|---|---|---|
| Domain | `src/Domain/` | The typed model: map, flag table, road network, building and settler tables, `Job`, `Activity`, and `RuleTables`. It has no assembly reference to another project, and it uses the source generators at build time only. |
| Application | `src/Application/` | `Game`, the coordinator, with a handler for each command, the command queue, and the game history. It also holds the rules of the game, such as transport, construction, production, the military, and the computer opponent. It references the domain. |
| Adapters | `src/Adapters/Simulation/` | The edge: importers that turn the original's bytes into the typed model (map generator output, and layouts, the JSONC files in `layouts/` that set up a game for the game view) and exporters that turn it back (the digest, a checksum of the game state in the original's encoding, and event snapshots). It references the domain, the application, the import ports, and the install's source assembly, of which it names only the state names. |

## How game data enters

The engine reads game data only through import ports. A port is an interface in `src/Import/` that returns dedicated types, never a format type. There is a port for each kind of data: the rule tables, the walk steps, the assets, and the graphics source. A source assembly implements the ports it can fill:

| Source | Folder | Fills |
|---|---|---|
| The install | `src/Import.HistoryEdition/` | Every port. It holds the file readers, the asset kinds, the program tables importer, and the graphics reading. Only this assembly reads the install. |
| The content set | `src/Import.OpenSettlers/` | The graphics source, the rule tables port (the set's own rules), and the walk steps port, all from a folder in the content format, such as `content/basic/`. |

The ports exist so that the map view, the asset check, the asset browser, the domain, and the application never learn the original's file formats. The readers and tables of a source assembly are internal to it, so the compiler refuses a use from outside. The types that build a source are public. So is `JobTableNames`, from which the adapters read the state names. The domain and the application reference no source assembly. A test keeps the map view and the asset code from naming a source type. The Godot host builds a source and hands it to the views as a port.

The Godot views read the game and the typed model directly. They draw through the graphics source: the map view asks it for an image for each draw term (a terrain triangle, a map object, a settler figure), and it answers with RGBA pixels. The simulation references no graphics source, so the drawing does not change the game. Each content set brings its own rules, so the same seed and commands can give another game on another set. The page [Graphics sources](https://github.com/Bomret/open-settlers/wiki/Graphics-sources) describes the sources.

## The content catalog

The goods, building types, and jobs a game knows are entries of one content catalog, each identified by a stable name such as `log`, `castle`, or `woodcutter`. The catalog orders its entries by stable name, so the order does not depend on the source that builds it. An entry keeps the number the original gives it as an optional original code, and holds the facts the rules read about it. An entry the original lacks has no code.

A rule tables source builds the catalog and hands it over as `RuleTables.Catalog`. The install's source assembly builds the original's entries, and the content set's source assembly builds those of the folder it reads. The rules, the adapters, and the map view read the catalog from the rule tables. The rules of the domain and the application identify goods, building types, and jobs by their stable names, and take their facts from the catalog entries. Two deliberate exceptions read an original number. A job that the engine has not ported has only its number, and the rule for its arrival at home reads it. The computer opponent keeps the original's numbering in its own counters, and it counts waiting settlers by job number. Apart from these exceptions, original codes serve the install's importer and the exporters. The map view's readout asks only whether an entry has one, to decide whether it shows a raw value beside the name. The adapters take only the state names from the install's source assembly. Goods, building types, and jobs take their names from the catalog.

The reason is that a content set other than the original's can add a good, a building type, or a job without a number from the original. The decision is in `docs/adr/0020-content-is-a-catalog-of-named-entries-and-the-original-s-codes-stay-at-its-edge.md` in the repository.

## How files are sorted

A large project sorts its files into feature folders, so that you find the files of one feature together. `src/Domain/`, `src/Application/`, their test projects, and `src/Adapters.Tests/` share one list of game features, such as `Transport` and `Military`. `src/MapView/` and its tests use a list of view folders, such as `Drawing` and `Input`. A file that belongs to no single feature stays in the root of its project.

A namespace is the root namespace of its project followed by the folder path. For example, the files in `src/Domain/Transport/` are in `OpenSettlers.Domain.Transport`. The build refuses another namespace, and a unit test covers the cases that the build does not judge. The Godot views and the init marker of the source generators are exempt. A type that you write by hand lies in one file.

`docs/agents/CODING_PATTERNS.md` in the repository lists the folders under "Feature folders" and says where a new file goes.

## Where new code goes

- A rule of the game goes in the application.
- A type that states what a rule reads goes in the domain.
- A conversion from or to the original's bytes goes in the adapters.
- A reader of an install file, and anything that names the number of an entry in one of the original's archives or a palette index (a position in an image's table of colors), goes in the install's source assembly.
- A new kind of game data a view or a rule needs goes behind a port in `src/Import/`.
- Map view code that needs no Godot type, such as drawing plans, click handling, and the camera, goes in `src/MapView/`.
- The state of the asset check and the asset browser goes in `src/Assets/`.
- Command-line arguments and the opening of the content folder go in `src/Launch/`.
- A Godot view or shader goes in `src/Viewer/`. That folder has no test project, so keep logic out of it.

## Testing

A test of a rule asserts typed state. Only a test of an importer or an exporter asserts the original's bytes. Golden tests, which compare a run's output with a stored expected result (`src/Adapters.Tests/GoldenTests.cs`), run fixed scenarios, each a seed or a layout plus a command script, on made-up tables. They pin the digest and the event log at checkpoint ticks, so a refactor that changes the outcome of those scenarios fails them. Paths that depend on the real program tables of an install are not covered by them.

Each library has a test project beside it, `src/<Name>.Tests/`, and only that project sees the internals of the library. `OpenSettlers.Tests/` holds the tests of the repository itself. The tests run without Godot. Boundary tests keep the ports honest: they check that the domain and the application reference no source assembly and that the map view and the asset code name no source type.

For the decisions behind this design, see the ADRs `docs/adr/0013-the-simulation-is-typed-and-the-original-s-bytes-stay-at-its-edge.md` and `docs/adr/0017-install-data-enters-through-import-ports.md` in the repository.
