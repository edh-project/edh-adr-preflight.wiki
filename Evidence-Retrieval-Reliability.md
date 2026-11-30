# Evidence Retrieval Reliability in LLM-Assisted Technical Due Diligence

> **Research proposal · 30 November 2026 · Exploratory / not validated**
>
> A public introduction to a proposed research direction in the EDH A-SDLC Research Portfolio. This page contains no EDH experimental evidence, results, test fixtures, scoring keys, or operational hypotheses. It is not an independent validation, a product announcement, or a claim of novelty.

## Abstract

Agent-assisted software engineering depends on more than the ability of a language model to reason. An independent reviewer must be able to obtain relevant primary engineering artifacts, identify their provenance and distinguish evidence actually examined from information inferred or retrieved indirectly. Public availability does not, by itself, establish that every agent interface can obtain the same material.

We propose studying the reliability of this evidence acquisition process across heterogeneous AI systems, and the complementary challenge of protecting independent evaluations from premature disclosure. The work asks whether retrieval failures can be characterized, reproduced and remediated under controlled conditions, and whether any useful findings generalize beyond a particular project or interface. Neither a universal mechanism nor a commercial opportunity is assumed.

## The problem space

![Conceptual evidence acquisition chain](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/err/evidence-chain.png)

*Figure 1. Conceptual dependency chain, not a measured result.*

A technical assessment can be limited at several distinct stages: the existence of a source, its accessibility, its discoverability, its integrity and provenance, its interpretation, and the justification of the final claim. A failure at an earlier stage must not be confused with an inability to reason at a later one. Equally, retrieval of a source is not proof that a subsequent claim is correct.

The proposed scope includes publicly available software engineering documentation and source artifacts, and the interfaces used by AI-assisted reviewers. It does not assume that a particular hosting platform, provider, model or tariff is responsible for a failure.

## Research questions

![Two complementary research objectives](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/err/research-directions.png)

*Figure 2. Proposed objectives on resources owned or authorized for controlled testing.*

- Can retrieval failures be characterized and reproduced under controlled, authorized conditions?
- Can their effects be reversed, without changing the underlying evidence being evaluated?
- Can findings generalize across independent resources and different reviewer interfaces?
- Can an evaluator distinguish the availability, fidelity and interpretation of primary sources?
- Under which circumstances, if any, would a reliable evidence-acquisition workflow provide meaningful engineering or economic value?

These are research questions, not established findings. Negative results, limited applicability and absence of practical value are valid outcomes.

## The documentation–disclosure tension

![Documentation and disclosure boundary](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/err/disclosure-boundary.png)

*Figure 3. Public research motivation is distinct from embargoed evaluation material.*

Open research requires durable records and transparent methods. Independent evaluations, however, can be compromised when participants obtain the investigators' conclusions or the expected answers before the evaluation is complete. This is particularly relevant to agents that can search external sources at inference time. A public report may itself become an input to a subsequent assessment.

The distinction is between documenting knowledge and disclosing it. Research motivation and established literature may be published; evaluation-specific materials should remain controlled until the relevant results are frozen. Exposure to this proposal may prime a reviewer to recognize the problem class. Consequently, a future evaluation of *unprompted discovery* or *independent novelty assessment* cannot assume that an exposed reviewer is blind. This is different from a task that measures retrieval of neutral, previously unseen resources.

The public proposal is not the experimental protocol. It deliberately omits test targets, treatment definitions, candidate causal mechanisms, private records and evaluation criteria. No security guarantee or claim of complete independence is made.

## Historical and scientific foundations

![Selected historical foundations](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/err/prior-art.png)

*Figure 4. Selected publication dates; not claims of historical priority.*

| Date | Reference | Relevance and boundary |
| --- | --- | --- |
| September 1975 | Saltzer & Schroeder, [The Protection of Information in Computer Systems](https://doi.org/10.1109/PROC.1975.9939) | Access control and compartmentalization; not an LLM retrieval study. |
| August 2001 | Adams et al., [RFC 3161: Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161) | Trusted evidence of existence at a time; does not validate the contents or establish authorship. |
| August 2015 | Dwork et al., [The reusable holdout: Preserving validity in adaptive data analysis](https://pubmed.ncbi.nlm.nih.gov/26250683/) | Validity under repeated adaptive analysis; not a direct solution to web-agent retrieval. |
| March 2018 | Nosek et al., [The preregistration revolution](https://doi.org/10.1073/pnas.1708274114) | Separation of exploratory and confirmatory research. |
| July 2023 / ICLR 2024 | Zhou et al., [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) | Reproducible environments for assessing web-agent task performance. |
| 2024 | Deng et al., [Investigating Data Contamination in Modern Benchmarks for Large Language Models](https://aclanthology.org/2024.naacl-long.482/) | Benchmark contamination in LLM evaluation; distinguish training exposure from retrieval at inference time. |
| October 2026 | Wang et al., [Search-Time Contamination in Deep Research Agents: Measuring Performance Inflation in Public Benchmark Evaluation](https://aclanthology.org/2026.findings-emnlp.760/) | Directly relevant prior work on exposure to evaluation metadata, context and answers during web search. It does not establish the causes or prevalence of the retrieval failures considered here. |

A practical precedent for delayed disclosure is the [Open Science Framework registration and embargo process](https://help.osf.io/article/330-create-a-preregistration). These references motivate the work; they are not evidence of the existence, novelty, or effectiveness of an EDH-specific solution.

Editable SVG figure sources are retained in the Wiki Git repository under `assets/err/`.

## Relationship to EDH

This proposal is an exploratory research direction adjacent to the [EDH A-SDLC Research Portfolio](https://github.com/edh-project/edh-adr-preflight/wiki/A-SDLC-Research-Portfolio). It addresses prerequisites for evidence-based architectural governance, not the correctness of the product itself. The main implementation and its evidence remain separate from this proposal.

The objective is to determine whether the problem merits further work, rather than to justify a new product component. No business case, technical capability, provider-specific attribution or claim of independent confirmation is presented here.

---

**Publication boundary:** public research introduction only. No EDH experimental evidence or results are included.
