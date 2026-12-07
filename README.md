# InnoSoft Roadmap 2027–2028 (study project)

> **Study project** · Franklin Institute · Digital Product Management, Module 8 · **InnoSoft is a fictional case company.**
> Nothing in this repository is a real product backlog, commitment or company plan.

This repository holds the roadmap prepared for Module 8 (product roadmapping) of the Digital Product Management programme at Franklin Institute. It shows how a 14-item backlog for a fictional personal-finance app was prioritised with WSJF, sequenced into a two-year roadmap and published as a public GitHub Project.

## Where to look

| What | Where |
|---|---|
| Live roadmap (timeline, board, Now / Next / Later) | **Projects** tab of this repository → *InnoSoft Roadmap 2027–2028 (study project)* |
| One issue per roadmap item, with WSJF score, squad, horizon and phase plan | **Issues** tab (11 open, 3 closed as not planned) |
| Items grouped by planned start quarter | **Milestones** (Q1 2027 start … Q2 2028 start) |
| Gantt chart with dependencies | [Section below](#gantt-chart-with-dependencies) |
| Business case (Task 2, deck slide 5) | [Section below](#business-case) |
| Submitted coursework (Tasks 1–5) | [`docs/`](docs/) |

### Project views

| View | Layout | Purpose |
|---|---|---|
| Now / Next / Later | Table grouped by horizon, sorted by WSJF rank | Commitment level at a glance |
| Roadmap | Timeline (Start → End), grouped by squad, rejected items filtered out | When each squad works on what |
| Board by phase | Board by delivery phase (Idea → Review, Closed / Rejected) | Where each item sits in the product lifecycle today |

## Roadmap at a glance

| WSJF rank | Item | Squad | Horizon | Phase today | Planned window | WSJF | Accountable |
|---:|---|---|---|---|---|---:|---|
| 1 | 13 · Spending categorisation (ML) | Data | Now | Solution discovery | 4 Jan – 30 Jul 2027 | 11.33 | Head of Product |
| 2 | 11 · Cross-platform compatibility | Core app | Now | Problem discovery | 4 Jan – 31 Mar 2027 | 6.80 | Head of Product |
| 3 | 6 · Security audit and data protection | Platform and Security | Now | Problem discovery | 4 Jan – 30 Jul 2027 | 3.69 | CTO / Engineering |
| 4 | 7 · Marketing campaign / local SEO pages | Marketing (non-squad) | Next | Idea | 1 Oct 2027 – 31 Mar 2028 | 3.00 | Marketing and SEO |
| 5 | 8 · Architecture optimisation | Platform and Security | Next | Idea | 2 Aug – 31 Dec 2027 | 2.75 | CTO / Engineering |
| 6 | 2 · Integration with Major Bank A | Integrations | Now | Problem discovery | 4 Jan – 30 Sep 2027 | 2.40 | CEO / Founders |
| 7 | 3 · Integration with Mid-sized Bank B | Integrations | Now | Problem discovery | 4 Jan 2027 – 31 Mar 2028 | 2.38 | CEO / Founders |
| 8 | 9 · Crypto balance via Coinbase | Integrations | Later | Idea | 3 Jan – 30 Jun 2028 | 2.33 | Head of Product |
| 9 | 10 · Advanced reporting | Data | Now | Problem discovery | 1 Apr – 17 Dec 2027 | 1.77 | Head of Product |
| 10 | 1 · Budgeting tool redesign | Core app | Next | Idea | 2 Aug 2027 – 31 Jul 2028 | 1.63 | Head of Product |
| 11 | 5 · Integration with New Bank D | Integrations | Later | Idea | 3 Apr – 29 Sep 2028 | 1.63 | CEO / Founders |

WSJF = cost of delay ÷ job size. Rank orders the backlog; the start dates also reflect squad capacity, dependencies and partner readiness, so the timeline is not a pure WSJF sort.

## Gantt chart with dependencies

![Gantt chart of the InnoSoft roadmap by delivery phase, with dependency arrows D1–D14](docs/InnoSoft_Gantt_dependencies.png)

Bars show the delivery phases from the Task 4 roadmap plan: discovery (blue), planning (yellow), implementation (red) and post-launch review / Gate 4 (grey). Arrows D1–D14 are the dependencies below. Rejected items are not shown. Vector version: [`docs/InnoSoft_Gantt_dependencies.svg`](docs/InnoSoft_Gantt_dependencies.svg).

| ID | From | To | Type | What | When |
|---|---|---|---|---|---|
| D1 | 6 · Security audit | 13 · Spending categorisation | Blocks start | Privacy clearance to train on historical data | End Apr 2027 |
| D2 | 6 · Security audit | 2 · Bank A | Due diligence | Remediation plan for the bank's due diligence | Feb 2027 |
| D3 | 6 · Security audit | 3 · Bank B | Due diligence | Full security evidence for the bank's due diligence | Jun 2027 |
| D4 | 11 · Cross-platform | 13 · Spending categorisation | Release | Same-day releases on iOS and Android | From end Mar 2027 |
| D5 | 11 · Cross-platform | 10 · Advanced reporting | Release | Same-day releases on iOS and Android | From end Mar 2027 |
| D6 | 13 · Spending categorisation | 10 · Advanced reporting | Data quality | Correct categories for trends and tax summary | Jul 2027 |
| D7 | 13 · Spending categorisation | 1 · Budgeting redesign | Data quality | Budgeting discovery runs on correct categories | Aug 2027 |
| D8 | 8 · Architecture (slice) | 2 · Bank A | Readiness | Bank A load tests by the Platform squad | Aug–Sep 2027 |
| D9 | 2 · Bank A | 3 · Bank B | Shared squad | Bank B build starts when Bank A is live | 1 Oct 2027 |
| D10 | 8 · Architecture | 3 · Bank B | Readiness | Full architecture work before Bank B goes live | Q4 2027 |
| D11 | 8 · Architecture | 5 · Bank D | Readiness | Scalability in place before the next bank | Q4 2027 |
| D12 | 10 · Advanced reporting | 7 · Marketing / SEO | Shared squad | CMS overhaul after Advanced reporting launch | Jan 2028 |
| D13 | 3 · Bank B | 9 · Coinbase | Shared squad | Coinbase build after Bank B launch | Apr 2028 |
| D14 | 9 · Coinbase | 5 · Bank D | Shared squad | Bank D build after Coinbase (unless the Oct 2027 fallback is used) | Jul 2028 |

External constraint: the Data Engineering team is booked until 1 Jul 2027, so Advanced reporting implementation starts then (purple marker).

### Assessed and rejected

| Item | WSJF | Reason |
|---|---:|---|
| 12 · Financial advisory features | 0.85 | Investment or financial advice requires a BaFin licence; the cost of delay does not justify the regulatory effort. |
| 14 · Tax advisory services | 0.54 | Tax advice is reserved to licensed advisers under the German Tax Advisory Act (StBerG); the need is covered by the tax summary in Advanced reporting. |
| 4 · Integration with Regional Bank C | 0.30 | Lowest score; the bank has not committed and the work would be a one-off API. Revisit only if the bank commits. |

## Business case

Three-year return from each item's go-live, built from the six Task 2 P/O statements. All figures are planning estimates for a fictional company.

| Tranche | Investment | Benefit per year (run rate) | Run-rate payback | 3-yr ROI |
|---|---:|---:|---:|---:|
| Committed now: P/O 1–4, plus discovery for P/O 5 and 6 | €1,185k | ≈ €1,351k | ≈ 11 months | +202% |
| Reserved: builds for P/O 5 (reporting) and P/O 6 (Bank B), released only if their gates pass | €600k | ≈ €274k | ≈ 26 months | +17% |
| Portfolio | €1,785k | ≈ €1,625k | ≈ 13 months | +140% (cash only +55%) |

Break-even for the reserved builds: a 10.7% reporting share of Premium cancellations (the gate requires ≥ 20%) and 1.9% Bank B activation (base case 2%). Method: undiscounted, running costs excluded; bank revenue ramps over 18 months, so Bank A's ramped payback is ≈ 19 months. Avoided BaFin risk is an expected value, so a cash-only ROI is shown as well. Workings: [`docs/InnoSoft_Task2_Business_Case_v1.0.pdf`](docs/InnoSoft_Task2_Business_Case_v1.0.pdf).

## Coursework in `docs/`

| File | Content |
|---|---|
| `InnoSoft_Task1_Stakeholder_Map_v1.2.pdf` | Stakeholder map |
| `InnoSoft_Task2_PO_Statements_v1.4.pdf` | Problem / opportunity statements |
| `InnoSoft_Task2_Business_Case_v1.0.pdf` | Business-case calculation (record of the sheet values) |
| `InnoSoft_Task3_WSJF_v1.2.pdf` | WSJF prioritisation |
| `InnoSoft_Task4_Roadmap_Plan_v1.0.pdf` | Roadmap plan (phases, gates, dependencies) |
| `InnoSoft_Task5_Presentation_v1.3.pdf` | Final presentation: 12 slides plus appendix A1–A9 |

---

Author: Ahmad Al Jabri · Study project, not affiliated with any real company named InnoSoft.
