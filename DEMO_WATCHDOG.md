# SWEwatchdog Demo Signal: Risky Config Change

This branch intentionally changes backend defaults for runtime environment and Miami risk-zone boundaries.

Demo story:
- The PR touches deploy-sensitive config.
- The Miami bounding box is wider, which can change who gets classified as in-zone.
- The default environment changed from development to production and needs explicit review.

Suggested labels:
- `demo`
- `high-risk`
- `config-change`
