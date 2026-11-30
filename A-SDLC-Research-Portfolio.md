# A-SDLC Research Portfolio — Living Research Directions Register

**Status:** proposed research portfolio / unprioritized; R08 has a validated standalone reference implementation; R09 has a locally tested implementation candidate; R10 is an exploratory research proposal

**Initial review:** 25 November 2026
**Portfolio steward:** unassigned
**Next review:** during Experiment 003 elaboration, subject to availability and approval.

## Purpose and scope

Maintain a single evolving register of independent research directions beyond reliance on frontier model providers. This is an organizing document referenced by Experiment 003, not another experiment, implementation roadmap, product selection or commitment. The directions may be added, merged, split, reprioritized, deferred or retired as evidence and organizational needs evolve.

Experiment 003 remains the framework for engineering alignment and knowledge/IP governance. The portfolio provides candidate questions for those workstreams. It does not establish a gap in any organization or authorize research using its internal information.

## Research directions

The IDs are stable register identifiers, not experiment numbers, rankings or a delivery sequence. Each value proposition below is a hypothesis; no comparative assessment has yet been made. The interoperability topic is separated from harness engineering because cross-system compatibility and portability warrant an independent decision.

| ID | Research direction | Scope / question | Potential value to investigate |
|---|---|---|---|
| R01 | Specification-Driven Architecture | Connect requirements, ADRs, constraints, acceptance criteria and executable specifications; investigate change propagation and consistency. | Less architectural drift and rework; traceable design intent before code. |
| R02 | Independent Verification & Software Factory | Explore independent behavioral scenarios, holdout tests, simulated dependencies and separation of implementation from verification. | Stronger acceptance evidence and reduced risk of agents validating their own mistakes. |
| R03 | Model-Agnostic Harness Engineering | Explore execution environments, bounded tools, durable workflows, checkpointing, recovery and model substitution. | More reliable execution without unnecessary dependency on one model or runtime. |
| R04 | Enterprise Context Engineering | Explore context discovery, provenance, freshness, relevance, access and cost across engineering knowledge. | Less context-search overhead and better grounded architectural and delivery decisions. |
| R05 | Verifiable Execution & Evidence Engineering | Explore linking intent, policy, approval, execution, verification and delivery evidence; reuse existing attestations and telemetry. | Improved control, accountability, reporting and diagnostic traceability. |
| R06 | Empirical A-SDLC Productivity | Explore defensible baselines, matched workloads, quality, review effort, rework, latency, cost and operational impact. | Evidence of actual engineering value rather than activity or generated-code volume. |
| R07 | Open Standards & Interoperability | Explore portable contracts, tool and agent interfaces, event/evidence conventions, compatibility and reuse across existing platforms. | Reduced integration friction and vendor lock-in; narrower replaceable boundaries. |
| R08 | [Governed Agent Execution (EDH MCP)](https://github.com/edh-project/edh-mcp) | Explore capability discovery, deterministic admission, scoped authorization, bounded execution and receipt verification through a replaceable MCP provider interface. | Separate agent intent from execution authority; investigate controlled, model-independent execution and reproducible evidence. |
| R09 | [Policy-Governed Cross-Boundary Evidence Publication](R09-Policy-Governed-Evidence-Publication) | Explore request-driven release of minimized engineering evidence across private/public repository boundaries without granting consumers private source access. | Reduce manual reporting and exposure risk; investigate reproducible, independently readable delivery evidence. |
| R10 | [Evidence Retrieval Reliability](Evidence-Retrieval-Reliability) | Explore the accessibility, reproducibility and integrity of evidence retrieval across LLM-assisted technical due diligence systems. | Investigate more reliable independent assessment and reproducible evidence discovery. |

No vendors, frameworks or tools are selected for organizational adoption by this register. A detailed literature and alternatives review belongs to a later, separately scoped research activity.

## Current portfolio register

| ID | Value assessment | Priority | Accountable research owner | State | Next review action |
|---|---|---|---|---|---|
| R01 | Unassessed | TBD | Unassigned | Candidate | Clarify specification/ADR research question. |
| R02 | Unassessed | TBD | Unassigned | Candidate | Define independent verification question. |
| R03 | Unassessed | TBD | Unassigned | Candidate | Map existing harness capabilities and alternatives. |
| R04 | Unassessed | TBD | Unassigned | Candidate | Define context quality and provenance question. |
| R05 | Unassessed | TBD | Unassigned | Candidate | Identify evidence correlation and reuse questions. |
| R06 | Unassessed | TBD | Unassigned | Candidate | Define comparison and baseline requirements. |
| R07 | Unassessed | TBD | Unassigned | Candidate | Identify relevant interface and interoperability questions. |
| R08 | Unassessed | TBD | Unassigned | **Standalone PoC validated — v0.1.0** | Review [reference implementation](https://github.com/edh-project/edh-mcp), [architecture](https://github.com/edh-project/edh-mcp/blob/main/docs/overview.md) and [passing CI](https://github.com/edh-project/edh-mcp/actions/runs/45615956732); assess provider interoperability and organizational relevance. |
| R09 | Unassessed | TBD | Unassigned | **Implementation candidate — local tests passed** | Review [design and acceptance gates](R09-Policy-Governed-Evidence-Publication); verify controlled publication and independent readback. |
| R10 | Unassessed | TBD | Unassigned | **Candidate — exploratory research proposal** | Review prior art, define research boundaries and establish independent controls. |

All entries are intentionally unranked and unassigned. No actual organizational staffing, budget, access or owner commitment is assumed.

## R08 — current technical readiness

**25 November 2026 · Standalone synthetic PoC validated.** The [public EDH MCP reference](https://github.com/edh-project/edh-mcp) implements a real local MCP stdio server, deterministic default-deny admission, exact request/capability/resource binding, single-use expiring demo authorization, bounded fixture execution, receipt checking and explicit ambiguous-outcome handling. Thirteen local tests passed; [hosted GitHub Actions acceptance](https://github.com/edh-project/edh-mcp/actions/runs/45615956732) completed successfully at revision `7c34d994ee031fb31bb2d2f01dd9cd80a121ee92`.

![Governed MCP reference architecture](https://raw.githubusercontent.com/edh-project/edh-mcp/7c34d994ee031fb31bb2d2f01dd9cd80a121ee92/docs/assets/architecture.svg)

The demo uses synthetic data, a process-local grant and a fixed fixture, not a production authorization or execution service. No external provider, private implementation, real workload, durable authorization or enterprise integration is required or connected. The proposed provider interface preserves implementation independence. R08 is a distinct research direction with links to R03, R05 and R07; it does not replace them.

**Research readiness is distinct from organizational readiness.** The reference can be reviewed and reproduced now. Organizational value, priority, ownership, provider compatibility and pilot authorization remain unassessed. Experiment 002 and Experiment 003 retain their separate readiness gates.

## R09 — current technical readiness

A locally tested candidate demonstrates policy-based daily aggregate projection, immutable release history and static report generation. The proposed public-request/private-processing pattern separates consumer intent from release authority. Cross-repository activation and independent public delivery remain unverified. See [R09 design, evidence and remaining gates](R09-Policy-Governed-Evidence-Publication).

![Policy-governed cross-boundary publication](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/r09-evidence-publication.svg)

## R10 — research readiness

**30 November 2026 · Exploratory research proposal.**

This direction investigates evidence retrieval reliability
in LLM-assisted technical due diligence, including the
relationship between evidence accessibility, independent
evaluation and research disclosure.

The proposal builds on established research in information
protection, reproducibility, preregistration, web-agent
evaluation and benchmark contamination.

![Evidence retrieval research](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/err/evidence-chain.svg)

See [Evidence Retrieval Reliability](Evidence-Retrieval-Reliability)
for the public research introduction and historical references.

No experimental findings, causal conclusions, validated
solution, commercial demand or implementation commitment
are claimed. Detailed research materials remain outside
the public portfolio.

R10 complements R02, R04 and R05 without replacing them.

## Portfolio maintenance and prioritization

For each direction, assess relevance to agreed objectives, demonstrated need, existing/planned alternatives, expected benefit, evidence confidence, feasibility, effort, operational burden, dependencies and security/IP constraints. Record a brief rationale and review date alongside changes to value, priority and ownership. Unknown evidence remains unknown; do not treat it as zero value or a confirmed gap.

Suggested priority vocabulary: **P0** immediate research needed for an approved decision; **P1** next research candidate; **P2** useful but non-blocking; **P3** watchlist; **TBD** not assessed. Priority is not implementation authority. An accountable research owner must accept the role before active research starts. Contributors and reviewers may be recorded as needed. Public entries must not identify organizational participants without authorization.

Suggested lifecycle: Candidate → Scoped → Active research → Evidence review → Retain / Reprioritize / Merge / Split / Defer / Retire. A retained direction may propose a distinct experiment charter; only an explicit readiness decision under Experiment 003 authorizes a separately scoped implementation.

![A-SDLC · LIVING RESEARCH PORTFOLIO: Organizational register · not a delivery roadmap](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/asdlc-research-portfolio-r10.svg)

*Visual overview. R01–R07 remain candidates; R08 has a validated standalone PoC; R09 has a locally tested candidate awaiting delivery verification; R10 is an exploratory candidate. Value, priority and owners remain unassessed. The detailed Mermaid diagrams below retain the logical representation.*

```mermaid
flowchart TD
  P["Living research portfolio: candidate directions"] --> A["Track A: engineering relevance, reuse and value"]
  P --> B["Track B: knowledge, evidence and IP boundaries"]
  A --> R["Portfolio review: value, priority, owner, dependencies"]
  B --> R
  R --> Q{"Research scope and owner agreed?"}
  Q -->|"No"| U["Retain unassigned / defer / retire"]
  Q -->|"Yes"| S["Separately scoped research activity"]
  S --> E["Evidence review"]
  E --> P
  E -.-> C["Optional experiment charter"]
  C -.-> G["Separate Experiment 003 readiness decision"]
```

## Relationships to Experiment 003

- [Integrated Engineering and Knowledge Governance Framework](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-Integrated-Engineering-and-Knowledge-Governance): governs the portfolio's organizational fit and readiness decisions.
- [Track A — Engineering Alignment](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-A-SDLC-Organizational-Alignment): evaluates relevance, reuse, dependencies, expected outcomes and evidence quality.
- [Track B — Knowledge & IP Governance](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-Demonstration-and-Disclosure-Boundaries): governs permitted research material, disclosure and use; organization-specific conclusions remain in approved restricted/internal context.

Portfolio reviews may happen during the existing elaboration window or when new evidence changes a decision. No fixed implementation dates are attached to these directions.

## Change record

| Date | Change | Rationale |
|---|---|---|
| 25 November 2026 | Initial seven candidate directions; all value assessments, priorities and owners pending. | Organize future inquiry without presupposing organizational gaps, technology choice or implementation scope. |
| 25 November 2026 | Added R08 — Governed Agent Execution (EDH MCP); standalone PoC validated. | Record a reproducible public reference and passing CI without implying organizational adoption or pilot readiness. |
| 26 November 2026 | Added R09 — Policy-Governed Cross-Boundary Evidence Publication; locally tested candidate. | Investigate controlled evidence disclosure and delivery independently of owner dashboard hosting. |
| 30 November 2026 | Added R10 — Evidence Retrieval Reliability; exploratory proposal. | Record an independent research direction without disclosing experimental evidence or findings. |

Use versioned updates to preserve decision history. Public register entries describe generic directions and approved non-identifying information only; organization-specific prioritization, evidence, identities and detailed conclusions remain in the appropriate approved environment.
