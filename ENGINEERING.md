# Engineering decisions

[Back to profile](README.md) · [Project index](PROJECTS.md) · [Development process](DEVELOPMENT.md)

## RainClash separates upstream mechanics from product changes

RainClash is a long-lived fork of FlClash. Early changes went directly into the upstream tree, so branding rewrites, product behavior and translations accumulated in the same files; each upstream update mixed mechanical renaming with decisions that had to survive it.

I separated those concerns:

- **Normalization.** A recipe declares path moves, protected attribution strings and identifier replacements. The normalizer rebuilds a clean upstream tree from it, rejects chained or non-idempotent rules and target collisions, and reports which files still differ downstream. That residual is the review surface; mechanical rewrites no longer appear as conflicts.
- **Feature contracts.** Each downstream behavior records its invariants, watched paths, the checks that prove them and a condition for removal. A registry maps changed paths and shared sentinels to affected contracts and checks, and emits a bounded context packet for reviewers.
- **Localization.** Upstream catalogs, locale bases and per-feature fragments are assembled with one owner per key, explicit removals and a stale-output check. A fragment is removed together with its feature.
- **Generated sources.** Assembled catalogs and generated Dart are ignored build outputs, rebuilt in order by preparation, which stops on the first failure. Versioned Rust bridge bindings are checked for matching content hashes and generator version.

The next upstream move required less manual work and completed without critical merge conflicts; the remaining differences were product decisions rather than naming. A sync receipt binds the source revision, normalized tree, normalizer fingerprint and check evidence, so changing the recipe, contracts or normalizer invalidates an earlier pass, and waivers are recorded as waivers. A read-only atlas exposes the registry, impact and receipts without executing checks or writing refs. [Normalization recipe](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/.fork/branding.yaml) · [Normalizer](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/src/fork/normalize.dart) · [Feature contracts](https://github.com/Hoxiee/RainClash/tree/3a8c440372263e40ac61a2fc8c49e5c2043645cd/.fork/features) · [Fork registry](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/src/fork/registry.dart) · [Localization assembler](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/assemble_l10n.dart) · [Sync tooling](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/src/fork/sync.dart) · [Normalization tests](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/test/tool/fork_normalize_test.dart) · [Atlas](https://github.com/Hoxiee/RainClash/blob/3a8c440372263e40ac61a2fc8c49e5c2043645cd/tool/fork_atlas/README.md)

The cost is maintaining the recipe, contracts and generators alongside the app, and they only help while they stay accurate. Upstream integration becomes more predictable without requiring control over upstream development.

## RainClash keeps a stable release line

I develop the next version on `dev` and cut maintenance branches such as `release/0.1` for hotfixes and small changes. Users can get fixes on their current version while feature work continues. A maintenance branch adds another target to review and test, so each backport needs a small enough scope to verify on that release.

On 0.1, an action button could end up outside a short dialog’s visible area. I backported a fix that kept the button visible and let the text scroll. Sizing the dialog to the available space was planned for 0.2.0. [Development branch](https://github.com/Hoxiee/RainClash/tree/dev) · [0.1 maintenance branch](https://github.com/Hoxiee/RainClash/tree/release/0.1) · [Dialog backport](https://github.com/Hoxiee/RainClash/commit/f897fa6995f1bb22bd19ca203ad0bca05ba27b4c)

## Rook stages desktop support

Rook’s desktop plan covers Linux, Windows and macOS. The Linux x86-64 CLI is the primary supported interface today, with release builds and automated checks. With limited time, I’m concentrating on the core workflows and will expand desktop support as the product direction stabilizes.

Every supported platform adds packaging work, live verification and platform-specific regressions. Keeping the current release focused limits how much of that work needs to be repeated as the workflows change. [Releases](https://github.com/rookstudio/rook/releases) · [Current support status](https://github.com/rookstudio/rook/blob/main/STATUS.md)

## ReLib brings seven repositories into one

A change to Minecraft authentication, metadata or mod handling could span separately pinned ReLib repositories. Changes across packages required matching updates in both Rook consumers, and a consumer could still build an older revision after the fix landed.

I moved the seven sources into one repository and kept the individual packages. CI builds and tests them from one commit, and the consumers pin one checkout. A coordinated update now has one source revision to track. [Consolidation commit](https://github.com/rookstudio/ReLib/commit/2688a5e5953ad34891b9c8042cdcb28a5f3ee164) · [Decision record](https://github.com/rookstudio/rook/blob/main/workspace/friction/ledger/FR-0015-relib-was-seven-repositories.md)

## Rook replaces duplicate integrations with data packs

Valheim and R.E.P.O. repeated much of the same Steam and Thunderstore loader, package and profile logic. I moved them to JSON packs that select from a fixed set of operations. Games that need behavior outside that set keep compiled integrations.

The new runtime concentrates maintenance in code shared by a game family. A runtime change can affect every pack in that family. The migration tests check that the runtime can read loader and profile data written by the old integrations. The migration removed 9,162 lines and added 79 in `rook-games`. That repository count excludes the runtime, generator and tests maintained elsewhere. Generated packs pass schema and source checks, with individual game installs still awaiting live testing as recorded in the support matrix. [Migration](https://github.com/rookstudio/rook-games/commit/14b3e682b28ff34f0d0005d1f24f87c410f05b8e) · [Compatibility tests](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tests/Re.Module.Recipes.Tests/MigrationParityTests.cs) · [Pack format](https://github.com/rookstudio/rook-modules/blob/main/docs/game-packs.md) · [Support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md)

## Rook checks recovery on disk

An install can stop after writing some files. Repeating every step can be unsafe if some effects already happened. Rook records operation effects so recovery can distinguish what it can resume from what needs investigation.

That adds bookkeeping to operations that modify state. To check whether it earns its keep, the test harness kills a child process during file operations and restarts it on the same directory. It checks the final file contents and verifies that staging files are cleaned up. The test covers the modeled file operations. [Recovery implementation](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/src/Re.Kernel/Recovery.cs) · [Process interruption test](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/tests/Re.Kernel.Tests/RecoveryHarnessTests.cs)

## Respect.CommandLine preserves the script interface on cancellation

Scripts that invoke a CLI with `--json` depend on getting a response they can parse, including when the operation is cancelled. Cancellation during command discovery could happen before the result was written. I made that path return the JSON result with a cancellation status and added a test at the application entry point. The test checks the exit code and parses stdout as a caller would. [Fix](https://github.com/Hoxiee/Respect.CommandLine/commit/592078ead1a78ce9e6d8c6fdae2446cb0abc5121) · [Application test](https://github.com/Hoxiee/Respect.CommandLine/blob/592078ead1a78ce9e6d8c6fdae2446cb0abc5121/tests/Respect.CommandLine.Tests/CommandLineApplicationTests.cs#L441)

## rain-core keeps downstream changes reviewable

RainClash builds on mihomo. I keep the downstream modifications as patches against a pinned revision and record their origins. A new patch needs a condition for removal, such as an upstream fix or a client feature that no longer needs it.

Updating the base means checking both whether patches still apply and whether their behavior survives the update. Changes at the app boundary also need platform-specific checks. The patch list and CI make that work reviewable on every update. [Patch maintenance rules](https://github.com/Hoxiee/rain-core#adding-a-patch) · [Credits](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md) · [Audit](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md) · [CI](https://github.com/Hoxiee/rain-core/actions)
