> **Excerpt** from the private repository `fab-digital-twin`, file `docs/system_overview_diagrams.md`, at commit `57eddeec2f3d` (2026-12-14).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

## 0. Provenance — when this was written, and against what

```yaml
created: 2026-08-13
position_in_execution_plan:
  after:  T07 (DatabaseManager / Repository) — merged to main at 14b721a
  before: T08 (seed generator) — S2's last task, NOT started when this was written
  springs_complete_at_time_of_writing: S1 (T01-T04, T02b) and S2's T05-T07
baseline_measured_at_time_of_writing:
  command: uv run pytest -q
  result: 445 passed, 0 skipped
  also: uv run ruff check . clean; uv run mypy src clean (21 source files)
  note: recorded as a dated observation, not as a maintained figure. Re-derive
    with the command; do not trust this line after the date above.
scope_rule: |
  Only content that is FROZEN at the time of writing appears in sections 1-4 —
  frozen meaning it is fixed by main.md, an FDF clause, an ADR or a frozen
  attachment, so changing it requires an ADR. Everything that is still an open
  design choice is deliberately ABSENT from those sections and is registered
  instead in section 10, with the task that will freeze it.
```

**Locate sections by heading, never by a remembered line number** — `grep '^## '`
in this file. Every sibling registry in this project states this rule because a
line-range reference has drifted silently here before.

---

## 1. What the system models, in one page

A virtual wafer fab. An order arrives; it becomes a work order; the work order
releases **lots** (a lot is a carrier of wafers); each lot walks a **process
flow** step by step; at every step it competes with other lots for a machine, and
a **dispatch rule** decides who goes first; when the last step is done the lot is
complete. Meanwhile machines break down, hot lots jump the queue, and a planner
periodically recomputes the ordering. Every state change is an event; every event
is persisted; after the run the data is exported and turned into KPIs, which is
what makes two strategies comparable on the same fab.

### 1.1 The value chain

```mermaid
flowchart LR
    A[Customer order] --> B[Sales order / Work order]
    B --> C[Lot and wafer creation]
    C --> D[Process flow traversal]
    D --> E[Equipment assignment]
    E --> F[LOT_HISTORY persistence]
    F --> G[Completion state update]
    G --> H[SQLite persistence]
    H --> I[End-of-Run ETL]
    I --> J[KPI / scenario compare / RAG]
```

Source: `main.md` §2, first flowchart. Reproduced here because §2 is the
architectural spine every session reads; this page adds the two views below that
§2 does not carry.

### 1.2 The static world versus the run

The single most useful distinction for reading this schema, and the one that is
easiest to get wrong: **some tables describe the fab, and some describe one
execution of it.**

```
  ┌─ THE FAB ──────────────────────────┐   ┌─ ONE RUN ───────────────────┐
  │  No run_id column.                 │   │  Every row carries run_id,  │
  │  Seeded once, before any run.      │   │  NOT NULL, referencing      │
  │  Survives every retention pass.    │   │  SIMULATION_RUN.            │
  │                                    │   │  Deleted by retention.      │
  │  plant / organisation              │   │                             │
  │  equipment groups and machines     │   │  the order tables           │
  │  recipes and qualifications        │   │  lots, wafers, history      │
  │  process flows and steps           │   │  dispatch decisions         │
  │  products, customers, materials    │   │  WIP snapshots              │
  │                                    │   │  downtime and PM records    │
  │  Written by: the T08 seed          │   │  planner audit              │
  │  generator, through the Repository │   │                             │
  └────────────────────────────────────┘   └─────────────────────────────┘
           ▲                                          ▲
           │ scenario_id identifies the CONFIGURATION │ run_id identifies the
           │ — stable across reruns                   │ EXECUTION — never reused
           └──────────────── ADR-011 ─────────────────┘
```

Authoritative membership of each side: `ATT-P0-002` `run_identity`
(`run_scoped_tables` / `not_run_scoped`, plus `rule_1_exception`). The table
counts are deliberately not written here — see §10.

**One exception worth knowing before reading any KPI code**: `AI_QUERY_LOG` sits
on the right-hand side but its `run_id` is NULLABLE, because an AI query is
produced by a user rather than by a run (`ADR-022`). It is the only such table.

