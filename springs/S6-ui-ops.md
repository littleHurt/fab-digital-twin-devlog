# Spring 6 · UI / Ops

**Tasks:** dashboard · scenario comparison · Helm packaging and health probes · Netdata demo
**Period:** 2026-12-15 to 2027-01-01 · **Closing merge in the private repository:**
`3a4aae8`

## Goal
Let a person see a run and compare two, and make the one Docker image something that can
be deployed and watched, without any of it changing how the simulation behaves.

## What was built
- **Dashboard** (NiceGUI): six pages (overview, dispatch timeline, equipment availability,
  scenario compare, Fab Copilot chat, AI development journal). It reads only; the one
  write is the Copilot's journal row, through the single write pipeline.
- **Scenario comparison** over DuckDB: every claim in its notes is computed from the two
  runs' own rows and has a test with a constructed case where the claim must fail.
  Nothing is stored and no run is started.
- **Deployment**: the image serves by default; a Helm chart runs it on a single volume
  with three probes, resource limits and confinement settings; the chart is also
  exercised in CI on a `kind` cluster.
- **Netdata demo**: an opt-in DaemonSet, off by default, with a mounted configuration, no
  Kubernetes token and no Service. It ships because it could not read the application's
  data or environment on the paths tried.

## Between two tasks: a toolchain move
Before the last task the project moved to Python 3.14.11, uv 0.13.15, the newest
compatible libraries and a newer Debian base image, as one recorded decision. The owner's
grounds were information security and how long the result stays current; the record does
not claim a failing test or a reachable advisory forced it.

## What this does not show
- **The comparison does not demonstrate that the planner or the reactive override helps**
  at the shipped loads: few dispatch decisions have more than one candidate.
- **Still no live answer from an AI provider.**
- **No real browser test yet**, including how untrusted text is rendered, and no test
  shows that the served dashboard reads the volume it was given.
- **Cluster results come from one Docker Desktop node (x86_64)** and CI's `kind`. Nothing
  was measured on arm64 or a real node. Some confinement settings could not be made to
  fail on the local cluster and are listed as not demonstrated.
- **The Netdata connection result is narrow:** three minutes after a restart on one
  cluster; the only destination tried was the cloud metadata address, and it was refused.
  The very first start was not captured. Its dashboard is closed source, and a viewer's
  browser may load it from the vendor.

## What went wrong, and how it was caught
- **A fix with no test.** A guard against a stale answer on the compare page was added
  during review; all ten page tests stayed green with it replaced by `if True`. A race
  test now goes red.
- **A run left "running" while the log said otherwise.** CI found it. Raising the stop
  signal at every instruction showed the status update was lost at 71 of 4,865 positions
  and in 1,078 pairs of signals.
- **"Rollout succeeded" for a pod that had not started.** Without a readiness probe the
  new pod counted as available before a crashing command exited; a test now waits for the
  state it means.
- **A measurement whose control failed.** Sampling the pod's connection table showed no
  connection; a deliberate request did not show up either. The result was discarded and a
  packet capture made instead. That capture reversed an earlier ruling, which only the
  independent review noticed; an approval request must now name any ruling it goes
  against.
- **A seam test that could not see the fault.** With the dashboard pointed at a missing
  database the end-to-end test still passed, because the pages load their data after they
  are served. The claim was narrowed and the gap handed to the next Spring.
- **A library with telemetry on by default.** `onnxruntime`, which runs the retrieval and
  anomaly models, ships that way. A warning in a pod log brought it up; the same warning had
  been seen in the previous Spring and left undecided. Switching it off in the image was not
  enough, because the tool server the Copilot starts as a child process receives only a few
  environment variables, so the code now switches it off itself. No outbound connection was
  observed before or after; the switch is checked by the library's warning, not by watching
  traffic.

## Keeping the project healthy
- A Spring-end security check of packages, toolchain and environment, recorded also when
  nothing is found.
- CI minutes are now treated as a monthly budget, after one run could not start.

## Evidence
| Task | Closed | Tests passed at close | Coverage |
|---|---|---|---|
| Dashboard | 2026-12-20 | 3165, 1 deselected, 0 skipped | 100.00% (8225 statements, 1662 branches), two separate runs |
| Scenario comparison | 2026-12-22 | 3303, 1 deselected, 0 skipped | 100.00% (8865 statements, 1818 branches), two separate runs |
| Helm packaging and probes | 2026-12-27 | 3421, 7 deselected, 0 skipped | 100.00% (9230 statements, 1860 branches), two runs made before a last library upgrade and a signal-handling fix; not re-measured |
| Toolchain move | 2026-12-28 | 3424, 7 deselected, 0 skipped | 100.00% (8844 statements, 1854 branches) |
| Netdata demo | 2027-01-01 | 3448, 16 deselected, 0 skipped | 100.00% (8844 statements, 1854 branches), two separate runs |
| CI on the last task's branch | 2027-01-01 | unit 2061, security 21, integration 1282 (1 deselected), acceptance 84 (15 deselected), cluster 6 and 9; 0 skipped | not measured in CI |

Dates are the dates each task was merged into the private repository's main branch.
Deselected tests are mainly those that need a running cluster. Test counts are the figures
recorded in its development journal at each task's close.
