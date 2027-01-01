> **Excerpt** from the private repository `fab-digital-twin`, file `docs/adr/ADR-025-retire-taipy-core.md`, at commit `3a4aae81dfb9` (2027-01-01).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

# ADR-025: Retire `taipy-core`; build scenario comparison directly on DuckDB

```yaml
status: Accepted
date: 2026-08-03
main_doc_version: v20260726-0512
related_fdf: [FDF-19, FDF-26, FDF-36, FDF-37]
supersedes: [ADR-004, ADR-023]
refines_nothing: true
invoked_under: G5
```

## Context

ADR-004 selected Taipy Core as the scenario-comparison backend and ADR-023
refined the dependency to the `taipy-core` distribution rather than the `taipy`
meta-package. ADR-023's *Alternatives Considered* explicitly weighed **"Retire
Taipy entirely"** and rejected it as *"disproportionate"*, on the grounds that
the `python-dotenv` conflict it was solving was "fully resolved without it".

That reasoning was correct for the problem ADR-023 faced. **This record
overturns the conclusion on evidence ADR-023 did not have**, gathered during
T02 and T03's sessions and re-measured here.

### What `taipy-core` was for

The frozen surface is unusually explicit, and unusually narrow:

- `faq_and_interview_notes.md` — *"What is Taipy Core's role?"* →
  **"It is only the scenario comparison data pipeline, not a second Web UI."**
