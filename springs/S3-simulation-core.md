# Spring 3 · Simulation core

**Tasks:** event bus and domain events · process-time model and FIFO dispatch ·
equipment agents and downtime handling · lot and wafer agents · run assembly and the
first full-flow execution (inserted later) · writers
**Period:** 2026-08-16 to 2026-09-09 · **Closing merge in the private repository:** `3ca1b19`

## Goal
Make the fab move: lots released from orders traverse a re-entrant flow across
equipment, every state change is a domain event, and writers persist those events to
SQLite, so that a full run can be checked against domain invariants instead of
against a counter.

## What was built
- **Event bus** with a fixed event vocabulary and two dispatch tiers, so an auxiliary
  subscriber can never stop a core one. The simulation library's environment is
  constructed in exactly one place, enforced by a guard.
- **Process-time model**: a lognormal draw around a nominal time, drawn from a named
  random substream; machine speed applies in exactly one place in the whole project.
- **Equipment**: a run-scoped registry that owns state and admission, an agent that
  admits up to a machine's capacity, and a downtime driver per machine.
- **Lots and wafers**: a lot agent that walks a routing table by position (never by
  counting step numbers), and factories that create lots and wafers.
- **Run assembly**: orders arrive as a Poisson stream, each releasing one lot, and a
  run lifecycle with a stopping horizon. This was the first execution of the whole
  flow, and it ran four domain invariants against real runs: conservation of lots,
  X-factor, a work-in-process stability check, and traversal completeness.
- **Writers**: four writers (history, completion state, snapshots, downtime) that
  turn events into rows, each with a declared payload contract and a check that no
  declared field is silently dropped.

## Decisions worth reading
- **A task was inserted into the plan** (by a formal decision record) when the lot
  release, run lifecycle and first full execution had no owner, and four of the
  eight planned writers had no producer until a later Spring. The writers task was
  narrowed to the four that can be tested now.
- Open-loop lot release (no WIP cap) is kept on purpose: a cap would bound WIP by
  construction and let the stability check pass without exercising the instability a
  re-entrant network can show even with every station under full load.
- Capacity is not "one lot at a time": the equipment agent admits lots up to the
  machine's declared capacity, which the seeded fab (all capacities 1) could never
  have exercised.

## What went wrong, and how it was caught
- **An arithmetic bug invisible to 698 passing tests and full coverage.** A speed
  factor was applied on both sides of a utilisation ratio, so a station twice as fast
  reported a quarter of its load instead of half, understating risk in exactly the
  direction that would let an unsound fab pass. Every seeded factor was 1.0, and
  1² = 1. Only a constructed fixture with a non-unit value could tell the formulas
  apart, and even that fixture's expected value was wrong until an independent review
  re-derived it by hand.
- **A recovered machine with queued work never resumed dispatch**, because waking the
  agent was the caller's job and one of three call sites had not been wired. The fix
  moved the responsibility into the one class that knows all three triggers. A second
  review then found a fourth route to the same starvation: registering the listener
  after work had already been queued.
- **A guard that checked the wrong thing.** A test asserted that a module was never
  imported by reading the interpreter's import table, but the test runner imports every
  test module before running any test, so the check answered a different question.
  Found by a third review; the fix runs the check in a fresh subprocess.
- **Coverage varied between identical runs** (99.94% and 100.00% on the same tree,
  reproduced several times). It is recorded as an unexplained measurement, and the
  rule became: run the full measurement twice and read the best as the figure.
- Three independent reviews were run on the run-assembly task and two on the writers
  task; in this Spring and the next, a high-severity defect was often found only in a
  later round, after the earlier fixes had been reported done.

## Evidence
| Task | Closed | Tests passed at close | Coverage |
|---|---|---|---|
| Event bus | 2026-08-16 | 658 | 100.00% |
| Process time + FIFO | 2026-08-18 | 698 | 100.00% |
| Equipment agent | 2026-08-20 | 781 | 100.00% |
| Lot agents | 2026-08-30 | 898 | 100.00% |
| Run assembly (after 3 review rounds) | 2026-09-06 | 1051 | 100.00% (2461 statements, 444 branches) |
| Writers (after 2 review rounds) | 2026-09-09 | 1094 | 100.00% (2645 statements, 464 branches) |

Dates are the dates each task was merged into the private repository's main branch.
Test counts are the figures recorded in its development journal at each task's close.
