# How the project is governed

> A condensed summary, written for this repository, of the rules in the private
> repository's instruction file for the AI agent (about 3,800 lines, with the closed history moved to a second file). The rules themselves cite
> internal decision and finding ids that cannot be resolved here, so they are
> summarised rather than excerpted. The original text can be shown on request.
> Task ids (T01 ... T32) refer to the execution plan in
> [`extracts/docs/main-section-10-execution-plan.md`](../extracts/docs/main-section-10-execution-plan.md).

The project is built with an AI coding agent (Claude Code). The owner writes the
rules, rules on every design trade-off, and accepts or rejects each result; the
agent reads, measures, proposes and implements under those rules. Every rule
below exists because the project paid for its absence at least once, and most
carry the story of that cost in the original text.

## 1. Seven goals every decision is measured against

| | Goal | In practice |
|---|---|---|
| G1 | The accumulated result must serve the tasks that come after it. | An option is judged by what it costs the furthest-future task that consumes it, never by what is shortest today. |
| G2 | The finished whole must actually, logically run. | (a) Everything builds and runs on Linux (WSL2); (b) every simulated number must be explainable in semiconductor-fab terms, not by an arbitrary counter; (c) the Docker image must deploy and re-run on another machine. Random draws need not match across machines; same image + seed + config must. |
| G3 | Executability is the verdict, not document comparison. | A limitation written in a docstring is text nobody runs; the same limitation as an assertion fails loudly. A static review of the Dockerfile found nine real issues and missed the one that mattered (an editable install that dangled once the runtime stage dropped the sources); only building and running the image found it. |
| G4 | When every avenue is exhausted, say so. | An unreachable goal is a legitimate finding. Every avenue tried is recorded with its real result. |
| G5 | A defect found out of turn may be fixed out of turn, but only against evidence. | Three conditions, all required: demonstrated (a failing test or a measured output), the cost asymmetry measured, and the cost of deferring it rising rather than flat. The legal form of changing a frozen design is a decision record. |
| G6 | Groundwork for a later task is not implementing it. | Publishing data this task already owns is allowed; building the later task's consumer is not. The test is what the action decides, not when it happens. |
| G7 | The owner's decision attention is budgeted. | When goals conflict, a stated order decides: an existing ruling, then a falsifiable structural risk, then the finished-whole value, then the smallest reversible mechanism, and only then fewer questions to the owner. |

## 2. Validation by execution

- **The document-versus-document review loop is closed.** Its last three rounds
  produced 15 of 16 findings that the review work itself had created. A wording
  inconsistency is corrected once, without a new mechanism.
- **Documents that must stay true are read as data by tests.** Registries of open
  structural findings, hand-off markers and Task Cards are parsed by tests that turn
  CI red when a later task starts without facing a row addressed to it.
- **A guard must prove it can fail.** Every scanning guard carries a synthetic
  violation it must catch, and a check that its scan target is not empty. A green
  result from a guard that scanned nothing reads the same as a real pass.
- **A measured zero needs a positive control.** "The change affected 0 decisions" is
  reported only next to a constructed case where the effect must appear and does.
- **Coverage is a ratchet, measured twice.** The coverage percentage was observed to
  vary on an identical tree, so each close runs the full measured suite twice and
  never reads one green run as the figure.

## 3. Deciding a question the owner must rule on

A seven-step sequence, used whenever a wrong answer would cost more to fix later than
now:

1. **Read** down to something that executes or to literal frozen text, never stopping at
   a paraphrase; run the library rather than trusting its documentation.
2. **Ask whether the question dissolves**: is it already answered by a document or an
   earlier ruling, or is it the shape of a trap already stepped on? An existing ruling
   closes the question.
3. **Three options**, each traced to the finished system running on another machine.
4. **Read again, then widen**: the code and documents most coupled to the question,
   then two more options.
5. **Choose**: greatest benefit to the finished system, then the smallest reversal cost;
   state what observation would prove the choice wrong, and check the reason separately
   from the conclusion.
6. **Report**: the recommendation, the rejected options, what kind of act is asked (a
   reading to confirm, a choice, or literal text to apply), and what was not checked,
   each item tagged as relevant now, later in this task, or another task's.
7. **Land it**: a ruling that exists only in the conversation did not happen. It becomes
   a row on the Task Card with the condition that would falsify it and how it would be
   rolled back.

Related issues are clustered first, so that one underlying decision is ruled once
instead of four symptoms ruled four times.

## 4. The life of one task

1. **Read to closure before reasoning.** A script lists every place the project has
   already written the task's id; each is read in its original text, then one layer
   wider, then searched by concept. Measured cost of skipping it: one task's first card
   faced 11 forward constraints where 20 bound it.
2. **Write the Task Card through two lenses.** One asks what the specification says;
   the other re-derives from the finished system (the furthest consumer, domain
   defensibility, reproducibility, executability). One issue list, clustered and ruled
   in batches, assembled last. A missing row is not recoverable downstream.
3. **Gate 1**: the owner confirms the card. **Gate 2**: a plan cut into batches, each
   ending at a stop the owner reviews.
4. **Implement batch by batch.** Each stop reports what changed, what was actually run,
   and what was not checked. A stop is never approval to commit, push or merge.
5. **Independent review** by a fresh-context reviewer agent against the architecture
   rules and the specification. Several tasks found a high-severity defect only in a
   second or third round, after the first fixes had been reported done. Each finding is
   checked against the code and earlier rulings before it is accepted or rejected, and
   classed as a shipped defect, instrument precision or wording before a fix is chosen.
6. **Close**: the definition-of-done checklist, a journal entry with real figures, a
   dependency-advisory scan of the lockfile, the project state written from command
   output rather than memory, then the owner's approval to merge. A Spring's last task
   adds a security check of the toolchain and environment and the update of this
   repository.

## 5. Non-negotiables

- The execution plan is the default order; leaving it needs evidence, never convenience.
- Commit, push, merge and each full coverage run happen only on the owner's word in
  that turn; finishing work is not a request to publish it.
- One approval may cover a numbered list of actions with stop conditions, and an action
  that goes against an earlier ruling names it. Commit, push, merge, coverage runs and
  deletion are never on such a list.
- No test result is recorded that was not actually run in that session.
- The first introduction of outside code or data (a new package, a changed base image,
  a downloaded model) is a security-relevant step: safeguards are listed and chosen
  before it, and recorded after it.
- An ambiguous specification stops the work and goes to the owner; it is never filled
  in silently.

## 6. Traps recorded so they are not stepped on twice

The original file keeps a list of about sixty such traps, each with the measurement
that found it. Three examples:

- **A bug invisible on the shipped data.** A scaling factor was applied on both sides of
  a ratio, so a station twice as fast reported a quarter of its load instead of half.
  698 passing tests and 100% coverage did not catch it, because every seeded value of
  that factor was 1.0. Only a constructed fixture with a non-unit value could.
- **A guard that holds three of four spellings.** A rule against a forbidden call that
  matches only the call's name lets the most natural spelling through. Recorded eight
  times; the remedy is to classify by what the engine does (for SQL, SQLite's own
  authorizer) rather than by the text.
- **A comparison that is true by construction.** Two runs' outputs were compared by
  identifiers that embed a per-run id, so they could never be equal, whatever the code
  did. Found only by re-applying the mutation the test was meant to catch.