### 1.3 Inside a run

```mermaid
flowchart TD
    ARR[Order arrival process] --> WO[Work order]
    WO --> LOT[Lot released, wafers created]
    LOT --> Q[Queue at the step's equipment group]
    Q --> DISP{Dispatch decision}
    DISP --> PROC[Processing on one machine]
    PROC --> MORE{More steps?}
    MORE -- yes --> Q
    MORE -- no --> DONE[Lot complete]

    PLAN[Daily planner, OR-Tools CP-SAT] -.periodic.-> DISP
    FAIL[Equipment failure and repair] -.blocks.-> PROC
    HOT[Hot lot injection] -.raises priority.-> DISP
    SNAP[WIP snapshot sampler] -.observes.-> Q
```

The `more steps? -- yes --> queue` edge is where **re-entrancy** lives: if the
next step's equipment group is one the lot has already visited, the lot returns
to a station it has been to before. `LOT_HISTORY.visit_seq` (`ADR-020`) is what
makes the second visit a new row rather than a row silently discarded by
`ON CONFLICT DO NOTHING`.

**Whether re-entrancy actually occurs is a property of the seeded process flow,
not of the schema** — the schema admits both shapes. `MA-007` recorded this as
an open risk and is now CLOSED onto `docs/modelling_assumptions.md` `MA-008`
(T08): the chosen topology is frozen and diagrammed in §5.

### 1.4 Dispatch — the four tiers

When a machine frees up and several lots are waiting, exactly one component
decides the order. This is the project's core design commitment (FDF-16, FDF-22).

```
    tier 3   REACTIVE OVERRIDE      GA/PSO reactive strategy said so
      │      ─────────────────────────────────────────────────────
    tier 2   PRIORITY CLASS         the lot is HOT or EXPEDITE
      │      ─────────────────────────────────────────────────────
    tier 1   DYNAMIC PRIORITY       the daily planner ranked it
      │      ─────────────────────────────────────────────────────
    tier 0   FIFO                   arrival order — the terminal branch
             ─────────────────────────────────────────────────────
             A lot falls THROUGH each tier it does not qualify for.
             Every tier produces one integer; larger wins.
```

Two properties that are easy to get backwards, both frozen:

- **A larger `final_priority` means HIGHER dispatch priority**, and all rank-like
  inputs are 1-based with 1 = most urgent. The band arithmetic that keeps tiers
  from crossing, and the tie-break rule that makes the ordering total, are in
  `ADR-010` and `ATT-P0-006`. They are not restated here.
- **`final_priority` has exactly one producer**, `PriorityResolver`. A weighted
  sum is forbidden; a second component computing its own priority is an
  architecture violation, not a style preference.

### 1.5 Every write takes the same path

```
   simulation core  ──emits──▶  EventBus  ──▶  Writer  ──▶  db/repository.py  ──▶ SQLite
                                                                   ▲
   seeding (T08) and OrderGenerator ─────────direct───────────────┘
                                    (bypasses the EventBus, NOT the Repository)
```

The direct-write exception is narrow, enumerated and does not generalise:
`ATT-P0-003` `direct_write_exception`, `ADR-012`. The one further exception —
the migration runner's own connection — is `ADR-024`, and it may write
`SCHEMA_VERSION` and DDL only, never a domain table.

Enforced rather than documented: no module outside `db/` may open a `sqlite3`
connection (`tests/unit/test_no_direct_sqlite_connections.py`), and reads through
`Repository.fetch_all` are held read-only by a SQLite authorizer rather than by
inspecting the SQL text.

### 1.6 After the run

```mermaid
flowchart LR
    S[Simulation end] --> CP[SQLite WAL checkpoint]
    CP --> PQ[Export run tables to Parquet]
    PQ --> DK[Register in DuckDB]
    DK --> KPI[KPI summary]
    KPI --> EV[Evidence manifest]
    EV --> RET[Retention cleanup]
```

Three rules govern this stage, all frozen:

- **Analytics are End-of-Run only** (FDF-26). Nothing syncs to DuckDB while the
  simulation is running.
