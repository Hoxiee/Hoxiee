# Индекс проектов

[К профилю](README.md) · [Инженерные решения](ENGINEERING.md) · [Техническая история](HISTORY.md) · [English](../PROJECTS.md)

## Rook

Модульная платформа для игровых экосистем, написанная на C# под .NET 10. Нейтральное ядро, хост и SDK модулей: игры, магазины, аккаунт-провайдеры и другие возможности поставляются независимыми модулями или data-паками, а поверх — общая библиотека, профили, аккаунты, шаринг и сетевая игра. [RookStudio](https://github.com/rookstudio) · [Релизы](https://github.com/rookstudio/rook/releases) · [Статус поддержки](https://github.com/rookstudio/rook/blob/main/STATUS.md) · [Поддержка по играм](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md)

| Репозиторий | Что внутри |
| --- | --- |
| [rook](https://github.com/rookstudio/rook) | Хост, ядро, CLI (`rl`), демон, desktop-оболочка и хост модулей. [Архитектура](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) · [SDK модулей](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md) |
| [rook-core](https://github.com/rookstudio/rook-core) | Общие контракты модулей и инструменты соответствия |
| [rook-games](https://github.com/rookstudio/rook-games) | Compiled-интеграции для игр с собственным поведением |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Общие функции вроде аккаунтов, Steam и netplay, плюс data-паки для семейств игр |
| [rook-registry](https://github.com/rookstudio/rook-registry) | Подписанный индекс и метаданные для распространения пакетов |

## Respect.CommandLine

Декларативный CLI-фреймворк для .NET 8 и .NET 10, где команды — неизменяемые данные, а не делегаты. Одно объявление команды управляет маршрутизацией, POSIX/GNU-разбором, типизированным связыванием, справкой, диагностикой, автодополнением оболочки, выводом `--json` и опциональным MCP-сервером. Основные пакеты зависят только от BCL, безопасны для trimming и совместимы с Native AOT. [NuGet](https://www.nuget.org/packages/Respect.CommandLine) · [Пакеты](https://github.com/Hoxiee/Respect.CommandLine#packages) · [Парсер](https://github.com/Hoxiee/Respect.CommandLine/blob/master/src/Respect.CommandLine/Parsing/ArgumentParser.cs) · [Тесты соответствия](https://github.com/Hoxiee/Respect.CommandLine/blob/master/tests/Respect.CommandLine.Conformance.Tests/Robustness.cs) · [MCP](https://github.com/Hoxiee/Respect.CommandLine/blob/master/docs/mcp.md)

## ReLib

.NET 10 библиотека для разрешения зависимостей, установки и запуска Minecraft Java Edition: vanilla и основные загрузчики модов — Forge, NeoForge, Fabric, Quilt и LiteLoader. Собирается как компонуемые NuGet-пакеты с модульными, approval- и conformance-тестами. [Пакеты](https://github.com/rookstudio/ReLib#packages) · [Решение об объединении](https://github.com/rookstudio/rook/blob/main/workspace/friction/ledger/FR-0015-relib-was-seven-repositories.md)

## RainClash

Кроссплатформенный прокси-клиент для Android, Windows, macOS и Linux. UI на Flutter, Go-ядро на базе mihomo и Rust-хелперы для платформенной интеграции. В приложении есть маршрутизация, диагностика и управление подписками. RainClash — долгоживущий форк FlClash: upstream-снимки нормализуются по рецепту, downstream-поведение записано в контрактах функций, а локализация собирается из фрагментов по функциям. [Сайт](https://rainclash.app) · [Стабильные релизы](https://github.com/Hoxiee/RainClash/releases)

| Репозиторий | Что внутри |
| --- | --- |
| [RainClash](https://github.com/Hoxiee/RainClash) | Flutter-клиент, платформенная интеграция, упаковка релизов и инструменты сопровождения форка. [Инструменты форка](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/fork.dart) · [Разработка](https://github.com/Hoxiee/RainClash/tree/dev) · [Сопровождение 0.1](https://github.com/Hoxiee/RainClash/tree/release/0.1) |
| [rain-core](https://github.com/Hoxiee/rain-core) | Патчи к mihomo, происхождение и проверка. [Аудит ядра](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md) · [Атрибуция upstream](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md) |
| [rainclash-site](https://github.com/Hoxiee/rainclash-site) | Публичный сайт и загрузка релизов |

## Библиотеки и инструменты

| Проект | Что внутри |
| --- | --- |
| [HOxxConsole](https://github.com/Hoxiee/HOxxConsole) | Консоль разработчика Unity с собственным языком команд, парсером и вычислителем (C#, на паузе) |
| [NanoTween](https://github.com/Hoxiee/NanoTween) | Обобщённая C#-библиотека твинов с опциональным пулингом |
| [yaptt](https://github.com/Hoxiee/yaptt) | Системная push-to-talk для Wayland с приложением настроек и интеграцией Waybar. Переход к одному исполняемому файлу сохранил работу существующих конфигов Waybar. [v0.4.0](https://github.com/Hoxiee/yaptt/releases/tag/v0.4.0) |
| [Yasb Fluent Onyx Theme](https://github.com/Hoxiee/Yasb-Fluent-Onyx-Theme) | Тёмная Fluent-тема для строки состояния Windows |

## Архивные Unity-проекты

| Проект | Что внутри |
| --- | --- |
| [Anow-old](https://github.com/Hoxiee/Anow-old) · [Anow](https://github.com/Hoxiee/Anow) | Unity-прототипы игр с data-driven контентом и модами из архивов |
| [KDebugger](https://github.com/Hoxiee/KDebugger) | Инспекция runtime и профилирование в Unity |
| [Ni-Essentials](https://github.com/Hoxiee/Ni-Essentials) | Утилиты C# и Unity, включая помощники для памяти и пулинг |
| [Ni-Scheduling](https://github.com/Hoxiee/Ni-Scheduling) | Планировщик на PlayerLoop для Unity |

Связанные Unity-утилиты. [Ni-Extensions](https://github.com/Hoxiee/Ni-Extensions) · [Ni-PlayerPrefs](https://github.com/Hoxiee/Ni-PlayerPrefs)

## Стек

<img src="https://skillicons.dev/icons?i=cs,dotnet,unity,sqlite,linux,bash,git,github&perline=8" alt="C#, .NET, Unity, SQLite, Linux, Bash, Git, GitHub" />
