# Getting started

Open Settlers is an engine for Die Siedler (Blue Byte, 1993). It ships no game content of the original. It reads the files of an install of The Settlers History Edition that you own. It also runs on the basic content set of the repository, which needs no install. The engine does not support the DOS CD release.

## Run without the game

The basic content set lets you run the engine without an install. Its art and its rules are the project's own. A game on it plays the original's loops with other numbers and looks. Run `mise install` once in the repository root (see "Set up the tools"), then:

```sh
mise run map -- --content-set basic
mise run game -- --content-set basic
```

On the basic set `SIEDLER_DIR` and `--game` are not read. The asset check and the asset browser need an install. [Graphics sources](https://github.com/Bomret/open-settlers/wiki/Graphics-sources) describes the set.

## Get the install

Ubisoft Connect installs the History Edition and runs only on Windows. On macOS or Linux, install the game on a Windows computer or in a virtual machine. Then copy the game folder unchanged to your computer. The folder holds `Siedler1.exe` and the folders `loca/` and `snd/`. The engine finds these names in any letter case.

## Set up the tools

[mise](https://mise.jdx.dev) installs every tool the project needs: the .NET SDKs, the Godot 4.7.2 .NET build, and the rest. Run this once in the repository root:

```sh
mise install
```

To use the install, create the file `mise.local.toml` in the repository root with its path:

```toml
[env]
SIEDLER_DIR = "/path/to/thesettlers"
```

Every command below runs from the repository root. `mise tasks` lists all tasks. Each task builds the C# project first, because without the build Godot cannot load the C# scripts.

## Check your install

The asset check reads every asset of the install and reports the result. It tells you at once whether the engine can read your files:

```sh
mise run assets
```

The check prints one line per file and one line per failure. Its exit code is 0 when every entry was read, 1 when an entry cannot be read or a listed file is missing, 2 when there is no usable install, 3 when two asset kinds share a name, and 4 for a bad argument.

## Browse the assets

The asset browser shows the asset kinds, the assets of each kind, and a preview of the selected asset. It shows a message instead when there is no usable install or two asset kinds share a name, and a notice when the selected kind lists no assets:

```sh
mise run browser
```

A programming error in the browser does not close it. The browser shows `<file or kind>: crashed: <Type>: <message>` in the preview pane and keeps the lists usable. A crash is a bug in the engine. A corrupt file is shown as a failure of that file, not as a crash.

## See the map and the game

The map view shows the terrain, the objects, and the roads of the map that a seed generates. The game view runs a game on that map at the original's normal speed. You place the castle, flags, roads, and a woodcutter's hut with buttons. [Controls](https://github.com/Bomret/open-settlers/wiki/Controls) describes both views.

```sh
mise run map
mise run game
```

Both take `-- --seed <seed> --size <1|2|3>` to open on a given map. On the History Edition, the default, every mode needs the install. `-- --content-set basic` runs on the basic set instead. The [Graphics sources](https://github.com/Bomret/open-settlers/wiki/Graphics-sources) page describes the two sets.

No mode changes the install.
