<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=header" width="100%"/>

<p align="right"><sub><a href="Russian/README.md">Русская версия</a></sub></p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=760&lines=Hey%2C+I'm+Hoxiee+%F0%9F%91%8B;.NET+%2F+C%23+Developer;Platform+architecture+%C2%B7+SDK+%C2%B7+CLI" alt="Typing SVG" />

**.NET developer · Platform architecture · SDK & CLI design · Developer tooling**

[Engineering notes](ENGINEERING.md) · [Project index](PROJECTS.md) · [Project history](HISTORY.md) · [Development process](DEVELOPMENT.md)

</div>

## 👨‍💻 About Me

I'm a **C# / .NET developer** building extensible systems: modular platforms, SDKs, CLI frameworks and reusable libraries.

I care about architecture: stable public contracts, clear module boundaries, predictable tooling and tests that prove behavior. My background is in Unity / C# game tooling, and I also ship and maintain RainClash, a cross-platform client with releases for four operating systems.

## 🚀 Featured .NET Projects

### [Respect.CommandLine](https://github.com/Hoxiee/Respect.CommandLine)

A declarative CLI framework for .NET 8 and .NET 10 where commands are immutable data, not delegates. One command declaration drives routing, POSIX/GNU parsing, typed binding, help, diagnostics, shell completion, `--json` output and an optional MCP server.

