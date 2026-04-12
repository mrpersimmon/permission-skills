---
name: real-biz-test-orchestrator
description: Legacy compatibility alias for the old real-biz-test-orchestrator entrypoint. Use when older prompts or existing habits still ask for this name. This alias now maps to the canonical `biz-test-pilot` workflow and should only handle compatibility routing, not maintain a separate execution model.
---

# Real Biz Test Orchestrator

This is a compatibility shim.

## Canonical Mapping

- Old name: `real-biz-test-orchestrator`
- Canonical skill: `biz-test-pilot`

## How To Use This Alias

- If the user asks for the old orchestrator name, follow the `biz-test-pilot` workflow.
- Read `context/asset_manifest.json` and `context/latest_handoff.md`.
- Route to the canonical next skill.
- Do not preserve a separate legacy rule set here.

## Canonical Flow

- `biz-test-pilot`
- `biz-test-architect`
- `biz-test-real-evidence`
- `biz-test-builder`
- `test-asset-recorder`

Final API UT still requires real logs and a real evidence bundle.
