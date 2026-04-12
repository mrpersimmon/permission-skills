---
name: real-biz-test-generator
description: Legacy compatibility alias for the old real-biz-test-generator entrypoint. Use when older prompts still ask for this name. This alias maps to `biz-test-architect` when only planning and analysis assets are needed, and maps to `biz-test-builder` when the canonical real evidence bundle already exists.
---

# Real Biz Test Generator

This is a compatibility shim.

## Canonical Mapping

- Old name: `real-biz-test-generator`
- Canonical skills:
- `biz-test-architect`
- `biz-test-builder`

## Routing Rule

- If `evidence/<method_name>_real_log_bundle.json` is missing:
- route to `biz-test-architect`

- If `evidence/<method_name>_real_log_bundle.json` exists:
- route to `biz-test-builder`

## Hard Rule

Do not generate final API UT from analysis assets alone.
Final API UT still requires real logs solidified into the canonical real evidence bundle.
