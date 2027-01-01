> **Excerpt** from the private repository `fab-digital-twin`, file `docs/adr/ADR-030-self-written-ga-pso-replaces-mealpy-deferred-to-t17.md`, at commit `3a4aae81dfb9` (2027-01-01).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

# ADR-030: `mealpy` is replaced by a self-written GA/PSO — execution deferred to T17

```yaml
status: Accepted
date: 2026-08-11
main_doc_version: v20260628-1454
related_fdf: [FDF-29]
supersedes: null
amends: null
```

## Context

`mealpy` is FDF-29's frozen choice for the reactive-override GA/PSO strategy
(locked by ADR-008, which this ADR does **not** supersede — ADR-008's decision
"lock to GA and PSO, no dynamic algorithm-switching framework" stands; only
the library providing GA/PSO changes). `mealpy` is currently a real,
installed, out-of-scope-to-remove-today dependency: `pyproject.toml`
pins `mealpy>=3.0`, `uv.lock` resolves `mealpy==3.0.3`, and it is cited by
name in FDF-29's own clause text, `README.md`, and
`error_handling_and_fallbacks.md`'s `mealpy_timeout` case. **This ADR records
a ruling, not a completed migration** — nothing described below has been
executed against the frozen surface yet.

Two problems, evaluated together during the 2026-08-11 pre-T08 remediation
pass:

1. **`mealpy`'s exclusive dependency subtree is 290 MB — 33% of an 867 MB
   venv** (measured 2026-08-08 by reachability-set difference over
   `uv.lock`; 14 packages exist only because of `mealpy`: `opfunu` 105 MB,
   `scipy` 113 MB, `matplotlib`, `fontTools`, `pillow`, `kiwisolver`,
   `contourpy`, `pyparsing`, `requests`, `urllib3`, `charset-normalizer`,
   `cycler`, `mealpy` itself).
2. **`mealpy` is the sole source of the project's `numpy<=1.26.0` cap.**
   `pyproject.toml:24`'s own comment records this: `"Reactive override —
   GA/PSO. Caps numpy at <=1.26.0."` The cap is a real constraint on any
   future task wanting a newer numpy for array work (plausibly T20, whose
   `onnxruntime` embedding output is a numpy array).

Three library replacements were evaluated in a throwaway venv — not assumed,
measured:

- **`scikit-opt` 0.6.6 — DISQUALIFIED.** `GA.__init__` and `PSO.__init__`
  carry no `seed` parameter; reproducibility would require seeding numpy's
  GLOBAL RNG, which violates FDF-17's implementation constraint,
  `tests/unit/test_no_bare_randomness.py`'s src-wide ban, and INV-T04-14
  ("never ambient") simultaneously. Last released 2022-01-14.
- **`Optuna` 4.9.0 — DISQUALIFIED.** Its sampler list has **no PSO sampler at
  all** — a hard conflict with `CFG-004`'s `GA|PSO` enum and FDF-29 — and it
  reintroduces `sqlalchemy` + `alembic` + `greenlet`, the exact dependency
  family ADR-025 removed on measured grounds.
- **`NiaPy` 2.7.0 — technically viable, not chosen.** GA and PSO both
  present; a per-instance `seed=` kwarg that accepts
  `RandomEngine.derived_seed(...)` directly (probed with a real 31-bit
  derived value, reproducible); no numpy upper bound. But it hard-requires
  `openpyxl` + `matplotlib` + `pillow`, and `openpyxl` is a package ADR-025
  named for removal elsewhere in this same dependency tree — trading one
  weight problem for another.

## Decision

**Replace `mealpy` with a self-written GA and a self-written PSO.** Population
30 / iterations 50 over `reactive_override_seq`'s 1-based ranking is a small
permutation problem; each algorithm is roughly 60–100 lines of pure Python.
Zero marginal dependency weight, no numpy upper bound at all, and it plugs
into `RandomEngine.stream(Substream.METAHEURISTIC)` — a stdlib
`random.Random` — with no adapter, the same property INV-T04-02 already
established for salabim. FDF-17's guard needs no exemption for it. Consistent
with `ATT-P2-004 interview_message`: "This project is not a tool-stacking
exercise; it is an architecture tradeoff showcase."

**Execution is deferred to T17**, and this is a deliberate, gated decision,
not an oversight — walked against CLAUDE.md's G5 licence:

1. **DEMONSTRATED, not asserted.** The dependency weight is measured (above).
   The numpy-cap conflict has **not** fired: `uv lock --check` resolves clean
   today, re-confirmed 2026-08-11. Only the weight side of condition 1 is
   satisfied; the conflict side is not yet real.
2. **MEASURED cost asymmetry.** `grep` across `src/`, `tests/`, `scripts/`
   finds **zero** functional imports of `mealpy` (five docstring mentions
   only, re-confirmed 2026-08-11), so today's replacement cost is one ADR
   (this one) plus a handful of document edits and a re-lock. At T17 the
   cost is the same set of edits plus the actual algorithm implementation,
   which has to be written at T17 regardless of when the library swap
   happens.
3. **RISING, not flat — this is why it waits.** Nothing between T05 and T16
   imports `mealpy`, so replacing it today costs exactly what replacing it
   at T17 costs: the cost is **flat**, and CLAUDE.md's G5 gate requires a
   rising cost to justify acting early. Flat cost is what task boundaries
   are for.

   **The one argument that could have overturned this was tested and
   closed:** removing `mealpy` now would free the numpy *version* while
   `test_no_bare_randomness.py`'s `RANDOMNESS_EXEMPTIONS` guard still blocks
   numpy's *use* project-wide (see "Related, not superseded" below) — so the
   flexibility an early removal claims to buy does not exist until that
   separate guard is also addressed. Doing the swap at T17 additionally
   frees numpy's version *before* T19 (ETL) and T20 (`onnxruntime`) are
   written, which is the useful direction for both.