[![NuGet](https://img.shields.io/nuget/v/Respect.CommandLine?label=nuget)](https://www.nuget.org/packages/Respect.CommandLine)
[![.NET 8 | 10](https://img.shields.io/badge/net-8.0%20%7C%2010.0-512BD4.svg)](https://github.com/Hoxiee/Respect.CommandLine/blob/master/Directory.Build.props)
[![Native AOT ready](https://img.shields.io/badge/Native%20AOT-ready-brightgreen.svg)](https://github.com/Hoxiee/Respect.CommandLine/tree/master/samples/Sample.Aot)

Core packages depend only on the BCL and are trimming-safe and Native AOT compatible. The repository also ships Roslyn analyzers, a source generator for typed commands, `dotnet new` templates, benchmarks and xUnit v3 unit, conformance and integration suites. [Packages](https://github.com/Hoxiee/Respect.CommandLine#packages) · [Parser](https://github.com/Hoxiee/Respect.CommandLine/blob/master/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [Conformance tests](https://github.com/Hoxiee/Respect.CommandLine/blob/master/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs)

### [Rook](https://github.com/rookstudio/rook) · [RookStudio](https://github.com/rookstudio)

A modular platform for gaming ecosystems, built in C# on .NET 10. The core is game-agnostic: games, stores, account providers and other capabilities arrive as independent modules and data packs, while the platform provides the host, kernel, CLI, module SDK, contracts and shared services such as library, profiles, accounts and multiplayer.

| Repository | Focus |
| --- | --- |
| [rook](https://github.com/rookstudio/rook) | Host, kernel, daemon, CLI (`rl`) and module SDK |
| [rook-core](https://github.com/rookstudio/rook-core) | Public contracts, ABI and conformance tooling |
| [rook-games](https://github.com/rookstudio/rook-games) | Compiled game integrations |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Shared modules, declarative recipes and ecosystem tooling |
| [rook-registry](https://github.com/rookstudio/rook-registry) | Signed module and game-pack distribution |

[Architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) · [SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md) · [Status](https://github.com/rookstudio/rook/blob/main/STATUS.md) · [Releases](https://github.com/rookstudio/rook/releases)

### [ReLib](https://github.com/rookstudio/ReLib)

A .NET 10 library for resolving, installing and launching Minecraft Java Edition across vanilla and major mod loaders — Forge, NeoForge, Fabric, Quilt and LiteLoader. It is built as composable NuGet packages: facade, metadata resolution, authentication providers, mod providers and content-addressed storage, with unit, approval and conformance suites. [Source](https://github.com/rookstudio/ReLib)

## 📦 Shipped Product

### [RainClash](https://github.com/Hoxiee/RainClash)

A proxy client for Android, Windows, macOS and Linux with smart routing, diagnostics and subscription management. RainClash is a long-lived FlClash fork: upstream snapshots are normalized from a recipe, downstream behavior is recorded in feature contracts, and localization is assembled from per-feature fragments.

[Website](https://rainclash.app) · [Releases](https://github.com/Hoxiee/RainClash/releases) · [rain-core](https://github.com/Hoxiee/rain-core) · [Core audit](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md) · [Upstream credits](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md)

## 🧩 More Libraries & Tools

| Project | Description |
| --- | --- |
| [HOxxConsole](https://github.com/Hoxiee/HOxxConsole) | Unity developer console with a custom command DSL, parser and evaluator (C#, on hold) |
| [NanoTween](https://github.com/Hoxiee/NanoTween) | Generic C# tweening library with optional pooling |
| [yaptt](https://github.com/Hoxiee/yaptt) | System-wide push-to-talk for Linux / Wayland |
| [Yasb Fluent Onyx Theme](https://github.com/Hoxiee/Yasb-Fluent-Onyx-Theme) | Dark Fluent theme for the Windows status bar |

**Archived Unity / C# projects** · [Anow](https://github.com/Hoxiee/Anow) / [Anow-old](https://github.com/Hoxiee/Anow-old) · [KDebugger](https://github.com/Hoxiee/KDebugger) · [Ni-Essentials](https://github.com/Hoxiee/Ni-Essentials) · [Ni-Scheduling](https://github.com/Hoxiee/Ni-Scheduling) · [Technical history](HISTORY.md)

## 🔬 Engineering Highlights

- **Extensibility:** [module contracts](https://github.com/rookstudio/rook-core) · [compiled-to-declarative migration](https://github.com/rookstudio/rook-games/commit/14b3e682b28ff34f0d0005d1f24f87c410f05b8e) · [recipe parity tests](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tests/Re.Module.Recipes.Tests/MigrationParityTests.cs)
- **Reliability:** [crash recovery](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/src/Re.Kernel/Recovery.cs) · [fault-injection tests](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/tests/Re.Kernel.Tests/RecoveryHarnessTests.cs) · [regression tracking](https://github.com/rookstudio/rook/blob/main/workspace/friction/INDEX.md)
- **CLI & language tooling:** [CLI parser](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [conformance tests](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs) · [command DSL](https://github.com/Hoxiee/HOxxConsole/tree/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL)
- **Upstream maintenance:** [reproducible normalization](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/src/fork/normalize.dart) · [feature contracts](https://github.com/Hoxiee/RainClash/tree/3a8c440372263e40ac61a2fc8c49e5c2043645cd/.fork/features) · [localization assembly](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/assemble_l10n.dart) · [normalization tests](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/test/tool/fork_normalize_test.dart)

More implementation details and trade-offs in [Engineering notes](ENGINEERING.md).

## 🛠️ Stack

<img src="https://skillicons.dev/icons?i=cs,dotnet,unity,sqlite,linux,bash,git,github&perline=8" alt="C#, .NET, Unity, SQLite, Linux, Bash, Git, GitHub" />

**C# / .NET:** .NET 8 & .NET 10 · BCL-only core packages · Native AOT · Roslyn analyzers & source generators · xUnit · NuGet packaging  
**Platform & tools:** SQLite · Linux CLI tooling · GitHub Actions · Unity

## 📊 GitHub Stats

<img height="180" src="https://streak-stats.demolab.com?user=Hoxiee&theme=tokyonight&hide_border=true&background=00000000" alt="GitHub Streak"/>

## 📫 Contact

**Open to work and proposals** — remote, worldwide · .NET / C#, platform architecture, SDK & CLI tooling.

[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ohnononoh)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordapp.com/users/416631033836863488/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hoxiee.dev@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@hoxiee_d)

<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=footer" width="100%"/>
