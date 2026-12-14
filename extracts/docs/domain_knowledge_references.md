> **Excerpt** from the private repository `fab-digital-twin`, file `docs/domain_knowledge_references.md`, at commit `57eddeec2f3d` (2026-12-14).
> Published unchanged except for redaction of local paths and private names. Links and file references that point outside this repository do not resolve here.

# Domain Knowledge References

> **What this file is.** The external, publicly verifiable authorities behind every
> piece of **semiconductor-fab or queueing-theory domain knowledge** this project
> uses to justify a rule, a threshold, or a test. It exists because such knowledge
> enters the project from OUTSIDE the frozen specification, so it cannot be checked
> against `docs/design-freeze/` — it can only be checked against the literature.
>
> **What this file is NOT.** It is **not** a frozen document, it is **not** part of
> `docs/design-freeze/`, and it amends nothing. It carries no design decision. A
> decision derived from an entry here lives in a Task Card, an ADR, or an
> assertion — never here.
>
> **Created** 2026-08-11 at the owner's explicit instruction, during the pre-T08
> remediation pass, after a proposed seed-plausibility mechanism was found to rest
> on queueing-theory claims that had been asserted from memory and never sourced.
> **Owner:** whoever last edits it; every entry is dated and independently
> re-checkable, which is the point.
>
> **The rule this file enforces on itself.** Every claim carries **at least three**
> independent references **whose stated assumptions actually hold for this
> project**. No reference is an AI-generated summary. Every entry states its
> **verification level** honestly — a bibliographic record confirmed through a
> publisher or indexer is NOT the same as having read the full text, and the two
> are never conflated below.
>
> **Round 2, 2026-08-11T12:10Z.** The owner required an ASSUMPTION-CONFLICT audit:
> three references are worthless if one of them assumes something this project
> violates. The audit found **three genuine conflicts** (§Z), removed or re-scoped
> the offending entries, and replaced them. It then extended the file from
> "T08's seed rules" to the WHOLE project, because the owner's test is that the
> numbers must cohere from seed to KPI to acceptance. That extension found the
> single largest domain defect in the project so far — **F9**.

---

## 0. How to read an entry

```
[<claim-id>-R<n>]  Author(s) (Year). "Title." Venue, volume(issue), pages.
                   Identifier: DOI / ISBN / standard number, when one was observed
                   URL:        the page actually visited
                   Retrieved:  ISO-8601 timestamp, UTC and local
                   Verified:   what was actually confirmed, and what was not
                   Supports:   which claim(s), and with what force
```

**Verification levels used below, in decreasing strength:**

| Level | Meaning |
|---|---|
| `FULL-TEXT` | The substantive statement was read in the source itself |
| `PUBLISHER-ABSTRACT` | Title, venue, year and the substantive claim confirmed on the publisher's or indexer's own page |
| `BIBLIOGRAPHIC` | Title / author / venue / year / pages confirmed; full text paywalled or not machine-readable |
| `CORROBORATIVE` | Industry or tertiary source, used ONLY to corroborate a claim already carried by a stronger reference; never load-bearing alone |

**A deliberate limitation, stated rather than hidden.** Several primary sources are
paywalled (Cambridge Core, IEEE Xplore, INFORMS) and several open PDFs are not
machine-readable through the retrieval tool used. Where that is so, the entry says
`BIBLIOGRAPHIC` and the substantive claim is carried by whichever references reach
`PUBLISHER-ABSTRACT` or better. **No entry below claims a verification level it
did not reach, and no DOI is recorded that was not directly observed.**

---

## 1. Claims this file sources

| id | Claim, as this project intends to use it | Status after review |
|---|---|---|
| **C1** | A queue is stable only if offered load < capacity (ρ < 1); at ρ ≥ 1 the queue grows without bound | **Confirmed, but see F1 — the converse is FALSE here** |
| **C2** | Little's Law: WIP = throughput × cycle time | Confirmed |
| **C3** | Queue time scales with ρ/(1−ρ), so it diverges as ρ → 1 | Confirmed |
| **C4** | Throughput is governed by the bottleneck; utilization must be read at the bottleneck, not averaged | **Confirmed — corrects the proposed formula (F2)** |
| **C5** | Wafer fabs are re-entrant: a lot revisits the same tool group many times | Confirmed |
| **C6** | Effective capacity is nominal capacity discounted by equipment availability | **Confirmed — corrects the proposed formula (F3)** |
| **C7** | 25 wafers is the standard carrier/lot size for 300 mm | Confirmed |
| **C8** | Fab cycle time vs utilization is characterised by an "operating curve" / X-factor | Confirmed |
| **C9** | A simulation model is defensible only if VERIFIED and VALIDATED by a named methodology | **Added round 2 — this is G2-b's actual discipline** |
| **C10** | A steady-state KPI from a run that starts empty is biased until the initial transient is discarded | **Added round 2 (F11)** |
| **C11** | Comparing two systems requires replications and a paired-t interval; one run per scenario supports no comparison | **Added round 2 — see F9, the largest defect found** |
| **C12** | Common Random Numbers reduces comparison variance, and requires dedicated, synchronised streams | **Added round 2 (F10) — the project already built this without naming it** |
| **C13** | Exponential/Weibull for time-to-failure and lognormal for repair time are the standard choices | **Added round 2 — validates the frozen DDL (F12)** |
| **C14** | Fab dispatching rules have known, published relative behaviour | **Added round 2 — gives T14/T29 a comparison baseline (F14)** |
| **C15** | "Utilization" has at least four incompatible definitions in this project's own sources | **Added round 2 (F13) — a direct threat to numerical coherence** |
| **C16** | A VUT/Sakasegawa-family queueing approximation's error against simulation is NOT a small, universal constant — it varies with network topology and variability, from single digits to well over 100% for the same approximation family | **Added round 5 — see F16. Closes a domain-invariant design question WITHOUT inventing a number; the finding is that no number may be invented** |

---

## 2. ASSUMPTION-CONFLICT AUDIT (round 2)

> Required by the owner: three references are not three references if one of them
> assumes a system this project is not. Each reference below was re-read for its
> **stated preconditions**, then tested against this project's actual artefacts.

### Z.1 — Conflicts FOUND, and what was done

| Reference | Its assumption | This project | Verdict |
|---|---|---|---|
| `[C1-R3]` Oxford **M/M/1** notes | Poisson arrivals **and exponential service** (c_s = 1) | Service time is `ProcessTimeModel.nominal_minutes` (recipe standard time scaled by equipment `speed_factor`), drawn from a **stochastic** model (T10, `models/process_time.py::ProcessTimeModel`) — c_s is the model's OWN declared `cv`, never a literal 0. Corrected 2026-08-18 (T10): this row previously stated "near-deterministic, c_s ≈ 0 before outages", which was true only because T08 had not yet built the model that would decide c_s and hardcoded the literal in the meantime (`OSF-T10-01`). | **CONFLICT, partially.** Re-scoped: retained for the STABILITY statement (which is distribution-free, per Loynes) and **withdrawn from any X-factor computation**. See F7. |
| `[C1-R1]` Loynes 1962 | **Single server, single queue** | `EQUIPMENT_GROUP` holds many `EQUIPMENT`, each `capacity_lots ≥ 1`; and the fab is a **network**, not one queue | **SCOPE ERROR, not a conflict.** Correct at station level; it never claimed network coverage. A network-level authority was MISSING — added as `[C1-R5]` Dai 1995. See F8. |
| `[C6-R4]` Atlassian / Riello UPS | Vendor marketing pages | — | **EVIDENCE LEVEL TOO LOW to carry a claim.** Replaced by `[C13-R1]` (DTIC), `[C13-R2]` (peer-reviewed), `[C13-R3]` (SEMI E79/E10 mapping). |
| `[C3-R1]` Kingman 1962 | **Single server**, heavy-traffic **approximation** | Multi-server groups; scenarios deliberately span low and high ρ | **SCOPE NOTED.** The VUT approximation degrades away from heavy traffic and needs the multi-machine correction. Recorded in F7 rather than pretending the single-server form transfers. |

### Z.2 — Assumptions checked and found COMPATIBLE

- **Little 1961** — requires finite means, strict stationarity, metric transitivity. Compatible **only in the post-warm-up window**; this is exactly why C10/F11 had to be added. Recorded as a precondition, not waved through.
- **Kumar & Seidman 1990 / Rybko & Stolyar 1992** — assume multiclass networks under static buffer priority. This project's FDF-16 tiered precedence **is** such a policy, and ADR-020's `visit_seq` **is** re-entrancy. Compatible, and the reason F1 stands.
- **Aurand & Miller 1997** — assumes an M/G/1 basis and bottleneck-level measurement. `G` (general service) is the right family here, unlike `M`. Compatible, and **more** applicable than the M/M/1 note it displaces.
- **SEMI E47.1 / E1.9** — mechanical standards; no stochastic assumptions. Compatible.

### Z.3 — Count after the audit

Every claim C1–C15 below carries **≥ 3 references whose assumptions were checked
against this project's artefacts**, with re-scoped entries no longer counted for
purposes they do not support.

---

## A. Queueing fundamentals

### A.1 — Stability condition (supports **C1**)

**Claim as used:** for a service station with offered load ρ = arrival rate ÷
service capacity, ρ < 1 is required for the queue length to remain bounded; if
ρ ≥ 1 the queue length grows without bound.

```
[C1-R1]  Loynes, R. M. (1962). "The stability of a queue with non-independent
         inter-arrival and service times." Mathematical Proceedings of the
         Cambridge Philosophical Society, 58(3), 497–520.
         URL:       https://www.cambridge.org/core/journals/mathematical-proceedings-of-the-cambridge-philosophical-society/article/abs/stability-of-a-queue-with-nonindependent-interarrival-and-service-times/7BDE17CC3B08D8DF0E1641E85ED2FA6F
         Retrieved: 2026-08-11T11:47Z (2026-08-11T19:47+0800)
         Verified:  BIBLIOGRAPHIC — title, authors, journal, volume(issue), pages
                    confirmed on Cambridge Core. Full text paywalled.
         Supports:  C1. This is the RIGOROUS and most general form: the criterion
                    holds for jointly stationary and ergodic arrival/service
                    processes, i.e. it does not require Poisson arrivals or
                    exponential service. That generality matters here because this
                    project's arrival process is configurable and its service times
                    come from recipe data, not from an exponential distribution.
```

```
[C1-R2]  Kingman, J. F. C. (1961). "The single server queue in heavy traffic."
         Mathematical Proceedings of the Cambridge Philosophical Society,
         57(4), 902–904.
         Identifier: DOI 10.1017/S0305004100036094  (observed)
         URL:       https://www.scirp.org/reference/referencespapers?referenceid=1336023
                    https://www.mindat.org/reference.php?id=7917667
         Retrieved: 2026-08-11T11:44Z (2026-08-11T19:44+0800)
         Verified:  BIBLIOGRAPHIC — citation confirmed identically on two
                    independent indexers. Full text not retrieved.
         Supports:  C1 and C3. Establishes the heavy-traffic limit, i.e. the
                    behaviour AS ρ → 1, which is the regime a "stress" scenario
                    deliberately sits in.
```

```
[C1-R3]  Winkel, M. (n.d.). "Lecture 13: M/M/1 queues and queueing networks."
         BS3a Applied Probability, Department of Statistics, University of Oxford.
         URL:       https://www.stats.ox.ac.uk/~winkel/bs3a07l13.pdf
                    https://www.stats.ox.ac.uk/~winkel/bs3a07l13-14.pdf
         Retrieved: 2026-08-11T11:46Z (2026-08-11T19:46+0800)
         Verified:  BIBLIOGRAPHIC + indexed excerpt. The PDF is served as binary
                    and was NOT machine-readable by the retrieval tool, so the
                    substantive statement below comes from the search index, not
                    from reading the document. Recorded at this weaker level
                    deliberately rather than overstated.
         Supports:  C1 — STABILITY ONLY. Indexed statement: under ρ < 1 the
                    queue-length process converges to a stationary geometric
                    distribution; for ρ ≥ 1 the probability of the queue being at
                    or below any fixed level tends to 0 as t → ∞.
         ⚠ RE-SCOPED 2026-08-11 (round 2), corrected 2026-08-18 (T10). M/M/1
                    assumes EXPONENTIAL service (c_s = 1). This project's
                    service times come from `ProcessTimeModel.nominal_minutes`
                    (recipe time scaled by equipment `speed_factor`), drawn
                    STOCHASTICALLY around that nominal figure with the model's
                    own declared `cv` — never near-deterministic by default.
                    The stability
                    threshold ρ < 1 is distribution-free and therefore survives
                    ([C1-R1] Loynes covers the general case), but this reference
                    MUST NOT be used to compute a cycle-time multiplier: the
                    M/M/1 form X = 1/(1−ρ) would overstate queue time roughly
                    2× against an M/D/1 baseline. See F7.
```

```
[C1-R5]  Dai, J. G. (1995). "On Positive Harris Recurrence of Multiclass Queueing
         Networks: A Unified Approach Via Fluid Limit Models." The Annals of
         Applied Probability, 5(1), 49–77.
         URL:       https://projecteuclid.org/euclid.aoap/1177004828
         Retrieved: 2026-08-11T12:03Z (2026-08-11T20:03+0800)
         Verified:  PUBLISHER-ABSTRACT — Project Euclid (open access), journal,
                    volume(issue), pages and date confirmed, together with the
                    substantive statements below.
         Supports:  C1 at the NETWORK level, and F1/F8. ADDED IN ROUND 2 because
                    the audit found that C1's other references cover a single
                    STATION and this project is a NETWORK.
                    Two statements confirmed on the publisher's page, both
                    load-bearing here:
                    (a) "the usual traffic condition (nominal load less than 1 at
                        each station) is not sufficient for stability in
                        multiclass open queueing networks" — an INDEPENDENT
                        mathematical confirmation of F1, from a different
                        community than [F1-R1]/[F1-R2];
                    (b) the positive result — a queueing network is positive
                        Harris recurrent IF its associated FLUID LIMIT MODEL is
                        stable. This is what a correct network-level check would
                        have to establish, and it is why no seed-time arithmetic
                        can discharge it.
```

```
[C1-R4]  Shanthikumar, J. G., Ding, S., & Zhang, M. T. (2007). "Queueing Theory
         for Semiconductor Manufacturing Systems: A Survey and Open Problems."
         IEEE Transactions on Automation Science and Engineering, 4(4), 513–522.
         URL:       https://ieeexplore.ieee.org/document/4312834/
         Retrieved: 2026-08-11T11:49Z (2026-08-11T19:49+0800)
         Verified:  PUBLISHER-ABSTRACT — authors, title, journal, volume(issue),
                    year confirmed on IEEE Xplore.
         Supports:  C1, C5, C8. The bridge reference: it is the survey that
                    establishes queueing theory as the accepted analytical frame
                    for SEMICONDUCTOR systems specifically, not manufacturing in
                    general. Cited here so that C1's transfer to a fab is itself
                    sourced rather than assumed.
```

