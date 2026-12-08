# Selected engineering case studies

[Back to profile](README.md) · [Project index](PROJECTS.md)

These are selected design and implementation examples, not claims of an independent audit or production-grade guarantees. Follow the linked code, tests, commits and current status to evaluate each claim. The examples describe project work under my technical direction, including AI-assisted implementation.

## 1. Rook — from per-game modules to declarative families

**Problem.** Similar Steam/Thunderstore games require overlapping loader installation, package resolution and profile operations. Maintaining a separate compiled integration per game repeats behavior and increases maintenance cost.

**Decision.** Keep game-specific behavior in compiled modules when necessary. For closed families, use a common runtime and validated JSON data selecting fixed primitives. Do not introduce a general-purpose DSL or arbitrary executable instructions in a recipe. Generate eligible game packs from a pinned upstream ecosystem snapshot, record loader versions and digests, and make drift reviewable.

**Evidence.**
- [Migration of Valheim and R.E.P.O.](https://github.com/rookstudio/rook-games/commit/14b3e682b28ff34f0d0005d1f24f87c410f05b8e): 79 additions and 9,162 deletions in `rook-games` (not a whole-workspace net reduction).
- [Generator introduction](https://github.com/rookstudio/rook-modules/commit/dd4e8cdc2a3e1bfcada9e10e5d063f4e9eee2ea1) and [loader-family expansion](https://github.com/rookstudio/rook-modules/commit/cfcf7c1bf60fa2f807bc8e920841edd61369cdf6).
- [SyncEngine](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tools/Re.Tool.EcosystemSync/SyncEngine.cs), [generator tests](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tests/Re.Tool.EcosystemSync.Tests/SyncEngineTests.cs) and [migration tests](https://github.com/rookstudio/rook-modules/blob/ca02a34d7a751cd601a7ab6e787752ccff24d023/tests/Re.Module.Recipes.Tests/MigrationParityTests.cs).
- [Game-pack specification](https://github.com/rookstudio/rook-modules/blob/main/docs/game-packs.md) and [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md).

**Result and limits.** The December 8, 2026 documentation reported 316 packs (314 generated plus two curated) in a 412-game catalog. Most generated packs were not individually live-tested. The initial recipe feature did introduce a generic [dynamic command source contract](https://github.com/rookstudio/rook-core/commit/6601790f7c79995f4c27ee82fa9ced6b939ef767); the claim is that later eligible games need no game-specific kernel changes, not that the whole feature required zero host work. Compiled integrations remain necessary outside the supported primitives.

## 2. Rook — recovering interrupted operations

**Problem.** Game installs, updates and other operations may be interrupted by process termination. Simply restarting an operation can be unsafe when earlier effects have already occurred.

**Decision.** Represent operations and recorded effects explicitly; distinguish recoverable states from effects with an uncertain result. Exercise recovery using process termination rather than relying only on normal-path unit tests.

**Evidence.** [Recovery.cs](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/src/Re.Kernel/Recovery.cs) · [RecoveryHarnessTests.cs](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/tests/Re.Kernel.Tests/RecoveryHarnessTests.cs) · [Architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md).

**Trade-off.** This adds complexity to the operation model. It is justified by interruption-sensitive paths, not a blanket requirement for all commands. Tests provide evidence for modeled failure scenarios, not a guarantee against every filesystem or external-service failure.

## 3. Rook — contracts and distribution

**Problem.** Independently distributed modules can become incompatible with their host or be replaced by unexpected artifacts. A successful build of the host alone does not verify a usable distribution.

**Decision.** Separate contract packages from the host, record approved API surfaces, check the host API generation at module admission, and make deliberate contract changes explicit. Use signed package and registry metadata, digest checks and withdrawal mechanisms. Record regressions and associate them with prevention checks.

**Evidence.** [Core contracts](https://github.com/rookstudio/rook-core) · [Host SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md) · [Registry](https://github.com/rookstudio/rook-registry) · [Module trust](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/src/Re.Modules/ModuleTrust.cs) · [Friction register](https://github.com/rookstudio/rook/blob/main/workspace/friction/INDEX.md) · [Gate](https://github.com/rookstudio/rook/blob/bb1b009b943b77f07a6e3845ce4998b4ac20b088/gate.sh).

**Trade-off.** Cross-repository changes and version synchronization are real maintenance costs. The SDK is stabilizing, not permanently frozen. Signing controls provenance and integrity; it does not sandbox executable modules. See the [security model](https://github.com/rookstudio/rook/blob/main/docs/security.md) and [status](https://github.com/rookstudio/rook/blob/main/STATUS.md) for the actual boundaries.

## 4. RainClash / rain-core — maintainable upstream adaptation

**Problem.** A product needs networking behavior beyond the base upstream while retaining the ability to incorporate upstream changes and identify the origin of downstream modifications.

**Decision.** Maintain an explicit patch stack against a pinned mihomo base, organize patches into profiles, record provenance and exercise the relevant builds and regression tests. Keep the product and its network-core maintenance separately inspectable.

**Evidence.** [rain-core repository](https://github.com/Hoxiee/rain-core) · [Credits](https://github.com/Hoxiee/rain-core/blob/fce67462d63e59555f4fdfb4d8f931c85d6134a6/CREDITS.md) · [Audit](https://github.com/Hoxiee/rain-core/blob/fce67462d63e59555f4fdfb4d8f931c85d6134a6/AUDIT.md) · [Core CI](https://github.com/Hoxiee/rain-core/actions) · [Client releases](https://github.com/Hoxiee/RainClash/releases).

**Trade-off.** An upstream patch stack can accumulate semantic conflicts and security regressions even when it applies cleanly. Successful compilation is not proof of protocol correctness, race freedom or interoperability. Attribution distinguishes original work, adaptation and donor contributions.

## 5. KDebugger and Anow — earlier roots of extensibility

**Problem.** Unity runtime inspection and content creation benefit from tools and data-driven mechanisms rather than repetitive game-specific changes.

**Evidence.** In Anow, the 2022 [base-content manifest](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Mods/Anow/modinfo.yaml) and [generic component loader](https://github.com/Hoxiee/Anow-old/blob/222ce4ecf1ab799b5b4711def8397b14e08ec2ca/Assets/Game/Scripts/Core/Mods/ComponentLoader.cs) expose a data-driven model. KDebugger's [reflection utility](https://github.com/Hoxiee/KDebugger/blob/9117751cc24ead79fe9458ff2cfeda25c2a1c7af/Assets/KDebugger/Code/Editor/Helpers/Utilities/ReflectionUtility.cs), [event bus](https://github.com/Hoxiee/KDebugger/blob/9117751cc24ead79fe9458ff2cfeda25c2a1c7af/Assets/KDebugger/Code/Runtime/Services/EventBus/Impl/BasicEventBus.cs) and [profiling code](https://github.com/Hoxiee/KDebugger/blob/9117751cc24ead79fe9458ff2cfeda25c2a1c7af/Assets/KDebugger/Code/Runtime/Services/Statistics/UnityProfiler/ProfilerStat.cs) demonstrate a later focus on developer tooling.

**Limits.** These are historical implementations, with incomplete features and legacy design choices. Their significance is the dated evidence of technical interests and design evolution, not present-day production readiness.
