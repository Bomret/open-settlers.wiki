# Build and setup

Open Settlers is a Godot 4 project in C#. It ships no game content and reads the files of a game install that you own. This page tells you what to install and how to build and test the project.

## Requirements

- [mise](https://mise.jdx.dev). It installs the tools that `mise.toml` pins: the .NET SDKs 10 and 8, the Godot 4.7.2 .NET build, and, for rule recovery, a JDK, Gradle, Python, and Ghidra. CSharpier is pinned in `dotnet-tools.json`, and the `restore` task, which `mise run check` runs first, installs it with `dotnet tool restore`. The project targets `net8.0` and builds with SDK 10.
- Windows: the Microsoft Visual C++ Redistributable, which mise needs. Linux: the ICU library, which .NET loads.
- An install of The Settlers History Edition (Ubisoft). It is the reference install. The project reads its data files and recovers the game's rules from its program `Siedler1.exe`. You need it for the original's art and rules and for rule recovery. Without one, you build, test, and run the engine on the basic content set (`--content-set basic`). That set holds stand-in rules and art of the project's own.

## Set up

```sh
mise install
```

To use an install, create the gitignored `mise.local.toml` with `SIEDLER_DIR = "<path of the install>"` under `[env]`. To get the install on macOS or Linux, follow [Getting started](https://github.com/Bomret/open-settlers/wiki/Getting-started).

## Build and test

Run every command through its mise task, so the pinned tools and `SIEDLER_DIR` are on hand:

```sh
mise run check
```

`mise run check` checks the formatting, runs the unit tests, and builds the project. The unit tests need neither Godot, the install, nor Ghidra. They need git and a git checkout: one of them judges the files git would commit, and fails without git. `mise run test` runs them alone, and `mise run format` formats the code. `mise run test:integration` runs the tests that need the install and Ghidra. Run it before you open a pull request that changes the install readers or the emulator tools.

GitHub Actions runs `mise run check` on Linux, macOS, and Windows for every pull request into `main` and every push to `main`. A pull request must pass all three results before it is merged. CI installs only the .NET SDKs and Python, and it has no install, Ghidra, or Godot. The integration tests and play runs therefore run only on your machine.

The build enforces the code style. The rules that the repository's coding guide (`docs/agents/CODING.md`) lists under "What the build enforces" are build errors in every project: the access modifiers, `var`, readonly fields, braces, naming, collection expressions, primary constructors, and, outside the test project, doc comments. A violation fails `mise run check`, a plain build, a play run, and the Godot editor's build alike, and prints as `<file>(<line>,<column>): error <rule ID>: <message>`. `docs/agents/toolchain.md` in the repository says how to fix one. The analyzers come with the .NET SDK that `mise.toml` pins, so a newer SDK can report new findings.

## Recovered rules

The rules that the project recovers from `Siedler1.exe` live in the repository under `docs/rules/`, each with its address in the program as evidence. `CONTRIBUTING.md` in the repository lists the contribution rules.

