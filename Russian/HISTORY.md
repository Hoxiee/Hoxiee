# Техническая история

[К профилю](README.md) · [Индекс проектов](PROJECTS.md) · [Инженерные решения](ENGINEERING.md) · [English](../HISTORY.md)

Я начинал с игр на Unity и C#-инструментов для разработчиков. Датированные примеры ниже показывают путь от data-driven игрового контента к runtime-инструментам и .NET-библиотекам.

## 2026 · Выпуск и сопровождение open-source продуктов

RainClash добавил в мой процесс сопровождение релизов. Он выпускается для четырёх операционных систем, со стабильной веткой сопровождения параллельно разработке следующей версии. Rook принёс другое решение о границах охвата. Я сделал Linux CLI основной целью релиза, пока развиваются ключевые сценарии и SDK, а более широкая desktop-поддержка запланирована на момент стабилизации продуктового направления. [Релизы RainClash](https://github.com/Hoxiee/RainClash/releases) · [Статус поддержки Rook](https://github.com/rookstudio/rook/blob/main/STATUS.md)

Respect.CommandLine вышел стабильным NuGet-релизом 1.0: декларативная модель команд для .NET 8 / .NET 10, которая управляет маршрутизацией, разбором, типизированным связыванием, справкой, автодополнением оболочки, выводом `--json` и опциональным MCP-сервером, с поддержкой Native AOT и наборами xUnit-тестов. HOxxConsole также появился в публичной истории в апреле 2026 года. В его коде есть парсер и вычислитель для консоли разработчика Unity. [Respect.CommandLine](https://github.com/Hoxiee/Respect.CommandLine) · [Парсер HOxxConsole](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Core/Pipeline/Parser/CommandParser.cs) · [Вычислитель](https://github.com/Hoxiee/HOxxConsole/blob/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL/Runtime/Evaluation/Impl/CommandInterpreter.cs)

## 2024–2025 · Unity-инструменты и C#-библиотеки

KDebugger объединял инспекцию runtime с профилированием для Unity. Ni-Scheduling работал с PlayerLoop, а NanoTween и Ni-Essentials исследовали твининг, пулинг и низкоуровневые помощники для памяти. Эти проекты показывают переход от кода под конкретную игру к инструментам и библиотекам с собственными потребителями. [KDebugger, июнь 2024](https://github.com/Hoxiee/KDebugger/commit/9117751cc24ead79fe9458ff2cfeda25c2a1c7af) · [Диспетчер PlayerLoop](https://github.com/Hoxiee/Ni-Scheduling/blob/6b84e8fb56903714c46d6cd2b74be874eb99a388/Code/Runtime/Dispatchers/PlayerLoopDispatcher.cs) · [NanoTween, апрель 2025](https://github.com/Hoxiee/NanoTween/commit/85d0b8ff60f5a080c4101d4780f1cb0207199578) · [Ni-Essentials, август 2025](https://github.com/Hoxiee/Ni-Essentials/commit/6922aa398ace7f9039dcd88d2f6800aa698257ad)

## 2022 · Data-driven игровой контент

В Anow я перенёс определения модов и персонажей в файлы, которые мог читать загрузчик, чтобы добавление поддерживаемого контента шло тем же путём, что и базового. Следующий прототип также пробовал упаковывать моды в архивы. [Anow-old, апрель 2022](https://github.com/Hoxiee/Anow-old/commit/222ce4ecf1ab799b5b4711def8397b14e08ec2ca) · [Манифест базового контента](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Mods/Anow/modinfo.yaml) · [Загрузчик компонентов](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Game/Scripts/Core/Mods/ComponentLoader.cs) · [Anow, май 2022](https://github.com/Hoxiee/Anow/commit/3dacb14fc4375e627323608e0f9c991a152bf2de)

## 2015–2021 · Ранние эксперименты

Я начал с модпаков Minecraft, Python-ботов, Linux и экспериментов с ассемблером и системными языками. Позже работал над играми на Unity и участвовал в game jam. Этот период описан по моим воспоминаниям. Датированные публичные примеры выше начинаются с 2022 года.

## Активность на GitHub

<img height="180" src="https://streak-stats.demolab.com?user=Hoxiee&theme=tokyonight&hide_border=true&background=00000000" alt="GitHub Streak" />
