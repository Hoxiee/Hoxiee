# Development process and attribution

[Back to profile](README.md) · [Engineering case studies](ENGINEERING.md)

## Role and ownership

My current work is independent open-source engineering. I define product direction, technical boundaries, architecture decisions, acceptance criteria and release decisions. I use AI coding agents extensively for implementation, exploration, review and testing. The resulting code is project output under my responsibility, not a claim of exclusive manual authorship.

## Working process

Depending on the task, I break changes into independently reviewable areas, use agents with different review scopes, examine findings, and iterate on implementation and verification. For larger changes, I prefer explicit constraints and tests over trusting a generated answer. I use multiple models and review passes when the complexity warrants it; the exact tools and number of passes vary.

Public examples of the process:

- [Rook architecture decisions and contract rules](https://github.com/rookstudio/rook-core/blob/main/docs/canon.md) and [ADRs](https://github.com/rookstudio/rook-core/tree/main/docs/adr).
- [Friction register](https://github.com/rookstudio/rook/blob/main/workspace/friction/INDEX.md): failure modes, fixes and recurrence-prevention checks.
- [Rook quality gate](https://github.com/rookstudio/rook/blob/main/gate.sh) and [CI runs](https://github.com/rookstudio/rook/actions).
- [rain-core audit](https://github.com/Hoxiee/rain-core/blob/main/AUDIT.md), [credits](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md) and [CI runs](https://github.com/Hoxiee/rain-core/actions).

## Evidence and limitations

- A Git commit establishes repository history; it does not establish how much code was typed manually, whether an agent participated or whether a particular author independently understands every line.
- A test in source is not a successful test run. A green build is not an end-to-end product guarantee. Live verification, automated verification and unverified support should remain distinct.
- Upstream and donor implementations are credited in the projects that use them. Integration and maintenance are distinct from authorship of the original algorithms.
- Earlier repositories demonstrate prior technical work, but no claim is made that every historical commit is AI-free based only on its timestamp. See [history](HISTORY.md) for dated artifacts.

## Engineering trade-offs

Reusable contracts and mechanisms can reduce the cost of future integrations, but they also create maintenance and coordination costs. Prefer a closed set of primitives when it is sufficient; add specialized behavior when it is not. Rook's contract stabilization, recipe migration and consolidation of per-game repositories are concrete places to examine these decisions.

The current Rook SDK is experimental for third-party use, and executable modules are not sandboxed. RainClash depends on upstream components and requires platform-specific and protocol-specific verification. These are ongoing engineering responsibilities, not guarantees solved by architecture or by AI.
