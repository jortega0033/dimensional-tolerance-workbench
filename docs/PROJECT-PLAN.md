# Dimensional Tolerance Workbench

Phase 1 of [the program](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Find the usable range | Tighten a datum pair against all other limits | C minus A is 14 to 16 mm |
| See which values conflict | Return a negative cycle with measurement IDs | The 16 and 17 mm limits yield a -1 mm cycle |
| Share inspection evidence | Keep the input revision in a range or conflict export | Reopened results match the download |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 fits one-dimensional datum chains, 60 datums and 220 directed bounds. All dimensions use exact rational millimetres. It works with entered drawing limits and fixture measurements.

### Core method

1. Normalize each measurement to lower and upper bounds on a signed difference. Represent upper xJ minus xI <= c as edge I to J of weight c. Represent the lower bound with the reverse edge and negated value. Values are fractions, and edges retain source measurement IDs.
2. Run exact Bellman-Ford from a zero-weight super-source. A relaxation in the vertex-count round yields a predecessor walk into a negative cycle. Reconstruct the cycle and add the edge weights. Validate continuity and negative sum separately before publishing a conflict.
3. For feasible input, shortest paths in each direction give tight upper and lower bounds on the selected pair. A missing path yields an unbounded side. Distances from a fixed query source satisfy all reachable edge bounds and supply endpoint witnesses for the finite fixture cases.

### Data contracts

- Measurement has datum IDs, a rational lower and upper limit, and a source key. Internally each limit becomes a directed edge.
- A query result has feasibility, lower and upper rational bounds or unbounded markers, and trace paths or a checked negative cycle. Saved runs pin their input revision.

### Local workflow and failure boundaries

Open the main datum chain, inspect its exact range, then add the conflicting 17 mm limit and export the cycle. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. B minus A is 10 to 12, C minus B is 4 to 5 and C minus A is at most 16. The exact range for C minus A is 14 to 16. Example witnesses use B=10,C=14 and B=11,C=16 with A=0.
2. Add C minus A at least 17. The edges of weights 16 and -17 give a cycle of -1. Report both measurement IDs.
3. An unrelated datum D with no constraints gives two unbounded sides relative to A.

Match feasibility and both finite bounds on 300 bounded small assemblies checked by enumeration. The main chain yields 14 to 16 mm.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/dimensional-tolerance-workbench/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match feasibility and both finite bounds on 300 bounded small assemblies checked by enumeration. The main chain yields 14 to 16 mm.
2. Check every reported conflict cycle for continuity and a strictly negative total. The contradictory fixture gives -1 mm.
3. In offline Chrome, inspect the range then add the conflicting bound. Reopen the saved chain and export the verified cycle with the same source IDs.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 DT-01 Define datums and exact limit inputs | The current scaffold | 13 |
| 2 | #3 DT-02 Build the graph and detect conflict cycles | #2 DT-01 | 13 |
| 3 | #4 DT-03 Compute tight pair ranges | #3 DT-02 | 13 |
| 4 | #5 DT-04 Cross-check small measurements | #2 DT-01 | 13 |
| 5 | #6 DT-05 Build range and conflict views | #4 DT-03 | 13 |
| 6 | #7 DT-06 Save and replay inspection evidence | #5 DT-04, #6 DT-05 | 13 |

Freeze the input format in DT-01. The engine follows DT-02 and DT-03. The reference work in DT-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
