<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=header" width="100%"/>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=760&lines=Hey%2C+I'm+Hoxiee+%F0%9F%91%8B;.NET+%2F+C%23+Developer;Platform+architecture+%C2%B7+SDK+%C2%B7+CLI" alt="Typing SVG" />

**.NET-разработчик · Архитектура платформ · Проектирование SDK и CLI · Инструменты разработчика**

[Инженерные решения](ENGINEERING.md) · [Индекс проектов](PROJECTS.md) · [История проектов](HISTORY.md) · [Процесс разработки](DEVELOPMENT.md) · [English](../README.md)

</div>

## 👨‍💻 Обо мне

Я **C# / .NET разработчик**. Строю расширяемые системы: модульные платформы, SDK, CLI-фреймворки и переиспользуемые библиотеки.

Особое внимание — архитектуре: устойчивые публичные контракты, чёткие границы модулей, предсказуемый инструментарий и тесты, доказывающие поведение. Мой бэкграунд — Unity и C#-инструменты; также я выпускаю и сопровождаю RainClash, кроссплатформенный клиент с релизами для четырёх ОС.

## 🚀 Избранные .NET-проекты

### [Respect.CommandLine](https://github.com/Hoxiee/Respect.CommandLine)

Декларативный CLI-фреймворк для .NET 8 и .NET 10, где команды — неизменяемые данные, а не делегаты. Одно объявление команды управляет маршрутизацией, POSIX/GNU-разбором, типизированным связыванием, справкой, диагностикой, автодополнением оболочки, выводом `--json` и опциональным MCP-сервером.

