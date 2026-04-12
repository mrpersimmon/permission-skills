---
name: biz-test-real-evidence
description: Handle the single official real-log evidence flow for business API UT generation. Use when architecture assets already exist and you need either to design the minimal real-log patch plan and real-execution return contract, or to convert returned real logs into the canonical real evidence bundle that will drive final API UT generation. This skill only supports the real-log evidence workflow.
---

# Biz Test Real Evidence

## Goal

Own the real-log evidence chain end to end:

- trace-plan stage
- real-execution return contract
- evidence-bundle stage

## Own

- Design the minimal real-log patch plan.
- Map critical fields and enum-driven branches to log evidence.
- Map scenario paths to required real-log events.
- Convert returned real logs into the canonical evidence bundle.

## Do Not Own

- Do not redo static architecture analysis. Delegate to `biz-test-architect`.
- Do not generate final API UT. Delegate to `biz-test-builder`.

## Required Input

- `目标函数`
- `资产目录`

Read these first:

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`

If any architecture asset is missing or incomplete, stop and route back to `biz-test-architect`.

## Evidence Policy

- Official evidence mode is real logs only.
- Reject any attempt to use non-real-log material as final proof.
- Final builder input must come from `evidence/<method_name>_real_log_bundle.json`.

## Two Stages

### 1. Trace-Plan Stage

Use when:

- architecture assets exist
- no real-log plan exists yet
- or the user explicitly asks for real-log patch planning

Output:

`evidence/<method_name>_real_log_plan.md`

It must contain:

- internal-call-chain to real-outbound-call mapping
- `关键字段 -> 分支/日志事件` mapping
- `枚举维度/枚举值 -> 内部调用链节点 -> 真实出站调用` mapping
- per-case required `[API_TRACE]` events
- per-case return requirements:
- `用例ID`
- `task_id`
- `日志时间范围`
- required log events

### 2. Evidence-Bundle Stage

Use when:

- returned real logs exist
- the user provides `用例ID -> task_id -> 日志时间范围`
- the goal is to solidify final evidence / fixture data

Output:

`evidence/<method_name>_real_log_bundle.json`

It must contain:

- case-task-log mapping
- normalized but still evidence-backed fixture data
- sample summary
- normalization rules
- patch target metadata
- evidence completeness per case

## Hard Gates

- Do not output a final patch plan if:
- internal call closure is incomplete
- critical field impact chains are incomplete
- enum-dimension coverage is incomplete

- Do not output the real evidence bundle if:
- returned logs cannot be mapped to cases
- critical events are missing
- evidence completeness is insufficient for builder consumption

## Output

Always output:

1. `当前 evidence 阶段`
2. `已读取的 architecture 资产`
3. `关键字段到日志事件映射`
4. `枚举值到调用链与日志映射`
5. `每条用例的 evidence 要求或 evidence 完整度`
6. `阻塞项`
7. `recorder handoff summary`
