# EldenRingTool - Convergence Edition

EldenRingTool is a Windows utility for inspecting and modifying an active Elden Ring game session. It provides tools for character editing, teleporting, unlocks, item management, and other gameplay helpers.

This Convergence Edition enhances Elden RingTool with support for the Convergence mod, including an expanded item catalog that allows you to spawn or drop Convergence mod items while playing the Convergence mod version of Elden Ring.

## Features

- Spawn individual items or build a multi-item spawn list
- Drop or place supported items from Elden Ring and Convergence
- Edit character stats and equipment-related values
- Unlock graces and manage in-game locations
- Apply saved character profiles and hotkeys
- Load Convergence-specific item names and IDs

## Convergence Mod Support

The Convergence item catalog is stored in `items.csv`. This edition includes Convergence-specific weapons, armor, spells, ashes, armor pieces, and other mod items. Item names containing commas or quotation marks are handled while loading the catalog.

Use the tool only with the Convergence mod game and make sure the displayed item is available in the currently loaded Convergence build. Some item IDs may differ between vanilla Elden Ring, DLC, and Convergence mod versions.

## Building

### Requirements

- Windows
- Visual Studio 2019 or later with the **.NET desktop development** workload and MSBuild
- The **.NET Framework 4.8 Developer Pack** (targeting pack) to compile the project
- .NET Framework 4.8 Runtime to run the built application

The project is a WPF application targeting .NET Framework 4.8. A .NET SDK alone is not sufficient to build this legacy WPF project; use Visual Studio/MSBuild with the .NET Framework targeting pack installed.

### Build with Visual Studio

1. Open `EldenRingTool.sln` in Visual Studio.
2. Select **Release** and **Any CPU** in the configuration controls.
3. Select **Build > Build Solution**.

### Build from a Developer Command Prompt

Open a Visual Studio Developer Command Prompt in the repository directory and run:

```bat
msbuild EldenRingTool.sln /t:Build /p:Configuration=Release
```

For a Debug build, use `/p:Configuration=Debug`.

The executable is written to:

- Release: `bin\Release\EldenRingTool.exe`
- Debug: `bin\Debug\EldenRingTool.exe`

The application targets the installed .NET Framework 4.8 runtime. Build output is not a self-contained .NET deployment; the target computer needs the runtime. When distributing the app, include the generated `EldenRingTool.exe.config` if present.

## Credits

This project is based on the original EldenRingTool (ERTool) repository:

- [kh0nsu/EldenRingTool](https://github.com/kh0nsu/EldenRingTool)
- Convergence mod: [The Convergence at Elden Ring Nexus - Mods and Community](https://www.nexusmods.com/eldenring/mods/3419)