- FDF-36 — *"NiceGUI and Taipy communicate only through ScenarioCompareResult
  DTO"*, `implementation_constraint: UI must not import Taipy internal
  entities`, `acceptance: import boundary test`.
- ATT-P0-010 `ScenarioCompareResult` — the entire contract is four KPI delta
  percentages, three chart paths, a list of DuckDB query ids and a list of
  Parquet artefacts.

So the deliverable is: read two completed runs, compute four deltas, render
three charts, list the evidence. FDF-26 already requires the data to be in
DuckDB by then (SQLite → DuckDB end-of-run batch ETL, T19).

### What it cost — MEASURED, 2026-08-03

`taipy-core` pulled **24 transitive packages**, including an **AWS SDK**
(`boto3`, `botocore`, `s3transfer`, `jmespath`), a **MongoDB driver**
(`pymongo`, `dnspython`), an **ORM** (`sqlalchemy`, `greenlet`) and an **Excel
writer** (`openpyxl`, `et-xmlfile`) — data-node connectors for backends this
project's architecture forbids. Every database write goes through
`db/repository.py`, and the only stores are SQLite, DuckDB and Parquet
(FDF-26, FDF-30).

Its exclusive subtree measured **175.5 MB**, about 14% of the 1.22 GB venv
inside a 1.74 GB image.

ADR-023 itself flagged the cause: *"`taipy-core` pins several of its own
transitives tightly … for data-node connectors this project does not use.
These are the narrowest ranges in the graph."*

### The decisive evidence: the vulnerabilities

Four Dependabot alerts stood open with **no lockfile action able to fix any of
them** (measured in T02 by attempting each upgrade; `uv add 'deepdiff>=8'`
fails resolution outright). Reverse-dependency analysis, measured here:

| package | severity | required by |
|---|---|---|
| `deepdiff` | **critical** + high | **only `taipy-common`** (via `taipy-core`) |
| `pyarrow` | high | **only `taipy-core`** |
| `protobuf` | high | `ortools`, and `pydantic-ai` → `logfire` (see ADR-026) |

**Three of the four alerts, including the only critical one, existed solely to
serve a dependency whose entire job was two DuckDB queries and four
subtractions.**

## Decision

**Retire `taipy-core`.** Scenario comparison is implemented directly on DuckDB,
which the project already hard-depends on.

**FDF-36's invariant is preserved, not deleted.** What FDF-36 protects is the
**DTO boundary** — that the UI may not reach into the scenario pipeline's
internals — not the vendor behind it. The clause is amended to name the
scenario-compare pipeline rather than Taipy; `ScenarioCompareResult` is
unchanged, and FDF-36's own `acceptance: import boundary test` becomes *easier*
to assert, because the boundary is now between two modules in this repository.

`pyarrow` is **not** replaced. Verified by execution in a clean virtualenv
containing `duckdb` and nothing else — no `pyarrow`, no `pandas`, no `numpy`:
the full FDF-26 path runs natively. SQLite `ATTACH` → DuckDB table →
`COPY … TO … (FORMAT PARQUET, COMPRESSION ZSTD)` → `PARTITION_BY (run_id)`
(the `data/exports/{run_id}` shape ATT-P0-002 retention requires) →
`read_parquet` round-trip with an equal checksum, and `pyarrow` never entered
`sys.modules`.

## Consequences

- **Measured after the re-lock:** 182 → **151 packages**; 38 removed, 7 added;
  **188.8 MB** of measured weight removed. `uv lock --check` clean;
  `uv run ruff check .`, `uv run mypy src` clean; **94 tests pass, 5 deselected**
  (docker-gated) — unchanged, because no source file imported taipy.
- **Open CVEs: 4 → 1.** `deepdiff` and `pyarrow` are gone from the lockfile.
  The survivor is `protobuf`, kept by `ortools` — which is FDF-locked (FDF-25,
  FDF-35, ATT-P0-005) and is tier 3 of FDF-16's dispatch precedence, so it is
  not a candidate for removal. Its vulnerability is a JSON-parsing recursion
  bypass, while `ortools` uses protobuf only to serialise the CP-SAT model
  across the Python/C++ boundary — an internal, trusted path with no untrusted
  protobuf-JSON input anywhere in this design. This is recorded as accepted
  residual risk; the SCANNING mechanism remains T30's.
- **T25 changes shape, not scope.** It still produces `ScenarioCompareResult`;
  it does so with DuckDB queries rather than Taipy Scenario/DataNode
  orchestration. It no longer has to configure a repository backend.
- **T19 (ETL) is unblocked of a hidden constraint.** ADR-023 recorded that
  Parquet output *"must be written against"* `pyarrow` 18.x rather than a 19.x
  API. That constraint is now void.
- **G2-b improves.** The comparison arithmetic is readable in this repository,
  so "why is this delta this value" is answered by reading our code rather than
  by reasoning about a framework's pipeline abstraction.
- **The portfolio narrative is not weakened.** `docs/design-freeze/rejected_tools.md`
  already exists for exactly this. Removing a dependency that shipped an AWS SDK
  and a MongoDB driver into a SQLite/DuckDB system, on measured evidence, while
  preserving the architectural boundary it served, is a stronger senior-engineer
  signal than integrating it would have been.
- **Not free: this is the project's largest amendment to date** — two superseded
  ADRs and roughly a dozen targeted edits across the frozen surface. That cost
  was accepted under G5 precisely because it grows: at T25 it would additionally
  touch T24's dashboard and ATT-P1-004's information architecture.

## Alternatives Considered

- **Keep `taipy-core` and accept the risk.** Rejected: it means shipping a
  permanent critical CVE plus 175.5 MB of AWS/Mongo/ORM/Excel code in every
  deployed image, for a component whose frozen job is four subtractions. Directly
  against G2-c.
- **Keep it but make it an optional extra**, so the default image excludes it —
  the `ui.taipy_compare_enabled` flag already exists in ATT-P0-009. Rejected:
  it creates two build variants, which **FDF-37 forbids** ("no MVP or Phase 2;
  only one final complete version"), and T29/T30 would have to test both.
- **Swap in a different pipeline/orchestration framework.** Rejected: the honest
  candidates are heavier (Prefect, Dagster) or amount to writing a thin
  abstraction ourselves, which is this decision without the removal.
- **Remove `ortools` instead, to clear the last CVE.** Rejected on measurement:
  `protobuf` has two roots, so removing `ortools` would not remove it; and
  `ortools` is tier 3 of the dispatch precedence with a full objective
  specification (ATT-P0-005), FDF-25's determinism guarantee written around
  `num_search_workers=1`, and `ortools_version` in the replay manifest. High
  cost, core surgery, goal not achieved.
- **Run the solver in a separate Python environment or container** to isolate
  its dependencies. Rejected, and the premise corrected: salabim's clock is
  SIMULATION time, so it does not advance while a Python event handler is
  executing — an ordinary in-process call already "pauses" it, and ATT-P0-005's
  `execution_flow` assumes exactly that synchronous shape. A second venv in the
  same image still ships `protobuf` in that image; a second image ships it
  anyway while doubling the artefacts G2-c must reproduce and blurring FDF-25's
  "same image" determinism scope.

## Evidence / Sources

- Reverse-dependency and footprint measurements over `uv.lock`, 2026-08-03,
  this session — subtree of 24 packages, 175.5 MB, and the `deepdiff`/`pyarrow`
  sole-requirer analysis.
- The no-`pyarrow` DuckDB Parquet probe, run in an isolated virtualenv,
  2026-08-03.
- `docs/task_cards/T02.md` `packaging_notes.dependency_vulnerabilities` — the
  four alerts with verbatim resolver failures. Do not re-derive it.
- ADR-004, ADR-023 (both superseded); ADR-003 (unaffected — NiceGUI remains the
  only UI); ADR-016 (the retire-a-dependency precedent, followed here).
- `.claude/CLAUDE.md` G5 and its three-condition gate, under which this
  out-of-turn amendment was authorised by the owner, 2026-08-03.
