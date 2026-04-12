---
name: real-sample-to-fixture
description: Legacy compatibility alias for the old real-sample-to-fixture entrypoint. Use when older prompts still ask for this name. This alias now maps to the canonical `biz-test-real-evidence` skill, specifically its evidence-bundle stage that consumes returned real logs and writes the canonical real evidence bundle.
---

# Real Sample To Fixture

This is a compatibility shim.

## Canonical Mapping

- Old name: `real-sample-to-fixture`
- Canonical skill: `biz-test-real-evidence`
- Canonical stage: `evidence-bundle`

## How To Use This Alias

- Consume returned real logs only.
- Build `evidence/<method_name>_real_log_bundle.json`.
- Do not generate final tests here.

Use `biz-test-builder` after the real evidence bundle is complete.