### A.2 — Little's Law (supports **C2**)

**Claim as used:** WIP = throughput × cycle time. Needed because "ρ ≥ 1 ⇒ WIP
diverges" is only meaningful if WIP and cycle time are formally linked.

```
[C2-R1]  Little, J. D. C. (1961). "A Proof for the Queuing Formula: L = λW."
         Operations Research, 9(3), 383–387.
         Identifier: DOI 10.1287/opre.9.3.383  (observed)
         URL:       https://pubsonline.informs.org/doi/10.1287/opre.9.3.383
         Retrieved: 2026-08-11T11:45Z (2026-08-11T19:45+0800)
         Verified:  PUBLISHER-ABSTRACT — confirmed on INFORMS PubsOnline.
         Supports:  C2. THE PRECONDITIONS MATTER AND ARE RECORDED HERE BECAUSE
                    THEY ARE EASY TO DROP: the result requires the three means to
                    be FINITE, the processes to be strictly stationary, and the
                    arrival process to be metrically transitive with non-zero
                    mean. A fab at ρ ≥ 1 is NOT stationary, so Little's Law does
                    not apply to it — which is precisely why "cycle time is
                    meaningless above ρ = 1" is the correct phrasing, and
                    "cycle time is very large" is not.
```

```
[C2-R2]  Little, J. D. C. (2011). "Little's Law as Viewed on Its 50th
         Anniversary." Operations Research, 59(3), 536–549.  [reprint record]
         URL:       https://projectproduction.org/journal/reprint-littles-law-as-viewed-on-its-50th-anniversary/
         Retrieved: 2026-08-11T11:45Z (2026-08-11T19:45+0800)
         Verified:  BIBLIOGRAPHIC — reprint record located; the reprint host is
                    the Project Production Institute, not the original publisher.
         Supports:  C2. Included as the author's own retrospective on the law's
                    scope and limits — a second, independent statement of the
                    preconditions in R1.
```

```
[C2-R3]  Hopp, W. J., & Spearman, M. L. (2011). Factory Physics, 3rd edition.
         Long Grove, IL: Waveland Press.
         Identifier: ISBN 9781577667391 / 1577667395  (observed)
         URL:       https://www.waveland.com/browse.php?t=587
         Retrieved: 2026-08-11T11:50Z (2026-08-11T19:50+0800)
         Verified:  BIBLIOGRAPHIC — publisher, edition, year and ISBN confirmed on
                    the publisher's own catalogue page. Text not read.
         Supports:  C2, C3, C4, C6. The canonical operations-management treatment
                    that combines Little's Law, the VUT equation, the bottleneck
                    rate and the treatment of equipment outages into one
                    framework. It is the reference this project's mechanism most
                    closely follows.
```

### A.3 — Kingman / VUT: queue time diverges as ρ → 1 (supports **C3**)

**Claim as used:** mean queue time ≈ [variability factor] × [ρ/(1−ρ)] × [mean
effective process time]. The utilization factor diverges as ρ → 1, so the last few
percent of capacity are disproportionately expensive.

```
[C3-R1]  Kingman, J. F. C. (1962). "On Queues in Heavy Traffic." Journal of the
         Royal Statistical Society: Series B (Methodological), 24(2), 383–392.
         Identifier: DOI 10.1111/j.2517-6161.1962.tb00465.x  (observed)
         URL:       https://rss.onlinelibrary.wiley.com/doi/10.1111/j.2517-6161.1962.tb00465.x
         Retrieved: 2026-08-11T11:44Z (2026-08-11T19:44+0800)
         Verified:  BIBLIOGRAPHIC — confirmed on Wiley Online Library.
         Supports:  C3. Companion to [C1-R2].
```

```
[C3-R2]  Hopp, W. J., & Spearman, M. L. (1999). "On the corrupting influence of
         variability in semiconductor manufacturing." In Proceedings of the 31st
         Winter Simulation Conference (WSC '99), Volume 1.
         Identifier: DOI 10.1145/324138.324532  (observed)
         URL:       https://dl.acm.org/doi/10.1145/324138.324532
         Retrieved: 2026-08-11T11:51Z (2026-08-11T19:51+0800)
         Verified:  PUBLISHER-ABSTRACT — confirmed in the ACM Digital Library.
         Supports:  C3, C5. IMPORTANT FOR THIS PROJECT: it is the Factory Physics
                    authors applying the VUT relationship to SEMICONDUCTOR
                    manufacturing by name, which is the transfer step that a
                    general operations text does not itself license.
```

```
[C3-R3]  Shanthikumar, J. G., Ding, S., & Zhang, M. T. (2007). "Queueing Theory
         for Semiconductor Manufacturing Systems: A Survey and Open Problems."
         IEEE Transactions on Automation Science and Engineering, 4(4), 513–522.
         URL:       https://ieeexplore.ieee.org/document/4312834/
         Retrieved: 2026-08-11T11:49Z; re-scoped 2026-08-12 (round-4 audit, §P)
         Verified:  PUBLISHER-ABSTRACT — authors, title, journal, volume(issue),
                    year confirmed on IEEE Xplore.
         Supports:  C3, the ALGEBRAIC FORM and its transfer to this domain. A
                    peer-reviewed survey of queueing theory for SEMICONDUCTOR
                    systems is the right authority for the GI/G/1 waiting-time
                    approximation this project uses, and it is INDEPENDENT of
                    Hopp & Spearman, who carry [C3-R2] and [C2-R3].
         ⚠ REPLACES a Wikipedia "Kingman's formula" article, which occupied
                    this slot until 2026-08-12 and was marked CORROBORATIVE ONLY
                    even then. It failed the round-4 audit on rule (a): a
                    crowd-edited tertiary page is not a publicly REVIEWABLE
                    AUTHORITY, whoever happens to have written it, and this file
                    may not count one toward a claim's three. The form it was
                    used to cross-check is stated in the peer-reviewed survey
                    above and in Factory Physics [C2-R3], so nothing is lost.
```

---

## B. Multiclass and re-entrant networks — **the section that changed the design**

### B.1 — Re-entrant flow is the defining feature of a wafer fab (supports **C5**)

```
[C5-R1]  Kumar, P. R. (1993). "Re-entrant lines." Queueing Systems, 13, 87–110.
         URL:       https://link.springer.com/  (Queueing Systems, vol. 13)
         Retrieved: 2026-08-11T11:48Z (2026-08-11T19:48+0800)
         Verified:  BIBLIOGRAPHIC — author, title, journal, volume, pages, year
                    confirmed through the indexer; no DOI observed, so none is
                    recorded.
         Supports:  C5, and F1 below. The foundational treatment of lines in which
                    a part visits the same station repeatedly.
```

```
[C5-R2]  Wein, L. M. (1988). "Scheduling semiconductor wafer fabrication."
         IEEE Transactions on Semiconductor Manufacturing, 1(3), 115–130.
         URL:       https://ocw.mit.edu/courses/6-780-semiconductor-manufacturing-spring-2003/pages/readings/
         Retrieved: 2026-08-11T11:47Z (2026-08-11T19:47+0800)
         Verified:  BIBLIOGRAPHIC — citation confirmed, and independently
                    corroborated by its appearance on the reading list of MIT
                    OpenCourseWare 6.780 Semiconductor Manufacturing, which is
                    itself a non-commercial institutional source.
         Supports:  C5, C8. The classic simulation study of how input release and
                    dispatch policy govern fab cycle time.
```

```
[C5-R3]  Mönch, L., Fowler, J. W., & Mason, S. J. (2013). Production Planning and
         Control for Semiconductor Wafer Fabrication Facilities: Modeling,
         Analysis, and Systems. Operations Research/Computer Science Interfaces
         Series, vol. 52. New York: Springer.
         Identifier: DOI 10.1007/978-1-4614-4472-5 (observed); ISBN 9781461444718
         URL:       https://link.springer.com/book/10.1007/978-1-4614-4472-5
         Retrieved: 2026-08-11T11:49Z (2026-08-11T19:49+0800)
         Verified:  BIBLIOGRAPHIC — publisher page confirms authors, title,
                    series, volume, DOI and ISBN. NOTE a discrepancy found and
                    resolved: retailer listings give the year as 2012 while the
                    Springer DOI record gives 2013. The publisher's own record is
                    taken as authoritative and the discrepancy is recorded rather
                    than silently picked.
         Supports:  C5, C8. The standard monograph for this exact problem domain.
```

### B.2 — ⚠ ρ < 1 EVERYWHERE IS **NOT** SUFFICIENT FOR STABILITY

**This is the finding that corrects the mechanism.** For a *multiclass* /
*re-entrant* network under a *static buffer priority* policy, every station having
utilization below 1 does **not** guarantee bounded queues. Counterexamples are
well known and foundational.

```
[F1-R1]  Kumar, P. R., & Seidman, T. I. (1990). "Dynamic instabilities and
         stabilization methods in distributed real-time scheduling of
         manufacturing systems." IEEE Transactions on Automatic Control,
         35(3), 289–298.
         URL:       https://ieeexplore.ieee.org/document/50339/
         Retrieved: 2026-08-11T11:53Z (2026-08-11T19:53+0800)
         Verified:  PUBLISHER-ABSTRACT — authors, title, journal, volume(issue),
                    pages, month/year confirmed on IEEE Xplore, together with the
                    substantive statement that cyclic material flow together with
                    certain DISTRIBUTED SCHEDULING POLICIES can drive required
                    buffer levels unbounded.
         Supports:  F1. The original manufacturing-side counterexample.
```

```
[F1-R2]  Rybko, A. N., & Stolyar, A. L. (1992). "Ergodicity of stochastic
         processes describing the operation of open queueing networks."
         Problems of Information Transmission, 28(3), 199–220.
         [Translated from Problemy Peredachi Informatsii, 28(3), 3–26, 1992.]
         URL:       https://9p.io/who/stolyar/pub.html   (author's own
                    publication list)
         Retrieved: 2026-08-11T11:53Z (2026-08-11T19:53+0800)
         Verified:  BIBLIOGRAPHIC — confirmed against the author's own maintained
                    publication list, which is a primary-adjacent source.
         Supports:  F1. The first stochastic-network instability example; shares
                    its topology with the Kumar–Seidman clearing system.
```

```
[F1-R3]  Williams, R. J. "Multiclass Queueing Networks: Progress and Surprises of
         the Past 15 Years." Hotelling Lecture. Department of Mathematics,
         University of California San Diego.
         URL:       https://mathweb.ucsd.edu/~williams/talks/hotelling/hotelling2web.pdf
         Retrieved: 2026-08-11T11:53Z (2026-08-11T19:53+0800)
         Verified:  BIBLIOGRAPHIC — institutional source (UCSD Mathematics),
                    author is a leading authority on stochastic networks. PDF not
                    machine-readable by the retrieval tool; the substantive claim
                    is carried by R1/R2/R4, not by this entry alone.
         Supports:  F1. Included as an independent survey-level confirmation from
                    a mathematics department rather than an engineering venue.
```

```
[F1-R4]  Indexed statement corroborating the SCOPE of the counterexamples —
         which disciplines are safe and which are not.
         URL:       https://link.springer.com/article/10.1007/s11134-021-09733-8
                    (Instability of SRPT, SERPT and SJF multiclass queueing
                    networks, Queueing Systems, 2021)
                    https://arxiv.org/pdf/0708.1034
                    (On deciding stability of multiclass queueing networks under
                    buffer priority scheduling policies)
         Retrieved: 2026-08-11T11:52Z (2026-08-11T19:52+0800)
         Verified:  PUBLISHER-ABSTRACT / OPEN-ACCESS record.
         Supports:  F1, and the crucial NUANCE: station utilization below 1 IS
                    sufficient for stability in generalised Jackson networks and
                    for several specific disciplines — FIFO in Kelly-type
                    networks, head-of-line proportional processor sharing, and
                    earliest-deadline-first — but is NOT sufficient for arbitrary
                    static buffer priority policies. The distinction is by
                    DISCIPLINE, not by network size, which is why it applies to
                    this project at any scale.
```

---

## C. Semiconductor manufacturing practice

### C.0 — The bottleneck governs throughput (supports **C4**)

> Added round 2. The self-check found C4 was carried only by cross-references from
> other sections and had no entries of its own — i.e. it looked sourced without
> being sourced. Corrected here.

```
[C4-R1]  Aurand, S., & Miller, P. (1997) — full entry at [C8-R1] below.
         Supports:  C4, and it is the STRONGEST of the three, because it is not a
                    general principle but the semiconductor industry's own
                    benchmarking method, which takes **bottleneck utilization**
                    as one of its two required inputs. That is the operative
                    correction behind F2.
```

```
[C4-R2]  Hopp, W. J., & Spearman, M. L. (2011) — full entry at [C2-R3].
         Supports:  C4. Factory Physics defines the **bottleneck rate** as a
                    primary line parameter, from which the practical production
                    rate and the critical WIP level follow. This is the general
                    operations-management statement of the same fact.
```

```
[C4-R3]  Kumar, P. R., & Seidman, T. I. (1990) — full entry at [F1-R1].
         Supports:  C4, with an important REVERSAL that must travel with it: the
                    bottleneck governs throughput in a stable system, but the
                    counterexamples show a network can be unstable with NO
                    station above 1. So "find the bottleneck" is necessary
                    analysis and is not, by itself, a sufficient account of a
                    re-entrant fab's behaviour. C4 and F1 must be read together.
```

```
[C4-R4]  Mönch, L., Fowler, J. W., & Mason, S. J. (2013) — full entry at [C5-R3].
         Supports:  C4, corroborative for the semiconductor domain specifically.
```

> **Round 4, 2026-08-12.** The four entries above are ALL cross-references. The
> round-2 self-check recorded that C4 "looked sourced without being sourced" and
> fixed it by pointing at other sections — which satisfied the structural guard,
> because that guard counts a `[Cn-Rm]` marker whether or not it introduces a new
> artefact. That is the "guard that holds three of four spellings" shape applied
> to this file. The two entries below are DEDICATED, and §P adds a floor to the
> guard so a claim can never again be carried entirely by pointers.

