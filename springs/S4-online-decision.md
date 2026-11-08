# Spring 4 · Online decision

**Tasks:** priority resolver · daily CP-SAT planner · downtime model · GA/PSO reactive
strategy · hot-lot injection
**Period:** 2026-09-20 to 2026-11-01 · **Closing merge in the private repository:** `0f168c1`

## Goal
Decide which lot an idle machine takes next, explainably. The design's four-tier
precedence now has a real producer for every tier, and a full run shows all four
dispatch sources.

## What was built
- **Priority resolver and its decision log**: tier by tier, with every decision
  recorded with its source. One writer owns both setting and clearing a reactive
  override, so a stale override cannot linger on a lot.
- **Daily planner** on OR-Tools CP-SAT: a two-phase solve, every phase's stop reason
  recorded, with a model audit written per cycle.
- **Downtime model**: exponential breakdowns on the calendar clock plus a fixed
  preventive-maintenance calendar; the planner treats each as a fixed block.
- **Reactive strategy**: a self-written GA and PSO (see below), time-bounded and
  seeded from a named substream.
- **Hot lots** as a flag on released demand, so comparing a run with hot lots to the
  same run without them holds the load fixed.

## Decisions worth reading
- [Retiring a scenario-comparison library](../extracts/docs/adr/ADR-025-retire-taipy-core.md)
  and [replacing a metaheuristic library with a self-written GA/PSO](../extracts/docs/adr/ADR-030-self-written-ga-pso-replaces-mealpy-deferred-to-t17.md)
  both removed dependencies on measured evidence. The second removed ten packages from
  the lock when it was executed in this Spring.
- [Making the planner's first phase deterministic](../extracts/docs/adr/ADR-039-planner-phase-one-deterministic-time-limit.md):
  a wall-clock stop makes the result depend on machine speed.
- At the close of every task the lockfile is scanned for known advisories, and any
  acceptance of a residual advisory is written down with a task by which it is due.
  An early scan of the whole lock had found 13 of 141 packages with advisories where
  an earlier count had said two; after the upgrade, the open Dependabot alerts fell
  from 89 to 1, the accepted one.

## What went wrong, and how it was caught
- **A multi-phase solve that reports one phase's status hides the other's failure.**
  The planner stored the first phase's status, which was optimal in 0.01 s every time,
  while the tie-break phase ran to the whole 10-second budget on every stressed cycle.
  Found only by reading the recorded solve times.
- **A load defined by the machine's core count is a different load on each machine.**
  The load test saturated every core, which slowed the solver 1.1× on the 16-core
  workstation it was calibrated on and 2.7× on the 2-vCPU CI runner. The repair pins
  the solver and one busy process to the same core, and fails the test if the load did
  not slow the solver by at least 1.3×.
- **A "this guard now catches it" claim failed its own probe.** A fix to an alias-aware
  AST guard passed its own tests and still missed three more spellings that a
  two-minute probe found.
- **A belief that measurement overturned.** Earlier notes said hot lots make lots late
  and push the planner to its limit. On the real injector, the hot lots' own tardiness
  was zero in both hot-lot runs, and it was the breakdown-bearing runs that loaded the
  planner. The original sentences are kept, with the correction beneath them.
- **A thin margin was recorded, not hidden.** The slowest loaded planner cycle reads
  about 90% of the 7-second rule on CI (median of three runs); nothing was loosened.
- The priority resolver task needed three independent review rounds and then an
  owner-directed reconsideration of two of its own round-three decisions.

## Evidence
| Task | Closed | Tests passed at close | Coverage |
|---|---|---|---|
| Priority resolver | 2026-09-22 | 1180 | 100.00% (2773 statements) |
| Daily planner | 2026-10-06 | 1373 | — |
| Downtime model | 2026-10-20 | 1570 | 100.00% (3666 statements, 718 branches) |
| GA/PSO strategy | 2026-10-26 | 1674 | 100.00% (4081 statements, 836 branches) |
| Hot lots | 2026-11-01 | 1728, 0 skipped | 100.00% (4129 statements, 844 branches), two separate runs |

Dates are the dates each task was merged into the private repository's main branch.
Test counts are the figures recorded in its development journal at each task's close. A dash means the journal records no figure I re-verified for this summary.
