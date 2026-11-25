# Engineering Evidence & Development Roadmap

**Review date:** 25 November 2026 · **Scope:** engineering research and standalone demonstrators, not an enterprise deployment commitment.

## Engineering principles

![Engineering principles](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/engineering-principles.svg)

```mermaid
flowchart TD
 A["Architecture before implementation"] --> B["Contracts before coupling"]
 B --> C["Authority before execution"]
 C --> D["Evidence before conclusions"]
 D --> E["Measurement before optimization"]
 E --> F["Integration before replacement"]
```

## Case study — contract-first platform decomposition

A controlled extraction separated shared contract definitions from presentation and execution responsibilities. The baseline was preserved; contracts were validated against actual producer behavior; consumer dependencies were pinned; standalone build and regression acceptance were measured. The observer does not own authoritative execution state.

![Controlled decomposition](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/engineering-decomposition.svg)

```mermaid
flowchart TD
 A["Coupled application: runtime, contracts, observer"] --> B["Freeze baseline and extract shared contracts"]
 B --> C["Validate contracts and preserve source regression"]
 C --> D["Independent component extraction"]
 D --> E["Versioned contracts"]
 E --> F["Observer: evidence projection"]
 E --> G["Runtime: execution authority"]
 F -. "No direct source dependency" .- G
```

| Evidence | Recorded result | Scope |
|---|---|---|
| Shared contract validation | 10 JSON contract files validated | Historical extraction |
| Source regression | 208/208 PASS | Historical baseline; not a fresh run |
| Standalone observer | 125/125 PASS | Historical clean-checkout acceptance |
| Build and lint | PASS | Historical Firefox package validation |
| Isolated HTTP/MCP security | 14/14 PASS | Historical scoped acceptance; no production claim |
| Governed MCP reference | 13/13 PASS; [hosted CI PASS](https://github.com/edh-project/edh-mcp/actions/runs/45615956732) | Current synthetic reference |

Historical counts are author-recorded engineering acceptance results, not independent audit certificates. Detailed restricted implementation records are not reproduced here. The synthetic MCP tests are publicly reproducible. No inference accuracy or enterprise-scale performance claim follows from these figures.

## Additional engineering research assets

| Area | Existing evidence | Next validation |
|---|---|---|
| Security and execution authority | Isolated authentication, scope and negative-path checks | Sanitized acceptance matrix; current reproducible checks |
| Evidence-driven observability | Event provenance and correlation; documented activity/attribution distinction | Validate freshness and unscoped activity semantics |
| Adaptive execution routing | Evidence-based routing design | Matched workload experiment; uncertainty and failure accounting |
| Adaptive local-model harness | Historical watchdog and bounded repair experiment | Repeated controlled runs and comparative metrics |

## Target integration architecture — proposed

![Incremental agentic platform integration](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/engineering-integration-target.svg)

```mermaid
flowchart TD
 A["Engineering teams / requirements"] --> B["ADR preflight"]
 B --> C["Versioned execution specification"]
 C --> D["MCP admission and provider interface"]
 D --> E["Authorized agents / existing CI/CD"]
 E --> F["AWS / GCP delivery targets"]
 B -.-> O["Observer: correlated evidence"]
 D -.-> O
 E -.-> O
 F -.-> O
```

This is a logical integration proposal. Existing IDP, CI/CD, identity and cloud delivery controls remain authoritative. Provider selection, workload access, policy, security and IP reviews precede any pilot. No actual AWS/GCP deployment or organizational adoption is claimed.

For the proposed review-driven end-to-end case and feedback questions, see [Technical Review & Acceptance Case](https://github.com/edh-project/edh-adr-preflight/wiki/Technical-Review-and-Acceptance-Case).

## Engineering development roadmap

The priorities below concern improving the public engineering evidence package, not prioritizing an organization's research budget or the eight research directions.

| Priority | Work item | Engineering capability demonstrated | Current state / acceptance gate |
|---|---|---|---|
| P0 | Establish a coherent public entry point | Platform architecture and communication | Wiki overview added; organization profile alignment pending |
| P0 | Establish Engineering Evidence Register | Evidence-backed delivery and traceability | Initial matrix documented; revision-linked verification and maintenance pending |
| P0 | Publish controlled decomposition case study | Architecture evolution and migration risk | Initial case study documented; independent repeat and fuller evidence review pending |
| P1 | Publish Security Acceptance Matrix | Security engineering | Historical scoped checks recorded; sanitized reproducible matrix pending |
| P1 | Build cross-component synthetic integration demo | Platform engineering and interoperability | Individual reference components exist; end-to-end integration not validated |
| P1 | Define incremental IDP adoption strategy | Cross-team technical leadership | Target architecture documented; organizational discovery, stakeholders, pilot gates and outcomes pending |
| P2 | Evaluate adaptive execution routing | Empirical engineering and reliability | Design exists; controlled comparative evaluation pending |

## Readiness and organizational impact

Technical evidence can demonstrate architectural judgment, engineering rigor and readiness to lead platform initiatives. Actual cross-team influence, adoption, business impact and sustained operational ownership require evidence from real organizational work; this research does not claim those outcomes.

See the [research register R01–R08](https://github.com/edh-project/edh-adr-preflight/wiki/A-SDLC-Research-Portfolio), [Experiment 002](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-002-External-Execution-Governance-Provider) and [Experiment 003](https://github.com/edh-project/edh-adr-preflight/wiki/Experiment-003-Integrated-Engineering-and-Knowledge-Governance). Existing disclosure boundaries remain in force.
