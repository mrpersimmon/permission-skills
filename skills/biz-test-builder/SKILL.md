---
name: biz-test-builder
description: Build the final real-log-backed business API UT from canonical architecture assets and the canonical real evidence bundle. Use when the target function has a complete scenario tree, test-case matrix, and a persisted real evidence bundle, and the goal is to generate the final test file with high-confidence assertions. This skill must block if only planning assets exist and no real evidence bundle is available.
---

# Biz Test Builder

## Goal

Generate final API UT only from canonical static assets plus real evidence.

## Own

- Read architecture assets.
- Read the real evidence bundle.
- Generate the final test file.
- Update the risk backlog with any remaining uncovered items.

## Do Not Own

- Do not perform trace planning. Delegate to `biz-test-real-evidence`.
- Do not consume raw returned logs directly. Expect the evidence bundle to be ready.
- Do not infer final tests when real evidence is missing.

## Required Input

- `目标函数`
- `资产目录`
- `参考测试` is optional

Read these first:

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`
- `evidence/<method_name>_real_log_bundle.json`
- `risks/<method_name>_risk_backlog.md`

## Hard Gates

Block immediately if:

- `evidence/<method_name>_real_log_bundle.json` is missing
- evidence completeness is insufficient
- any test case in the matrix lacks required real evidence

No fallback evidence mode exists. Final tests require real evidence.

## Build Rules

- Keep core business logic execution as real as possible.
- Prefer `DbBaseTestCase`.
- Prefer project `fakeredis`.
- Patch only at the real runtime lookup path.
- Assert:
- result payload
- critical entity state transitions
- DB state
- Redis state
- derived values
- error codes and exceptions

- If a critical entity is an ORM object, `refresh_from_db()` before final assertions.

## Output

Always output:

1. `builder readiness check`
2. `evidence completeness summary`
3. `test file plan`
4. `final assertions summary`
5. `remaining risk items`
6. `recorder handoff summary`
