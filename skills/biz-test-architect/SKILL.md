---
name: biz-test-architect
description: Perform static architecture analysis for the real-log-based business API UT workflow. Use when the target function and asset_root are known but coverage assets are missing or stale. This skill builds the project-internal call closure, traces all reachable internal callees to legal leaves, identifies critical entities and field-impact chains, scans enum dimensions, produces the scenario tree, derives the test-case matrix, and writes the real-environment execution checklist. It does not consume real logs or generate final tests.
---

# Biz Test Architect

## Goal

Produce the complete static architecture layer that every downstream real-log stage depends on.

## Own

- Build the project-internal reachable call closure.
- Identify all critical entities.
- Trace field-impact chains for critical fields.
- Scan all enum-like dimensions and their values.
- Build the cross-function scenario tree.
- Derive the test-case matrix.
- Produce the real-environment execution checklist.

## Do Not Own

- Do not design logging patches. Delegate to `biz-test-real-evidence`.
- Do not consume real logs or solidify evidence. Delegate to `biz-test-real-evidence`.
- Do not generate final API UT. Delegate to `biz-test-builder`.

## Required Input

- `目标函数`
- `资产目录`
- `参考测试` is optional

Read these first if they exist:

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`
- `risks/<method_name>_risk_backlog.md`

## Core Rules

- Read every project-internal reachable direct and indirect callee.
- Stop only at legal boundaries:
- source missing
- third-party or framework internals
- dynamic dispatch that cannot be resolved statically
- Complexity is never a legal stop reason.
- Do not proceed to scenario-tree finalization until call-closure coverage, critical-field impact coverage, and enum-dimension coverage are all complete.

## Core Assets You Own

### `analysis/<method_name>_overview.md`

Must contain:

- method responsibility
- inputs / outputs
- side effects
- internal dependency layers
- external dependency overview

### `analysis/<method_name>_coverage_map.md`

This is the merged coverage asset. It must contain four sections:

1. `子函数遍历覆盖`
Fields:
- `caller`
- `callee`
- `file:line`
- `depth`
- `source_read`
- `merged_into_scenario_tree`
- `leaf_type`
- `stop_reason`
- `scenario_nodes_or_paths`

2. `关键字段影响链`
Fields:
- `entity_name`
- `field_name`
- `required_basis`
- `field_source`
- `read_sites`
- `validate_sites`
- `write_sites`
- `affected_branch_nodes`
- `affected_scenario_paths`
- `affected_test_case_ids`

3. `枚举维度覆盖`
Fields:
- `dimension_source`
- `field_name`
- `enum_value`
- `declaration_site`
- `compare_sites`
- `affected_branch_nodes`
- `affected_scenario_paths`
- `affected_test_case_ids`
- `default_or_unknown_branch`

Sources must include:
- Enum classes
- framework choices
- state constants
- string or integer status codes
- enum-like literals in `if / match / case`

4. `分支与动作失败映射`
Fields:
- source branch
- scenario branch
- action failure path
- corresponding test-case ids

### `scenarios/<method_name>_scenario_tree.md`

This merged scenario asset must contain:

- Mermaid scenario tree
- node/edge explanation table
- SFMEA
- error-code / exception mapping

### `scenarios/<method_name>_test_case_matrix.md`

This merged matrix asset must contain:

- test-case matrix
- real-environment execution checklist
- expected log-return requirements per case

## Completion Criteria

Architecture is complete only when:

- every reachable internal callee is either expanded or stopped for a legal reason
- every critical field has a full impact chain
- every enum dimension has a full value list plus default or unknown branch mapping
- every source branch is represented in scenario paths
- every scenario path is represented in test cases

If any of the above is incomplete, stop and emit blockers instead of pretending downstream stages can continue.

## Output

Always output:

1. `analysis overview summary`
2. `coverage map summary`
3. `scenario tree summary`
4. `test case matrix summary`
5. `real-environment execution checklist summary`
6. `remaining blockers`
7. `recorder handoff summary`
