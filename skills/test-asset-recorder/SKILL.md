---
name: test-asset-recorder
description: "将真实业务测试建设过程中的关键中间产物按新流程落盘到用户指定目录，包括完整代码调用链分析、方法入口核心实体说明、跨函数场景树、场景树节点/边说明表、SFMEA、错误码映射、由场景树导出的测试用例矩阵、真实环境用例执行清单、按用例反推的日志补点方案、用例ID/task_id 日志映射、真实样本说明、fixture 设计、风险清单和最终测试代码。用于用户已经有阶段性产物、希望长期保存和持续补强、或只想把当前分析结果整理成资产目录时。"
---

# Test Asset Recorder

## 目标

把测试建设过程中的中间产物整理成长期可复用资产，让后续补强同一方法时可以基于已有资产增量推进，而不是每次重新分析。

## 只负责什么

- 按用户指定目录或建议目录结构整理已有产物。
- 把不同类型的信息拆成稳定文件，而不是塞进一个大文档。
- 识别哪些内容适合增量更新，哪些内容适合新增文件。
- 在阶段不完整时优先沉淀“现在已经足够稳定”的资产。

## 不负责什么

- 不替代上游 skill 重新做深度分析。
- 不凭空补齐没有证据的样本、fixture 或测试代码。
- 不把目录设计成一次性临时输出。

## 必守规则

- 让用户指定目录优先。
- 如果用户未指定目录，先给建议目录结构，再决定是否落盘。
- 让一份资产只承载一类信息。
- 让文件命名稳定、清晰、可复用。
- 让同一方法的多轮补强优先增量更新，避免无序散落。
- 即使当前阶段上下文不足，也优先沉淀已完成的分析资产。

## 读取输入

优先收集这些输入：

- `asset_root` 或用户指定目录。
- 目标方法名或方法全路径。
- 当前已有产物：方法分析、依赖分层、外部接口清单、日志补点方案、日志样本、fixture、测试用例矩阵、风险清单、测试代码。
- 当前已有设计产物：完整代码调用链分析、场景树、场景树节点/边说明表、SFMEA 分析、错误码/异常输出表、由场景树导出的测试用例矩阵、真实环境用例执行清单。
- 当前已有真实执行映射：`用例ID -> task_id -> 日志时间范围`、fixture 覆盖核对表。
- 现有资产目录结构和已有文件。

## 默认目录结构

```text
<asset_root>/
  method_analysis/
    <method_name>.md
    <method_name>_input_entities.md
  dependency_analysis/
    <method_name>_dependencies.md
    <method_name>_external_apis.md
    <method_name>_patch_points.md
  log_plan/
    <method_name>_log_patch_plan.md
    <method_name>_case_trace_coverage.md
    <method_name>_log_return_requirements.md
  samples/
    <method_name>_sample_summary.md
    <method_name>_normalization_rules.md
    <method_name>_case_task_log_mapping.md
  fixtures/
    <method_name>_fixtures.md
    <method_name>_fixture_data.json
  scenarios/
    <method_name>_scenario_tree.md
    <method_name>_scenario_tree_nodes.md
    <method_name>_branch_coverage_check.md
    <method_name>_action_failure_paths.md
    <method_name>_sfmea.md
    <method_name>_error_code_map.md
    <method_name>_test_case_matrix.md
    <method_name>_real_env_case_runbook.md
  tests/
    test_<method_name>.py
  risks/
    <method_name>_risk_backlog.md
```

## 落盘步骤

1. 检查已有目录和已有文件，优先判断应增量更新还是新建。
2. 按当前阶段选择最小可用文件集，不强行把没有内容的目录都补齐。
3. 把方法分析、依赖分析、日志补点、样本、fixture、场景、风险、测试代码拆分存放。
4. 为每个文件补充用途说明和内容摘要，保证后续可读性。
5. 明确记录本轮新增内容和仍待补强内容。

## 文件最低要求

