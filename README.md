<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=header" width="100%" alt="" />

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=760&lines=Hey%2C+I'm+Hoxiee+%F0%9F%91%8B;Generalist+Software+Engineer;C%23+%7C+Flutter+%7C+Go+%7C+Rust" alt="Hey, I'm Hoxiee! Generalist Software Engineer. C#, Flutter, Go and Rust." />

**Software platforms · Developer tooling · SDK & API design · Cross-platform systems**

[Engineering notes](ENGINEERING.md) · [Project index](PROJECTS.md) · [Project history](HISTORY.md) · [Development process](DEVELOPMENT.md)

</div>

## 👨‍💻 About Me

I’m Hoxiee, an independent software engineer. I build and ship open-source apps, software platforms and developer tools. C# and .NET are home. My current projects also use Flutter, Go and Rust.

## 🚀 Current Projects

### [Rook](https://github.com/rookstudio/rook) · [RookStudio](https://github.com/rookstudio)

A modular, local-first gaming platform for games, mods, profiles, accounts and multiplayer. Game-specific functionality is provided by independently distributed modules and declarative game packs.

The desktop plan covers Linux, Windows and macOS. I’m concentrating release testing on the Linux x86-64 CLI while the core workflows and product direction settle. Expanding desktop support later gives me time to get those workflows right before taking on more packaging and platform-specific testing.

| Repository | Focus |
| --- | --- |
| [rook](https://github.com/rookstudio/rook) | Host, kernel, daemon, CLI and module SDK |
| [rook-core](https://github.com/rookstudio/rook-core) | Public contracts, ABI and conformance tooling |
| [rook-games](https://github.com/rookstudio/rook-games) | Native game integrations |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Shared modules, declarative recipes and ecosystem tooling |
| [rook-registry](https://github.com/rookstudio/rook-registry) | Signed module and game-pack distribution |
| [ReLib](https://github.com/rookstudio/ReLib) | Minecraft installation, launch and runtime infrastructure |

[Architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) · [SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md) · [Status](https://github.com/rookstudio/rook/blob/main/STATUS.md) · [Releases](https://github.com/rookstudio/rook/releases)

### [RainClash](https://github.com/Hoxiee/RainClash)

Cross-platform proxy client for Android, Windows, macOS and Linux. Flutter UI, mihomo-based Go core and Rust helpers, with smart routing, diagnostics and subscription management.

I develop the next version on `dev` and use branches such as `release/0.1` for hotfixes and small changes. When short dialogs hid an action button, I backported a fix to keep it visible. The broader dialog sizing change was planned for 0.2.0.

[Website](https://rainclash.app) · [Releases](https://github.com/Hoxiee/RainClash/releases) · [rain-core](https://github.com/Hoxiee/rain-core) · [Core audit](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md) · [Upstream credits](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md)

[Development branch](https://github.com/Hoxiee/RainClash/tree/dev) · [0.1 maintenance branch](https://github.com/Hoxiee/RainClash/tree/release/0.1) · [Dialog backport](https://github.com/Hoxiee/RainClash/commit/f897fa6995f1bb22bd19ca203ad0bca05ba27b4c)

## 🧩 Libraries & Tools

| Project | Description |
| --- | --- |
| [Respect.CommandLine](https://github.com/Hoxiee/Respect.CommandLine) | Composable .NET CLI library with parsing, routing and shell completion |
| [yaptt](https://github.com/Hoxiee/yaptt) | System-wide push-to-talk for Wayland. The move to one executable kept existing Waybar configs working. [v0.4.0](https://github.com/Hoxiee/yaptt/releases/tag/v0.4.0) |
| [KDebugger](https://github.com/Hoxiee/KDebugger) | Unity runtime debugging, introspection and profiling |
| [HOxxConsole](https://github.com/Hoxiee/HOxxConsole) | Unity developer console with a custom command DSL |
| [Ni-Essentials](https://github.com/Hoxiee/Ni-Essentials) | C# / Unity utilities, unsafe memory helpers and pooling |
| [NanoTween](https://github.com/Hoxiee/NanoTween) | Generic tweening library with optional pooling |
| [Ni-Scheduling](https://github.com/Hoxiee/Ni-Scheduling) | Unity PlayerLoop and task scheduling (archived) |
| [Anow](https://github.com/Hoxiee/Anow) / [Anow-old](https://github.com/Hoxiee/Anow-old) | Experimental data-driven Unity game and modding system |
| [Yasb Fluent Onyx Theme](https://github.com/Hoxiee/Yasb-Fluent-Onyx-Theme) | Dark Fluent theme for the Windows status bar |

## 🔬 Engineering Highlights

- **Extensibility.** I moved Valheim and R.E.P.O. from compiled modules to data packs that share a fixed set of operations and still read the old profiles. [Module contracts](https://github.com/rookstudio/rook-core) · [Migration](https://github.com/rookstudio/rook-games/commit/14b3e682b28ff34f0d0005d1f24f87c410f05b8e) · [Compatibility tests](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tests/Re.Module.Recipes.Tests/MigrationParityTests.cs)
- **Reliability.** Rook’s recovery test kills and restarts a process during file operations, then checks the contents on disk and verifies that staging files are cleaned up. [Crash recovery](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/src/Re.Kernel/Recovery.cs) · [Fault-injection tests](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/tests/Re.Kernel.Tests/RecoveryHarnessTests.cs) · [Regression tracking](https://github.com/rookstudio/rook/blob/main/workspace/friction/INDEX.md)
- **Language tooling.** Respect.CommandLine still returns structured JSON to the calling script if command discovery is cancelled. [CLI parser](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [Cancellation test](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/tests/Respect.CommandLine.Tests/CommandLineApplicationTests.cs#L441) · [Conformance tests](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs) · [Unity command DSL](https://github.com/Hoxiee/HOxxConsole/tree/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL)
- **Maintenance.** I consolidated seven ReLib repositories into one checkout while keeping the individual packages. Coordinated changes now have one revision to track. [Consolidation](https://github.com/rookstudio/ReLib/commit/2688a5e5953ad34891b9c8042cdcb28a5f3ee164) · [Decision record](https://github.com/rookstudio/rook/blob/main/workspace/friction/ledger/FR-0015-relib-was-seven-repositories.md)

More implementation details and trade-offs in [Engineering notes](ENGINEERING.md).

## 🛠️ Stack

<img src="https://skillicons.dev/icons?i=cs,dotnet,flutter,dart,kotlin,go,rust,vue,ts,js,docker,postgres,nginx,unity,linux,git&perline=8" alt="C#, .NET, Flutter, Dart, Kotlin, Go, Rust, Vue, TypeScript, JavaScript, Docker, PostgreSQL, Nginx, Unity, Linux, Git" />

## 📊 GitHub Stats

<img height="180" src="https://streak-stats.demolab.com?user=Hoxiee&theme=tokyonight&hide_border=true&background=00000000" alt="GitHub Streak"/>

## 🎯 Currently

**Building** Rook · **Shipping** RainClash · **Maintaining** open-source tooling<br>
*From game loops to event loops* 🎮 → 🌐

## 📫 Contact

[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ohnononoh)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordapp.com/users/416631033836863488/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hoxiee.dev@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@hoxiee_d)

<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=footer" width="100%" alt="" />
