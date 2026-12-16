# Project index

[Back to profile](README.md) · [Engineering decisions](ENGINEERING.md) · [Technical history](HISTORY.md)

## Rook

A modular platform for gaming ecosystems, built in C# on .NET 10. A neutral host, kernel and module SDK: games, stores, account providers and other capabilities ship as independent modules or data packs, with a shared library, profiles, accounts, sharing and multiplayer on top. [RookStudio](https://github.com/rookstudio) · [Releases](https://github.com/rookstudio/rook/releases) · [Support status](https://github.com/rookstudio/rook/blob/main/STATUS.md) · [Support by game](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md)

| Repository | What you’ll find |
| --- | --- |
| [rook](https://github.com/rookstudio/rook) | Host, kernel, CLI (`rl`), daemon, desktop shell and module host. [Architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) · [Module SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md) |
| [rook-core](https://github.com/rookstudio/rook-core) | Shared module contracts and conformance tooling |
| [rook-games](https://github.com/rookstudio/rook-games) | Compiled integrations for games with their own behavior |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Shared features such as accounts, Steam and netplay, plus data packs for game families |
| [rook-registry](https://github.com/rookstudio/rook-registry) | Signed index and metadata for distributing packages |

## Respect.CommandLine

A declarative CLI framework for .NET 8 and .NET 10 where commands are immutable data, not delegates. One declaration drives routing, POSIX/GNU parsing, typed binding, help, diagnostics, shell completion, `--json` output and an optional MCP server. Core packages depend only on the BCL and are trimming-safe and Native AOT compatible. [NuGet](https://www.nuget.org/packages/Respect.CommandLine) · [Packages](https://github.com/Hoxiee/Respect.CommandLine#packages) · [Parser](https://github.com/Hoxiee/Respect.CommandLine/blob/master/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [Conformance tests](https://github.com/Hoxiee/Respect.CommandLine/blob/master/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs) · [MCP](https://github.com/Hoxiee/Respect.CommandLine/blob/master/docs/mcp.md)

## ReLib

A .NET 10 library for resolving, installing and launching Minecraft Java Edition across vanilla and major mod loaders — Forge, NeoForge, Fabric, Quilt and LiteLoader. It is built as composable NuGet packages with unit, approval and conformance suites. [Packages](https://github.com/rookstudio/ReLib#packages) · [Consolidation decision](https://github.com/rookstudio/rook/blob/main/workspace/friction/ledger/FR-0015-relib-was-seven-repositories.md)

## RainClash

A proxy client for Android, Windows, macOS and Linux. It uses a Flutter UI, a mihomo-based Go core and Rust helpers for platform integration. The app includes routing, diagnostics and subscription management. RainClash is a long-lived FlClash fork: upstream snapshots are normalized from a recipe, downstream behavior is recorded in feature contracts, and localization is assembled from per-feature fragments. [App website](https://rainclash.app) · [Stable releases](https://github.com/Hoxiee/RainClash/releases)

| Repository | What you’ll find |
| --- | --- |
| [RainClash](https://github.com/Hoxiee/RainClash) | Flutter client, platform integration, release packaging and fork maintenance tooling. [Fork tooling](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/fork.dart) · [Development](https://github.com/Hoxiee/RainClash/tree/dev) · [0.1 maintenance](https://github.com/Hoxiee/RainClash/tree/release/0.1) |
| [rain-core](https://github.com/Hoxiee/rain-core) | Patches against mihomo, provenance and verification. [Core audit](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md) · [Upstream credits](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md) |
| [rainclash-site](https://github.com/Hoxiee/rainclash-site) | Public site and release downloads |

## Libraries and tools

| Project | What you’ll find |
| --- | --- |
| [HOxxConsole](https://github.com/Hoxiee/HOxxConsole) | Unity developer console with its own command language, parser and evaluator (C#, on hold) |
| [NanoTween](https://github.com/Hoxiee/NanoTween) | Generic C# tweening library with optional pooling |
| [yaptt](https://github.com/Hoxiee/yaptt) | System-wide push-to-talk for Wayland, with a settings app and Waybar integration. The move to one executable kept existing Waybar configs working. [v0.4.0](https://github.com/Hoxiee/yaptt/releases/tag/v0.4.0) |
| [Yasb Fluent Onyx Theme](https://github.com/Hoxiee/Yasb-Fluent-Onyx-Theme) | Dark Fluent theme for the Windows status bar |

## Archived Unity projects

| Project | What you’ll find |
| --- | --- |
| [Anow-old](https://github.com/Hoxiee/Anow-old) · [Anow](https://github.com/Hoxiee/Anow) | Unity game prototypes with data-driven content and archive-based mods |
| [KDebugger](https://github.com/Hoxiee/KDebugger) | Unity runtime inspection and profiling |
| [Ni-Essentials](https://github.com/Hoxiee/Ni-Essentials) | C# and Unity utilities, including memory helpers and pooling |
| [Ni-Scheduling](https://github.com/Hoxiee/Ni-Scheduling) | Unity PlayerLoop scheduler |

Related Unity utilities. [Ni-Extensions](https://github.com/Hoxiee/Ni-Extensions) · [Ni-PlayerPrefs](https://github.com/Hoxiee/Ni-PlayerPrefs)

## Stack

<img src="https://skillicons.dev/icons?i=cs,dotnet,unity,sqlite,linux,bash,git,github&perline=8" alt="C#, .NET, Unity, SQLite, Linux, Bash, Git, GitHub" />
