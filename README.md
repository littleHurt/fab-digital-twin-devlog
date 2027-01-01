# fab-digital-twin — development log

[繁體中文簡介](#繁體中文簡介) · [Blog (Traditional Chinese)](https://passintotheiris.blogspot.com/)

This repository is the **public evidence trail** for *fab-digital-twin*, a
discrete-event digital twin of a semiconductor fab that I am building as a
senior-developer portfolio project. The project's source code and detailed design
are private. This repository holds what is needed to check that the work described
in my blog posts exists, is rigorous, and keeps moving: selected design documents,
per-Spring summaries, and how the project is governed.

## What the project is

A Salabim discrete-event simulation of lots moving through a re-entrant process flow
across equipment; domain events flow through an event bus into SQLite writers; an
end-of-run ETL lands Parquet for DuckDB analytics; an OR-Tools CP-SAT daily planner
and a self-written GA/PSO reactive strategy feed one explainable dispatch resolver;
a NiceGUI dashboard and a read-only MCP/RAG agent sit on top as auxiliary layers.
Everything runs from one Docker image, with a Helm chart for lightweight Kubernetes.

It is **not** a commercial MES, APS, SPC or FDC product. It is a technical showcase
of domain modelling, event architecture, deterministic simulation, constraint
optimisation and evidence-based AI in one reproducible system. The project's own
README is in [`extracts/project-README.md`](extracts/project-README.md).

## Status

Work is organised in Springs (stages) of tasks; the full plan is in
[`extracts/docs/main-section-10-execution-plan.md`](extracts/docs/main-section-10-execution-plan.md).
The merge commit is the one in the private repository's `main` branch.

| Spring | Scope | State | Closed | Merge commit |
|---|---|---|---|---|
| [0 · Design freeze](springs/S0-design-freeze.md) | Specification and constraint layer | Complete | 2026-06-28 | — |
| [1 · Foundation](springs/S1-foundation.md) | Repository, container, config loader, randomness and logging primitives | Complete | 2026-08-08 | `7660e3a` |
| [2 · Data](springs/S2-data.md) | SQLite schema, single write pipeline, seed generator | Complete | 2026-08-16 | `8b52808` |
| [3 · Simulation core](springs/S3-simulation-core.md) | Event bus, equipment and lot agents, run assembly, writers | Complete | 2026-09-09 | `3ca1b19` |
| [4 · Online decision](springs/S4-online-decision.md) | Priority resolver, CP-SAT planner, downtime model, GA/PSO strategy, hot lots | Complete | 2026-11-01 | `0f168c1` |
| [5 · Analytics / AI](springs/S5-analytics-ai.md) | ETL, RAG embeddings, MCP tools, Fab Copilot, anomaly model | Complete | 2026-12-13 | `3b7d5a0` |
| [6 · UI / Ops](springs/S6-ui-ops.md) | Dashboard, scenario comparison, Kubernetes packaging, monitoring demo | Complete | 2027-01-01 | `3a4aae8` |
| 7 · Quality / evidence / demo | Tests, acceptance and security, CI/CD, AI development journal, final demo script | Next | — | — |

The Spring 0 date is the day the design was frozen, before the repository existed.

## How to verify this work: three levels of evidence

1. **Public, here.** Selected documents, copied verbatim from the private repository
   with only local paths and private names redacted (see [`extracts/`](extracts/)),
   and documents written for this repository ([`governance/`](governance/),
   [`docs/`](docs/)). Each extract names its source file and the commit it was taken
   at, and [`extracts/MANIFEST.md`](extracts/MANIFEST.md) lists a sha256 for every
   file. This updates once per Spring, and each Spring gets a tag.
2. **Public evidence summaries.** One summary per Spring in [`springs/`](springs/):
   what was built, the decisions, what went wrong and how it was caught, and a table
   of test counts and coverage at each task's close, so that a claim in a blog post can
   be checked against a number.
3. **On request, during an interview process.** Read-only access to the private
   repository for a limited period, or a live walk-through. The merge commits in the
   table above can then be checked against the history, and the documents here against
   the code they describe. To ask, open an issue in this repository.

## What is published, and what is not

| Published | Why |
|---|---|
| [Execution plan](extracts/docs/main-section-10-execution-plan.md) | Shows which stage each blog post is about |
| [Domain knowledge references](extracts/docs/domain_knowledge_references.md) | Sourced authority behind every queueing and reliability claim, with the rule for what may be added |
| [What the simulation leaves out](docs/modelling-assumptions.md) | Each simplification as a recorded decision, with the direction it biases results |
| [System overview, sections 0-4](extracts/docs/system_overview_diagrams-sections-0-4.md) | The shape of the system: business flow, scenarios, dependency direction |
| [Three architecture decision records](extracts/docs/adr/README.md) | Decisions taken on measured evidence |
| [How the project is governed](governance/README.md) | The rules the AI agent works under, and why each exists |

Not published: source code, tests, the database schema, the frozen design documents,
Task Cards and the other decision records. Nothing here licenses their use; see
[`LICENSE`](LICENSE).

## How this was built

The project is developed with an AI coding agent (Claude Code), and I say so
plainly. My role is to design the rules the agent works under, to rule on every
design trade-off, and to accept or reject each result; the agent reads, measures,
proposes and implements within those rules. The governance summary describes how that
division of work is kept honest: independent review by a fresh agent, tests that must
prove they can fail, and the rule that a ruling which exists only in a conversation
did not happen.

## License

Read-only. You may read and link; you may not reproduce, use commercially, adapt, or
use these files to train a model. Full terms in [`LICENSE`](LICENSE).

---

## 繁體中文簡介

這個 repository 是 *fab-digital-twin* 專案的**公開佐證資料**。fab-digital-twin 是我
作為資深開發者作品集所建立的半導體晶圓廠離散事件數位孿生系統。程式碼與詳細設計
不公開；這裡放的是讓你能查證[部落格文章](https://passintotheiris.blogspot.com/)
所描述的工作確實存在、嚴謹、而且持續推進的資料：精選的設計文件、每個 Spring 的
摘要，以及專案的治理方式。

**三層佐證：**

1. **公開（本 repo）**：從私有 repo 逐字摘錄的文件（僅遮蔽本機路徑與私人名稱）、
   為本 repo 另行撰寫的摘要，以及每份檔案的 sha256 清單。每個 Spring 結束時更新並
   打 tag，部落格文章連結到對應的 tag。
2. **公開的證據摘要**：每個 Spring 的測試數、覆蓋率、CI 結果與執行紀錄。
3. **面試流程中應請求提供**：限期的唯讀存取，或現場說明；屆時可用上表的合併
   commit 對照私有 repo 的歷史，並用本 repo 的文件對照程式碼。

**開發方式：**本專案與 AI 程式代理（Claude Code）協作開發，我不迴避這一點。我負責
設計代理所遵循的規則、裁決每一項設計取捨、並驗收或退回每一項成果；代理負責閱讀、
量測、提案與實作。[治理摘要](governance/README.md)（英文）說明這套分工如何維持可信。

**授權：**僅供閱讀與連結；不得轉載、商用、改作，亦不得用於訓練模型。詳見
[`LICENSE`](LICENSE)。
