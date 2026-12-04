# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `dimensional_tolerance_workbench/server.py` | DT-01 | Loopback entry point and static resource allowlist. |
| `dimensional_tolerance_workbench/contracts.py` | DT-01 | Define datums and exact limit inputs. |
| `dimensional_tolerance_workbench/graph.py` | DT-02 | Build the graph and detect conflict cycles. |
| `dimensional_tolerance_workbench/bounds.py` | DT-03 | Compute tight pair ranges. |
| `dimensional_tolerance_workbench/oracle.py` | DT-04 | Cross-check small measurements. |
| `dimensional_tolerance_workbench/browser.py` | DT-05 | Build range and conflict views. |
| `dimensional_tolerance_workbench/verification.py` | DT-06 | Save and replay inspection evidence. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