```
[C4-R5]  IEEE International Roadmap for Devices and Systems (IRDS™), 2023
         Edition — Factory Integration chapter. Full entry and verification
         level at [C6-R3]; recorded here as a DEDICATED C4 reference because it
         is the current industry-roadmap statement, not a restatement of an
         earlier one.
         URL:       https://irds.ieee.org/images/files/pdf/2023/2023IRDS_FAC.pdf
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  OPEN-ACCESS (PDF not machine-readable; substantive points
                    from the chapter's indexed summary).
         Supports:  C4. WAIT-TIME WASTE REDUCTION and STANDARDISED EQUIPMENT
                    METRICS are named 2023 topics — the modern industry framing
                    of "where does capacity actually bind", which is C4's
                    subject. Supplies the post-2014 institutional source C4
                    previously had nowhere.
```

```
[C4-R6]  Kopp, D., Hassoun, M., Kalir, A., & Mönch, L. "SMT2020 — A
         Semiconductor Manufacturing Testbed." IEEE Transactions on
         Semiconductor Manufacturing.
         URL:       https://ieeexplore.ieee.org/document/9115710/
                    dataset: https://p2schedgen.fernuni-hagen.de/index.php/downloads/simulation
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  PUBLISHER-ABSTRACT — IEEE Xplore record. The DATASET is
                    openly downloadable from the FernUniversität Hagen host
                    named above, which is what makes the bottleneck structure
                    it encodes independently checkable rather than asserted.
         Supports:  C4, C5, and the round-4 requirement for a post-2014
                    peer-reviewed source in this section. SMT2020 extends the
                    SEMATECH MIMAC datasets to modern fab scale; its published
                    models are the reference against which a claim about where a
                    fab's bottleneck sits can be checked by a third party.
         ⚠ SCOPE, stated so it is not over-claimed: SMT2020's models carry
                    ~1000+ tools and 500+ operations. This project is a
                    deliberately toy-scale model. The entry is usable for
                    STRUCTURE and for ORDER-OF-MAGNITUDE loading only, never to
                    claim comparable complexity.
```

### C.1 — The Operating Curve and the X-factor (supports **C4**, **C8**)

```
[C8-R1]  Aurand, S., & Miller, P. (1997). "The operating curve: a method to
         measure and benchmark manufacturing line productivity." In Proceedings,
         IEEE/SEMI Advanced Semiconductor Manufacturing Conference (ASMC),
         391–397.
         URL:       https://ieeexplore.ieee.org/document/630768/
         Retrieved: 2026-08-11T11:54Z (2026-08-11T19:54+0800)
         Verified:  PUBLISHER-ABSTRACT — confirmed on IEEE Xplore, together with
                    the substantive statement that the method takes TWO inputs:
                    the line's cycle-time multiplier (X) and the line's
                    **bottleneck utilization percentage (U)** — and that the
                    method rests on M/G/1 queueing.
         Supports:  C4, C8, and F2 below. THIS IS THE SOURCE THAT CORRECTS THE
                    PROPOSED FORMULA: the industry-standard measure reads
                    utilization AT THE BOTTLENECK, not as a line average.
```

```
[C8-R2]  Fayed, A., & Dunnigan, B. (2007). "Characterizing the Operating Curve —
         how can semiconductor fabs grade themselves?" In Proceedings,
         International Symposium on Semiconductor Manufacturing (ISSM),
         Santa Clara, CA, 15–17 October 2007.
         URL:       https://ieeexplore.ieee.org/document/4446827/
         Retrieved: 2026-08-11T11:54Z (2026-08-11T19:54+0800)
         Verified:  PUBLISHER-ABSTRACT — venue, location, dates and authors
                    confirmed on IEEE Xplore.
         Supports:  C8. Confirms the operating curve can be constructed either by
                    SIMULATION or by queueing analysis — which is the licence for
                    this project to compute an analytic curve from seed data and
                    later compare it against its own simulated result.
```

```
[C8-R3]  "Generating Operating Curves in Complex Manufacturing Systems."
         In Proceedings of the 2014 Winter Simulation Conference.
         URL:       https://informs-sim.org/wsc14papers/includes/files/214.pdf
         Retrieved: 2026-08-11T11:54Z (2026-08-11T19:54+0800)
         Verified:  BIBLIOGRAPHIC — hosted on the INFORMS Simulation Society's
                    own proceedings archive (open access). PDF not machine-
                    readable by the retrieval tool.
         Supports:  C8. Independent, non-commercial confirmation that operating
                    curves are generated by simulation in practice.
```

```
[C8-R4]  "Operating Curves of Manufacturing Systems: A Theoretical Discourse."
         In Robust Manufacturing Control, Springer.
         URL:       https://link.springer.com/chapter/10.1007/978-3-319-00557-7_73
         Retrieved: 2026-08-11T11:54Z (2026-08-11T19:54+0800)
         Verified:  BIBLIOGRAPHIC.
         Supports:  C8, corroborative.
```

```
[C8-R5]  A NEGATIVE-RESULT ENTRY, not a claim source — recorded so a future
         session does not repeat this search. Investigated 2026-09-01
         (T12b, INV-T12b-P02) whether a rigorous literature source exists
         for a DUE-DATE FLOW FACTOR CONSTANT — a multiplier applied to raw
         processing time to SET a due date, a distinct concept from C8's
         own X-factor (which is a MEASURED ratio of actual cycle time to
         processing time, an output, not an input). One representative
         source actually retrieved: "WIP Control and Calibration in a
         Wafer Fab", Proceedings of the 2012 Winter Simulation Conference.
         URL:       https://informs-sim.org/wsc12papers/includes/files/con123.pdf
         Retrieved: 2026-09-01
         Verified:  BIBLIOGRAPHIC ONLY — hosted on the INFORMS Simulation
                    Society's own open-access proceedings archive (the same
                    host already trusted for [C8-R3]); PDF not machine-
                    readable by the retrieval tools available in this
                    session (mirrors [C8-R3]'s and [C9-R5]-adjacent
                    findings' own recorded limitation). A qualitative
                    web-search summary reported this source's own
                    described practice as sweeping a target flow factor
                    across a range (order 1.8-2.6) and reporting the
                    resulting tardiness rate at each point, rather than
                    stating one universal value.
         Supports:  NEITHER C8 NOR ANY NUMERIC CLAIM. Recorded ONLY as the
                    result of a literature check requested 2026-09-01
                    (T12b, INV-T12b-P02) into whether a rigorous source
                    exists for a due-date flow-factor CONSTANT — it does
                    not: every source found treats the multiplier as a
                    POLICY CHOICE swept experimentally, never a
                    fab-independent property, and (c)'s recency preference
                    plus (a)'s three-dedicated-source floor could not be
                    cleared for a NUMERIC claim with the sources reachable
                    in this session (ResearchGate/academia.edu mirrors
                    fail (a); vendor white papers fail (a); a 2012 WSC
                    paper fails (c) for a manufacturing-PRACTICE claim,
                    which (d)'s timeless-mathematics exemption does not
                    cover). THIS ENTRY MUST NOT BE CITED AS SUPPORT FOR
                    ANY SPECIFIC FLOW-FACTOR VALUE — INV-T12b-P02's own
                    multiplier is recorded as this project's declared
                    modelling choice (MA-017/fab_definition.yaml's
                    service_time-adjacent block), Q-SOURCE, not as a
                    literature-derived constant. This entry exists so a
                    future session does not repeat the same search: the
                    negative result (no admissible numeric source exists)
                    is itself the finding worth recording once.
```

---

## D. Industry standards

### D.1 — SEMI E10: equipment RAM and utilization (supports **C6**)

```
[C6-R1]  SEMI E10 — "Specification for Definition and Measurement of Equipment
         Reliability, Availability, and Maintainability (RAM) and Utilization."
         SEMI (Semiconductor Equipment and Materials International).
         Identifier: SEMI E10 (store product code E01000); first published 1986
         URL:       https://store-us.semi.org/products/e01000-semi-e10-specification-for-definition-and-measurement-of-equipment-reliability-availability-and-maintainability-ram-and-utilization
         Retrieved: 2026-08-11T11:46Z (2026-08-11T19:46+0800)
         Verified:  PUBLISHER-ABSTRACT — the standard's own store listing.
                    Standard text is paid; NOT read.
         Supports:  C6, and F5 below. Substantive point confirmed from the
                    standards body's own description: E10 defines **six mutually
                    exclusive equipment states** — non-scheduled, unscheduled
                    downtime, scheduled downtime, engineering, standby, and
                    productive time — and derives availability and utilization
                    FROM THOSE STATES.
```

```
[C6-R2]  SEMI. "SEMI E10 Specification for Equipment Reliability, Availability
         and Maintainability." SEMI Standards programme page.
         URL:       https://www.semi.org/en/Standards/CTR_031244
                    https://www.semi.org/en/update-semi-e10-and-future-semi-equipment-performance-and-productivity-standards
         Retrieved: 2026-08-11T11:46Z (2026-08-11T19:46+0800)
         Verified:  PUBLISHER-ABSTRACT — the standards body's own pages.
         Supports:  C6. Confirms purpose: a common measurement basis between
                    equipment suppliers and users.
```

```
[C6-R3]  IEEE International Roadmap for Devices and Systems (IRDS™), 2023
         Edition — Factory Integration chapter. IEEE Standards Association
         Industry Connections programme, sponsored by the IEEE Rebooting
         Computing Initiative.
         URL:       https://irds.ieee.org/images/files/pdf/2023/2023IRDS_FAC.pdf
         Retrieved: 2026-08-12T (round-4 recency audit, §P)
         Verified:  OPEN-ACCESS — published without paywall by IEEE on the
                    roadmap's own site, and freely re-downloadable by anyone
                    checking this entry. The PDF is not machine-readable by the
                    retrieval tool used, so the substantive statements are taken
                    from the chapter's indexed summary; recorded at that weaker
                    level deliberately rather than overstated.
         Supports:  C6, and it is this file's REQUIRED CURRENT INSTITUTIONAL
                    INDUSTRY SOURCE (see §P). Substantive points: the Factory
                    Integration chapter's stated scope is the manufacturing
                    infrastructure needed to produce at affordable cost and high
                    volume, and its named 2023 topics include STANDARDISED
                    EQUIPMENT METRICS and WAIT-TIME WASTE REDUCTION — i.e. the
                    modern industry frame for exactly the capacity-and-queueing
                    quantities C4/C6/C8/C15 are about.
         ⚠ REPLACES the ITRS 2007 Factory Integration chapter, which occupied
                    this slot until 2026-08-12 and failed the round-4 recency
                    audit on a DEMONSTRABLE ground rather than a stylistic one:
                    the ITRS issued its FINAL roadmap in 2016 and was superseded
                    in May 2016 by the IEEE IRDS, so the previous entry cited a
                    19-year-old chapter of a programme that no longer exists.
                    The replacement is the SAME body of industry roadmap work
                    under its current, actively maintained name — not a
                    different authority.
```

```
[C6-R4]  ⚠ WITHDRAWN 2026-08-11 (round 2 audit, §2.1). This slot previously
         cited two VENDOR MARKETING pages (a SaaS incident-management KPI page
         and a UPS manufacturer's FAQ) for the availability formula. They were
         mutually consistent and not AI-generated, but a vendor page is not an
         acceptable authority for a formula that sets this project's capacity
         denominator. Replaced by [C13-R1], [C13-R2] and [C13-R3] in §H, which
         are respectively a government technical report, a peer-reviewed journal
         article, and the SEMI standards body. The withdrawal is recorded rather
         than silently deleted, because "which sources were rejected, and why" is
         itself part of the evidence.
```

### D.2 — SEMI E47.1 / E1.9: the 25-wafer carrier (supports **C7**)

```
[C7-R1]  SEMI E47.1 — "Mechanical Specification for FOUPs Used to Transport and
         Store 300 mm Wafers." SEMI.
         Identifier: SEMI E47.1 (store product code E04701)
         URL:       https://store-us.semi.org/products/e04701-semi-e47-1-mechanical-specification-for-foups-used-to-transport-and-store-300-mm-wafers
         Retrieved: 2026-08-11T11:50Z (2026-08-11T19:50+0800)
         Verified:  PUBLISHER-ABSTRACT — the standards body's own listing.
         Supports:  C7. A FOUP is an E47.1-compliant box with an E1.9-compliant
                    cassette holding 25 or fewer wafers.
```

```
[C7-R2]  Entegris. "Manual SB300 Full-Pitch Front Opening Shipping Boxes (FOSBs)
         for 300 mm Wafers." Product documentation.
         URL:       https://www.entegris.com/content/dam/product-assets/sb300fullpitchfrontopeningshippingboxesfosbs/manual-sb300-fosb-for-300mm-wafers-7429.pdf
         Retrieved: 2026-08-11T11:50Z (2026-08-11T19:50+0800)
         Verified:  CORROBORATIVE — a manufacturer's own datasheet for a
                    standards-compliant product.
         Supports:  C7.
```

```
[C7-R3]  ePAK. "300 mm FOUP Wafer Carrier" product specification — 25 × 300 mm
         wafers at 10 mm pitch, first wafer at 44 mm nominal from the horizontal
         datum plane per SEMI E47.1.
         URL:       https://www.epak.com/products/efoup-wafer-handling/
         Retrieved: 2026-08-11T11:50Z (2026-08-11T19:50+0800)
         Verified:  CORROBORATIVE — a second, independent manufacturer stating
                    the same capacity and citing the same standard.
         Supports:  C7. Two independent vendors agreeing with the standards body
                    is the corroboration pattern this file requires.
```

**Consistency check against this project's own frozen DDL, executed 2026-08-11:**
`sql/create_tables_phase1.sql` declares `wafers_per_lot INTEGER NOT NULL DEFAULT 25
CHECK(wafers_per_lot BETWEEN 1 AND 25)`, `WAFER.wafer_seq CHECK(wafer_seq BETWEEN
1 AND 25)` and `wafer_size_mm IN (150, 200, 300)`. These agree with C7. **The frozen
DDL was already right; this file only records why.**

---

## E. Simulation verification and validation — **G2-b's actual discipline** (supports **C9**)

> Added round 2. The project has been treating "is the simulation defensible in
> domain terms?" as an unsolved problem of its own invention. **It is not.** It is
> a named discipline with a standard methodology and a canonical reference author.
> This section is the single most consequential addition in this file.

