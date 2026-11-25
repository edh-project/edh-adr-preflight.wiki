# R09 — Policy-Governed Cross-Boundary Evidence Publication

**Research state:** implementation candidate; local verification only. **Organizational value, priority and owner:** unassessed.

## Research question

Can engineering evidence be delivered from a restricted source to a public consumer through a deterministic disclosure contract, without granting the consumer access to the private source or coupling publication to a full interactive dashboard?

![Request and disclosure architecture](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/r09-evidence-publication.svg)

## Reference design

A public repository issues a fixed refresh request. A private producer validates the request and selects a verified source snapshot. A deterministic projection releases only approved aggregate bands, preserving immutable historical records and excluding overlapping releases. A narrowly scoped publisher delivers static SVG and machine-readable JSON. Independent public readback establishes delivery, rather than treating successful internal computation as completion.

The consumer receives no private source credential. The request conveys intent, not release authority. Missing or suppressed observations are distinct from zero. Illustrative policy: mature daily UTC intervals, minimum distinct-count threshold, coarse bands, no raw observations or identities. These controls reduce disclosure risk but do not establish anonymity.

## Implementation and evidence

A private reference candidate has passed 23 local regression tests, including daily projection, schema rejection and immutable history checks. The public request producer, dedicated publisher authorization and live end-to-end publication have not been validated. Private source code, raw reports and operational credentials are deliberately not disclosed here.

![Verification and delivery readiness](https://raw.githubusercontent.com/wiki/edh-project/edh-adr-preflight/assets/r09-evidence-readiness.svg)

## Acceptance and research next steps

- Validate the fixed request interface, freshness, replay handling and concurrency.
- Establish least-privilege publication authority and verify the exact output destination.
- Demonstrate actual publication, anonymous readback, immutability and idempotency.
- Evaluate disclosure risk, operational cost and portability against alternatives.

This is a distinct research direction related to R05 evidence engineering, R06 empirical measurement and R07 interoperability. It is not an organizational deployment commitment or a new numbered experiment. Experiment 003 readiness and disclosure gates remain applicable.

[Return to the living research portfolio](A-SDLC-Research-Portfolio).
