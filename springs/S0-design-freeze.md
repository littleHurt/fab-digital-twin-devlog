# Spring 0 · Design freeze

**Closed:** 2026-06-28 · **Private repository:** not yet created (the work was
specification only)

## Goal
Fix what the project is, and what it is not, before writing any code: positioning,
architecture, the dispatch-priority rule, the directory layout, a set of numbered
design-freeze clauses, and an execution plan split into Springs and tasks.

## What was produced
- A main design document and its attachments, frozen on 2026-06-28. "Frozen" means
  changeable only through a formal decision record and the owner's ruling, never as a
  side effect of other work.
- A four-tier dispatch precedence that is the core of the design (see the
  [execution plan](../extracts/docs/main-section-10-execution-plan.md) and the
  [system overview](../extracts/docs/system_overview_diagrams-sections-0-4.md)).
- The execution plan, published here. The plan was later amended twice by decision
  record, each time inserting a task that no existing task owned (a container
  hardening task in Spring 1, a run-assembly task in Spring 3).

## What went wrong, and what it taught
Twenty-one sessions of specification work were closed before the repository had any
source code or any test. The only way the project could validate itself was to compare
one document with another. That loop eventually produced more problems than it solved:
its last three rounds yielded 16 findings, of which 15 had been created by the review
work itself. The owner closed the loop. The rule that replaced it is the central
discipline of the later Springs: **validate by execution, not by comparing
documents.** A claim that can be tested is made into an assertion; a limitation
written in a comment is treated as text nobody runs.

## Evidence
- Freeze date and the final-form execution plan: see the table in the
  [README](../README.md) and the [plan](../extracts/docs/main-section-10-execution-plan.md).
- The governance rules that came out of this stage:
  [governance/README.md](../governance/README.md).