```
[C9-R1]  Sargent, R. G. "Verification and validation of simulation models."
         Proceedings of the Winter Simulation Conference — published and revised
         across many editions; the 2005, 1998, 2008 and 2013 proceedings entries
         were all located.
         URL:       https://dl.acm.org/doi/10.5555/1162708.1162736   (WSC 2005)
                    https://dl.acm.org/doi/10.5555/293172.293216     (WSC 1998)
                    https://dl.acm.org/doi/abs/10.5555/1516744.1516780 (WSC 2008)
                    https://dl.acm.org/doi/abs/10.5555/2675983.2676023 (WSC 2013,
                    "An introduction to verification and validation of simulation
                    models")
         Retrieved: 2026-08-11T12:05Z (2026-08-11T20:05+0800)
         Verified:  PUBLISHER-ABSTRACT — ACM Digital Library records for four
                    separate editions, confirming author, title and venue.
         Supports:  C9. The standard framework separates VERIFICATION ("is the
                    model implemented correctly?") from VALIDATION ("is the model
                    an adequate representation of the real system for its intended
                    use?"). THE SECOND HALF IS WHAT THIS PROJECT CALLS G2-b, AND
                    IT HAS A LITERATURE. Named techniques include conceptual-model
                    validation, face validity by domain experts, degenerate and
                    extreme-condition tests, internal-validity replication,
                    fixed-value / trace testing, and comparison to other models.
```

```
[C9-R2]  Sargent, R. G. (1982). "Verification and validation of simulation
         models." Chapter IX in F. E. Cellier (Ed.), Progress in Modelling and
         Simulation, 159–169. London: Academic Press.
         Retrieved: 2026-08-11T12:05Z (2026-08-11T20:05+0800)
         Verified:  BIBLIOGRAPHIC — book chapter, editor, pages and publisher
                    confirmed through indexed citation records.
         Supports:  C9. The earliest formulation, cited to show the framework is
                    four decades established rather than a recent fashion.
```

```
[C9-R3]  Sargent, R. G. (1992). "Validation and verification of simulation
         models." Proceedings of the 24th Winter Simulation Conference.
         Identifier: DOI 10.1145/167293.167311  (observed)
         URL:       https://dl.acm.org/doi/10.1145/167293.167311
         Retrieved: 2026-08-11T12:05Z (2026-08-11T20:05+0800)
         Verified:  PUBLISHER-ABSTRACT — ACM DL, with an observed DOI.
         Supports:  C9.
```

```
[C9-R4]  Sargent, R. G. (1987). "An overview of verification and validation of
         simulation models." Proceedings of the 19th Winter Simulation Conference.
         Identifier: DOI 10.1145/318371.318379  (observed)
         URL:       https://dl.acm.org/doi/10.1145/318371.318379
         Retrieved: 2026-08-11T12:05Z (2026-08-11T20:05+0800)
         Verified:  PUBLISHER-ABSTRACT — ACM DL, with an observed DOI.
         Supports:  C9.
```

```
[C9-R5]  NASA-STD-7009B, "Standard for Models and Simulations." National
         Aeronautics and Space Administration, Office of the Chief Engineer.
         Revision B, effective date 2024-03-05.
         URL:       https://standards.nasa.gov/standard/NASA/NASA-STD-7009
                    https://standards.nasa.gov/sites/default/files/standards/NASA/B/1/NASA-STD-7009B-Final-3-5-2024.pdf
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  OPEN-ACCESS + PUBLISHER-CONFIRMED — the standard number,
                    revision letter, approval date and issuing office were read
                    from NASA's own standards portal page for this document.
                    The full PDF is openly downloadable; it was fetched but is
                    not machine-readable by the retrieval tool used, so the
                    eight-factor list below comes from the portal's own
                    description and the standard's indexed summary, not from
                    reading the PDF body. Recorded at that level deliberately.
         Supports:  C9, and it is this section's CURRENT INSTITUTIONAL anchor —
                    a 2024 government technical standard rather than a
                    1982–2013 methodology line alone. Its credibility
                    assessment names eight factors: Verification, Validation,
                    Input Pedigree, Results Uncertainty, Results Robustness,
                    Use History, M&S Management, and People Qualifications.
                    THE OPERATIVE POINT FOR THIS PROJECT: credibility is
                    assessed and REPORTED as a set of named, separable factors
                    accompanying a result — which is the same shape as the
                    PlausibilityReport ruling (a reviewer needs a reported
                    artefact, not a green assertion), reached independently by
                    this project and confirmed here by a standards body.
         ⚠ ASSUMPTION CHECK: NASA-STD-7009 was written for high-consequence
                    engineering M&S and is, in NASA's own listing, an endorsed
                    but NOT MANDATORY standard. It is used here as a source for
                    WHAT MUST BE RECORDED about a model (assumptions,
                    limitations, credibility factors), never as a compliance
                    claim. This project does not assert NASA-STD-7009
                    conformance, and no artefact may say that it does — the
                    same discipline F5 applies to SEMI E10.
```

> **Added 2026-08-12, Step 1 of the Q2 domain-knowledge review.** The two
> entries below are what `docs/modelling_assumptions.md` cites directly for
> its own existence — the discipline of writing DOWN what a model does not
> represent, and why, is "conceptual model validation" by name, not an
> invention of this project's.

```
[C9-R6]  Robinson, S. (2008). "Conceptual modelling for simulation Part I:
         definition and requirements." Journal of the Operational Research
         Society, 59(3), 278–290.
         Identifier: DOI 10.1057/palgrave.jors.2602368  (observed)
         URL:       https://www.tandfonline.com/doi/abs/10.1057/palgrave.jors.2602368
                    https://wrap.warwick.ac.uk/id/eprint/30324/
         Retrieved: 2026-08-12T (Step 1 of the Q2 domain-knowledge review)
         Verified:  PUBLISHER-ABSTRACT — Taylor & Francis record and an
                    independent institutional-repository record (Warwick WRAP)
                    agree on journal, volume(issue), pages and year. Full text
                    is paywalled at both; not read.
         Supports:  C9. Proposes a formal DEFINITION of a conceptual model and
                    its four requirements — VALIDITY, CREDIBILITY, UTILITY and
                    FEASIBILITY — and states the need to develop the SIMPLEST
                    model possible. `docs/modelling_assumptions.md` is this
                    project's executable answer to that fourth requirement: a
                    record of which simplifications were chosen and why, so
                    "develop the simplest model possible" is a decision a
                    reviewer can inspect rather than a slogan.
```

```
[C9-R7]  Balci, O. (1997). "Verification, validation and accreditation of
         simulation models." Proceedings of the 29th Conference on Winter
         Simulation (WSC '97), 135–141.
         Identifier: DOI 10.1145/268437.268462  (observed)
         URL:       https://dl.acm.org/doi/10.1145/268437.268462
         Retrieved: 2026-08-12T (Step 1 of the Q2 domain-knowledge review)
         Verified:  PUBLISHER-ABSTRACT — ACM Digital Library record with an
                    observed DOI.
         Supports:  C9. Fifteen guiding principles for VV&A and the
                    distinction between four validity types — conceptual
                    model, model verification, operational, and data validity.
                    Independent of the Sargent line ([C9-R1]-[C9-R4]): a
                    different author, a different WSC year, the same
                    discipline reaching the same conclusion that CONCEPTUAL
                    MODEL validity is checked BEFORE the code is, which is the
                    order this project's own workflow now follows
                    (`docs/modelling_assumptions.md` was written 2026-08-12,
                    before T09 opened S3 and therefore before any T09-T13
                    implementation existed).
```

---

## F. Output analysis: the initial transient (supports **C10**)

```
[C10-R1] Law, A. M., & Kelton, W. D. Simulation Modeling and Analysis.
         New York: McGraw-Hill. (3rd edition, 2000; later editions by Law.)
         URL:       https://books.google.com/books/about/Simulation_Modeling_and_Analysis.html?id=QqkZAQAAIAAJ
         Retrieved: 2026-08-11T12:07Z (2026-08-11T20:07+0800)
         Verified:  BIBLIOGRAPHIC — authors, title, publisher and edition
                    confirmed; text not read.
         Supports:  C10, C11, C12. The standard reference covering all three:
                    warm-up determination via Welch's graphical procedure,
                    replication–deletion for steady-state estimation, and
                    variance-reduction including common random numbers.
```

```
[C10-R2] Hoad, K., Robinson, S., & Davies, R. (2010). "Automating warm-up
         length estimation." Journal of the Operational Research Society,
         61(9), 1389–1403.
         Identifier: DOI 10.1057/jors.2009.87  (observed)
         URL:       https://link.springer.com/article/10.1057/jors.2009.87
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  PUBLISHER-ABSTRACT — Springer/JORS record with an observed
                    DOI.
         Supports:  C10. Confirms warm-up estimation is an active, non-trivial
                    METHODOLOGICAL question rather than a rule of thumb — which
                    is the substance of ruling O.3 (a warm-up length cannot
                    honestly be fixed at seed time).
         ⚠ REPOINTED 2026-08-12. This slot previously cited two ResearchGate
                    pages, and the entry itself said ResearchGate is an
                    author-upload repository rather than a publisher. Round-4
                    rule (a) does not accept an upload repository as the
                    canonical record when a publisher record exists, and one
                    does. Same papers, same authors, publisher record.
```

```
[C10-R3] Proceedings of the 2013 Winter Simulation Conference (INFORMS
         Simulation Society open proceedings archive).
         URL:       https://informs-sim.org/wsc13papers/includes/files/028.pdf
         Retrieved: 2026-08-11T12:07Z (2026-08-11T20:07+0800)
         Verified:  BIBLIOGRAPHIC — hosted on the professional society's own open
                    archive. PDF not machine-readable by the retrieval tool.
         Supports:  C10, corroborative.
```

**Substantive statement, carried by [C10-R1]:** steady-state studies must delay
data collection until initial transient effects have dissipated; the
replication–deletion approach discards the first portion of each run to remove
startup bias, with the warm-up length determined by Welch's graphical approach.

---

## G. Comparing systems: replications, paired-t, and Common Random Numbers (supports **C11**, **C12**)

```
[C11-R1] Goldsman, D. "Comparing Systems." Module 10, ISyE 6644 Simulation.
         H. Milton Stewart School of Industrial and Systems Engineering,
         Georgia Institute of Technology.
         URL:       https://www2.isye.gatech.edu/~sman/courses/6644/Module10-ComparingSystems-201128.pdf
         Retrieved: 2026-08-11T12:08Z (2026-08-11T20:08+0800)
         Verified:  BIBLIOGRAPHIC + indexed excerpt — institutional course
                    material from a leading simulation group, authored by a
                    recognised authority on simulation output analysis.
         Supports:  C11, C12. Indexed substantive statements:
                    (a) a paired-t confidence interval is formed by taking b
                        REPLICATIONS from each system and analysing their
                        DIFFERENCES;
                    (b) the interval is "very efficient if the correlation
                        between the two systems is positive" — which is what CRN
                        induces;
                    (c) CRN means using the same pseudo-random numbers "in
                        exactly the same ways for corresponding runs of each of
                        the competing systems".
```

```
[C11-R2] Banks, J., Carson, J. S., Nelson, B. L., & Nicol, D. M.
         Discrete-Event System Simulation. Upper Saddle River, NJ: Pearson
         Prentice Hall. (4th ed. ISBN 9780130887023; 5th ed. ISBN 9780136062127.)
         URL:       https://link.springer.com/article/10.1057/palgrave.jos.4250022
                    (review record in the Journal of Simulation)
                    https://experts.illinois.edu/en/publications/discrete-event-system-simulation-2/
         Retrieved: 2026-08-11T12:14Z (2026-08-11T20:14+0800)
         Verified:  BIBLIOGRAPHIC — authors, title, publisher and two edition
                    ISBNs confirmed; independently corroborated by a university
                    publication record and a journal review record. Text not read.
         Supports:  C11. The textbook carries a dedicated chapter, "Comparison and
                    Evaluation of Alternative System Designs", covering
                    confidence intervals for comparing expected performance
                    across systems. Added in round 2 because C11 — the claim
                    behind F9, the largest defect found — had only ONE reference
                    and this file's own rule requires three.
```

```
[C11-R3] Ranking, selection and multiple-comparison procedures for discrete-event
         simulation — survey literature. Representative records:
         "Discrete-Event Simulation Optimization Using Ranking, Selection, and
         Multiple Comparison Procedures: A Survey"; and the Hsu–Nelson multiple
         comparisons with the best (MCB) line of work.
         URL:       https://www.researchgate.net/publication/220136266_Discrete-Event_Simulation_Optimization_Using_Ranking_Selection_and_Multiple_Comparison_Procedures_A_Survey
                    https://arxiv.org/pdf/2503.11773
         Retrieved: 2026-08-11T12:14Z (2026-08-11T20:14+0800)
         Verified:  BIBLIOGRAPHIC / OPEN-ACCESS. The first host is an
                    author-upload repository and is recorded at that weaker
                    level; the arXiv record is open access.
         Supports:  C11. Establishes that selecting "the best" among several
                    simulated alternatives is a formal statistical procedure with
                    a guarantee, not a comparison of point estimates. DIRECTLY
                    RELEVANT: `ATT-P0-004` defines SEVEN scenarios, so T25 is a
                    multiple-comparison problem, not a pairwise one — and
                    comparing seven point estimates has no error control at all.
```

```
[C11-R4] Hoad, K., Robinson, S., & Davies, R. (2010). "Automated selection of
         the number of replications for a discrete-event simulation."
         Journal of the Operational Research Society, 61(11), 1632–1644.
         Identifier: DOI 10.1057/jors.2009.121  (observed)
         URL:       https://link.springer.com/article/10.1057/jors.2009.121
                    https://wrap.warwick.ac.uk/id/eprint/5071/
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  PUBLISHER-ABSTRACT — Springer/JORS record with an observed
                    DOI, independently mirrored by the authors' institutional
                    repository (Warwick WRAP).
         Supports:  C11, and it is the reference F9 most directly needs: it
                    addresses HOW MANY REPLICATIONS a discrete-event simulation
                    requires, as an automatable decision rather than a rule of
                    thumb. Whoever eventually rules on F9 should read this
                    before choosing a replication count.
         ⚠ REPLACES a self-referential entry that pointed back at [C11-R1]
                    (the same Goldsman course module) and therefore inflated
                    C11's count without adding an independent artefact. Found
                    2026-08-12 by the round-4 audit; it is the same padding
                    shape the round-2 self-check found in C4, and the reason
                    §P adds a DEDICATED-entry floor to the structural guard.
```

