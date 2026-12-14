# Spring 5 · Analytics / AI

**Tasks:** end-of-run ETL · RAG embeddings · MCP tools · Fab Copilot · equipment anomaly
model
**Period:** 2026-11-02 to 2026-12-14 · **Closing merges in the private repository:**
`3b7d5a0` (last task), `57eddee` (review of the whole Spring)

## Goal
Turn a finished run into numbers that can be queried and explained, and put an AI layer
on top that can only read, must cite what it actually received, and can be switched off
without touching the simulation.

## What was built
- **End-of-run ETL**: SQLite to Parquet to DuckDB, ten KPIs, an evidence manifest per
  run, and a retention pass.
- **Retrieval over the design documents**: a static index built inside the image with a
  local embedding model, no network at run time, and an evaluation gate that runs on
  every CI run against a recorded baseline.
- **Six read-only tools** over MCP. Read-only is enforced by the database engines
  themselves (a SQLite authorizer on every read connection, external access off on every
  read-only DuckDB open), and a failure is never turned into an empty result.
- **Fab Copilot**: an agent whose answer must be backed by evidence it received from a
  tool; refusals and degraded outcomes are named values, and every executed question
  leaves one journal row.
- **Equipment anomaly detector**: an offline-trained, frozen ONNX model that raises an
  observation-only trigger. Nothing acts on it, and the same seed with detection off and
  on produces an identical dispatch sequence.

## What this does not show
- **No live answer from an AI provider has been obtained.** The agent is tested with
  test doubles; the one real call was refused with an authentication error, which
  exercised the degraded path and nothing else.
- **The anomaly model does not beat simple baselines.** On held-out seeds (745 positive
  rows) it flags one evaluated row, which is not a positive one: F1 0.000, against
  0.000, 0.022, 0.153 and 0.346 for four rules of one or two conditions. The threshold
  first specified flagged nothing at all. What the task demonstrates is the mechanism; a
  trigger means "unusual", not "about to fail".
- **Retrieval quality is modest.** For 10 of 36 answerable evaluation queries, no correct
  file is in the top ten results, and the similarity score does not separate those cases.
- Nothing was measured on arm64.

## What went wrong, and how it was caught
- **A label tested against a placebo.** The disturbance window after a breakdown had a
  positive row in 33.1% of real windows and in 31.3% of windows placed where nothing had
  failed. The signal the model was asked to learn is barely there, which was measured
  before the model was judged.
- **A review loop that fed itself.** Four review rounds went into one guard: the first
  found a real defect, the next three found gaps only in instruments the loop had added.
  A rule now classes each finding (shipped defect, instrument precision, wording) before
  any fix is chosen.
- **Tests that could not fail.** Mutating the code showed a limit compared with itself
  and two secret-leak checks that held whatever the code did.
- **A child process outliving its owner.** The tool server stayed alive after the agent's
  own cleanup in a long-lived event loop. A scan made after the loop closed hid it,
  because closing the loop killed the child.
- **A clock that runs backwards.** The development machine's wall clock stepped back by
  up to 1.08 s, so a test that called the first-created run "oldest" failed on a
  different case each time.
- **An ignore file that only looked like the other one** (found by the review of the
  whole Spring). `.env` in `.dockerignore` matches the top directory only, unlike in
  `.gitignore`, so an ignored file in a subdirectory would have entered the image. The
  existing guard compared the two files' lines as text and stayed green. The fix is
  checked by building a context, not by reading the files.

## Keeping the project healthy
- The same review split CI, whose single job had passed one hour, into three parallel
  jobs (about 33 minutes), and removed a second image build caused by host bytecode in
  the build context.
- Spring ends now carry a security check of packages, toolchain and environment,
  recorded also when nothing is found. The first one found new advisories with no fix
  yet in a library no code imports so far; they were accepted with a task by which they
  must be looked at again.

## Evidence
| Task | Closed | Tests passed at close | Coverage |
|---|---|---|---|
| End-of-run ETL | 2026-11-09 | 1963 | 100.00% (4960 statements, 964 branches) |
| RAG embeddings | 2026-11-19 | 2237, 0 skipped | 100.00% (5569 statements), not re-measured after the last review fixes |
| MCP tools | 2026-12-02 | 2616 in CI, 0 skipped | 100.00% (6182 statements, 1172 branches); 28 container tests skipped in that run and passed separately |
| Fab Copilot | 2026-12-06 | 2845, 0 skipped | 100.00% (6858 statements, 1342 branches), two separate runs |
| Anomaly model | 2026-12-13 | 3022, 0 skipped | 100.00% (7400 statements, 1478 branches), two separate runs |
| Review of the whole Spring | 2026-12-14 | 3029 in CI, 1 deselected, 0 skipped | not measured; no source code changed |

Dates are the dates each task was merged into the private repository's main branch.
Test counts are the figures recorded in its development journal at each task's close.
