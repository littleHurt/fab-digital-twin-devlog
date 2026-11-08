> **Excerpt** from the private repository `fab-digital-twin`, file `docs/design-freeze/main.md`, at commit `3a016e06d6b1` (2026-11-02).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

## 10. Engineering Execution Plan: Spring → Stage → Task

Spring / Stage / Task is engineering execution order only; it is not product editioning.

```yaml
execution_plan:
  S0:
    stage: Design Freeze
    tasks:
    - T00 freeze main document and attachments
  S1:
    stage: Foundation
    tasks:
    - T01 repo scaffold
    - T02 Docker/Compose/base config
    # Inserted by ADR-027: runtime writability (F1) and build provenance (F2),
    # both image/Compose-layer work that no task owned. Scheduled AFTER T04 and
    # immediately before T05; its deadline is T05's first write to /app/data.
    # Named T02b, not a renumber — T03..T32 keep their ids.
    - T02b runtime writability and build provenance
    - T03 SimConfig/YAML loader
    - T04 Logger/IDGenerator/RandomEngine
  S2:
    stage: Data
    tasks:
    - T05 SQLite 22 core tables
    - T06 phase2+ schema
    - T07 DatabaseManager/Repository
    - T08 seed generator
  S3:
    stage: Simulation Core
    tasks:
    - T09 EventBus/DomainEvent
    - T10 ProcessTimeModel/FIFO
    - T11 EquipmentAgent
    - T12 LotAgent/WaferFactory/LotFactory
    # Inserted by ADR-035: run assembly and the first full-flow execution
    # (OrderGenerator, RunLifecycleManager, lot release policy, and
    # scripts/run_simulation.py), owning work OSF-T08-01/-02/-07 and R5 had
    # no task for. Zero writers are constructed here — T12b's dynamic
    # WIP-stability check (FC-T08-03/FC-T10-06) runs against T11's
    # in-process registry, not SQLite. Named T12b, not a renumber — T13..T32
    # keep their ids, matching ADR-027's own precedent for T02b.
    - T12b run assembly and first full-flow execution
    # Narrowed by ADR-035 to the four writers with a producer no later than
    # this Spring (HistoryWriter, CompletionStateWriter, SnapshotWriter,
    # DowntimeWriter) plus handlers/base.py. DispatchDecisionWriter,
    # PlannerAuditWriter, PMScheduleWriter and AIJournalWriter moved to
    # T14/T15/T16/T22 respectively — see ADR-035.
    - T13 Writers
  S4:
    stage: Online Decision
    tasks:
    # Gains DispatchDecisionWriter by ADR-035 — built alongside its sole
    # producer (PriorityResolver/FDF-22) rather than as a T13 fixture.
    - T14 PriorityResolver
    # Gains PlannerAuditWriter by ADR-035 — PRODUCER_OWNER already mapped
    # Producer.PLANNER to T15 before this ADR made the writer follow it.
    - T15 DailyPlannerAgent/OR-Tools
    # Gains PMScheduleWriter by ADR-035 — the PM lifecycle's sole producer.
    - T16 downtime model
    - T17 GA/PSO reactive strategy
    - T18 HotLotInjector
  S5:
    stage: Analytics / AI
    tasks:
    - T19 ETL
    - T20 RAG embeddings
    - T21 MCP tools
    # Gains AIJournalWriter by ADR-035 — AI_QUERY_EXECUTED is the only
    # event type a run-free bus may ever emit, and T22 is its sole producer.
    - T22 Fab Copilot
    - T23 equipment anomaly model notebook/registry (REQUIRES at least one
      completed run exported by T19 ETL; see ATT-P1-008 training_data_dependency)
  S6:
    stage: UI / Ops
    tasks:
    - T24 NiceGUI dashboard
    - T25 scenario compare pipeline (DuckDB) + DTO   # ADR-025
    - T26 Helm/PVC/probes
    - T27 Netdata demo
  S7:
    stage: Quality / Evidence / Demo
    tasks:
    - T28 tests
    - T29 acceptance/scenario/security
    - T30 CI/CD
    - T31 AI dev journal
    - T32 final demo script
```


---

```mermaid
flowchart TD
S0[Design Freeze] --> S1[Foundation] --> S2[Data] --> S3[Simulation Core] --> S4[Online Decision] --> S5[Analytics and AI] --> S6[UI and Ops] --> S7[Quality and Demo]
```

---
