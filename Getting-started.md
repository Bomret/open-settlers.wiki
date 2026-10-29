# Getting started

Open Settlers is an engine for Die Siedler (Blue Byte, 1993). It ships no game content. It reads the files of an install of The Settlers History Edition that you own. The engine does not support the DOS CD release.

## Get the install

Ubisoft Connect installs the History Edition and runs only on Windows. On macOS or Linux, install the game on a Windows computer or in a virtual machine. Then copy the game folder unchanged to your computer. The folder holds `Siedler1.exe` and the folders `loca/` and `snd/`.

## Check your install

The asset check reads every asset of the install and reports the result. It tells you at once whether the engine can read your files. Build the C# project once after a clone and again after each code change. Without the build Godot cannot load the C# scripts. Run both commands from the repository root:

```sh
dotnet build OpenSettlers.csproj
```

```sh
godot-mono --headless --path . -- --check --game <install>
```

Set the `SIEDLER_DIR` environment variable to the install folder to leave out `--game`. The check prints one line per file and one line per failure. Its exit code is 0 when every entry was read, 1 when an entry cannot be read or a listed file is missing, 2 when there is no usable install, and 3 when two asset kinds share a name.

## Browse the assets

The asset browser shows the asset kinds, the assets of each kind, and a preview of the selected asset. It shows a message instead when there is no usable install or two asset kinds share a name, and a notice when the selected kind lists no assets:

```sh
godot-mono --path . -- --game <install>
```

A programming error in the browser does not close it. When the browser fails while it selects a kind or an asset, or while it draws a preview, it shows `<file or kind>: crashed: <Type>: <message>` in the preview pane and keeps the lists usable. A crash while the window opens shows that text in place of the window. Each crash also goes to stderr as `asset browser crashed`. A crash is a bug in the engine. A corrupt file is shown as a failure of that file, not as a crash.

Neither mode changes the install. `godot-mono` is the binary of the Homebrew cask `godot-mono`, the Godot 4.7 .NET build.
