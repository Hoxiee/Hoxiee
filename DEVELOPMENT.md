# How I work

[Back to profile](README.md) · [Engineering case studies](ENGINEERING.md)

My current projects are independent open-source work. I set product direction, decide which workflows a release will support and define how to verify them. I use AI coding agents extensively for implementation, exploration, review and testing. I review the resulting changes and take responsibility for what ships. Projects that use upstream or donor code document the attribution.

## Scope a change before building it

I start with the user workflow to deliver or the failure to fix. When a design adds a shared interface or another release target, I look at who will change it, what will need retesting and how much work the next update will take. I keep a change local when one workflow needs it. Repeated integration work or a costly failure can make a shared layer worth maintaining.

For large changes I split the work into pieces I can review and verify independently. For release work I make the support scope explicit, including where there are build checks, automated integration tests and live verification. [Rook support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) · [RainClash maintenance branch](https://github.com/Hoxiee/RainClash/tree/release/0.1)

## Make verification follow the failure

A Rook release check passed even though the archived launcher failed to load its modules. The smoke test had exercised a different path from the package users would install. The gate now installs the archived build and checks that its modules load. The publishing script separately enforces signatures for releases that require them. The failure record also lists the remaining end-to-end check for the official trust configuration. [Failure record](https://github.com/rookstudio/rook/blob/main/workspace/friction/ledger/FR-0022-release-gate-loaded-no-modules.md) · [Release gate](https://github.com/rookstudio/rook/blob/main/gate.sh)

I record why a public contract changed and use API checks to catch unplanned changes. For upstream patches, I track the original revision and what I need to verify when updating the base. [Rook decisions](https://github.com/rookstudio/rook-core/tree/main/docs/adr) · [Contract rules](https://github.com/rookstudio/rook-core/blob/main/docs/canon.md) · [rain-core credits](https://github.com/Hoxiee/rain-core/blob/main/CREDITS.md)
