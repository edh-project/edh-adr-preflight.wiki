# Project Engagement

Weekly repository engagement for EDH ADR Preflight, based on aggregate GitHub Traffic API reports.

[![Project engagement overview](https://raw.githubusercontent.com/edh-project/edh-adr-preflight/docs/analytics-methodology/docs/engagement/engagement-overview.svg)](https://github.com/edh-project/edh-adr-preflight/blob/docs/analytics-methodology/docs/engagement/README.md)

## Weekly trends

![Weekly engagement trends](https://raw.githubusercontent.com/edh-project/edh-adr-preflight/docs/analytics-methodology/docs/engagement/engagement-trends.svg)

[Full engagement report](https://github.com/edh-project/edh-adr-preflight/blob/docs/analytics-methodology/docs/engagement/README.md) · [Machine-readable weekly metrics](https://github.com/edh-project/edh-adr-preflight/blob/docs/analytics-methodology/docs/engagement/public-metrics.json)

## Reporting methodology

Reports cover complete Monday–Sunday UTC weeks, evaluated at least 48 hours after the period ends. Values are ranges, not exact counts. A metric is reported when coverage and the minimum distinct-count threshold are met. Not reported does not mean zero. Repository-level statistics do not estimate separate Wiki readership.

[![Reporting methodology](https://raw.githubusercontent.com/edh-project/edh-adr-preflight/docs/analytics-methodology/docs/assets/analytics-methodology.svg)](https://github.com/edh-project/edh-adr-preflight/blob/docs/analytics-methodology/docs/analytics-methodology.md)

```mermaid
flowchart LR
  A["GitHub aggregate reports"] --> B["Weekly validation"]
  B --> C["Reporting thresholds and ranges"]
  C --> D["Engagement report"]
```

[Reporting methodology](https://github.com/edh-project/edh-adr-preflight/blob/docs/analytics-methodology/docs/analytics-methodology.md)
