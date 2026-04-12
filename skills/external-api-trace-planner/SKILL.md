---
name: external-api-trace-planner
description: Legacy compatibility alias for the old external-api-trace-planner entrypoint. Use when older prompts still ask for this name. This alias now maps to the canonical `biz-test-real-evidence` skill, specifically its real-log trace-plan stage.
---

# External API Trace Planner

This is a compatibility shim.

## Canonical Mapping

- Old name: `external-api-trace-planner`
- Canonical skill: `biz-test-real-evidence`
- Canonical stage: `trace-plan`

## How To Use This Alias

- Read canonical architecture assets first.
- Produce only the real-log patch plan and return contract.
- Do not assume any alternate evidence mode.

Final API UT still depends on returned real logs and the canonical real evidence bundle.
