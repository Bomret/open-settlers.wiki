# Build and setup

Open Settlers is a Godot 4 project in C#. It ships no game content of the original. It reads the files of a game install that you own, or a content set in the content format. This page tells you what to install and how to build and test the project.

## Requirements

- [mise](https://mise.jdx.dev). It installs the tools that `mise.toml` pins: the .NET 11 SDK, the Godot 4.7.2 .NET build, Python, and, for rule recovery, a JDK, Gradle, and Ghidra. CSharpier is pinned in `dotnet-tools.json`, and the `restore` task, which `mise run check` runs first, installs it with `dotnet tool restore`. The projects target `net11.0`, except the source generator.
- Windows: the Microsoft Visual C++ Redistributable, which mise needs. Linux: the ICU library, which .NET loads.
- An install of The Settlers History Edition (Ubisoft). It is the reference install. The project reads its data files and recovers the game's rules from its program `Siedler1.exe`. You need it for the original's art and rules and for rule recovery. Without one, you build, test, and run the engine on the basic content set (`--content content/basic`). That set holds stand-in rules and art of the project's own.

## Set up

```sh
mise install
```

To use an install, create the gitignored `mise.local.toml` with `SIEDLER_DIR = "<path of the install>"` under `[env]`. To get the install on macOS or Linux, follow [Getting started](https://github.com/Bomret/open-settlers/wiki/Getting-started).

Without an install, run `mise run map -- --content content/basic` to open the map view on the basic set. Run `mise run game -- --content content/basic` to open the game view.

## Build and test

Run every command through its mise task, so the pinned tools and `SIEDLER_DIR` are on hand:

```sh
mise run check
```

`mise run check` checks the formatting, runs the unit tests, and builds the project. The unit tests need neither Godot, the install, nor Ghidra. They need git and a git checkout: one of them judges the files git would commit, and fails without git. `mise run test` runs them alone, and `mise run format` formats the code. `mise run test:integration` runs the tests that need the install and Ghidra. Run it with `SIEDLER_DIR` set before you open a pull request that changes what these tests cover, such as the install readers, the rules, the map generator, or the emulator tools.

GitHub Actions runs `mise run check` on Linux, macOS, and Windows for every pull request into `main` and every push to `main`. The Linux and Windows results must pass before a pull request is merged. A failure on macOS must be fixed too, but a macOS job that GitHub cancels because no runner is free does not hold the merge back. CI installs only the .NET SDK and Python, and it has no install, Ghidra, or Godot. The integration tests and play runs therefore run only on your machine.

The build enforces the code style. The rules that the repository's coding guide (`docs/agents/CODING.md`) lists under "What the build enforces" are build errors in every project: the access modifiers, `var`, readonly fields, braces, naming, collection expressions, primary constructors, namespaces that follow their folders, and, outside the test and helper projects, doc comments. A violation fails every build of the project that holds it, and prints as `<file>(<line>,<column>): error <rule ID>: <message>`. `mise run check` builds every project. `mise run build` and a play run do not build the test and helper projects. `docs/agents/toolchain.md` in the repository says how to fix a violation. The analyzers come with the .NET SDK that `mise.toml` pins, so a newer SDK can report new findings.

## Recovered rules

The rules that the project recovers from `Siedler1.exe` live in the repository under `docs/rules/`, each with its address in the program as evidence. `CONTRIBUTING.md` in the repository lists the contribution rules.