- **Only the newest runs keep their raw data** (FDF-29), selected by
  `started_at` and never grouped by `scenario_id` (`ADR-011`, `ATT-P1-002`). The
  delete order is a topological sort of the foreign-key graph and executing it in
  any other order aborts retention partway — it lives in `ATT-P1-002`
  `sqlite_delete_order` and in `db/repository.py`, and is not copied here.
- **The `SIMULATION_RUN` row and the evidence manifest are never deleted**
  (FDF-34), so a run stays comparable after its raw rows are gone.

---

## 2. The scenario matrix

Scenarios are input and stress profiles, not product phases. The naming rule is
`SCN_{suite}_{profile}_{decision}_{fault}_{seed}` (`ATT-P0-004`).

| | FIFO | OR-Tools + PriorityResolver | + GA/PSO reactive override |
|---|---|---|---|
| **CALM** (low / normal load) | `SCN_DEMO_CALM_FIFO_NONE_SEED42`<br>*baseline comparison* | `SCN_DEMO_CALM_OPT_NONE_SEED42`<br>*planner benefit* | — |
| **STRESS** (high load) | `SCN_DEMO_STRESS_FIFO_NONE_SEED42`<br>*stress baseline* | `SCN_DEMO_STRESS_OPT_NONE_SEED42`<br>*optimised stress* | `SCN_DEMO_STRESS_OPT_BREAKDOWN_SEED42`<br>*downtime + reactive*<br><br>`SCN_DEMO_STRESS_OPT_HOTLOT_SEED42`<br>*hot-lot precedence* |
| **STRESS + anomaly model** | — | — | `SCN_DEMO_STRESS_OPT_GNN_SEED42`<br>*anomaly trigger* — built by T23 |

The id list is frozen by `ATT-P0-004`; if this table ever disagrees with it, the
attachment wins.

**The seventh scenario, and why T08 did not build it.** `ATT-P0-009`'s schema had no
`anomaly_detection`-shaped key and the schema is CLOSED (an unknown key is a
load-time error), so T08 could not express it without inventing T23's interface
nine tasks early (`ADR-031`, `OSF-T08-06`). T23 added the key
(`scenario.anomaly_detection {enabled, model_id}`, `ADR-046`) and the file is now
generated like the other six. It equals `SCN_DEMO_STRESS_OPT_BREAKDOWN_SEED42` except
for its id and `enabled: true`, so the pair isolates the detector. The detector only
raises a trigger and stores it (`EQUIPMENT_ANOMALY_LOG`); nothing acts on it, and
dispatch is identical with it off and on (`INV-T23-02`, `OSF-T23-01`). The run row
says whether detection was DISABLED, ACTIVE or DEGRADED.

**Why every id ends in `SEED42`, and what that costs.** All scenarios share one
master seed and nothing specifies replications, so each scenario yields exactly
one sample path with no variance estimate. This is a known, recorded finding
(`domain_knowledge_references.md` §L `F9`), ruled by the owner as deferred rather
than skipped — the frozen surface already permits the eventual fix, and what the
seed generator owes is only that it must not foreclose it (ruling `O.1`).

**A second recorded finding on this matrix**: running these scenarios once each,
in document order, ages a CALM baseline out of raw-data retention — the scenario
the comparison needs as its low-load reference point. Open and deliberately
unowned; see `domain_knowledge_references.md` §L `F15` and the operational note
in `.claude/CLAUDE.md`. Do not act on it from this page.

---

## 3. Architecture — the dependency direction

```
  ┌──────────────────────────────────────────────────────────────┐
  │  AUXILIARY — the core must run and produce valid results     │
  │  with all of this absent.                                    │
  │                                                              │
  │      ui/            ai/              strategies/             │
  │      NiceGUI        MCP · RAG        PriorityResolver        │
  │      scenario       Fab Copilot      planner · GA/PSO        │
  │      compare DTO    (read-only)                              │
  └───────────────────────────┬──────────────────────────────────┘
                              │  imports  (one way only)
                              ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  CORE — the dependency root. Never imports from the layer     │
  │  above. Not by convention: by test.                          │
  │                                                              │
  │      simulation/    models/    events/    handlers/    db/   │
  └───────────────────────────┬──────────────────────────────────┘
                              │
                              ▼
                     db/repository.py  ──▶  SQLite
                     the only write pipeline (FDF-30)
```

