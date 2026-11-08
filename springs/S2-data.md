# Spring 2 · Data

**Tasks:** SQLite schema (core tables) · decision and analytics tables · single write
pipeline · static-fab seed generator
**Period:** 2026-08-08 to 2026-08-16 · **Closing merge in the private repository:** `8b52808`

## Goal
Build the persistence layer: a 31-table schema applied by a migration runner, a single
write path that nothing can bypass, and a seed generator that populates a fab whose
numbers are defensible rather than merely present.

## What was built
- **Migration runner** that applies the core schema and records it, with the database
  directory created at the point it is first needed.
- **The rest of the schema** (decision and analytics tables), with the schema's
  acceptance conditions made executable. The old document-checking scripts were
  demolished once their SQL-executing checks had been rewritten as real tests.
- **One write pipeline.** A connection manager (pragmas, read-only mode, a
  single-writer registry keyed by database path, bounded busy retry, WAL checkpoint)
  and a repository that owns all writes. A guard now fails the build if any module
  outside the database package opens a SQLite connection.
- **A seed generator** for a declared fab: five stations, a six-step re-entrant flow
  that visits the lithography station twice, six scenario configurations, and a
  plausibility report that estimates the bottleneck utilisation and expected queueing
  with sourced formulas rather than a naive one.

## Decisions worth reading
- Read-only is enforced by SQLite itself (an authorizer that decides by the action
  SQLite plans), not by scanning the SQL text. A text scan had let a common-table
  expression that deletes rows, and a pragma, pass.
- A write that conflicts raises by default; ignoring a conflict is an explicit
  opt-in, so a later writer cannot silently drop rows by omission.
- Reproducibility fingerprints hash the loaded schema and the resolved configuration,
  never file bytes, so a checkout with different line endings is not a different
  schema.

## What went wrong, and how it was caught
- **A comment stated behaviour that measures false.** Review found a comment claiming a
  particular database call resets a flag; on the interpreter in use it does not. The
  comment was made honest and the real property pinned with a test.
- **A decision addressed to this task by name sat outside the documents the task was
  told to read** (a note in an ignore file). It was found only when the owner asked
  whether anything was left over. A sweep tool now searches for hand-offs addressed to
  a task by name.
- **A checklist undercounted.** It said two assertions depended on a transient setup
  step; a search found two more inside the container tests, which skip silently when no
  Docker daemon is present. Reported before changing anything.
- **The demolition would have removed five of eight acceptance conditions' only
  executable assertion** had the SQL-executing checks not been rewritten first.
- **A reviewer found a defect introduced by the first fix** of a previous finding.
- **Design targets declared but asserted by nobody.** The seed generator declared
  acceptable bands for utilisation and queueing, but no test checked them; the review
  found seven real issues in total, all fixed in the same session.
- Nine measurements shaped the write pipeline's design before a line was written, and
  three more found defects that code review could not.

## Evidence
| Task | Closed | Tests passed at close | Coverage |
|---|---|---|---|
| Core schema + migration runner | 2026-08-09 | 322, 0 skipped | — |
| Decision / analytics tables | 2026-08-09 | 342, 0 skipped | 99.62% |
| Write pipeline | 2026-08-10 | 425, 0 skipped | — |
| Seed generator | 2026-08-16 | 572, 0 skipped | 99.86% |

Dates are the dates each task was merged into the private repository's main branch.
Test counts are the figures recorded in its development journal at each task's close.
