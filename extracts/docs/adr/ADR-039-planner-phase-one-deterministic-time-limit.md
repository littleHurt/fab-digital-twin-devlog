> **Excerpt** from the private repository `fab-digital-twin`, file `docs/adr/ADR-039-planner-phase-one-deterministic-time-limit.md`, at commit `3a4aae81dfb9` (2027-01-01).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

# ADR-039: Phase 1 of the planner solve gains a deterministic-time limit

```yaml
status: Accepted
date: 2026-10-11
main_doc_version: v20260726-2037
related_fdf: [FDF-25, FDF-35]
gate: Owner ruling INV-T16-12 (2026-10-07), Gate 1 confirmed 2026-10-11;
  Gate 2 (Plan Mode) plan approved by the owner 2026-10-11, recorded on the T16 card. Landed as its own commit before the
  planner change that depends on it.
supersedes_nothing: true
amended: 2026-10-18 (see "AMENDED 2026-10-18" at the end; the original text above it is kept)
amends: planner_objective_spec.md (ATT-P0-005) solver_parameters (adds one
  phase-1 parameter; max_time_in_seconds stays)
origin: docs/open_structural_findings.md OSF-T15-03 (a phase-1 solve that
  reaches the 10 s wall limit returns whatever incumbent the machine's speed
  produced); docs/task_cards/T15.md INV-T15-10 item (8).
```

## Context

`ATT-P0-005` `solver_parameters` bounds a planner solve by wall clock only
(`max_time_in_seconds: 10`). A wall-clock stop makes the returned incumbent a
function of machine speed and load, so two same-seed runs on one machine can
differ (FDF-25 requires determinism given the same image, seed, config and
`workers=1`). T15 closed this for phase 2 (a src/ constant
`PHASE_TWO_MAX_DETERMINISTIC_TIME = 1.0`) and left phase 1 uncapped because no
shipped cycle reached the limit. T16 makes lots late and takes machines out
of capacity, and a probe on a surrogate (P-D2) showed phase 1 reaching the
wall limit on every STRESS cycle; `OSF-T15-03` named that as the trigger.

## Decision

1. **Phase 1 gains `max_deterministic_time`**, a constant in
   `strategies/daily_planner.py` recorded in `solver_parameters_json`. It is
   NOT a config key (a per-scenario axis would make two scenarios incomparable
   for a reason no one chose, INV-T15-P04). `max_time_in_seconds: 10` stays as
   the outer safety net; phase 2's limit is unchanged.
