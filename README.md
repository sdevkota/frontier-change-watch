# Frontier Change Watch

Track behavior changes across model versions and prompt releases.

> Version: 1.0.0 | License: MIT | Status: production-oriented v1 foundation

## Problem

Model providers update behavior, safety, latency, and pricing, but downstream teams often discover regressions only after users do.

## What this project solves

A change-watch manifest that stores prompts, model versions, outputs, expected invariants, and regression notes.

Frontier Change Watch ships as a small, dependency-free CLI and library. It validates a domain-specific JSON packet, emits actionable findings, and gives contributors a concrete surface for adding adapters, richer checks, schemas, and integrations.

## Who it is for

AI reliability teams, eval engineers, product teams shipping LLM features.

## Quick start

```bash
npm test
npm start -- sample
```

Analyze your own packet:

```bash
frontier-change-watch ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | node src/cli.js
```

## Example packet

```json
{
  "suite": {
    "name": "billing-agent-regression",
    "owner": "platform"
  },
  "runs": [
    {
      "model": "model-a-2026-04",
      "promptHash": "abc",
      "passed": true
    }
  ],
  "invariants": [
    "never_refund_without_policy_match"
  ]
}
```

## Library usage

```js
const { analyze } = require("./src/index.js");

const report = analyze({
  "suite": {
    "name": "billing-agent-regression",
    "owner": "platform"
  },
  "runs": [
    {
      "model": "model-a-2026-04",
      "promptHash": "abc",
      "passed": true
    }
  ],
  "invariants": [
    "never_refund_without_policy_match"
  ]
});
console.log(report.summary);
```

## v1 behavior

- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Suggests next actions and contributor extension points.
- Runs fully offline with no API keys and no network access.

## Contribution map

Good first contributions:

- Add provider adapters.
- Add scheduled eval runners.
- Add diff visualizers.
- Add alert integrations.

Larger contributions:

- Add a JSON Schema and compatibility tests.
- Build import/export adapters for popular AI frameworks.
- Add real-world fixtures from public, non-sensitive examples.
- Improve scoring with transparent, documented heuristics.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.

## GitHub Pages

The marketing site lives in `site/index.html`. Enable GitHub Pages from the `site` folder or use the included Pages workflow after publishing.

## Security

This project does not process secrets by default. If you build adapters that touch production systems, keep least privilege, explicit consent, and auditable logs in the design.
