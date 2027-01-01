# What the simulation deliberately leaves out

> A plain-language summary, written for this repository, of the project's
> modelling-assumptions register. The register itself records each item with the
> schema evidence, the measurement and the task that owns it; those details can be
> shown on request.

Every simulation is a simplification. What matters is that each simplification is a
**decision**, recorded with its reason and with the direction in which it biases the
numbers, so that a reviewer who asks "why doesn't your model do X?" gets an answer
instead of a silence. The project keeps that record as a register and updates it in
the same change that introduces a new simplification.

## 1. Fab features that are not modelled

| Left out | Why | How it biases the results |
|---|---|---|
| **Batch tools** (furnaces that process several lots at once) | Batch-formation policy is a scheduling problem of its own. | Work-in-process and queue lengths are likely **lower** than in a real fab. |
| **Setup / changeover time** between recipes | It multiplies the state the dispatcher must reason about. | Cycle time is **understated**, and the benefit of running same-recipe lots together cannot appear. |
| **Transport between stations** | Material-handling simulation is a separate discipline. | Cycle time is **understated** by the travel component. |
| **Yield loss and scrap** | Needs loss-rate data per step and a policy for scrapped wafers. | No yield figure is reported at all. |
| **Rework loops** | Needs an inspection model; same missing quality layer as yield. | Cycle time and throughput are somewhat **optimistic**, the opposite direction from the three rows above. |
| **Lot size affecting process time** | Only one lot size exists in the modelled fab. | No bias today; equal durations are not a claim that lot size never matters. |
| **Release control** (WIP caps and similar) | No planned task builds it, and a WIP cap would make the stability check pass trivially. | Lots are released as orders arrive; due dates use a declared factor of twice the total process time, not a due-date policy. |
| **A reaction to an equipment anomaly signal** | The detector is observation-only by design: it records a trigger, and no dispatch, planning or maintenance step reads it. An unsupervised score carries no recovery time and is not a failure. | Run results are the same with detection on or off; no benefit from early warning can appear. |
| **Labour, shifts, materials, order-fulfilment status, wafer-level tracking** | No part of the system consumes them. | None. The data tables exist for completeness; nothing reads them, and the register says so. |

## 2. How the fab's shape is constrained

- **One process flow for every product.** Every lot follows the same six-step route,
  and that route revisits the lithography station. Revisiting matters because
  queueing theory shows a re-entrant line can become unstable even when no single
  station is overloaded. The degree of revisiting is measured and tested, so the
  route cannot be quietly flattened.
- **Customer tiers exist but have no effect.** They are kept so the data stays
  realistic. Giving a tier a meaning (a tighter due date, a higher priority) would be
  a design decision, and none has been made.
- **Planning sees a station, execution sees each machine.** A load screen before the
  run treats a station as one pooled queue. During the run each machine has its own
  queue, so queueing can come out higher than the screen predicts. Lots already queued
  at a machine that breaks down wait for it rather than moving to a sibling. Measured
  cost: roughly 4-8% of queued lots are stranded this way, and an idle sibling
  machine is available at the same moment in only 0.5-0.7% of cases.

## 3. Equipment downtime

- **Breakdowns** follow the calendar clock, not machine busy time, so a machine's
  breakdown history is the same in every scenario of one fab. That lets a comparison
  between dispatch strategies stay fair. A breakdown never interrupts the lot already
  in process: the machine only stops taking new work. The congestion formula used for
  screening therefore over-predicts slightly. Measured: +11% to +34%, depending on
  load.
- **Preventive maintenance** follows a fixed, staggered calendar, identical in every
  scenario. Its capacity cost is modelled. Its reliability benefit is not, because the
  failure model has no memory, so maintenance cannot make a machine fail less. A
  maintenance window that a breakdown cuts short is recorded as ending early. One
  that falls due while the machine is broken is skipped.
- **Breakdowns can be switched off** per scenario. The run's own result then says so,
  so that a run without breakdowns is never mistaken for a perfectly reliable fab.

## 4. Hot lots

A hot lot is a **flag on a lot that would have been released anyway**, not extra
demand. With the flag, a scenario with hot lots and the same scenario without them
release identical lots at identical times, so the comparison isolates the effect of
the hot lots. The share of hot lots is a declared value: no admissible published
source gives one.

## 5. Values the database allows but the model never produces

The schema was designed before the model and allows more than the model uses: a
SCRAPPED lot status, a Weibull failure law, calibration and qualification downtime,
an EXPEDITE priority class. Each one is listed in the register as "not produced, by
design", together with what would have to be built to produce it. **The risk this
guards against is the opposite of the usual one:** a reviewer seeing SCRAPPED in the
schema could believe yield is modelled.

The same applies to the daily planner's solver outcomes. "Infeasible" cannot happen,
by construction of the model. "No solution found in time" does not happen at the
shipped loads, but it was measured to happen under deliberate overload. In that case
the previous plan keeps steering dispatch.

## Further reading (public sources cited by the register)

- IEEE, *International Roadmap for Devices and Systems*, 2024 edition, Yield
  Enhancement chapter: yield is a first-order topic of its own.
- Uzsoy, R., Lee, C.-Y., and Martin-Vega, L. A. (1994). "A review of production
  planning and scheduling models in the semiconductor industry, Part II: shop-floor
  control." *IIE Transactions* 26(5), 44-55. Rework is a real shop-floor control
  topic in its own right.
