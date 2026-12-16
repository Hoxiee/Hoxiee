# Technical history

[Back to profile](README.md) · [Project index](PROJECTS.md) · [Engineering decisions](ENGINEERING.md)

I started with Unity games and C# developer tools. The dated examples below trace that path from data-driven game content to runtime tooling and .NET libraries.

## 2026 · Shipping and maintaining open-source products

RainClash brought release maintenance into my workflow. It ships across four operating systems, with a stable maintenance branch alongside development of the next version. Rook brought a different scope decision. I made the Linux CLI the primary release target while the core workflows and SDK evolve, with broader desktop support planned as the product direction stabilizes. [RainClash releases](https://github.com/Hoxiee/RainClash/releases) · [Rook support status](https://github.com/rookstudio/rook/blob/main/STATUS.md)

Respect.CommandLine reached a stable 1.0 NuGet release: a declarative .NET 8 / .NET 10 command model that drives routing, parsing, typed binding, help, shell completion, `--json` output and an optional MCP server, with Native AOT support and xUnit test suites. HOxxConsole also entered public history in April 2026. Its code includes a parser and evaluator for a Unity developer console. [Respect.CommandLine](https://github.com/Hoxiee/Respect.CommandLine) · [HOxxConsole parser](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Core/Pipeline/Parser/CommandParser.cs) · [Evaluator](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Runtime/Evaluation/Impl/CommandInterpreter.cs)

## 2024–2025 · Unity tooling and C# libraries

KDebugger combined runtime inspection with profiling for Unity. Ni-Scheduling worked with the PlayerLoop, while NanoTween and Ni-Essentials explored tweening, pooling and low-level memory helpers. These projects show the move from game-specific code to tools and libraries with their own callers. [KDebugger, June 2024](https://github.com/Hoxiee/KDebugger/commit/9117751cc24ead79fe9458ff2cfeda25c2a1c7af) · [PlayerLoop dispatcher](https://github.com/Hoxiee/Ni-Scheduling/blob/6b84e8fb56903714c46d6cd2b74be874eb99a388/Code/Runtime/Dispatchers/PlayerLoopDispatcher.cs) · [NanoTween, April 2025](https://github.com/Hoxiee/NanoTween/commit/85d0b8ff60f5a080c4101d4780f1cb0207199578) · [Ni-Essentials, August 2025](https://github.com/Hoxiee/Ni-Essentials/commit/6922aa398ace7f9039dcd88d2f6800aa698257ad)

## 2022 · Data-driven game content

In Anow I moved mod and character definitions into files a loader could read, so adding supported content could use the same path as base content. The follow-up prototype also tried packing mods into archives. [Anow-old, April 2022](https://github.com/Hoxiee/Anow-old/commit/222ce4ecf1ab799b5b4711def8397b14e08ec2ca) · [Base-content manifest](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Mods/Anow/modinfo.yaml) · [Component loader](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Game/Scripts/Core/Mods/ComponentLoader.cs) · [Anow, May 2022](https://github.com/Hoxiee/Anow/commit/3dacb14fc4375e627323608e0f9c991a152bf2de)

## 2015–2021 · Early experiments

I started with Minecraft modpacks, Python bots, Linux and experiments in assembly and systems languages. Later I worked on Unity games and took part in a game jam. This period is based on my own account. The dated public examples above start in 2022.

## GitHub activity

<img height="180" src="https://streak-stats.demolab.com?user=Hoxiee&theme=tokyonight&hide_border=true&background=00000000" alt="GitHub Streak" />
