> **Excerpt** from the private repository `fab-digital-twin`, file `README.md`, at commit `3a4aae81dfb9` (2027-01-01).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

# Fab Digital Twin

A discrete-event digital twin of a semiconductor fab, built as a senior-developer
portfolio project for Windows 11 + WSL2 + Docker + lightweight Kubernetes.

A Salabim DES core simulates lots moving through a process flow across equipment;
domain events flow through an EventBus into SQLite writers; an end-of-run ETL
lands Parquet for DuckDB analytics; an OR-Tools CP-SAT daily planner and a
self-written GA/PSO reactive strategy feed a single explainable dispatch resolver; and
a NiceGUI dashboard plus a read-only MCP/RAG agent sit on top as auxiliary
layers.

> **This is not a commercial MES, APS, SPC or FDC platform**, and not an
> enterprise data platform. It is a technical showcase: domain modelling, event
> architecture, deterministic simulation, constraint optimisation, evidence-based
> AI, and Kubernetes packaging, in one coherent and reproducible system.
> Full positioning: `docs/design-freeze/main.md` §0-§1.

---

## Status

**Spring 1 · Foundation — complete and merged.** The package and test
skeletons, the lint/type/test contract and CI (T01); the digest-pinned image and
local Compose bring-up (T02), hardened by the T02b remediation — a writable data
volume and readable build provenance, inserted into the plan by
`docs/adr/ADR-027`; the config loader and the cwd-independent resource anchor
(T03); and the RandomEngine / IDGenerator / Logger primitives (T04).

**Spring 2 · Data — complete.** The SQLite schema and its DDL contract (T05,
T06); the single write pipeline, `DatabaseManager` and `Repository` (T07); and
the static-fab seed generator, the six demo scenario configs, and the seed
plausibility report (T08).

**Spring 3 · Simulation Core — complete.** The event bus and domain event
vocabulary; the process-time model and FIFO dispatch; equipment agents and
downtime handling; multi-step lot traversal; run assembly and the first
full-flow execution; and the writers that turn simulated events into
persisted rows, closing the Spring's seam with a full CALM/STRESS run now
satisfying `ACC-CORE-001` end to end.

**Spring 4 · Online Decision — complete.** The tiered priority resolver and
its decision log (T14); the daily CP-SAT planner (T15); the breakdown and
preventive-maintenance downtime model (T16); a self-written GA/PSO reactive
strategy (T17); and hot-lot injection (T18), closing the Spring's seam with all
four dispatch sources observed in one full run.

**Spring 5 · Analytics / AI — complete.** The end-of-run ETL to Parquet and
DuckDB with its KPI records (T19); retrieval over the design documents with a
local embedding model (T20); six read-only MCP tools (T21); the Fab Copilot
agent, which must cite evidence it actually received, exercised with test
doubles (no live provider answer has been obtained) (T22); and an equipment
anomaly detector, a frozen ONNX model that raises an observation-only trigger
(T23). The model does not beat the simple baselines in the recorded evaluation;
what it demonstrates is the mechanism, not predictive skill.

**Spring 6 · UI and Ops — complete.** A NiceGUI dashboard (T24); scenario
comparison over DuckDB (T25); a Helm chart with one persistent volume and health
probes (T26); and an opt-in Netdata monitoring demo, off by default (T27). The
cluster results were measured on one Docker Desktop node (x86_64); arm64 and a
real node are not demonstrated.

The Netdata demo references the vendor's image and does not redistribute it. The
agent is GPLv3+, its dashboard is closed source (NCUL1), and your browser may load
the dashboard from the vendor.

**Next: Spring 7 · Quality** — tests, CI, release checks and the demo script.

This section tracks Spring-level state only. Which task is in flight, and every
design ruling in force, lives in `.claude/CLAUDE.md`; the full Spring/Stage/Task
plan is `docs/design-freeze/main.md` §10.

---

## Architecture boundaries

These are hard rules, not conventions. `docs/design-freeze/main.md` §2 has the
full layer contract.

- The DES core — `simulation/`, `models/`, `events/`, `db/` — is the dependency
  root. It **never** imports from `ai/`, `ui/` or `strategies/`. The dependency
  direction is one-way.
- Every AI, RAG, agent, UI and ops capability is auxiliary. The simulation core
  must run and produce valid results with all of them absent (FDF-18).
- All database writes go through `db/repository.py` (FDF-30). The migration
  runner is the single enumerated exception, recorded in ADR-024.
- All MCP tools are read-only. They never write the database and never mutate
  simulation state.
- `final_priority` is produced only by the PriorityResolver's tiered sort key —
  Reactive Override → priority_class → dynamic_priority → FIFO. Weighted sums
  are forbidden (FDF-16, FDF-22, ADR-010).
- The EventBus dispatches in two tiers: a `Tier.CORE` subscriber's failure
  PROPAGATES and aborts the run (a lost write must not be survivable);
  `Tier.AUXILIARY` failures are caught, logged and the run continues. Every
  writer (`handlers/`) subscribes at `Tier.CORE` and is idempotent by
  construction — `OnConflict.IGNORE` plus a post-write rowcount check that
  raises loudly on any short write, never a silent partial insert.
- Secrets are never committed. Local development uses a gitignored `.env`;
  build-time tokens use Docker BuildKit `--secret` mounts only (FDF-32).

---

## Stack

