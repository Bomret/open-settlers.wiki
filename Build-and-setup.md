# Build and setup

Open Settlers is a Godot 4 project in C#. It ships no game content and reads the files of a game install
that you own. This page tells you what to install and how to build and test the project.

## Requirements

- Godot 4.7 .NET build. On macOS: `brew install --cask godot-mono`.
- .NET SDK 10, pinned in `global.json`. The project targets `net8.0`.
- An install of The Settlers History Edition (Ubisoft). It is the reference install: the project reads
  its data files and recovers the game's rules from its program `Siedler1.exe`.

## Get the History Edition install

Ubisoft Connect installs the History Edition and runs only on Windows. On macOS or Linux:

1. Install The Settlers History Edition through Ubisoft Connect on a Windows computer or in a Windows
   virtual machine.
2. Copy the game folder unchanged to your computer. The game folder holds `Siedler1.exe` and the folders
   `loca/` and `snd/`.
3. Pass that folder as `--game`, or set `SIEDLER_DIR` to it.

The engine does not support an install of the DOS CD release.

## Build and test

```sh
dotnet tool restore
dotnet csharpier check .
dotnet test --project tests/OpenSettlers.Tests
dotnet build OpenSettlers.csproj
```

The unit tests need neither Godot nor an install.

## Recovered rules

The rules that the project recovers from `Siedler1.exe` live in the repository under `docs/rules/`, each
with its address in the program as evidence.