```
[C12-R1] Schruben, L. W. (2011). "Common Random Numbers." In Wiley Encyclopedia
         of Operations Research and Management Science. Hoboken, NJ: Wiley.
         Identifier: DOI 10.1002/9780470400531.eorms0166  (observed)
         URL:       https://onlinelibrary.wiley.com/doi/abs/10.1002/9780470400531.eorms0166
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  PUBLISHER-ABSTRACT — Wiley Online Library record, with an
                    observed DOI. A commissioned, edited encyclopedia article in
                    the field's own reference work, by a recognised authority on
                    simulation experiment design.
         Supports:  C12. Carries the DEFINITION and the standard taxonomy
                    position of CRN among the variance-reduction techniques —
                    the role the withdrawn entry below was doing without the
                    authority to do it.
         ⚠ REPLACES a Wikipedia "Variance reduction" article, withdrawn
                    2026-08-12 for the same reason as the Wikipedia entry once
                    at [C3-R3]: rule (a) requires a publicly reviewable
                    AUTHORITY, and a crowd-edited tertiary page is not one, even
                    when it is correct and even when it is labelled
                    non-load-bearing. Counting it toward C12's three left C12
                    effectively carried by ONE solid reference ([C12-R3]).
```

```
[C12-R2] "The Method of Common Random Numbers: An Example."
         Wolfram Demonstrations Project.
         URL:       https://demonstrations.wolfram.com/TheMethodOfCommonRandomNumbersAnExample/
         Retrieved: 2026-08-11T12:08Z (2026-08-11T20:08+0800)
         Verified:  PUBLISHER-ABSTRACT — a moderated, peer-reviewed demonstration
                    archive. Confirms CRN "only applies when comparing two or
                    more alternative scenarios of a single system" — the exact
                    scope of T25.
         Supports:  C12.
```

```
[C12-R3] Applied studies of variance-reduction effectiveness in manufacturing
         discrete-event simulation. Representative open-access records:
         "Investigating the effectiveness of Variance Reduction Techniques in
         Manufacturing, Call Center and Cross-docking Discrete Event Simulation
         Models"; "An Investigation of the Sequential Sampling Method for
         Crossdocking Simulation Output Variance Reduction."
         URL:       https://arxiv.org/pdf/1305.7424
                    https://arxiv.org/pdf/0803.1985
         Retrieved: 2026-08-11T12:08Z (2026-08-11T20:08+0800)
         Verified:  OPEN-ACCESS preprint records (arXiv).
         Supports:  C12. Confirms the two implementation requirements this
                    project must satisfy: **dedicating a different stream to each
                    source of model randomness**, and **synchronisation** — a
                    given random number must be used for the SAME PURPOSE in
                    every configuration compared. See F10.
```

---

## H. Reliability and maintainability distributions (supports **C13**, replaces the withdrawn [C6-R4])

```
[C13-R1] "A Study of the Application of the Lognormal Distribution [to
         Maintainability]." Defense Technical Information Center, ADA072320.
         URL:       https://apps.dtic.mil/sti/tr/pdf/ADA072320.pdf
         Retrieved: 2026-08-11T12:09Z (2026-08-11T20:09+0800)
         Verified:  BIBLIOGRAPHIC — a US Government technical report held in the
                    DTIC public archive. PDF not machine-readable by the tool.
         Supports:  C13. Government specifications favour the lognormal
                    distribution as best representing active repair/restoration
                    time — which is the authority behind the frozen DDL's
                    `repair_distribution` default of `'lognormal'`.
```

```
[C13-R2] "Suitability of the lognormal distribution for corrective maintenance
         repair times." Reliability Engineering (Elsevier), 1984.
         URL:       https://www.sciencedirect.com/science/article/abs/pii/0143817484900416
         Retrieved: 2026-08-11T12:09Z (2026-08-11T20:09+0800)
         Verified:  PUBLISHER-ABSTRACT — Elsevier/ScienceDirect record.
         Supports:  C13. A peer-reviewed examination of the very question, rather
                    than an assertion that lognormal is conventional.
```

```
[C13-R3] Scholz, F. "Weibull Reliability Analysis." Department of Statistics,
         University of Washington.
         URL:       https://faculty.washington.edu/fscholz/Reports/weibullanalysis.pdf
         Retrieved: 2026-08-11T12:09Z (2026-08-11T20:09+0800)
         Verified:  BIBLIOGRAPHIC — institutional (UW Statistics) teaching/report
                    material by a named statistician.
         Supports:  C13. The Weibull shape parameter governs the hazard: β = 1
                    gives a CONSTANT hazard rate and the Weibull reduces exactly
                    to the exponential (random/chance failures); β > 1 gives an
                    increasing hazard (wear-out).
```

```
[C13-R4] "Probability Distributions Used in Reliability Engineering."
         Center for Risk and Reliability, University of Maryland.
         URL:       https://crr.umd.edu/sites/crr.umd.edu/files/Free%20Ebook%20Probability%20Distributions%20Used%20in%20Reliability%20Engineering.pdf
         Retrieved: 2026-08-11T12:09Z (2026-08-11T20:09+0800)
         Verified:  BIBLIOGRAPHIC — freely published by a university research
                    centre.
         Supports:  C13, corroborative across the whole distribution family.
```

---

## I. Dispatching rules — published relative behaviour (supports **C14**)

```
[C14-R1] "A survey of dispatching rules for operational control in wafer
         fabrication." IFAC Proceedings Volumes (Elsevier).
         URL:       https://www.sciencedirect.com/science/article/pii/S1474667015360833
         Retrieved: 2026-08-11T12:10Z (2026-08-11T20:10+0800)
         Verified:  PUBLISHER-ABSTRACT — Elsevier/ScienceDirect record.
         Supports:  C14. Confirms dispatching rules are the most commonly used
                    shop-floor control tool in this industry, and enumerates the
                    standard family: FIFO, SPT, EDD, SRPT, CR.
```

```
[C14-R2] "Comparison of Due-date Oriented Dispatch Rules in Semiconductor
         Manufacturing."
         URL:       https://www.researchgate.net/publication/2859216_Comparison_of_Due-date_Oriented_Dispatch_Rules_in_Semiconductor_Manufacturing
         Retrieved: 2026-08-11T12:10Z (2026-08-11T20:10+0800)
         Verified:  BIBLIOGRAPHIC — author-upload repository record; recorded at
                    this weaker level deliberately.
         Supports:  C14. Indexed findings that give T14/T29 a published baseline:
                    EDD has almost no positive on-time-delivery effect versus
                    FIFO; CR and Operation Due Date reduce tardiness
                    considerably; ODD is more robust than CR when target cycle
                    times are set below the FIFO average.
```

```
[C14-R3] Mönch, L., Fowler, J. W., & Mason, S. J. (2013) — see [C5-R3].
         Supports:  C14. The monograph treats dispatching and scheduling for this
                    exact domain and is the strongest of the three.
```

```
[C14-R4] Wein, L. M. (1988) — see [C5-R2].
         Supports:  C14. The classic demonstration that input release and dispatch
                    policy dominate fab cycle time.
```

```
[C14-R5] "Scalability of Reinforcement Learning Methods for Dispatching in
         Semiconductor Frontend Fabs: A Comparison of Open-Source Models with
         Real Industry Datasets." arXiv preprint (2025).
         URL:       https://arxiv.org/abs/2505.11135
                    https://arxiv.org/pdf/2505.11135
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  OPEN-ACCESS preprint record (arXiv). Recorded as a preprint,
                    NOT as a peer-reviewed article — the distinction is kept
                    because this file's own rules require it.
         Supports:  C14, and it discharges the round-4 recency requirement that
                    C14 previously failed outright (its other four entries date
                    from 1988–2013). Two points are directly usable here:
                    (a) it benchmarks the classical dispatching family — FIFO,
                        CR, SRPT, SPT, EDD — against each other, so C14's
                        "published relative behaviour" claim now has a CURRENT
                        comparison and not only 1990s ones;
                    (b) it runs that comparison on the INTEL MINIFAB model among
                        others, which is independent corroboration that Minifab
                        remains a live benchmark topology and not a historical
                        curiosity.
         ⚠ ASSUMPTION CHECK: its own subject is reinforcement-learning
                    dispatching, which this project does NOT build (ADR-008 and
                    FDF-29 lock the online decision layer to GA/PSO, and
                    ADR-007 forbids a local model runtime). Only its
                    CLASSICAL-RULE BASELINE is usable here. Nothing in this
                    entry licenses an RL dispatcher.
```

---

## J. Equipment productivity metrics and the word "utilization" (supports **C15**)

```
[C15-R1] SEMI E79 — "Specification for Definition and Measurement of Equipment
         Productivity." SEMI. (store product code E07900)
         URL:       https://store-us.semi.org/products/e07900-semi-e79-specification-for-definition-and-measurement-of-equipment-productivity
                    https://www.semi.org/en/products-services/standards/step/equipment-performance-metrics
         Retrieved: 2026-08-11T12:10Z (2026-08-11T20:10+0800)
         Verified:  PUBLISHER-ABSTRACT — the standards body's own pages. Standard
                    text is paid; NOT read.
         Supports:  C15, F13. E79 defines Overall Equipment Efficiency (OEE) and
                    throughput; **SEMI's own description states that E10 is the
                    foundation for E79 and that a MAPPING exists between E10
                    states and E79 OEE.** So E10 utilization and E79 OEE are
                    related but distinct, and neither is the queueing ρ.
```

```
[C15-R2] "From overall equipment efficiency (OEE) to overall Fab effectiveness
         (OFE)." Materials Science in Semiconductor Processing (Elsevier).
         URL:       https://www.sciencedirect.com/science/article/abs/pii/S1369800103000118
                    https://publica.fraunhofer.de/entities/publication/b3a2c6ad-057b-41f1-b2b9-8d4e90fc03a4
         Retrieved: 2026-08-11T12:10Z (2026-08-11T20:10+0800)
         Verified:  PUBLISHER-ABSTRACT — Elsevier record, independently mirrored
                    in the Fraunhofer institutional repository.
         Supports:  C15. Establishes that equipment-level OEE does not aggregate
                    naively to a fab-level effectiveness measure — the exact trap
                    a dashboard KPI falls into.
```

```
[C15-R3] SEMI E10 — see [C6-R1], [C6-R2].
         Supports:  C15. The six-state basis, which is a THIRD definition again.
```

```
[C15-R4] Aurand & Miller (1997) — see [C8-R1].
         Supports:  C15. Uses "bottleneck utilization percentage" — a FOURTH
                    sense, and the one the operating curve actually needs.
```

```
[C15-R5] IEEE International Roadmap for Devices and Systems (IRDS™), 2023
         Edition — Factory Integration chapter. Full entry at [C6-R3].
         URL:       https://irds.ieee.org/images/files/pdf/2023/2023IRDS_FAC.pdf
         Retrieved: 2026-08-12T (round-4 audit, §P)
         Verified:  OPEN-ACCESS (PDF not machine-readable; substantive point
                    from the chapter's indexed summary).
         Supports:  C15, and supplies its post-2014 institutional source.
                    STANDARDISED EQUIPMENT METRICS is a named 2023 Factory
                    Integration topic — i.e. the industry's own roadmap still
                    lists metric standardisation as OPEN WORK. That is
                    independent, current confirmation of F13: the ambiguity of
                    "utilization" is not this project's local confusion, it is
                    the state of the field, which is why naming the SENSE in
                    the symbol is the right response rather than picking one
                    and calling it canonical.
```

---

## K. Findings that CHANGE this project's design (round 1)

> Each finding states what was believed, what the sources actually say, and what
> must change. These are the reason this file exists — the review found five real
> corrections and one confirmation, and **one of them inverts the proposed rule.**

### ⚠ F1 — `ρ < 1` is NECESSARY but NOT SUFFICIENT. The proposed invariant was stated backwards.

**Believed:** "ρ ≥ 1 ⇒ WIP diverges" and, implicitly, "ρ < 1 ⇒ the fab is sound."

**Sources say:** the first half is right ([C1-R1], [C1-R3]). **The second half is
false for exactly this project's kind of system.** In a multiclass / re-entrant
network under a static buffer priority discipline, every station can have
utilization below 1 and the network can still be unstable ([F1-R1], [F1-R2],
[F1-R4]). Stability under ρ < 1 is guaranteed for generalised Jackson networks and
for specific disciplines — FIFO in Kelly-type networks, HLPPS, EDF — **but not for
arbitrary priority policies** ([F1-R4]).

**Why this hits THIS project squarely, not hypothetically:**
- `main.md` §3 / FDF-16 define a four-tier precedence — Reactive Override >
  priority_class > dynamic_priority > FIFO. That is a **priority discipline**, and
  only its tier-4 baseline is the FIFO case the literature calls safe.
- ADR-020 added `LOT_HISTORY.visit_seq` precisely so a lot may **revisit** a step.
  That is the re-entrant structure the counterexamples are built on.

**Change required:**
1. The seed-time invariant must be labelled a **necessary condition**, and its
   failure message must say so. It may never be presented as proof of a sound fab.
2. A **dynamic** WIP-boundedness check is mandatory once a dispatch policy exists.
   This promotes the "per-Spring domain invariants" option from *nice to have* to
   **required** — the seed check alone cannot discharge G2-b.
3. T14 (PriorityResolver) and T17 (reactive override) inherit a sourced warning:
   a priority policy can destabilise a network that FIFO keeps stable. A
   FIFO-versus-OPT comparison that shows OPT with *higher* WIP is therefore a
   known phenomenon to investigate, not automatically a bug.

### F2 — ρ must be read at the BOTTLENECK, not averaged

**Sources:** the industry-standard Operating Curve takes **bottleneck utilization**
as one of its two inputs ([C8-R1]); Factory Physics builds on the bottleneck rate
([C2-R3]).

**Change required:** compute ρ **per `EQUIPMENT_GROUP`** and evaluate the maximum.
A line-average ρ of 0.7 can hide one group at 1.2 — and an averaged invariant would
pass on a fab that cannot run.

### F3 — Nominal capacity is the wrong denominator; availability must discount it

