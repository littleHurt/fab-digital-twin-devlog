# Spring 1 · Foundation

**Tasks:** repository scaffold · container and base config · container hardening
(inserted later) · config loader · randomness, ID and logging primitives
**Period:** 2026-08-01 to 2026-08-08 · **Closing merge in the private repository:** `7660e3a`

## Goal
Give the project executable feedback. Until now it could only check itself by comparing
documents; this Spring builds the lint, type and test contract, a reproducible image,
a configuration loader that cannot be tricked by the working directory, and the three
cross-cutting primitives every later task depends on.

## What was built
- **Scaffold and CI.** Ten empty sub-packages matching the design's directory layout,
  strict type checking, an explicit lint rule set, and four CI stages. The first
  commit already carried 57 tests and a generator that keeps a machine-readable
  interface ledger of every published symbol.
- **Container.** A digest-pinned, CPU-only, multi-architecture-ready image, a local
  Compose bring-up whose volume shape rehearses the later Kubernetes volume, and a
  non-root user.
- **Container hardening** (a task the original plan lacked; inserted by a formal
  decision record). A named volume replaces a bind mount that would have been created
  root-owned and shadowed the image's writable directory, and the image now carries
  readable build provenance.
- **Config loader.** An immutable configuration object with eleven validation rules,
  plus a single path-resolution primitive that never consults the working directory.
- **Primitives.** A name-addressed random engine (the same seed and substream name
  always give the same stream, regardless of allocation order), run and entity IDs
  that are unique by construction, and a logger that can never stop a run.

## Decisions worth reading
- Configuration is baked into the image, not delivered only by a Compose bind mount,
  because a Kubernetes Pod has no bind mount. The first recommendation was the bind
  mount; measuring it against "the finished system must run" overturned it.
- The Spring's four goals (accumulated result serves later tasks; the whole must
  run; executability is the verdict; say so when a goal is unreachable) were written
  down in this Spring, after they had governed several decisions without existing
  anywhere but a conversation.

## What went wrong, and how it was caught
- **The image built, but did not run.** A static review of the container definition,
  including an independent reviewer agent, found nothing. The first real CI build
  failed: 26 of 27 acceptance tests passed, and the one that ran the console script
  failed because the project had been installed as a link back to the source
  directory, and the runtime stage did not copy the source. Only building and running
  the image found it.
- **A mutation check that lied.** Consecutive mutations each removed the same number of
  characters, so Python's bytecode cache (validated by file size and a one-second
  timestamp) served the previous mutation's code, and "surviving" mutants flapped
  between runs. The fix, and the rule to purge caches per run, is recorded.
- **A real hole in a validation rule.** A relative path compared as outside the data
  directory while being inside it at runtime, because the container's working
  directory differs. An independent reviewer found it.
- **The owner's refusal of two checkpoints** during the randomness work was recorded as
  the most valuable event of that task: a question raised without an executed result
  has not yet been thought through. Re-deriving them under "run something first"
  dissolved one entirely and showed the other was already answered.
- **A known vulnerability that no lockfile action could fix** was recorded rather than
  worked around, together with every avenue tried.

## Evidence
| Task | Closed | Tests passed at close | Coverage |
|---|---|---|---|
| Scaffold | 2026-08-01 | 57 | — |
| Container | 2026-08-02 | 94 (5 skipped without a Docker daemon) | — |
| Config loader | 2026-08-05 | 159 (6 skipped) | 99.07% |
| Primitives | 2026-08-06 | 227 (6 skipped) | 99.49% |
| Container hardening | 2026-08-08 | 288, 0 skipped (Docker daemon reachable) | 99.57%* |

\* Measured on the suite without the Docker-marked tests. Coverage is a ratchet
(it may not regress), not a target; see the [governance summary](../governance/README.md).
Dates are the dates each task was merged into the private repository's main branch.
Test counts are the figures recorded in its development journal at each task's close.