## Consequences

**Until T17 lands this ADR's decision, nothing changes.** `mealpy>=3.0` stays
pinned, FDF-29's clause text is unchanged, and no re-lock happens as a side
effect of this ADR. T17's own diff is the amendment; it:

- Removes `mealpy` from `pyproject.toml` and re-locks (`uv lock`).
- Rewrites FDF-29's clause text (`docs/design-freeze/final_design_freeze.md`)
  from "mealpy algorithms are locked to GA/PSO" to name the self-written
  implementation, keeping ADR-008's "GA and PSO, no dynamic
  algorithm-switching framework" restriction intact.
- Updates `main.md` §0/§1/§2/§9's `mealpy` mentions, `error_handling_and_fallbacks.md`'s
  `mealpy_timeout` case (renamed to whatever T17's own timeout/failure
  vocabulary is), `README.md`, and `pyproject.toml`'s `mealpy.*` mypy
  override (dropped).
- Renames `tests/integration/test_random_engine_consumers.py`'s
  "`mealpy` half" test — it asserts only that a derived seed clears
  `numpy.random.seed`'s `2**32-1` ceiling, an internal project constant, not
  a `mealpy`-specific fact; naming it after `mealpy` is the same
  named-after-an-external-authority defect class CLAUDE.md's Mines section
  already records three other instances of.
- Is the natural point to also narrow `RANDOMNESS_EXEMPTIONS`'s
  whole-module `numpy` ban to an AST-level `np.random.*` call check — see
  `docs/open_structural_findings.md` `OSF-T08-04`, `resolve_by: T17` — since
  T17 is where "numpy is transitive via mealpy" (the guard's own stated
  justification for the over-approximation) stops being true regardless.

**`ATT-P1-006 substream_rules.metaheuristic`, `CFG-004`, and `ATT-P2-008`**
name only "GA" and "PSO" as algorithm labels, never `mealpy` — none of the
three needs to change.

## Alternatives Considered

`scikit-opt`, `Optuna`, `NiaPy` — all evaluated above and rejected on
measured, not stylistic, grounds. Keeping `mealpy` indefinitely was
considered and rejected: the 290 MB weight and the numpy cap are both real,
persistent costs with no offsetting benefit once the project commits to
exactly two named algorithms (ADR-008) rather than `mealpy`'s full
catalogue.

## Evidence / Sources

- `uv.lock` (`mealpy==3.0.3`, `numpy==1.26.0`), 2026-08-11.
- Reachability-set diff over `uv.lock`, 2026-08-08 (14-package, 290 MB
  mealpy-exclusive subtree).
- Throwaway-venv probes of `scikit-opt` 0.6.6, `Optuna` 4.9.0, `NiaPy` 2.7.0,
  2026-08-08 (see `.claude/CLAUDE.md` "Pre-registered for T17" for the
  session record this ADR is the durable copy of).
- `grep -rn "mealpy" --include="*.py" src/ tests/ scripts/` → zero functional
  imports, 2026-08-11.

## Execution record (added 2026-10-25, T17)

The removal half of the Consequences list was executed on `task/T17`, in the
owner's order (rule-level change first, its own commits, before any strategy
code; `docs/task_cards/T17.md` `INV-T17-01`, `-02`, `-04`, `-14`):

- `mealpy` removed from `pyproject.toml` (the dependency, the `mealpy.*` mypy
  override and two comments) and from `uv.lock`: 152 -> 142 packages, exactly the
  ten that were reachable only through it; no package added; no surviving version
  or wheel hash changed; lock header unchanged; numpy stays 1.26.0 (ortools keeps
  it).
- FDF-29's clause text, `main.md` section 0 / 1 / 2 / 9, `final_design_freeze.md`,
  `error_handling_and_fallbacks.md` (`mealpy_timeout` renamed
  `reactive_override_not_applied`), `README.md` and the mealpy-named test docstring
  amended. The `mealpy` URL in `main.md` section 8 and `attachment_index.md` SRC-22
  stay as FROZEN CITATION RECORDS (the ADR-025 / SRC-16 precedent).
- `OSF-T08-04` was re-pointed from T17 to T20 (`INV-T17-04`): numpy remains
  available through `ortools`, so the whole-module ban still costs nothing; only
  its "transitive via mealpy" attribution became false and was corrected.
- Not done here, owned by the same task: the self-written GA/PSO itself.
- CORRECTED 2026-10-25 (same day, `INV-T17-15`): the sentence above that numpy "stays
  1.26.0" described the mealpy-removal commit only. The option-D re-lock moved numpy
  to 2.5.4 (ortools 9.14 accepts it); the conclusion (nothing under `src/` imports
  numpy, the whole-module ban costs nothing) is unchanged.
- Which GA / PSO variant, 2026-10-25 (owner-ruled, `INV-T17-11` ADDENDUM): no paper
  or variant is cited and none is to be hunted. The self-written algorithms are the
  standard families (permutation GA, order crossover, swap mutation, elitism;
  random-key PSO with constriction coefficients) with declared constants. What
  this ADR decided - and what the project keeps - is a heuristic search as the
  means of the dynamic decision, not a particular state-of-the-art algorithm.
