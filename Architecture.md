# Architecture

Open Settlers is an engine for Die Siedler (1993) on Godot 4 with C#. It reads the files of an install you own and ships none of them. It ships one content set of its own graphics. This page describes how the simulation is built, so that you know where new code belongs. The terms `Job`, `Activity`, and `RuleTables` are defined in the glossary, `CONTEXT.md` in the repository root.

## Why the simulation is typed

The original kept its state in packed bytes because of its memory and speed limits. Open Settlers reproduces the original's rules, not its memory layout. The engine therefore holds its state in typed form: a settler has a job and an activity, a flag has six sides and eight waiting goods, and no rule reads a bit mask or a bare code. The original's bytes appear only where something outside needs them. These are the game's digest (a checksum of the game state in the original's encoding), the recorded events, and the raw-value readouts of the map view.

## The three layers

The simulation is three class-library assemblies. Each depends only inward, and the compiler refuses a reference that points outward. None of them uses a Godot type.

| Layer | Folder | Holds |
|---|---|---|
| Domain | `src/Domain/` | The typed model: map, flag table, road network, building and settler tables, `Job`, `Activity`, and `RuleTables`. It references no other project. |
| Application | `src/Application/` | `Game`, the coordinator, with a handler for each command, the command queue, the game history, and the rules as behaviors (carriers, goods, removal, walking home, woodcutting, forestry, stonecutting, sawmilling, building sites, the builder, and the digger). It references the domain. |
| Adapters | `src/Adapters/Simulation/` | The edge: importers that turn the original's bytes into the typed model (program tables, map generator output, layouts) and exporters that turn it back (the digest, event snapshots). It references the domain and the application. |

The Godot views read the game and the typed model directly. They draw through a graphics source: the map view asks a source for an image for each draw term (a terrain triangle, a map object, a settler figure), and the source answers with RGBA pixels. One source reads the art of the install, and one reads the repository's content set. The simulation references no graphics source, so the same seed and commands give the same game digest under both. The original's graphics encoding (entry numbers, palette indexes) stays inside the install's source. The page Graphics sources describes the sources.

## Where new code goes

- A rule of the game goes in the application.
- A type that states what a rule reads goes in the domain.
- A conversion from or to the original's bytes goes in the adapters.

## Testing

A test of a rule asserts typed state. Only a test of an importer or an exporter asserts the original's bytes. Golden tests (`tests/OpenSettlers.Tests/GoldenTests.cs`) run fixed scenarios, each a seed or a layout plus a command script, on made-up tables. They pin the digest and the event log at checkpoint ticks, so a refactor that changes the outcome of those scenarios fails them. Paths that depend on the real program tables of an install are not covered by them.

For the decision behind this design, see the ADR `docs/adr/0013-the-simulation-is-typed-and-the-original-s-bytes-stay-at-its-edge.md` in the repository.
