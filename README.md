# Hoxiee

I'm an independent software engineer. I build and ship open-source desktop apps, platform software and developer tools. C# and .NET are my home base. My current projects also use Flutter, Go and Rust.

[Engineering case studies](ENGINEERING.md) · [Project index](PROJECTS.md) · [Technical history](HISTORY.md) · [How I work](DEVELOPMENT.md)

## Selected work

### RainClash

Proxy client for Android, Windows, macOS and Linux. I develop the next version on `dev` and keep branches such as `release/0.1` focused on hotfixes and small changes. When short dialogs hid an action button, I backported a small layout fix. The broader sizing change was planned for 0.2.0.

[Source](https://github.com/Hoxiee/RainClash) · [Releases](https://github.com/Hoxiee/RainClash/releases) · [Backport](https://github.com/Hoxiee/RainClash/commit/f897fa6995f1bb22bd19ca203ad0bca05ba27b4c)

### Rook

Local-first game launcher and mod manager. The desktop plan covers Linux, Windows and macOS. Today I concentrate release testing on the Linux x86-64 CLI while the core workflows settle. For Valheim and R.E.P.O., I replaced two compiled modules with data packs that share a runtime and can still read the old profiles.

[Source](https://github.com/rookstudio/rook) · [Releases](https://github.com/rookstudio/rook/releases) · [Support status](https://github.com/rookstudio/rook/blob/main/STATUS.md) · [Migration](https://github.com/rookstudio/rook-games/commit/14b3e682b28ff34f0d0005d1f24f87c410f05b8e)

### Developer tools

- **Respect.CommandLine** handles parsing, routing and completion for .NET CLIs. A command cancelled during discovery still returns structured JSON to the calling script. [Source](https://github.com/Hoxiee/Respect.CommandLine) · [Cancellation test](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/tests/Respect.CommandLine.Tests/CommandLineApplicationTests.cs#L441)
- **yaptt** gives Wayland users one push-to-talk key across apps. The move to one executable kept the old command names working for existing Waybar configs. [Source](https://github.com/Hoxiee/yaptt) · [v0.4.0](https://github.com/Hoxiee/yaptt/releases/tag/v0.4.0)

## Contact

[Email](mailto:hoxiee.dev@gmail.com) · [Telegram](https://t.me/ohnononoh) · [Discord](https://discordapp.com/users/416631033836863488/) · [YouTube](https://www.youtube.com/@hoxiee_d)