[![NuGet](https://img.shields.io/nuget/v/Respect.CommandLine?label=nuget)](https://www.nuget.org/packages/Respect.CommandLine)
[![.NET 8 | 10](https://img.shields.io/badge/net-8.0%20%7C%2010.0-512BD4.svg)](https://github.com/Hoxiee/Respect.CommandLine/blob/master/Directory.Build.props)
[![Native AOT ready](https://img.shields.io/badge/Native%20AOT-ready-brightgreen.svg)](https://github.com/Hoxiee/Respect.CommandLine/tree/master/samples/Sample.Aot)

Основные пакеты зависят только от BCL, безопасны для trimming и совместимы с Native AOT. В репозитории также есть Roslyn-анализаторы, source generator типизированных команд, шаблоны `dotnet new`, бенчмарки и наборы xUnit v3 для модульных, conformance- и интеграционных тестов. [Пакеты](https://github.com/Hoxiee/Respect.CommandLine#packages) · [Парсер](https://github.com/Hoxiee/Respect.CommandLine/blob/master/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [Тесты соответствия](https://github.com/Hoxiee/Respect.CommandLine/blob/master/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs)

### [Rook](https://github.com/rookstudio/rook) · [RookStudio](https://github.com/rookstudio)

Модульная платформа для игровых экосистем, написанная на C# под .NET 10. Ядро не привязано к конкретной игре: игры, магазины, аккаунт-провайдеры и другие возможности поставляются независимыми модулями и data-паками, а платформа даёт общий хост, ядро, CLI, SDK модулей, контракты и общие сервисы — библиотеку, профили, аккаунты и сетевую игру.

| Репозиторий | Направление |
| --- | --- |
| [rook](https://github.com/rookstudio/rook) | Хост, ядро, демон, CLI (`rl`) и SDK модулей |
| [rook-core](https://github.com/rookstudio/rook-core) | Публичные контракты, ABI и инструменты соответствия |
| [rook-games](https://github.com/rookstudio/rook-games) | Compiled-интеграции с играми |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Общие модули, декларативные рецепты и инструменты экосистемы |
| [rook-registry](https://github.com/rookstudio/rook-registry) | Подписанное распространение модулей и игровых паков |

[Архитектура](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) · [SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md) · [Статус](https://github.com/rookstudio/rook/blob/main/STATUS.md) · [Релизы](https://github.com/rookstudio/rook/releases)

### [ReLib](https://github.com/rookstudio/ReLib)

.NET 10 библиотека для разрешения зависимостей, установки и запуска Minecraft Java Edition: vanilla и основные загрузчики модов — Forge, NeoForge, Fabric, Quilt и LiteLoader. Собирается как компонуемые NuGet-пакеты: фасад, разрешение метаданных, провайдеры аутентификации и модов, content-addressed хранилище; с модульными, approval- и conformance-тестами. [Исходники](https://github.com/rookstudio/ReLib)

## 📦 Выпущенный продукт

### [RainClash](https://github.com/Hoxiee/RainClash)

Прокси-клиент для Android, Windows, macOS и Linux с умной маршрутизацией, диагностикой и управлением подписками. RainClash — долгоживущий форк FlClash: upstream-снимки нормализуются по рецепту, downstream-поведение записано в контрактах функций, а локализация собирается из фрагментов по функциям.

[Сайт](https://rainclash.app) · [Релизы](https://github.com/Hoxiee/RainClash/releases) · [rain-core](https://github.com/Hoxiee/rain-core) · [Аудит ядра](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md) · [Атрибуция upstream](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md)

## 🧩 Другие библиотеки и инструменты

| Проект | Описание |
| --- | --- |
| [HOxxConsole](https://github.com/Hoxiee/HOxxConsole) | Консоль разработчика Unity с собственным языком команд, парсером и вычислителем (C#, на паузе) |
| [NanoTween](https://github.com/Hoxiee/NanoTween) | Обобщённая C#-библиотека твинов с опциональным пулингом |
| [yaptt](https://github.com/Hoxiee/yaptt) | Системная push-to-talk для Linux / Wayland |
| [Yasb Fluent Onyx Theme](https://github.com/Hoxiee/Yasb-Fluent-Onyx-Theme) | Тёмная Fluent-тема для строки состояния Windows |

**Архивные Unity / C#-проекты** · [Anow](https://github.com/Hoxiee/Anow) / [Anow-old](https://github.com/Hoxiee/Anow-old) · [KDebugger](https://github.com/Hoxiee/KDebugger) · [Ni-Essentials](https://github.com/Hoxiee/Ni-Essentials) · [Ni-Scheduling](https://github.com/Hoxiee/Ni-Scheduling) · [Техническая история](HISTORY.md)

## 🔬 Инженерные акценты

- **Расширяемость:** [контракты модулей](https://github.com/rookstudio/rook-core) · [миграция с compiled на декларативные паки](https://github.com/rookstudio/rook-games/commit/14b3e682b28ff34f0d0005d1f24f87c410f05b8e) · [тесты паритета рецептов](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tests/Re.Module.Recipes.Tests/MigrationParityTests.cs)
- **Надёжность:** [восстановление после сбоев](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/src/Re.Kernel/Recovery.cs) · [тесты с инъекцией отказов](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/tests/Re.Kernel.Tests/RecoveryHarnessTests.cs) · [учёт регрессий](https://github.com/rookstudio/rook/blob/main/workspace/friction/INDEX.md)
- **CLI и языковой инструментарий:** [CLI-парсер](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [тесты соответствия](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs) · [DSL команд](https://github.com/Hoxiee/HOxxConsole/tree/537810a54f9be74074fa4ff940105a99e575eb1c/Code/Runtime/Services/CommandDSL)
- **Сопровождение upstream:** [воспроизводимая нормализация](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/src/fork/normalize.dart) · [контракты форка](https://github.com/Hoxiee/RainClash/tree/3a8c440372263e40ac61a2fc8c49e5c2043645cd/.fork/features) · [сборка локализаций](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/assemble_l10n.dart) · [тесты нормализации](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/test/tool/fork_normalize_test.dart)

Больше деталей реализации и компромиссов — в [инженерных заметках](ENGINEERING.md).

## 🛠️ Стек

<img src="https://skillicons.dev/icons?i=cs,dotnet,unity,sqlite,linux,bash,git,github&perline=8" alt="C#, .NET, Unity, SQLite, Linux, Bash, Git, GitHub" />

**C# / .NET:** .NET 8 & .NET 10 · основные пакеты только на BCL · Native AOT · Roslyn-анализаторы и source generators · xUnit · NuGet-пакеты  
**Платформа и инструменты:** SQLite · Linux CLI · GitHub Actions · Unity

## 📊 Статистика GitHub

<img height="180" src="https://streak-stats.demolab.com?user=Hoxiee&theme=tokyonight&hide_border=true&background=00000000" alt="GitHub Streak"/>

## 📫 Контакты

**Открыт к работе и предложениям** — удалённо, из любой точки · .NET / C#, архитектура платформ, SDK и CLI-инструменты.

[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ohnononoh)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordapp.com/users/416631033836863488/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hoxiee.dev@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@hoxiee_d)

<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=footer" width="100%"/>