Four boundaries, all of them enforced by something that runs:

| Boundary | Enforced by |
|---|---|
| Core never imports `ai/`, `ui/`, `strategies/` | `.claude/CLAUDE.md` Architecture Theme; `tests/unit/test_layer_boundaries.py` (T09 — corrected here from "package layout tests", which MEASURED 2026-08-16 never checked this; `test_package_layout.py` is an import-smoke test only) |
| Every write goes through `db/repository.py` | `tests/unit/test_no_direct_sqlite_connections.py` — four spellings proven detectable |
| AI/MCP tools are read-only | `ATT-P0-007`, FDF-21; read path held by a SQLite authorizer |
| Published symbols cannot drift silently | `docs/interface_ledger.md`, regenerated and `--check`ed in CI |

The role of each package is fixed by `main.md` §7 `role_map`. A diagram cannot
enforce any of the above and does not try to; it is here so a reader can see in
one view what the tests already hold.

**The CORE box above is ILLUSTRATIVE, not the guard's definition — do not copy
it into code.** It names five packages; `.claude/CLAUDE.md`'s Architecture
Theme names four; `main.md` §7 `role_map` names seven and excludes `config/`,
`utils/` and `models/`. The three lists have always disagreed, which is
exactly why `tests/unit/test_layer_boundaries.py` defines core by
**complement** — everything under `src/fab_digital_twin` EXCEPT
`{ai, ui, strategies}` — rather than by any of them (ruled `Q-LAYER`,
`docs/task_cards/T09.md` `gate_a_rulings`). A complement cannot go stale when
a package is added; a fourth hand-written list here would. So `config/` and
`utils/` ARE core to the guard even though this box omits them.

---

## 4. How to read a number this system produces

Recorded because it is the single most repeated source of confusion in this
project's own sources, and because it is frozen enough to state.

**"Utilization" has at least five incompatible meanings here** — the queueing
ratio ρ, SEMI E10 utilization, SEMI E79 OEE, the operating curve's
bottleneck-utilization input, and the KPI dictionary's *sampled* measure taken at
`snapshot_interval_sim_minutes`. None equals any other, so a bare label reading
"Utilization 82%" is ambiguous by construction. The catalogue and its sources are
`domain_knowledge_references.md` §J and §L `F13`; the owner's ruling is `O.2` —
**every quantity of this kind carries its sense in its own name.**

**A per-station load below 1 does not prove the fab is stable.** For a
re-entrant network under a priority dispatch policy — which is exactly what
FDF-16 specifies — every station can be below 1 and queues can still grow without
bound. Sources and the counterexamples: `domain_knowledge_references.md` §B and
§K `F1`, §L `F8`. Any seed-time arithmetic is therefore a **necessary screen, never
a proof**, and a dynamic check on a real run is owed separately.

**KPIs from a run that starts empty are biased** until the initial transient is
discarded, and the literature's own method for choosing that cut-off is
retrospective — it needs the output data first. No warm-up length is set; ruling
`O.3`.

**A number PREDICTED at seed time and a number MEASURED from a run are two
different quantities, and the report ships only the first.** The FAB REFERENCE
REPORT carries an X-factor computed from queueing theory before anything has run.
Since T19 a run's `kpi_records` carry an achieved-X-factor diagnostic beside that
prediction with the basis of both (`INV-T19-05`, `ADR-040`; `OSF-T10-02` is
closed), so the two can be read together - but the diagnostic is not one of the
ten hashed KPIs, and a shipped number whose PREMISE is not stated beside it is
still read as a measurement. The premise it rests on - the service-time
distribution and its coefficient of variation - is a declared modelling choice of
this project with no external source (`docs/task_cards/T10.md` `Q-SOURCE`). The
outage term assumes preemption in a fab whose `ACC-DOWN-001` forbids it - since
T16 a DECLARED conservative approximation with its measured over-prediction stated
in the report (`OSF-T10-03` closed). Read the report's own self-description block
before quoting any figure from it.

---