- `方法分析文档`：记录方法路径、职责、输入输出、异常、状态变化、副作用。
- `入参实体说明`：记录方法入口核心实体名称、类型、主键字段、关键状态字段、关键业务字段、哪些字段会被当前方法读取/改写。
- `依赖分层文档`：记录入口函数调用到的所有项目内业务子函数/私有方法/service/helper/adapter、外部依赖、依赖类型、用途、处理策略，以及哪些子函数已展开进场景树、哪些暂未展开和原因。
- `外部接口清单`：记录调用点、接口名、返回、异常、业务影响、采样必要性。
- `真实环境用例执行清单`：记录每个 `用例ID` 对应的场景树路径、入口实体/DB/Redis 初态准备、触发动作、预期命中的内部子函数和外部接口、执行后必须回传的 `task_id`、日志时间范围、终态实体证据和错误码/异常证据。
- `日志补点方案`：记录方法入口实体快照、状态变更前后快照、真实外部调用函数/adapter 补点位置、`[API_TRACE]`、`task_id`、字段要求、日志回传要求、“仅新增日志”声明，以及“用例ID -> 必采日志事件 -> real_call_expr/patch_target”的覆盖表。
- `用例日志映射文档`：记录用户真实环境执行后回传的 `用例ID -> task_id -> 日志时间范围`、对应原始日志区间、采样完整性结论和缺口。
- `fixture 文档`：记录 fixture 名称、来源场景、原始请求/响应字段、关键实体字段、归一化规则。
- `fixture 与场景树映射`：记录每份 fixture 对应的 `scenario_tree_path`、`scenario_leaf_node`、`test_case_id`、`task_id`、`log_time_range`，以及外部调用 mock 的 `patch_target`。
- `场景树文档`：记录从功能/方法入口开始的跨函数场景树，严格区分实体、检验条件、动作、结束圆圈；如果场景树包含内部子函数/私有方法/service/helper/adapter 子图，保存 Mermaid `subgraph` 结构和父子函数调用连线。
- `场景树节点/边说明表`：记录节点ID、节点类型、所属函数/子图、是否结束节点、关键字段或校验表达式、入边动作、出边动作、正常/异常属性、关联错误码/异常输出、分支完备性说明、动作失败去向说明、未展开函数及原因。
- `分支覆盖检查表`：逐个列出源码里的 `if / elif / else`、隐式默认分支、guard return、条件表达式、`match/case`、`try/except/finally`，记录所属函数、源码分支条件、对应场景树节点/路径、对应用例ID、是否已覆盖、未覆盖原因；任何分支不能被“认为不重要”而省略。
- `动作失败去向表`：逐个列出场景树里的 action，记录动作名称、所属函数、输入实体、输出实体、成功去向、失败/异常去向、失败类型/错误码、对应 SFMEA 行和用例ID；如果某个动作无显式失败分支，必须写明不可失败依据或统一上抛归属。
- `SFMEA 文档`：面向异常叶子节点记录失效模式、原因、影响、当前检测/防护点、期望错误码/异常输出、建议用例ID。
- `错误码映射文档`：记录异常场景、触发条件、代码实际返回/抛出的错误码或异常、期望测试断言。
- `测试用例矩阵`：必须基于场景树根到叶路径导出，记录用例ID、场景名/路径、源码 if/elif/else 分支标识、动作失败覆盖点、入参核心实体初始态、外部返回或异常、patch_target、DB / Redis 初始状态、预期结果、实体终态断言、错误码/异常断言和其他断言重点。
- `fixture 覆盖核对表`：按测试用例矩阵逐条记录该用例是否已有 fixture、是否缺入口实体终态/外部响应/异常日志/DB Redis 终态、是否需要回到真实环境补跑。
- `风险清单`：记录未覆盖项、原因、后续建议。

## 记录优先级

如果阶段不完整，优先记录这些内容：

1. 方法分析
2. 依赖分层
3. 场景树
4. 分支覆盖检查表
5. 动作失败去向表
6. SFMEA 与错误码映射
7. 由场景树导出的测试用例矩阵
8. 真实环境用例执行清单
9. 外部接口清单
10. 日志补点方案
11. 风险清单

如果已经拿到真实样本，再追加这些内容：

12. 用例日志映射文档
13. 样本说明
14. fixture 设计
15. fixture 覆盖核对表
16. 测试代码

## 输出格式

至少输出以下几部分：

1. `建议落盘文件清单`
2. `每个文件的用途`
3. `文件内容摘要`
4. `适合增量更新还是新建`

## 收尾要求

- 明确指出本轮落盘覆盖到了哪一阶段。
- 明确指出哪些文件仍待上游 skill 产出后再补。
- 让目录结构服务长期维护，而不是只服务当前一次对话。