**Sources:** effective capacity is nominal capacity reduced by outages
([C2-R3] Factory Physics' effective-process-time treatment); inherent availability
A = MTBF/(MTBF+MTTR) ([C6-R4]); E10 formalises equipment states and utilization
([C6-R1]).

**Change required:** `EQUIPMENT_GROUP` already carries `mtbf_minutes` and
`mttr_mean_minutes`, so ρ must use effective capacity. **Omitting availability
makes the invariant pass on an overloaded fab** — with a 0.85-availability tool
set, a nominal ρ of 0.95 is an effective ρ of ~1.12, i.e. unstable while the naive
check reports "fine".

### F4 — `ρ < 1` is not a useful threshold; bound the X-factor instead

**Sources:** queue time scales as ρ/(1−ρ) ([C1-R2], [C3-R1], [C3-R2]); the
operating curve is expressed in terms of the cycle-time multiplier X ([C8-R1]).

**Change required:** ρ = 0.99 satisfies "ρ < 1" and implies a queue-time factor
about 99× that of ρ = 0.5. A scenario at ρ = 0.99 is stable and useless. The
invariant should therefore bound the implied X-factor, and CALM vs STRESS should be
defined as **bottleneck-utilization bands** with a stated X-factor ceiling — which
finally gives ATT-P0-004's `profile: CALM|STRESS` a definition it has never had.

### F5 — Do not claim SEMI E10 conformance from MTBF/MTTR columns

**Sources:** E10 derives availability and utilization from six mutually exclusive
equipment **states** ([C6-R1]); the MTBF/MTTR form is inherent availability and
explicitly excludes scheduled downtime ([C6-R4]).

**Change required:** the two are different definitions. This project may use the
MTBF/MTTR form — it is what the DDL carries — but no artefact, docstring, KPI name
or interview claim may describe the result as an E10 metric. If E10 alignment is
ever wanted, it is a separate, sourced decision, and `EQUIPMENT_PM_SCHEDULE`
(scheduled downtime) is the column set it would have to consume.

### F6 — Multi-server and batching: the condition is λ < c·μ, not λ < μ

**Sources:** the general criterion is offered load below **capacity** ([C1-R1]);
the M/M/1 form quoted in most teaching material is the single-server special case
([C1-R3]).

**Change required:** an `EQUIPMENT_GROUP` holds several `EQUIPMENT` rows and each
carries `capacity_lots >= 1`, so the denominator is `Σ(equipment × capacity_lots)`,
not one server. Using the single-server form would understate capacity and fail a
sound fab — the opposite error to F3, and equally wrong.

**Corrected 2026-08-18 (T10, second architecture-guardian review).** This
finding's own text previously put `speed_factor` INSIDE the denominator
(`Σ(equipment × capacity_lots × speed_factor)`). That was wrong once T10 also
started scaling the DEMAND side by the same column
(`ProcessTimeModel.nominal_minutes`) — dividing on one side and multiplying
on the other for the SAME factor double-counts it, moving `rho` by
`1/speed_factor²` instead of `1/speed_factor`. `speed_factor` is applied
EXACTLY ONCE, on the duration side, never here (`INV-T10-04b`,
`models/plausibility.py::_station_loads`).

---

## L. Round-2 findings (2026-08-11) — from the assumption audit and the whole-project sweep

### F7 — The X-factor reference model was wrong: service here is not exponential

**Believed:** `X_implied = 1/(1−ρ)`, quietly the **M/M/1** result.

**Sources say:** M/M/1 assumes exponential service, i.e. c_s = 1 ([C1-R3], now
re-scoped). The general form is Kingman/VUT, Wq ≈ ((c_a² + c_s²)/2)·(ρ/(1−ρ))·τ
([C3-R1], [C3-R3] for the form).

**Corrected 2026-08-18 (T10).** This finding previously described service time
as "near-deterministic" and stated `c_s` was **not** 0 only once outages were
added. Both halves of that were an artefact of `models/process_time.py` not
existing yet: `x_factor_service_only` hardcoded `c_s = 0` because nothing had
been built to decide otherwise (`OSF-T10-01`), and the finding's prose
described the hardcoded value as if it were a domain fact rather than a
placeholder. T10 built the model: service time is **stochastic** by
declaration (`configs/fab/fab_definition.yaml`'s `service_time` block,
lognormal, `cv` this project's own modelling choice — Q-SOURCE, no external
source), and `c_s` is that model's `service_time_cv`, read by BOTH
`x_factor_service_only` and `x_factor_with_outages` — never a literal in
either.

**Change required:** never use `1/(1−ρ)`. Compute the X-factor from VUT with
**explicitly stated `c_a` and `c_s`**, where `c_s` is `ProcessTimeModel.
service_time_scv`, with the failure/repair model's own inflation ADDED on top
for `x_factor_with_outages` (`_effective_process_scv`'s `c_0_sq` argument).
The two coefficients become **declared, reviewable inputs** — which is itself
a G2-b win: a reviewer can ask "why that variability?" and get an answer.

### F8 — Network-level stability needs a fluid model; station arithmetic cannot reach it

**Sources:** Dai (1995) states directly that nominal load below 1 at each station
is **not sufficient** for multiclass open networks, and gives the positive
criterion — the network is positive Harris recurrent if its **fluid limit model**
is stable ([C1-R5]).

**Change required:** this **closes** the question F1 opened, and closes it against
any seed-time arithmetic. The seed check is a *screen*, not a proof, and the file's
own language must never imply otherwise. It also gives the dynamic check its
correct shape: **observe whether scaled WIP settles or grows** over a long run —
which is the empirical shadow of a fluid-limit argument, and is implementable at
T13 without any new mathematics.

### ⚠⚠ F9 — THE LARGEST DEFECT FOUND: one run per scenario supports no comparison at all

**This is a whole-project finding and it invalidates a headline feature as specified.**

**The facts, from this project's own artefacts:**
- `ATT-P0-004 scenario_matrix` defines **seven** scenarios; **every one ends in
  `SEED42`** — a single, identical master seed.
- `configs/default_config.yaml` sets `runtime.master_seed: 42` and
  `duration_sim_minutes: 10080`.
- Nothing anywhere specifies **replications**.

**Therefore each scenario yields exactly ONE sample path, i.e. one point estimate
with NO variance estimate.**

**Sources say:** comparing two systems requires **b replications from each**, and
inference is made on the **differences** via a paired-t confidence interval
([C11-R1]). Without replications there is no interval, and with no interval a
statement that scenario A outperforms scenario B is **not supported at any
confidence level** — the observed difference cannot be separated from sampling
noise.

**What this hits:**

| Artefact | Consequence if unaddressed |
|---|---|
| **T25** scenario compare (`ScenarioCompareResult`, FDF-36) | Renders a chart comparing two noise-bearing point estimates. Exactly the "chart that renders and is simply wrong" failure INV-T03-08 and INV-T04-14 were written to prevent — one level up, and currently unguarded. |
| **ATT-P2-001** KPI dictionary | Every KPI is a single realisation; no dispersion is defined or reported. |
| **T29** acceptance / **ATT-P0-008** | An acceptance test asserting a KPI relationship between scenarios would be asserting on noise. |
| **T19** ETL / **ATT-P0-010** `KPISummary` | The DTO has no field for a replication index, a variance, or an interval. |
| **T32** demo | "The planner improved cycle time by X%" is unsupportable as a claim. |

**Why nobody caught it:** the project's determinism machinery is *excellent* and
answers a different question. `ACC-DET-001` asks "does the same input reproduce the
same output?" — a **verification** question. Statistical adequacy asks "is one run
enough to conclude anything?" — a **validation** question ([C9-R1]'s distinction).
Perfect determinism and zero statistical power are entirely compatible, and this
project has achieved exactly that pairing.

**Change required — and it is a PLANNING act, not a G5 fix:**
1. The owner rules whether the finished system runs **N replications per scenario**.
2. If yes, the reproduction identity must carry a **replication index**;
   `master_seed` becomes the seed of a *sequence* of replication seeds. **T04's
   design already supports this** — see F10.
3. `KPISummary` / `ScenarioCompareResult` need a dispersion field. That is **T19's
   and T25's** to design, by ADR, in their own diffs. **Nothing here is T08's**,
   except that T08's scenario config files must not foreclose it.
4. **Recorded, not fixed, today.** Under the G5 gate this is condition-1 satisfied
   (demonstrated from the artefacts) but condition-3 unclear — so it goes to the
   owner as a planning question, exactly as ADR-027 handled ownerless work.

### F10 — `RandomEngine` IS Common Random Numbers, built correctly, and used at half strength

**The project built a textbook variance-reduction mechanism without naming it.**

CRN requires two things ([C11-R1], [C12-R3]):

| CRN requirement | This project | Status |
|---|---|---|
| A **dedicated stream per source of randomness** | Seven named substreams (`ATT-P1-006`) | ✅ satisfied |
| **Synchronisation** — a given random number serves the SAME purpose in every configuration compared | `derived = sha256(f"{seed}:{name}")`, **name-addressed, allocation-order irrelevant** (INV-T04-12) | ✅ satisfied, and this is precisely the property CRN demands |
| A **different starting seed per replication pair** | `master_seed` is a single fixed value; no replication concept exists | ❌ **missing** |

**Two consequences, one pleasant and one not:**
- INV-T04-12's ruling — derivation by NAME, never by allocation order — was
  justified at the time on reproducibility grounds. It turns out to be the exact
  synchronisation condition the comparison literature requires. **The ruling was
  more right than its own reasoning knew**, and it should be cited as CRN
  synchronisation from now on, because that is a stronger and checkable claim.
- The missing third row is F9. The fix is not a redesign: it is supplying a
  **sequence** of master seeds instead of one. `RandomEngine` needs no change.

### F11 — Initial transient: KPIs from a fab that starts empty are biased

**Facts:** `duration_sim_minutes: 10080` (7 days) from an empty fab. WIP, queue
lengths and cycle time all start at zero and climb toward steady state.

**Sources say:** steady-state studies must delay data collection until the initial
transient dissipates, using replication–deletion with the warm-up length set by
Welch's graphical procedure ([C10-R1], corroborated by [C10-R2], [C10-R3]).
Independently, **Little's Law requires strict stationarity** ([C2-R1]) — so
computing WIP = TH × CT across the transient violates the law's own precondition.

**Change required:** the run needs a declared **warm-up period**, and KPIs must be
computed over the post-warm-up window. Owners: **T13** (must record enough to
identify the window), **T19** (must exclude it), **T29** (acceptance depends on
it). `SIMULATION_RUN` already persists `snapshot_interval_sim_minutes` for a
directly analogous reason (ADR-022: a digest cannot recover the interval a number
was measured at) — **a warm-up cut-off has exactly the same property and exactly
the same argument**, so if it is adopted it belongs in the same place, by ADR.

### F12 — The frozen DDL's distribution enums are correct, and now have authorities

`sql/create_tables_phase1.sql:157–160` constrains
`failure_distribution IN ('exponential','weibull')` and
`repair_distribution IN ('lognormal','exponential','constant')`.

- **exponential for time-to-failure** = constant hazard = random/chance failures;
  **Weibull with β = 1 reduces exactly to it**, β > 1 models wear-out ([C13-R3]).
  The two-value enum is therefore not arbitrary — it is "random failures" plus
  "ageing", the two regimes that matter.
- **lognormal for repair** is the standard maintainability choice, favoured by
  government specifications ([C13-R1]) and examined on its merits in the
  peer-reviewed literature ([C13-R2]).

**Caveat recorded rather than buried:** some reliability sources warn that the
usual availability formula assumes exponential *repair*, which lognormal is not.
This project uses the **steady-state** availability form, which depends only on the
means — the time-DEPENDENT availability is what depends on the distributions.
**T16 must use the steady-state form and must not claim time-dependent
availability from `mtbf_minutes` / `mttr_mean_minutes` alone.**

### ⚠ F13 — "Utilization" has FOUR incompatible meanings in this project's own source set

| Sense | Definition | Where it appears |
|---|---|---|
| **ρ** — offered load ÷ capacity | queueing theory | F1–F4, the seed screen |
| **E10 utilization** | share of time in productive state, from six mutually exclusive states | `[C6-R1]` |
| **E79 OEE** | equipment productivity, mapped from E10 states | `[C15-R1]` |
| **Bottleneck utilization** | the operating curve's own input | `[C8-R1]` |

And a fifth inside the project itself: **`ATT-P2-001` KPI-004 is a SAMPLED
approximation** taken at `snapshot_interval_sim_minutes` (the reason ADR-022 added
that column), computed from `WIP_SNAPSHOT.busy_flag`.

**None of these five equals any other.** A dashboard label reading "Utilization
82%" is therefore ambiguous by construction, and an interview claim of "SEMI E10
utilization" would be false.

**Change required:** every utilization-like quantity carries its **sense** in its
name or its documented definition — and the KPI dictionary's sampled measure must
never be described as an E10 or E79 metric. **This is precisely the "numbers must
cohere end to end" failure the owner asked about**, and it is the cheapest of all
the findings to fix, because today only one of the five exists in code.

### F14 — Published dispatching-rule behaviour gives T14/T29 a baseline they currently lack

**Sources:** EDD gives almost no on-time-delivery improvement over FIFO; CR and
Operation Due Date reduce tardiness considerably; ODD is more robust than CR when
target cycle times are set below the FIFO average ([C14-R2], within the family
surveyed by [C14-R1]).

**Why it matters here:** this project will run FIFO and OPT scenarios and compare
them. Without a published expectation, **any** result looks acceptable — which is
the definition of a number that cannot be defended. With one, T14 and T29 can state
in advance what direction the effect should have, and investigate when it does not.
Combined with **F1** (a priority policy can destabilise a network FIFO keeps
stable), this gives the FIFO-versus-OPT comparison a real hypothesis instead of a
chart.

### ⚠⚠ F15 — Retention deletes exactly the two scenarios T25 exists to compare against

**This finding required no literature search — it was found by EXECUTING this
project's own code**, and is recorded here because it emerged directly from the
F9/F11 line of inquiry (whether a single run, and a fixed retention count, can
support the comparisons `ATT-P0-004`/T25 promise).

**Probe run 2026-08-11** (`db/migrations.py` + `db/database_manager.py` +
`db/repository.py`, the real T07 pipeline, against an on-disk SQLite database):
started one `SIMULATION_RUN` row for each of `ATT-P0-004`'s seven scenario ids, in
the attachment's own listed order, then called
`Repository.expired_run_ids(keep=5)` — `keep` bound to `DatabaseConfig.
retention_run_count`, whose frozen default (CFG-008) is 5.

```
scenarios run                 : 7   (ATT-P0-004, in document order)
retention_run_count (CFG-008) : 5   (frozen default)
runs selected for DELETION    : 2
scenarios losing RAW DATA     :
    - SCN_DEMO_CALM_FIFO_NONE_SEED42   (ATT-P0-004 purpose: "baseline comparison")
    - SCN_DEMO_CALM_OPT_NONE_SEED42    (ATT-P0-004 purpose: "planner benefit
                                         demonstration")
```

> **⚠ UPDATE 2026-08-12 — the OPERATIONAL number is now ONE, not two. The probe
> above is retained UNCHANGED as a valid historical record of a DIFFERENT input
> set.** The probe above seeded all SEVEN `ATT-P0-004` scenario ids. Since then
> `ADR-031` ruled that T08 generates only SIX scenario config files — the
> seventh (`SCN_DEMO_STRESS_OPT_GNN_SEED42`) needs an `anomaly_detection` schema
> key that does not exist and is deferred to T23 (`OSF-T08-06`). Re-running the
> SAME T07 pipeline over the SIX ADR-031 scenarios in document order:
>
> ```
> scenarios run                 : 6   (ADR-031: the six T08 generates, not seven)
> retention_run_count (CFG-008) : 5   (frozen default, unchanged)
> runs selected for DELETION    : 1
> scenarios losing RAW DATA     :
>     - SCN_DEMO_CALM_FIFO_NONE_SEED42   (ATT-P0-004 purpose: "baseline comparison")
> ```
>
> `SCN_DEMO_CALM_OPT_NONE_SEED42` now SURVIVES (six rows, keep 5, one deleted).
> **The finding STANDS** — one run per scenario plus a 5-run keep still ages out
> a CALM baseline T25 needs, and the frozen-surface analysis below is unchanged.
> Only the count moved, because the input set moved. Neither probe is wrong: the
> seven-scenario one measures `ATT-P0-004`'s full frozen matrix; the
> six-scenario one measures what T08 actually seeds, and is the number a
> T19/T25/T29 session must act on. Mirrored in `.claude/CLAUDE.md`'s UNOWNED
> bullet, which carries the six-scenario number as the operational one.

**Why this is not a corner case.** `ATT-P1-002 selection` orders retention by
`SIMULATION_RUN.started_at DESC` and keeps the newest `keep` — never grouped by
`scenario_id`, a rule ADR-011 states deliberately ("Retention is never keyed by
scenario_id — one scenario may have many runs"). Running the seven demo scenarios
once each, in the attachment's own order, is not an adversarial input; it is the
ATT-P2-005 demo script's literal sequence. **The two scenarios deleted are exactly
the two the operating-curve literature (§C.1) and Little's Law (§A.2) need as the
LOW-ρ reference points** — without them, every remaining scenario is STRESS, and
"planner benefit demonstration" has nothing to demonstrate a benefit against.

**Scope check against this file's own claims:** this is NOT the same defect as F9.
F9 is that one run per scenario carries no variance estimate. F15 is that even the
single point estimate for two of the seven scenarios **does not survive to the
comparison step** under the frozen default. Fixing F9 (running N replications)
would make F15 WORSE, not better — more runs age the CALM scenarios out faster.

**Deliberately NOT resolved here.** The candidate fixes each touch a different
frozen surface:
- Raising `retention_run_count` — FDF-29 states "5-run retention" as a design
  freeze clause; changing it is an ADR.
- Retention keyed per-scenario — contradicts `ATT-P1-002 selection` AND the
  reasoning ADR-011 gave for the opposite rule; reopening it needs its own ADR
  and cannot be done as a side effect of any other task.
- A cross-run KPI summary that survives retention by construction — this is
  `T19`'s ETL layer and `ATT-P2-009`'s evidence-manifest design, not a database
  rule at all.

This is recorded as an OPEN, UNOWNED finding — see the ruling in §N below.

---

## M. Confirmed without change

- **C2 (Little's Law)** stands, with its stationarity precondition now recorded —
  which is itself the justification for saying cycle time is *meaningless* rather
  than merely *large* above ρ = 1.
- **C5 (re-entrancy)** stands and is well sourced.
- **C7 (25 wafers)** stands and **agrees with the already-frozen DDL**.

---

## N. Owner rulings — 2026-08-11 (round 3)

> The owner ruled on F9, F11 and F13 on 2026-08-11, during the pre-T08
> remediation pass, applying `.claude/CLAUDE.md` → "The four goals every decision
> is measured against". **F15 was reviewed and deliberately left unruled** — it is
> recorded above as OPEN and UNOWNED, not resolved, not deferred to a named task.
> The method used for all four (owner's instruction): generate options that are
> not restricted to yes/no, rank by benefit to the FINISHED WHOLE first, and by
> lowest rework cost only where benefit ties. Full reasoning for each ruling lives
> in the conversation this session produced; this section carries the RULING and
> its EXECUTABLE CONSEQUENCE, not the deliberation — the deliberation is not a
> durable artefact and this file is.

### O.1 — F9 (no replications; a comparison has no error bars)

**Ruled:** do not add replications, a DTO field, or a DDL column now. **Confirm
first that the frozen surface already supports the eventual fix** — checked this
session: `ADR-011` already allows one scenario to have many runs, and
`ATT-P0-004`'s own naming rule already carries the seed inside the scenario id.
Nothing frozen blocks adding replications later, so under this project's own G5
gate, condition 3 (rising cost) fails and the fix is correctly deferred, not
skipped.

**What T08 owes, as its own remit, so the door stays open:** every scenario
config file T08 generates must have its `scenario_id`'s trailing `SEED{n}` token
equal to that file's `runtime.master_seed`, checked by an assertion — not a
comment. This is the entire cost of keeping F9 fixable later.

**What is explicitly NOT T08's:** the replication count, the `KPISummary` /
`ScenarioCompareResult` dispersion field, and the ranking-and-selection procedure
`[C11-R3]` implies for a SEVEN-way comparison. These are named forward to
whichever task designs `T19`'s DTO and `T25`'s comparison pipeline, as a planning
question — not assigned to either by this file, because assigning it is a
planning act for the owner, not a citation act for this document.

### O.2 — F13 (five incompatible senses of "utilization")

**Ruled:** do not write a naming-convention document now — a convention with zero
subjects to govern is prose, not a rule (this project's own recurring defect
shape). **Instead, the first quantity of this kind that gets written into code
carries its sense in its name, and that quantity is T08's.**

**What T08 owes:** name its plausibility quantity `rho_bottleneck` (or an
equally unambiguous name) and never `utilization`. Its docstring states which of
the five senses catalogued in §J it is (queueing ρ) and which four it is not
(SEMI E10 utilization, SEMI E79 OEE, the operating curve's bottleneck-utilization
input, and `ATT-P2-001` KPI-004's sampled measure). This is a one-symbol cost.

**What is explicitly NOT T08's:** reconciling or renaming the other four senses.
T19 (KPI-004) and T24 (any UI label reading "utilization") inherit this section
by reference when they are written — this file is the citable source, not a
paraphrase of it in their cards.

### O.3 — F11 (initial transient / warm-up)

**Ruled:** do not set a warm-up length now. **Confirmed this session that the
literature's own method (Welch's graphical procedure, `[C10-R1]`) is inherently
RETROSPECTIVE — it requires the output data before a warm-up length can be
chosen, so fixing a number today would not be an application of the method, it
would be a guess wearing the method's name.**

**What T08 owes:** verify, for every scenario config it writes, that
`duration_sim_minutes / snapshot_interval_sim_minutes` yields enough sampled
points for a Welch analysis to be possible at all (an assertion with a stated
floor, not a judgement call at seed time). The default config's own numbers
(10080 / 30 = 336 points) already clear a generous floor; T08's job is to make
sure no generated scenario file quietly regresses this.

**What is explicitly NOT T08's:** choosing the warm-up length or excluding the
transient from any KPI. That is `T13` (must retain enough resolution to run
Welch's method after the fact — it already does, via `WIP_SNAPSHOT`), `T19`
(must exclude the transient from steady-state KPI computation) and `T29`
(acceptance depends on it). If a warm-up cut-off is later adopted as a persisted
value, `ADR-022`'s reasoning for `snapshot_interval_sim_minutes` — a digest
cannot recover a value it did not store — applies identically, and the same ADR
shape is the right precedent to reuse.

**Annotation 2026-11-02 (T19, owner-ruled; the ruling above is left as written).** T19 does NOT exclude the
transient: its canonical KPIs are full-horizon with the window stated (`docs/task_cards/T19.md` `INV-T19-04`). The
premise moved in two ways once output existed: (a) the method this ruling names is stated over replications (C10's
"replication-deletion"), and the project runs one per scenario (O.1); (b) a single-path probe (a 12-hour moving
average of WIP, settled when within 10% of its second-half mean; the band is the probe's own criterion) never settled
on the three STRESS runs and settled on CALM only from 8670 of 10080 sim-min. The exclusion is handed on, with
replications and F15, as `docs/open_structural_findings.md` `OSF-T19-01` (resolve_by T25).

### O.4 — Executable form of these three rulings

**Deliberately not written as a new mechanism.** All three land as ordinary rows
on `docs/task_cards/T08.md` — `forward_constraints` for what T08 owes, and
`invented:` entries recording that the naming/consistency choices above were
made against this file rather than against `ATT-P0-004`, which is silent on all
three. **Nothing above authorises writing code before that card exists and is
ruled at Gate 1.** This section is the citable RECORD of the ruling; the card is
where it becomes a requirement with a test attached.

---

## O. Maintenance rule

A later task adding a domain-derived threshold, distribution choice, or rule of
thumb adds a claim id and **at least three references** here, at the verification
levels defined in §0, with retrieval timestamps — or it does not add the rule.
**A number attributed to "industry practice" with no citation is the same defect
class as a count written in prose with no test behind it.**

**Every reference must additionally clear the five round-4 rules in §P.2.**

---

## P. Round-4 audit, 2026-08-12 — where each claim is USED, and a five-rule source audit

> **Why this round happened.** Rounds 1–3 asked "is this claim sourced?" and "do
> the sources' assumptions hold?". They never asked two further questions the
> owner put on 2026-08-12: **which part of this project's design actually
> consumes each claim**, and **are the sources themselves still admissible** —
> current enough, authoritative enough, and from an acceptable jurisdiction.
> Both questions found real defects. The recency question found a reference to a
> STANDARDS PROGRAMME THAT NO LONGER EXISTS; the authority question found two
> Wikipedia entries and one self-referential entry being counted toward claims'
> three-reference minimum.

### P.1 — Which design element consumes each claim

> This table is the answer to "what is this reference actually FOR". It was
> absent until round 4, and its absence is why two claims could sit with padded
> reference counts without anyone noticing they were load-bearing.
>
> **Owning task is derived from `main.md` §10, never invented here.** Where a
> claim is consumed by a task whose card does not exist yet, that is normal —
> the row states the obligation, it does not create a task.

| Claim | The design element in THIS project that consumes it | Owning task(s) |
|---|---|---|
| **C1** stability ρ<1 | `rho_bottleneck < 1` as a NECESSARY SCREEN in the seed plausibility report; the dynamic WIP-boundedness check on a real run (`tests/integration/test_domain_invariants.py`'s `D4`) | T08 · T12b (repointed from T13 by ADR-035) |
| **C2** Little's Law | Mutual consistency of KPI-001 (throughput), KPI-002 (cycle time) and KPI-003 (WIP average) — they cannot be computed independently and disagree | T19 |
| **C3** Kingman / VUT | `x_factor_implied` in the plausibility report, computed from VUT with EXPLICIT `c_a` / `c_s` (never `1/(1−ρ)`, per F7); the analytic curve T19/T25 compare simulated results against | T08 · T19 · T25 |
| **C4** bottleneck governs throughput | Reading ρ at the MAX-loaded `EQUIPMENT_GROUP` rather than averaging across stations | T08 |
| **C5** re-entrancy | The `PROCESS_FLOW` / `PROCESS_STEP` seed topology; T12's `LotAgent`, which is the runtime traversal that actually walks the re-entrant flow the topology declares; and the precondition on which F1's and F8's entire stability argument rests | T08 · T12 · T13 · T14 · T17 |
| **C6** availability discounts capacity | Discounting station capacity by `MTBF/(MTBF+MTTR)` from `EQUIPMENT_GROUP` in `rho_bottleneck`; the downtime model itself | T08 · T16 |
| **C7** 25 wafers per carrier | `sql/create_tables_phase1.sql` — `wafers_per_lot BETWEEN 1 AND 25`, `WAFER.wafer_seq BETWEEN 1 AND 25` (already frozen); the seed data that must respect it; T12's `WaferFactory`, which is the runtime enumerator that actually produces `wafer_seq` 1..N against this bound | T05 (frozen) · T08 · T12 |
| **C8** operating curve / X-factor | The CALM-vs-STRESS separation in the generated scenario configs, and the reported X-factor that makes the separation visible | T08 · T19 · T25 |
| **C9** V&V methodology | The project's whole "executability is the verdict" discipline; the modelling-assumption and limitation record; the acceptance and evidence layer | T28 · T29 |
| **C10** initial transient | Retaining enough `WIP_SNAPSHOT` resolution for a retrospective Welch analysis; excluding the transient from steady-state KPIs; acceptance that depends on it | T13 · T19 · T29 |
| **C11** replications / paired-t | F9 — the missing replication concept, the `KPISummary` / `ScenarioCompareResult` dispersion field, and the seven-way comparison's error control | T19 · T25 (unassigned by ruling O.1) |
| **C12** Common Random Numbers | `RandomEngine`'s name-addressed derivation, `derived = sha256(f"{seed}:{name}")` — already built, and it IS the CRN synchronisation condition (F10); the scenario comparison that exploits it | T04 (built) · T25 |
| **C13** reliability distributions | `EQUIPMENT_GROUP.failure_distribution` / `repair_distribution` CHECK domains (already frozen); the failure and repair sampling itself | T05 (frozen) · T16 |
| **C14** dispatching-rule behaviour | `PriorityResolver`'s tier-4 FIFO baseline, and the DIRECTION a FIFO-versus-OPT comparison is expected to move in before it is run; T15's constructed-contention fixture (`tests/unit/test_daily_planner.py`) states that direction on ONE contended machine and makes NO claim about total tardiness on the shipped scenarios (`INV-T15-P03`, `OSF-T15-01`) | T14 · T15 · T29 |
| **C15** five senses of "utilization" | The name `rho_bottleneck` (never `utilization`); KPI-004's sampled measure; any UI label | T08 · T19 · T24 |
| **C16** approximation accuracy has no universal tolerance | `tests/integration/test_domain_invariants.py`'s `D3` invariant — WHY it asserts only the threshold-free ordering property (achieved X-factor ordered by profile) and carries no percent-band comparison between achieved and predicted X-factor | T12b (added round 5, 2026-08-22, ahead of P.1's own round-4 dating — see §Q) |

### P.2 — The five admissibility rules applied in this round

| Rule | Statement |
|---|---|
| **(a)** | Every claim carries **at least three publicly reviewable AUTHORITIES**. A crowd-edited tertiary page, an author-upload repository standing in for an existing publisher record, and a pointer back to another entry of the SAME claim are none of them. |
| **(b)** | The three must not conflict in their stated assumptions, and those assumptions must hold for this project. |
| **(c)** | No source whose theoretical basis or issuing programme has been superseded. Prefer recent work, and **each claim family should reach at least one CURRENT INSTITUTIONAL source** (a standards body, a government technical standard, or an openly published industry roadmap). |
| **(d)** | Timeless mathematical foundations — discrete-event simulation structure, probability and statistics, queueing and network models in operations research — are **exempt from (c)'s recency preference**. Everything else should reach 2014 or later. |
| **(e)** | No source registered or issued in China, Hong Kong or Macau. |

### P.3 — What the audit found, and what was done

| # | Finding | Rule | Action taken 2026-08-12 |
|---|---|---|---|
| 1 | `[C6-R3]` cited the **ITRS 2007** Factory Integration chapter. The ITRS issued its FINAL roadmap in 2016 and was superseded that May by the IEEE IRDS — a 19-year-old chapter of a programme that no longer exists. | **(c)** | **REPLACED** by the IEEE **IRDS 2023** Factory Integration chapter — the same body of industry roadmap work under its current name. This single replacement also supplies the current-institutional source that C4, C6 and C15 all lacked. |
| 2 | `[C3-R3]` was a **Wikipedia** article, counted toward C3's three even while labelled CORROBORATIVE ONLY. | **(a)** | **REPLACED** by Shanthikumar, Ding & Zhang (2007), IEEE T-ASE — peer-reviewed, and independent of Hopp & Spearman who already carry two C3-adjacent entries. |
| 3 | `[C12-R1]` was a **Wikipedia** article. With `[C12-R2]` being a demonstrations archive, C12 was effectively carried by ONE solid reference. | **(a)** | **REPLACED** by Schruben (2011), Wiley Encyclopedia of OR & MS, DOI observed. |
| 4 | `[C11-R4]` pointed back at `[C11-R1]` — the same Goldsman course module. C11 is the claim behind **F9**, the largest defect this file records, and it was padded to three. | **(a)** | **REPLACED** by Hoad, Robinson & Davies (2010), *JORS* 61(11) — which is directly about how many replications a discrete-event simulation needs, i.e. the question F9 leaves open. |
| 5 | `[C10-R2]` cited two **ResearchGate** pages while the entry itself noted ResearchGate is an upload repository, not a publisher. A publisher record exists. | **(a)** | **REPOINTED** to Springer/*JORS* DOI 10.1057/jors.2009.87. |
| 6 | **C4 had four entries and all four were cross-references** — zero dedicated artefacts. It passed the structural guard because that guard counts a `[Cn-Rm]` marker whether or not it introduces a new source. | **(a)** | **ADDED** `[C4-R5]` (IRDS 2023) and `[C4-R6]` (SMT2020, IEEE T-SM, open dataset). Guard strengthened — see P.5. |
| 7 | **C14 had no source later than 2013**, and its second entry was a ResearchGate record. Dispatching-rule relative behaviour is empirical practice, not timeless mathematics, so (d)'s exemption does not apply. | **(c)** | **ADDED** `[C14-R5]` — a 2025 open-access benchmark comparing FIFO / CR / SRPT / SPT / EDD, run on the Intel Minifab model among others. |
| 8 | **C15 had two dedicated entries and two cross-references.** | **(a)** | **ADDED** `[C15-R5]` (IRDS 2023 — "standardised equipment metrics" is a named open topic, which is current confirmation of F13). |
| 9 | **C9 (V&V) had no current institutional anchor** — Sargent 1982–2013 and nothing since. | **(c)** | **ADDED** `[C9-R5]` — **NASA-STD-7009B**, "Standard for Models and Simulations", Rev B effective 2024-03-05, openly downloadable. |
| 10 | **The whole file contained no current institutional industry source of any kind.** | **(c)** | Closed by findings 1 and 9: IRDS 2023 and NASA-STD-7009B are now load-bearing in five claim families. |

**Rule (e) — jurisdiction check, executed rather than assumed.** Every URL in this
file was extracted and reduced to its host, and the hosts were checked. Re-run it
with:

```
grep -oE 'https?://[^ )]+' docs/domain_knowledge_references.md \
  | sed -E 's#https?://([^/]+).*#\1#' | sort -u
```

MEASURED 2026-08-12: **no host is registered in China, Hong Kong or Macau.** The
one commercial host that needed checking rather than eyeballing was
`www.epak.com` (`[C7-R3]`) — ePAK International, Inc., headquartered in Austin,
Texas, United States. Recorded because "it looked fine" is not a check.

**Rule (d) — which claims take the exemption, stated explicitly so it is not
used as a blanket excuse.** C1, C2, C3, C10, C11, C12 and C13 rest on queueing
theory, Little's Law, output analysis, variance reduction and reliability
statistics; their foundational references are exempt from (c)'s recency
preference and are retained on those grounds. **C4, C5, C6, C8, C14 and C15 are
NOT exempt** — they are claims about semiconductor manufacturing PRACTICE, which
moves. Each of those six now reaches a 2020-or-later source.

### P.4 — Assumption limits that must travel WITH the citation

> Round 2 established that a reference is worthless if one of the three assumes
> something this project violates. Round 4 adds three more such limits, and they
> are listed together here because every one of them is a case where the source
> is CORRECT and this project's use of it must still be narrower than the source.

| Source | Its scope | This project | The limit that must be stated wherever it is cited |
|---|---|---|---|
| `[C4-R6]` SMT2020 | ~1000+ tools, 500+ operations | toy scale | Usable for STRUCTURE and ORDER-OF-MAGNITUDE loading only. Never a claim of comparable complexity. |
| `[C9-R5]` NASA-STD-7009B | High-consequence engineering M&S; NASA-endorsed but **not mandatory** | a portfolio simulation | Usable as a source for WHAT MUST BE RECORDED. **No artefact may claim NASA-STD-7009 conformance** — the same discipline F5 applies to SEMI E10. |
| `[C14-R5]` 2025 RL dispatching benchmark | Reinforcement-learning dispatchers | GA/PSO only, locked by ADR-008 / FDF-29; no local model runtime by ADR-007 | Only its CLASSICAL-RULE BASELINE is usable. Nothing in it licenses an RL dispatcher. |

### P.5 — The guard was strengthened, because it could not see finding 6

`tests/unit/test_domain_knowledge_references.py` asserted "every claim has at
least three `[Cn-Rm]` entries" and C4 passed it with **zero** entries of its own,
because a cross-reference entry carries the marker too. That is this project's
recorded "a guard that holds three of four spellings" shape, in a guard written
during the round-2 pass to catch exactly this class of gap.

The guard now additionally requires each claim to carry **at least two DEDICATED
entries** — entries that introduce an artefact rather than pointing at another
entry. Mutation-checked by removing one of C4's two new dedicated entries and
observing the assertion go red.

---

## Q. Round-5 finding (2026-08-22) — approximation accuracy has no universal tolerance

> **Why this round happened.** T12b's D3 domain invariant
> (`tests/integration/test_domain_invariants.py`) needs to compare an
> ACHIEVED X-factor (from a real run) against the PREDICTED one
> `models/plausibility.py` computes from the Sakasegawa VUT approximation.
> "How close is close enough" is a numeric tolerance, and CLAUDE.md forbids
> inventing one from memory — it requires ≥3 independent references, ≥2
> dedicated, checked against this project's assumptions, never an
> AI-generated summary. This section is that search, done properly: every
> source below was DOWNLOADED and its full text READ (not summarised by a
> search tool), using a throwaway `uv run --with pypdf` environment so
> nothing was installed into the project's own dependency tree.

### ⚠ F16 — No small, universal tolerance is defensible; the literature's own answer is "it depends on topology and variability"

**This is the finding, stated first because the search's OUTCOME is itself
what closes the design question — not a number the search turned up.**

```
[C16-R1]  Sakasegawa, H. (1977). "An approximation formula
          Lq ≃ α·ρ^β/(1−ρ)." Annals of the Institute of Statistical
          Mathematics, 29(1), 67–75.
          Identifier: DOI 10.1007/BF02532775 (observed)
          URL:       https://ideas.repec.org/a/spr/aistmt/v29y1977i1p67-75.html
                     (RePEc/IDEAS independent bibliographic index;
                     https://link.springer.com/article/10.1007/BF02532775
                     is the publisher record, paywalled beyond the abstract)
          Retrieved: 2026-08-22T00:15Z (2026-08-22T08:15+0800)
          Verified:  BIBLIOGRAPHIC — author, title, journal, volume, pages,
                     year cross-checked against RePEc/IDEAS, an index
                     independent of the publisher.
          Supports:  C16. The ORIGIN of the approximation form this project's
                     own `x_factor_service_only` computes
                     (`models/plausibility.py::_sakasegawa_wait`). Timeless
                     mathematical foundation — exempt from the recency
                     preference (rule d). Does NOT itself state an accuracy
                     figure: a formula's own paper proposing it is not
                     independent evidence of its error against reality, which
                     is why R2 and R3 below are load-bearing rather than
                     corroborative.
```

```
[C16-R2]  Whitt, W. (1993). "Approximations for the GI/G/m Queue."
          Production and Operations Management, 2(2), 114–161.
          Identifier: DOI 10.1111/j.1937-5956.1993.tb00094.x (observed)
          URL:       https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1937-5956.1993.tb00094.x
          Retrieved: 2026-08-22T00:10Z (2026-08-22T08:10+0800)
          Verified:  BIBLIOGRAPHIC — title, author, journal, volume, issue,
                     pages, year confirmed on Wiley Online Library. The full
                     text sits behind Wiley's subscription wall and was NOT
                     read — recorded here rather than silently assumed
                     (compare `domain_knowledge_references.md` §0's own
                     `BIBLIOGRAPHIC` definition). Owner-approved at this
                     level 2026-08-22 rather than excluded for it.
          Supports:  C16. The classical, most-cited treatment of GI/G/m
                     approximation ACCURACY as its own subject (as opposed to
                     C3's citations, which establish the VUT FORM, not its
                     error against reality) — Sakasegawa-type α·ρ^β/(1−ρ)
                     forms are members of the family this paper analyses.
                     Timeless mathematical foundation — exempt from rule d.
```

```
[C16-R3]  Deenen, P. C., Adan, J., & Fowler, J. W. (2021). "Predicting Cycle
          Time Distributions with Aggregate Modelling of Work Areas in a
          Real-World Wafer Fab." In Proceedings of the 2021 Winter
          Simulation Conference, S. Kim, B. Feng, K. Smith, S. Masoud,
          Z. Zheng, C. Szabo, and M. Loper, eds. IEEE.
          Identifier: ISBN/ISSN 978-1-6654-3311-2 (observed, on the PDF's
                     own copyright line)
          URL:       https://www.informs-sim.org/wsc21papers/146.pdf
          Retrieved: 2026-08-22T00:05Z (2026-08-22T08:05+0800)
          Verified:  FULL-TEXT — the complete 12-page PDF was downloaded and
                     its text extracted and read directly (not summarised by
                     a search tool). Authors: Eindhoven University of
                     Technology (Netherlands) and Nexperia (Netherlands/UK);
                     third author John W. Fowler, Arizona State University
                     (USA) — jurisdiction checked per rule (e), no author or
                     venue registered in China, Hong Kong or Macau.
          Supports:  C16. A REAL semiconductor wafer fab (Nexperia,
                     Manchester UK), three months of real MES arrival/
                     departure data, validating an analytical cycle-time
                     model (a different approximation family than
                     Sakasegawa — a WIP-dependent effective-process-time
                     aggregate model, Veeger et al.'s method) against the
                     ACTUAL measured cycle-time distributions. MEASURED from
                     the paper's own §3.2 Results: validation is reported
                     QUALITATIVELY and by DISTRIBUTION SHAPE ("the model can
                     accurately estimate the cycle time distributions,
                     especially in the photolithography work area", "the
                     peaks... are slightly lower than the measured ones") —
                     the paper reports NO single percent-error figure at
                     all, and its own Conclusions section (§4) states the
                     approach was validated "for the same data set as that
                     the model is trained on" and that how it performs on
                     OTHER data sets is explicit FUTURE WORK. This is
                     independent, real-world, RECENT (2021, satisfying rule
                     c/d's 2014+ preference) evidence for the SAME
                     conclusion R1/R2 support by a different route: even a
                     real, carefully-fitted, real-fab-validated analytical
                     cycle-time model is checked by shape/distribution
                     comparison, not by asserting a single small percent
                     tolerance.
```

**A fourth candidate was found and DELIBERATELY excluded, recorded per this
file's own discipline of stating what was NOT used and why** (mirroring
`[C3-R3]`'s Wikipedia exclusion and P.3 finding 1's ITRS exclusion): Whitt,
W., & You, W. (2022), "A Robust Queueing Network Analyzer Based on Indices
of Dispersion," *Naval Research Logistics*. Full text was downloaded and
read (43 pages, `uv run --with pypdf`), and it carries the SHARPEST
quantitative evidence found for F16 — Table 3 compares six approximation
algorithms (including QNA/QNET, the same near-neighbour family as
Sakasegawa) against simulation across several three-station network
configurations: **individual-station errors from −49% to +97%, and the six
algorithms' own AVERAGE absolute relative errors ranging from 3.80% to
92.50%** across the SAME test cases. Owner-excluded 2026-08-22: the second
author's affiliation is listed as the Hong Kong University of Science and
Technology, which the owner ruled falls under this file's jurisdiction
exclusion (rule e) even though the publisher (Wiley) and the host
(columbia.edu) are not China/Hong Kong/Macau-registered — author
affiliation, not only publisher/host registration, is the operative test.
**The finding this reference would have carried most sharply — that the
same approximation family's error ranges over roughly two orders of
magnitude depending on network topology — is not lost**: R1–R3 above
converge on the identical conclusion by a different, jurisdiction-clean
route (R2's classical accuracy literature plus R3's real-fab evidence that
even validated models are checked by shape, not a fixed percentage).

### Ruled — no numeric tolerance is invented; `D3` stays ordering-only

**Same shape as `O.1` (F9, replications) and `O.3` (F11, warm-up): the
literature's own answer is that the number this project would need does not
exist as a small universal constant, so asserting one would be "a guess
wearing the method's name" (`O.3`'s own phrase, reused deliberately —
this is the third time this file has reached that exact conclusion).**
`tests/integration/test_domain_invariants.py`'s `D3` invariant therefore
asserts only the THRESHOLD-FREE ordering property (a more loaded profile
must show a larger X-factor; MEASURED against the real fab in
`test_d3_the_predicted_ordering_across_profiles_holds`) rather than a
percent-band comparison. If a future task (T12b or later) accumulates enough
real achieved-vs-predicted data points to fit an EMPIRICAL tolerance the way
`[C16-R3]`'s own aggregate model is fitted from real MES data, that is a
NEW, data-derived claim at that time — not a number retrofitted onto this
one.

**What this changes on `D3`'s own manifest entry**: `claim=("C3", "C8")`
becomes `claim=("C3", "C8", "C16")` — C16 is the reason `D3` has no
`tolerance` field at all, and a future session reading the invariant's own
code should find that reason without returning to this file.
