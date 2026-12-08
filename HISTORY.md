# Technical history

[Back to profile](README.md) · [Engineering case studies](ENGINEERING.md)

This is a technical timeline, not a personal biography or employment history. Early experimentation is self-reported where no public artifact survives. Dates in the evidence column refer to visible repository history; a public import date is not necessarily the original development date.

| Period | Technical focus | Public evidence |
| --- | --- | --- |
| 2015–2019 | Early programming experiments, Minecraft modpack composition, Python bots, assembly and systems-language exploration, Linux | Self-reported; no surviving public artifacts cited here |
| 2019–2021 | Unity and game development, early team/game-jam experience | Self-reported; private game-jam project not included |
| 2022 | Data-driven gameplay content and mod infrastructure | [Anow-old, April 2022](https://github.com/Hoxiee/Anow-old/commit/222ce4ecf1ab799b5b4711def8397b14e08ec2ca), [Anow, May 2022](https://github.com/Hoxiee/Anow/commit/3dacb14fc4375e627323608e0f9c991a152bf2de) |
| 2024 | Unity runtime/editor tooling, profiling and scheduling | [KDebugger, June 2024](https://github.com/Hoxiee/KDebugger/commit/9117751cc24ead79fe9458ff2cfeda25c2a1c7af), [Ni-Scheduling history](https://github.com/Hoxiee/Ni-Scheduling/commits/master/) |
| 2024–2025 | Reusable libraries, low-level C# helpers, tweening and allocation-conscious APIs | [NanoTween, April 2025](https://github.com/Hoxiee/NanoTween/commit/85d0b8ff60f5a080c4101d4780f1cb0207199578), [Ni-Essentials, August 2025](https://github.com/Hoxiee/Ni-Essentials/commit/6922aa398ace7f9039dcd88d2f6800aa698257ad) |
| 2026 | CLI/SDK design, gaming platforms, network-client integration and AI-assisted product development | [Respect.CommandLine](https://github.com/Hoxiee/Respect.CommandLine), [RookStudio](https://github.com/rookstudio), [RainClash](https://github.com/Hoxiee/RainClash), [rain-core](https://github.com/Hoxiee/rain-core) |

## Source-level historical examples

- **Anow:** [documented character data](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Mods/Example/Components/Characters/ExCharacter/Character.yaml), [generic loader](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Game/Scripts/Core/Mods/ComponentLoader.cs), [archive packer](https://github.com/Hoxiee/Anow/blob/3dacb14fc4375e627323608e0f9c991a152bf2de/Assets/Game/Scripts/Core/ModSystem/Utility/ModPacker.cs).
- **KDebugger:** [reflection utility](https://github.com/Hoxiee/KDebugger/blob/9117751cc24ead79fe9458ff2cfeda25c2a1c7af/Assets/KDebugger/Code/Editor/Helpers/Utilities/ReflectionUtility.cs), [event bus](https://github.com/Hoxiee/KDebugger/blob/9117751cc24ead79fe9458ff2cfeda25c2a1c7af/Assets/KDebugger/Code/Runtime/Services/EventBus/Impl/BasicEventBus.cs), [runtime services](https://github.com/Hoxiee/KDebugger/tree/9117751cc24ead79fe9458ff2cfeda25c2a1c7af/Assets/KDebugger/Code/Runtime/Services).
- **Ni-Essentials:** [unsafe helpers](https://github.com/Hoxiee/Ni-Essentials/tree/6922aa398ace7f9039dcd88d2f6800aa698257ad/Code/Runtime/Unsafe), [pooled buffer](https://github.com/Hoxiee/Ni-Essentials/blob/6922aa398ace7f9039dcd88d2f6800aa698257ad/Code/Runtime/Features/Pooling/Buffer/AbstractPooledBuffer.cs).
- **NanoTween:** [builder](https://github.com/Hoxiee/NanoTween/blob/85d0b8ff60f5a080c4101d4780f1cb0207199578/src/NanoTweenBuilder.cs), [update implementation](https://github.com/Hoxiee/NanoTween/blob/85d0b8ff60f5a080c4101d4780f1cb0207199578/src/NanoTweenUpdate.cs).
- **Ni-Scheduling:** [PlayerLoop dispatcher](https://github.com/Hoxiee/Ni-Scheduling/blob/6b84e8fb56903714c46d6cd2b74be874eb99a388/Code/Runtime/Dispatchers/PlayerLoopDispatcher.cs).
- **HOxxConsole:** [lexer](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Core/Pipeline/Lexer/CommandLexer.cs), [parser](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Core/Pipeline/Parser/CommandParser.cs), [interpreter](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Runtime/Evaluation/Impl/CommandInterpreter.cs), [overload matcher](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Runtime/Scoring/Matcher/Impl/CommandOverloadMatcher.cs). Its public history starts in April 2026, so it is not used as independently dated pre-2026 evidence.

The recurring interest is extensibility: separating behavior from reusable infrastructure, building tools for developers, and making domain-specific content configurable. Historical projects also show abandoned approaches and defects; they are included to make development history inspectable rather than to imply that every earlier solution was optimal.
