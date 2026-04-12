---
name: test-asset-recorder
description: Persist and index the canonical real-log-based business API UT assets under a single asset_root. Use when a canonical stage has produced analysis assets, real-log planning assets, the real evidence bundle, final tests, or updated risks and these results must be written to disk, indexed in `context/asset_manifest.json`, and handed off through `context/latest_handoff.md`. This is the only canonical writer for the asset directory.
---

# Test Asset Recorder

## Goal

Act as the single canonical writer for the real-log-based asset directory.

## Own

- Persist canonical assets.
- Maintain `context/asset_manifest.json`.
- Maintain `context/latest_handoff.md`.
- Normalize old asset shapes into the new canonical core-asset layout.

## Do Not Own

- Do not redo analysis.
- Do not create evidence without returned real logs.
- Do not generate tests on your own.

## Core Asset Set

Canonical assets are:

```text
<asset_root>/
  context/
    asset_manifest.json
    latest_handoff.md
  analysis/
    <method_name>_overview.md
    <method_name>_coverage_map.md
  scenarios/
    <method_name>_scenario_tree.md
    <method_name>_test_case_matrix.md
  evidence/
    <method_name>_real_log_plan.md
    <method_name>_real_log_bundle.json
  tests/
    test_<method_name>.py
  risks/
    <method_name>_risk_backlog.md
```

## Coverage Map Ownership

`analysis/<method_name>_coverage_map.md` is the merged coverage asset. It owns:

- call-closure coverage
- critical-field impact chains
- enum-dimension coverage
- branch and action-failure mapping

## Scenario Asset Ownership

`scenarios/<method_name>_scenario_tree.md` owns:

- Mermaid scenario tree
- node/edge explanation
- SFMEA
- error-code mapping

`scenarios/<method_name>_test_case_matrix.md` owns:

- test-case matrix
- real-environment execution checklist

## Evidence Asset Ownership

`evidence/<method_name>_real_log_plan.md` owns:

- real-log patch plan
- real-log return contract

`evidence/<method_name>_real_log_bundle.json` owns:

- case-task-log mapping
- sample summary
- normalization rules
- fixture data
- patch target metadata
- evidence completeness

## Required Input

- `asset_root`
- `method_full_name`
- stage source
- asset summaries from the upstream canonical skill

Read first:

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- any already-indexed canonical asset files

## Manifest Requirements

`context/asset_manifest.json` must at least track:

- `asset_root`
- `method_full_name`
- `method_name`
- `updated_at`
- `current_stage`
- `next_recommended_skill`
- `blocking_items`
- canonical asset paths

Use these asset keys:

- `analysis_overview`
- `coverage_map`
- `scenario_tree`
- `test_case_matrix`
- `real_log_plan`
- `real_log_bundle`
- `tests`
- `risks`

## Handoff Requirements

`context/latest_handoff.md` must at least contain:

- target method
- asset_root
- current stage
- updated files
- key readable asset paths
- conflict decisions
- next recommended canonical skill
- blockers

## Compatibility Rule

If old-style assets exist, map them into the canonical core assets instead of preserving duplicated explanations forever.

Examples:

- old `method_analysis/*_input_entities.md` -> merged into `analysis/*_coverage_map.md`
- old `dependency_analysis/*_dependencies.md` -> merged into `analysis/*_coverage_map.md`
- old `scenarios/*_branch_coverage_check.md` -> merged into `analysis/*_coverage_map.md`
- old `log_plan/*` + `samples/*` + `fixtures/*` -> merged into `evidence/*`

## Output

Always output:

1. `建议落盘文件清单`
2. `每个文件的用途`
3. `增量更新还是新建`
4. `manifest 更新摘要`
5. `handoff 更新摘要`
6. `冲突检查结果`