2. **The value is derived, not invented.** The whole cycle's deterministic
   budget (the phase-1 limit plus phase 2's) must complete within about 70% of
   the 10 s wall budget when measured on a LOADED development machine. The
   numeric value is a constant of this project's hardware envelope, is
   measured at implementation and recorded on the T16 card, and is NOT frozen
   by this ADR.
3. **A cycle whose phase 1 reaches the limit ends FEASIBLE**, reproducibly,
   logs the existing WARN and counts as feasible in KPI-009.
4. **Observability.** The cycle log and `PlanResult` report each phase's stop
   reason read from the solver's own data, so a stored phase-1 status can never
   hide a phase that did not finish.

## Alternatives considered

- A config key. Rejected (see 1).
- Leave phase 1 wall-bounded. Rejected: the incumbent then depends on machine
  speed, which OSF-T15-03 measured on shipped-load surrogates.
- Raise the wall limit. Rejected: ATT-P0-005 freezes it and a longer wall
  budget does not make the result machine-independent.

## Consequences

- `PHASE_ONE_MAX_DETERMINISTIC_TIME` and the stop-reason fields land in the
  T16 planner change; `OSF-T15-03` is closed by that implementation.
- A Pod with a CPU limit below the development machine changes the
  deterministic-to-wall ratio; T26 sizes the Pod (FC-T16-07).
- A changed constant changes which cycles are cap-bound and every recorded
  dispatch hash that depends on them (FC-T16-05).

## What this record does NOT license

It does not add a config key, change `objective_version`, or change the
objective or its weights.

## AMENDED 2026-10-18 — what "LOADED" means, and which machines calibrate

*Owner-ruled 2026-10-18 (S1-S6, T16 card `INV-T16-12` ADDENDUM of the same date).
Decision 2's rule is kept; its undefined term "loaded development machine" is
replaced, because the first CI runs falsified the reading it had been given.*

**Why.** Decision 2 was calibrated with 16 busy processes on a 16-core machine,
which slowed the solver about 1.1x. The test that checks it saturated with
`os.cpu_count()` busy processes, which is the same load only on 16 cores. On the
2-vCPU CI runner it slowed the solver about 2.7x (idle 4854 ms; saturated
10001 ms with phase 2 wall-cut at 0.53 of 1.0 units, run `39089713674`), so
the rule could not be applied mechanically on the other machine.

**Decision 2, replaced.** The rule is unchanged: the whole cycle's deterministic
budget (phase-1 cap plus phase 2's) must complete within about 70% of the 10 s
wall budget, read as the MEDIAN whole-cycle wall time (ruled 2026-10-12). What
changes:

1. **The reference load is independent of core count:** the solver and ONE
   CPU-bound process share a single core (the solver's process pinned to one
   core, the busy process pinned to the same core). A fair scheduler then gives
   the solver about half of that core on any machine. Measured on the 16-core
   development machine (cap-binding 30-lot model, 3 repeats): idle 3887 ms,
   shared core 7753 ms (2.0x), two busy processes on the core 9998 ms with
   phase 2 wall-cut.
2. **Two machines calibrate, not one:** the 16-core WSL2 development machine and
   the 2-vCPU GitHub `ubuntu-latest` runner (the machine this project's CI
   runs on every push). The rule must hold on both; the smaller one binds.
3. **The numeric cap is still not frozen by this ADR.** It is re-measured under
   the reference load on both machines and recorded on the T16 card; this
   amendment does not state it.

**Consequences.** The whole-cycle budget is expected to fall below the current
2.0 units (the development machine needs 7.75 s at 2.0 units under the reference
load); the split between phase 1 and phase 2 is decided by measurement. T26
sizes the Pod so the rule holds under the same reference load, taking the CI
runner's 2 vCPU as the smallest envelope already measured (FC-T16-07 is
amended accordingly). The reference load is
also the load the slow idle-versus-saturated test applies.

*CORRECTION 2026-10-18 (same day, CI run 39106089887): the expectation above that the
whole-cycle budget "is expected to fall below the current 2.0 units" rested on a
prediction for the 2-vCPU runner that the run refuted - the shipped caps (1.0 / 1.0)
passed on the runner under the reference load, with no phase wall-cut. The caps are
unchanged; whether they have margin is open until the tests' new self-check
(INV-T16-12 ADDENDUM (i)) has reported the load's slowdown on the runner.*

**What this amendment does NOT license.** It does not add a config key, remove
the wall limit, relax the property "no phase is stopped by the wall clock", or
make the loaded maximum a pass/fail bar. It does not change phase 2's role
(T15 `INV-T15-10`); if the measurement lowers `PHASE_TWO_MAX_DETERMINISTIC_TIME`
that is recorded as a dated addendum on that row.

*CORRECTION 2026-10-18 (owner-ruled, INV-T16-12 ADDENDUM (j)): the amendment above
names the CI runner as "2-vCPU". GitHub's assigned runner varies (`cpu_count=2` in
run 39089713674, `cpu_count=4` in run 39111109628, same image). Read every
"2-vCPU" and "2 vCPU" in this ADR as "the runner GitHub assigns, whose size the
reference-load tests print"; the rule is checked on whichever runner CI gets, and
the slower of the machines measured binds.*

*NOTE 2026-10-18 (owner-ruled, INV-T16-12 ADDENDUM (k)): Decision 1 says "phase 2's
limit is unchanged". It is now 0.25 deterministic units (was 1.0), a `src/` constant
of the T15 phase-2 tie-break, which this ADR never owned; the phase-1 cap stays 1.0.
The reason is the margin on the hardest shipped cycle under the reference load, not a
change to this ADR's rule. "What this record does NOT license" still holds.*