| Layer | Choice |
|---|---|
| Simulation | salabim (DES) |
| OLTP | SQLite (WAL, single writer) |
| OLAP | DuckDB + Parquet, end-of-run batch ETL only |
| Planning | OR-Tools CP-SAT, every 1440 sim-minutes |
| Reactive | self-written GA / PSO (no dependency; `docs/adr/ADR-030`) |
| UI | NiceGUI (the only GUI); scenario compare is a DuckDB-backed backend behind the `ScenarioCompareResult` DTO |
| AI | MCP read-only tools + pydantic-ai + RAG over `docs/` |
| Packaging | uv 0.13.15 · Python 3.14.11 · Docker · Helm · one RWO PVC at `/app/data` |

Substituting any of these requires an ADR. Three dependency rulings are already
in force and must not be undone. `taipy-core` was **retired** by
`docs/adr/ADR-025` — it carried 24 transitive packages and three of the
project's four CVEs to deliver two DuckDB queries; do not reintroduce it. The AI
stack is `pydantic-ai-slim` with an explicit extras list plus
`fastmcp-slim[server]`, never the `pydantic-ai` meta-package, which activates
nine extras unconditionally (`docs/adr/ADR-026`). The reactive
GA/PSO is self-written (`docs/adr/ADR-030`, executed in T17), so it adds no
package and no longer caps numpy.

---

## Quickstart

Requires [uv](https://docs.astral.sh/uv/) 0.13.15 exactly (`required-version`; another uv refuses
to run here) and Python 3.14.11 (`docs/adr/ADR-051`).

```bash
uv sync                     # install runtime + dev dependencies from uv.lock
uv run fab-digital-twin     # console entry point — still prints a scaffold
                             # banner; not yet wired to a real run

uv run ruff check .         # lint
uv run mypy src             # type-check (strict)
uv run pytest -v            # full suite, all five stages
```

To actually run the simulation core (Spring 3, complete) against a seeded,
migrated database:

```bash
uv run python scripts/init_db.py
uv run python scripts/seed_static_data.py --config configs/default_config.yaml
uv run python scripts/run_simulation.py --scenario SCN_DEMO_CALM_FIFO_NONE_SEED42
```

The last command prints the run's `RunResult` as JSON — `lots_released`,
`lots_completed`, `achieved_x_factor`, `bottleneck_station_id` and more —
and leaves a fully populated `SIMULATION_RUN`/`LOT`/`LOT_HISTORY`/`WAFER`/
`WIP_SNAPSHOT` trail in `data/db/production.db`.

Individual test stages, matching the CI jobs:

```bash
uv run pytest tests/unit
uv run pytest tests/integration
uv run pytest tests/acceptance
uv run pytest tests/security
```

Regenerate the interface ledger after changing any public symbol in `src/`:

```bash
uv run python scripts/gen_interface_ledger.py
uv run python scripts/gen_interface_ledger.py --check   # fails if stale
```

---

## Layout

```
src/fab_digital_twin/
  config/       SimConfig — YAML loader, validation, config-dir  (T03, T08)
  db/           SQLite / DuckDB / Repository / seeding           (T05-T08)
  events/       EventBus and DomainEvent                         (T09)
  handlers/     Writers — history, completion, snapshot, downtime (T13)
  models/       Lot, Wafer, Equipment, ProcessFlow, dispatch     (T08, T10-T12)
  simulation/   Salabim DES core — agents, traversal, run assembly (T09-T13)
  strategies/   PriorityResolver, planner, reactive override    (T14-T18)
  ai/           MCP, RAG, pydantic-ai agent, anomaly inference  (T20-T23)
  ui/           NiceGUI app + ScenarioCompareResult DTO         (T24-T25)
  utils/        Logger, IDGenerator, RandomEngine               (T04)

tests/          unit · integration · acceptance · scenario · security
sql/            authoritative DDL — executable truth, above any document
scripts/        project tooling
docs/
  design-freeze/  the frozen specification (main.md + attachments)
  adr/            why every non-obvious choice was made
  task_cards/     per-task contracts
  interface_ledger.md   generated; never hand-edited
  ai_dev_journal.md     one entry per completed task
```

`configs/` exists and is baked into the image at `/app/configs` (T02, filled by
T03). `data/`, `helm/` and `notebooks/` arrive with the tasks that own them;
`data/` is the PVC mount and is never source-controlled.

---

## Reproducibility

Same image + same lockfile + same seed + same config + `workers=1` produces the
same dispatch sequence and the same KPI summary (FDF-23, FDF-25, FDF-39). All
randomness derives from `master_seed` through named RandomEngine substreams
(FDF-17) — see `docs/design-freeze/randomness_determinism.md`. This is no
longer only a design intent: since Spring 3, `run_simulation()` is a real,
callable full-flow entry point, and
`tests/integration/test_t12b_run_assembly.py::test_two_same_seed_runs_produce_identical_event_sequences`
asserts it — two independent runs of the same seeded scenario produce
identical, run-id-stripped event sequences.

CI enforces the reproducibility half of that on every push: `uv lock --check`,
`uv sync --frozen`, then lint, type-check and four separate test stages.

---

## Contributing

Single-maintainer project with a frozen specification. Work happens on
`task/T{nn}` branches and merges to `main` with `--no-ff` after review;
`main` on GitHub holds only approved work. The per-task workflow, the read-list
and the git policy are in `.claude/CLAUDE.md`; the definition of done is in
`docs/task_dod_checklist.md`.

Where a document and a passing test disagree, **the test is right** and the
document is a defect to raise.
