# Selected architecture decision records

The private repository holds about forty ADRs. These three are published because each shows a decision taken on measured evidence and recorded before the code that depends on it.

## [ADR-025-retire-taipy-core](ADR-025-retire-taipy-core.md)

Removing a dependency the frozen design had chosen, on measured evidence: a 24-package subtree (an AWS SDK among it) went, the lock moved from 182 to 151 packages and open CVEs from 4 to 1. Shows that a frozen decision is changed by a formal record with numbers, not quietly in code.

## [ADR-030-self-written-ga-pso-replaces-mealpy-deferred-to-t17](ADR-030-self-written-ga-pso-replaces-mealpy-deferred-to-t17.md)

Replacing a metaheuristic library with a small self-written GA/PSO after measuring three alternatives against reproducibility (a seedable random stream) and dependency weight, and deferring the work to the task that needed it instead of doing it early.

## [ADR-039-planner-phase-one-deterministic-time-limit](ADR-039-planner-phase-one-deterministic-time-limit.md)

Making a time-bounded CP-SAT solve deterministic, and calibrating a load test so that it means the same on a 2-vCPU CI runner as on a 16-core workstation; amended in place when CI measurements disproved the first calibration.
