# Dimensional Tolerance Workbench

Manufacturing inspection datum and tolerance chains. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8832/ in Chrome.

    python -m dimensional_tolerance_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local exact tolerance-chain solver from difference constraints and cycle witnesses through sensitivity checks, larger assemblies and reproducible inspection revisions. Write the graph solver and independent reference checks.

**Score.** Count differences in feasibility, exact bounds and checked witnesses against a small exhaustive reference. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Prove feasible dimension ranges and show conflicting measurements. Match feasibility and both finite bounds on 300 bounded small assemblies checked by enumeration. The main chain yields 14 to 16 mm. | 78 | [#1](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/1) |
| 2 | Sensitivity of limits. Fifty single-limit changes agree with full recomputation. | 85 | [#9](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/9) |
| 3 | Shared datum assemblies. A hundred multi-chain fixtures preserve shared constraints. | 87 | [#10](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/10) |
| 4 | Incremental cycle detection. A fixed 2,000-edit trace agrees with full rebuild on every step. | 88 | [#11](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/11) |
| 5 | Measurement round trips. Sixty imported dimension records retain unit and source IDs. | 89 | [#12](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/12) |
| 6 | Cross-axis workspaces. Fifty linked-axis fixture assemblies reproduce independent expected ranges. | 90 | [#13](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/13) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
