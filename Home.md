# EDH ADR Preflight — engineering research

## Feedback & Contact

[**Join the technical review discussion**](https://github.com/edh-project/edh-adr-preflight/discussions/3) — architecture, research priorities, reuse and acceptance criteria.

[**Report a technical finding**](https://github.com/edh-project/edh-adr-preflight/issues/new/choose) — reproducible defects, evidence and documentation corrections.

These are public channels. Please use synthetic or public information only. For reviewers already in contact with L B: L B has the author's direct contact details. For private communication, use your existing introduction or direct channel. No personal email address is published here; do not post sensitive details.

## Technical review invitation

The current reference implementations and engineering evidence are intended to enable an architecture discussion, not to prescribe an enterprise solution. Some capabilities can be reproduced today; the integrated architecture and organizational adoption remain proposed.

**[Technical Review & Acceptance Case](https://github.com/edh-project/edh-adr-preflight/wiki/Technical-Review-and-Acceptance-Case)** explains what is implemented, what is still a hypothesis, which non-sensitive reviewer feedback would shape the next step, and how a bounded acceptance case could be agreed before integration. Reuse, adaptation, deferment and no change are all valid outcomes.

## Engineering Background & Demonstrated Capabilities

This research initiative builds on practical engineering work in agentic software delivery, platform architecture, contract-driven integration, execution governance, and evidence-driven observability. Its purpose is to translate architectural intent into bounded, measurable engineering outcomes, while preserving existing organizational systems and execution authority.

| Engineering capability | Demonstrated evidence | Evidence status |
|---|---|---|
| Architecture governance | Deterministic ADR preflight and model-assisted review interface | Fixture validated; live inference evaluation pending |
| Platform decomposition | Contract-first extraction with 208/208 source regression checks | Historical acceptance |
| Component independence | 125/125 standalone observer tests; clean-checkout build and lint | Historical acceptance |
| Contract engineering | Versioned schemas, pinned dependencies and explicit authority boundaries | Historical contract validation |
| Execution governance | Local MCP protocol reference with bounded admission and receipt checks | 13/13 tests; hosted CI PASS |
| Security engineering | 14/14 isolated HTTP/MCP checks, including authorization and negative paths | Historical scoped acceptance; not production assurance |
| Observability | Correlated events, provenance and observer/runtime separation | Implemented components; attribution refinements pending |
| Engineering strategy | Eight structured research directions and explicit readiness gates | Research register |
| Enterprise integration | Incremental adoption and provider interoperability framework | Proposed; organizational validation pending |

![Engineering capability and evidence map](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/engineering-capability-map.svg)

The evidence distinguishes historical acceptance, current synthetic reference validation and future research. No production deployment, organization-wide adoption, or independent third-party assessment is implied.

[Engineering evidence and development roadmap](https://github.com/edh-project/edh-adr-preflight/wiki/Engineering-Evidence-and-Development-Roadmap) · [Eight research directions](https://github.com/edh-project/edh-adr-preflight/wiki/A-SDLC-Research-Portfolio)

## EDH ADR Preflight — research and integration

- [Architecture](https://github.com/edh-project/edh-adr-preflight/wiki/Architecture)
- [Phase 0 — Organizational and Technical Discovery](https://github.com/edh-project/edh-adr-preflight/wiki/Phase-0-Organizational-and-Technical-Discovery)
- [Experiment 001 — JSON vs JSONL](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-001-JSON-vs-JSONL)
- [Mid-December 2026 — Integration Test Intent](https://github.com/edh-project/edh-adr-preflight/wiki/Mid-December-2026-Integration-Test-Intent)

Research protocols and proposed integration plans are not claims of live model effectiveness or corporate deployment. The versioned source is [PR #2](https://github.com/edh-project/edh-adr-preflight/pull/2).

- [Experiment 002 — External Execution Governance Provider](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-002-External-Execution-Governance-Provider)
  - [Elaboration and Decision Gates](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-002-Elaboration-and-Decision-Gates)
  - [Hypothetical Team Integration Options](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-002-Team-Integration-Options)
  - [Success Criteria and Evidence Plan](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-002-Success-Criteria-and-Evidence)

- [Experiment 003 — Integrated Engineering and Knowledge Governance Framework](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-Integrated-Engineering-and-Knowledge-Governance)
  - [Track A — Engineering Alignment](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-A-SDLC-Organizational-Alignment)
  - [Track B — Knowledge & IP Governance](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-Demonstration-and-Disclosure-Boundaries)
  - [Living A-SDLC Research Portfolio](https://github.com/edh-project/edh-adr-preflight/wiki/A-SDLC-Research-Portfolio)

- [Project Engagement](https://github.com/edh-project/edh-adr-preflight/wiki/Project-Engagement)
