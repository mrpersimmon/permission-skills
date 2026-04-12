---
name: test-asset-recorder
description: "将真实业务测试建设过程中的关键中间产物按新流程增量落盘到用户指定目录，并维护 `context/asset_manifest.json` 和 `context/latest_handoff.md` 作为后续 skill 固定回读入口；包括完整代码调用链分析、方法入口核心实体说明、跨函数场景树、场景树节点/边说明表、SFMEA、错误码映射、由场景树导出的测试用例矩阵、真实环境用例执行清单、按用例反推的日志补点方案、用例ID/task_id 日志映射、真实样本说明、fixture 设计、风险清单和最终测试代码。用于用户已经有阶段性产物、希望长期保存和持续补强、需要让 orchestrator 或其他子 skill 从资产目录继续执行、或只想把当前分析结果整理成资产目录时。"
---

# Test Asset Recorder

## 目标

把测试建设过程中的中间产物整理成长期可复用资产，并额外维护一个稳定的上下文回读入口，让后续 orchestrator、业务子 skill 或其他命令可以直接从 `asset_root/context/asset_manifest.json` 和 `asset_root/context/latest_handoff.md` 接着执行，而不是只依赖当前聊天上下文。

## 只负责什么

- 按用户指定目录或建议目录结构整理已有产物。
- 把不同类型的信息拆成稳定文件，而不是塞进一个大文档。
- 识别哪些内容适合增量更新，哪些内容适合新增文件。
- 在阶段不完整时优先沉淀“现在已经足够稳定”的资产。
- 维护 `context/asset_manifest.json` 作为机器可回读索引，维护 `context/latest_handoff.md` 作为人可读阶段交接摘要。
- 当 `asset_root` 已有旧资产时，先基于“本轮用户输入 + 旧 manifest + 旧 handoff + 相关旧资产文件”做冲突检查，列出冲突点并暂停让用户确认，不静默覆盖。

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
- 让 `method_name`、默认资产文件名、默认测试文件名优先从 `method_full_name` 自动推导；例如 `app.services.backup.backup.backup_prepare` 自动推导 `method_name=backup_prepare`、`tests/test_backup_prepare.py`。不要默认要求用户手填方法名或文件名。
- 即使当前阶段上下文不足，也优先沉淀已完成的分析资产。
- 所有业务子 skill 的阶段性产物都应由 `test-asset-recorder` 统一负责写入 `asset_root`；不要让多个业务 skill 各自直接写同一批资产文件，避免目录结构漂移和并发覆盖。
- 每次增量落盘后必须同步更新 `context/asset_manifest.json` 和 `context/latest_handoff.md`，让下一跳 skill 可以先从这两个文件回读上下文。
- 如果本轮输入与旧资产冲突，先输出冲突清单并等待用户确认“保留旧资产/采用本轮输入/另存新分支目录”，禁止直接覆盖旧文件。
- 如果旧 `context/asset_manifest.json` 里的 `method_full_name` 或 `method_name` 与本轮目标函数全路径及其尾段自动推导值不一致，先输出冲突清单并暂停确认；不要把新产物直接写进旧方法目录。

## 读取输入

优先收集这些输入：

- `asset_root` 或用户指定目录。
- 目标方法全路径。若用户只提供函数全路径，自动从最后一段推导 `method_name` 和默认资产文件名；若用户只给方法短名，先尝试从旧 manifest 的 `method_full_name` 补齐，补不齐或多候选时再暂停确认。
- 参考测试或目标测试风格是可选输入；未提供时默认按目标方法路径自动搜索候选测试文件/测试类，用户显式提供时作为覆盖信息写入交接摘要或测试资产说明。
- 本轮阶段来源和下一跳建议，例如来自 orchestrator 的“当前阶段、上游 skill、本轮新增产物摘要、下一步推荐 skill、阻塞项”。
- 当前已有产物：方法分析、依赖分层、外部接口清单、日志补点方案、日志样本、fixture、测试用例矩阵、风险清单、测试代码。
- 当前已有设计产物：完整代码调用链分析、子函数遍历覆盖台账、关键字段影响台账、枚举维度覆盖表、场景树、场景树节点/边说明表、SFMEA 分析、错误码/异常输出表、由场景树导出的测试用例矩阵、真实环境用例执行清单。
- 当前已有真实执行映射：`用例ID -> task_id -> 日志时间范围`、fixture 覆盖核对表。
- 现有资产目录结构和已有文件，优先先读 `asset_root/context/asset_manifest.json` 和 `asset_root/context/latest_handoff.md`，再按 manifest 中登记的路径回读相关旧资产文件。

## 默认目录结构

其中 `method_name` 默认由目标函数全路径最后一段自动推导，例如 `app.services.backup.backup.backup_prepare` 推导为 `backup_prepare`；用户通常只需要提供 `asset_root` 和 `method_full_name`，不需要手填下面这些文件名模板。

```text
<asset_root>/
  context/
    asset_manifest.json
    latest_handoff.md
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

## 上下文文件协议

`context/asset_manifest.json` 用作机器稳定回读索引，建议至少维护这些字段：

```json
{
  "asset_root": "<asset_root>",
  "method_full_name": "<module.path.method>",
  "method_name": "<method_name derived from method_full_name>",
  "updated_at": "<ISO-8601>",
  "current_stage": "scenario_designed | trace_planned | fixture_ready | test_generated | partial",
  "next_recommended_skill": "real-biz-test-generator | external-api-trace-planner | real-sample-to-fixture | real-biz-test-generator | none",
  "blocking_items": ["<需要用户补充的内容>"],
  "assets": {
    "method_analysis": ["method_analysis/<method_name>.md"],
    "input_entities": ["method_analysis/<method_name>_input_entities.md"],
    "dependency_analysis": ["dependency_analysis/<method_name>_dependencies.md"],
    "external_apis": ["dependency_analysis/<method_name>_external_apis.md"],
    "patch_points": ["dependency_analysis/<method_name>_patch_points.md"],
    "scenario_tree": ["scenarios/<method_name>_scenario_tree.md"],
    "scenario_tree_nodes": ["scenarios/<method_name>_scenario_tree_nodes.md"],
    "branch_coverage_check": ["scenarios/<method_name>_branch_coverage_check.md"],
    "action_failure_paths": ["scenarios/<method_name>_action_failure_paths.md"],
    "sfmea": ["scenarios/<method_name>_sfmea.md"],
    "error_code_map": ["scenarios/<method_name>_error_code_map.md"],
    "test_case_matrix": ["scenarios/<method_name>_test_case_matrix.md"],
    "real_env_case_runbook": ["scenarios/<method_name>_real_env_case_runbook.md"],
    "log_patch_plan": ["log_plan/<method_name>_log_patch_plan.md"],
    "case_trace_coverage": ["log_plan/<method_name>_case_trace_coverage.md"],
    "sample_summary": ["samples/<method_name>_sample_summary.md"],
    "case_task_log_mapping": ["samples/<method_name>_case_task_log_mapping.md"],
    "fixtures": ["fixtures/<method_name>_fixtures.md", "fixtures/<method_name>_fixture_data.json"],
    "tests": ["tests/test_<method_name>.py"],
    "risks": ["risks/<method_name>_risk_backlog.md"]
  }
}
```

`context/latest_handoff.md` 用作人可读交接摘要，至少包含：

- `目标方法`
- `asset_root`
- `当前阶段`
- `本轮新增/更新文件`
- `可直接回读的关键资产路径`
- `已识别冲突点与用户确认结果`
- `下一步推荐 skill 或命令`
- `阻塞项/待用户补充项`

写完 `latest_handoff.md` 后，在本轮输出里把这两个 context 文件路径明确返回给 orchestrator 或用户。

## 落盘步骤

1. 先读 `asset_root/context/asset_manifest.json`、`asset_root/context/latest_handoff.md` 和本轮涉及的旧资产文件；如果目录首次创建，则先规划 `context/` 与业务资产目录。
2. 先从本轮 `method_full_name` 自动推导 `method_name` 和默认资产文件名；如果旧 manifest 中的 `method_full_name/method_name` 与本轮自动推导值不一致，先按冲突协议暂停确认。
3. 联合比对“本轮用户输入/上游 skill 产物”和“旧 manifest/旧 handoff/旧资产文件”，如果目标方法、场景树结论、patch_target、fixture 映射、DB/Redis 约束等存在冲突，先输出冲突清单并暂停等待用户确认，不要直接覆盖。
4. 在用户确认无冲突或确认覆盖策略后，按当前阶段选择最小可用文件集，优先增量更新已有文件，不强行把没有内容的目录都补齐。
5. 把方法分析、依赖分析、日志补点、样本、fixture、场景、风险、测试代码拆分存放，并为每个文件补充用途说明和内容摘要。
6. 更新 `context/asset_manifest.json`：补齐本轮新增/更新资产路径、当前阶段、下一步推荐 skill、阻塞项、更新时间。
7. 更新 `context/latest_handoff.md`：写清本轮阶段产出摘要、关键资产路径、冲突处理结论、下一跳建议、待用户补充项。
8. 明确记录本轮新增内容和仍待补强内容，并把 `asset_manifest.json`、`latest_handoff.md` 路径回传给 orchestrator 或用户。

## 文件最低要求

- `context/asset_manifest.json`：记录 `asset_root`、目标方法、当前阶段、下一步推荐 skill、阻塞项、更新时间、各类资产文件路径索引、可选的文件状态摘要；路径优先使用相对 `asset_root` 的稳定路径，方便后续 skill 直接回读。
- `context/latest_handoff.md`：记录本轮来自哪个上游 skill、完成到哪一阶段、更新了哪些文件、关键资产在哪里、识别到哪些冲突及用户确认结果、下一跳建议、哪些输入还缺；内容面向人读，但字段标题要稳定，便于后续 skill 快速定位。
- `方法分析文档`：记录方法路径、职责、输入输出、异常、状态变化、副作用。
- `入参实体说明 / 关键字段影响台账`：记录所有关键实体，而不是只记录入口实体；逐实体、逐字段记录 `entity_name`、`field_name`、`required_basis`、`field_source`、`read_sites`、`validate_sites`、`write_sites`、`affected_branch_nodes`、`affected_scenario_paths`、`affected_test_case_ids`，用于证明必填字段和关键字段的影响链已被追完整。
- `依赖分层文档 / 子函数遍历覆盖台账`：记录入口函数调用到的所有项目内业务子函数/私有方法/service/helper/adapter、外部依赖、依赖类型、用途、处理策略，并逐条记录 `caller`、`callee`、`file:line`、`depth`、`是否已读源码`、`是否已并入场景树`、`leaf_type`、`stop_reason`、`对应场景树节点/路径`；这份文档必须证明所有项目内可达子函数都已展开到叶子或合法停止边界，复杂度不是停止理由。
- `外部接口清单`：记录调用点、接口名、返回、异常、业务影响、采样必要性。
- `真实环境用例执行清单`：记录每个 `用例ID` 对应的场景树路径、入口实体/DB/Redis 初态准备、触发动作、预期命中的内部子函数和外部接口、执行后必须回传的 `task_id`、日志时间范围、终态实体证据和错误码/异常证据。
- `日志补点方案`：记录方法入口实体快照、状态变更前后快照、真实外部调用函数/adapter 补点位置、`[API_TRACE]`、`task_id`、字段要求、日志回传要求、“仅新增日志”声明，以及“用例ID -> 必采日志事件 -> real_call_expr/patch_target”的覆盖表。
- `用例日志映射文档`：记录用户真实环境执行后回传的 `用例ID -> task_id -> 日志时间范围`、对应原始日志区间、采样完整性结论和缺口。
- `fixture 文档`：记录 fixture 名称、来源场景、原始请求/响应字段、关键实体字段、归一化规则。
- `fixture 与场景树映射`：记录每份 fixture 对应的 `scenario_tree_path`、`scenario_leaf_node`、`test_case_id`、`task_id`、`log_time_range`，以及外部调用 mock 的 `patch_target`。
- `场景树文档`：记录从功能/方法入口开始的跨函数场景树，严格区分实体、检验条件、动作、结束圆圈；如果场景树包含内部子函数/私有方法/service/helper/adapter 子图，保存 Mermaid `subgraph` 结构和父子函数调用连线。
- `场景树节点/边说明表`：记录节点ID、节点类型、所属函数/子图、是否结束节点、关键字段或校验表达式、入边动作、出边动作、正常/异常属性、关联错误码/异常输出、分支完备性说明、动作失败去向说明、未展开函数及原因。
- `分支覆盖检查表 / 枚举维度覆盖表`：逐个列出源码里的 `if / elif / else`、隐式默认分支、guard return、条件表达式、`match/case`、`try/except/finally`，记录所属函数、源码分支条件、对应场景树节点/路径、对应用例ID、是否已覆盖、未覆盖原因；同时系统性记录所有枚举态来源，包括 Enum、choices、状态常量、字符串/整数状态码、条件分支中的枚举型字面量，并逐值记录 `dimension_source`、`field_name`、`enum_value`、`declaration_site`、`compare_sites`、`affected_branch_nodes`、`affected_scenario_paths`、`affected_test_case_ids`、`default_or_unknown_branch`。任何枚举维度和值不能被省略。
- `动作失败去向表`：逐个列出场景树里的 action，记录动作名称、所属函数、输入实体、输出实体、成功去向、失败/异常去向、失败类型/错误码、对应 SFMEA 行和用例ID；如果某个动作无显式失败分支，必须写明不可失败依据或统一上抛归属。
- `SFMEA 文档`：面向异常叶子节点记录失效模式、原因、影响、当前检测/防护点、期望错误码/异常输出、建议用例ID。
- `错误码映射文档`：记录异常场景、触发条件、代码实际返回/抛出的错误码或异常、期望测试断言。
- `测试用例矩阵`：必须基于场景树根到叶路径导出，记录用例ID、场景名/路径、源码 if/elif/else 分支标识、动作失败覆盖点、入参核心实体初始态、外部返回或异常、patch_target、DB / Redis 初始状态、预期结果、实体终态断言、错误码/异常断言和其他断言重点。
- `fixture 覆盖核对表`：按测试用例矩阵逐条记录该用例是否已有 fixture、是否缺入口实体终态/外部响应/异常日志/DB Redis 终态、是否需要回到真实环境补跑。
- `风险清单`：记录未覆盖项、原因、后续建议。

## 记录优先级

如果阶段不完整，优先记录这些内容：

1. 方法分析
2. 关键字段影响台账
3. 依赖分层
4. 子函数遍历覆盖台账
5. 场景树
6. 分支覆盖检查表 / 枚举维度覆盖表
7. 动作失败去向表
8. SFMEA 与错误码映射
9. 由场景树导出的测试用例矩阵
10. 真实环境用例执行清单
11. 外部接口清单
12. 日志补点方案
13. 风险清单

如果已经拿到真实样本，再追加这些内容：

14. 用例日志映射文档
15. 样本说明
16. fixture 设计
17. fixture 覆盖核对表
18. 测试代码

## 输出格式

至少输出以下几部分：

1. `建议落盘文件清单`
2. `每个文件的用途`
3. `文件内容摘要`
4. `适合增量更新还是新建`
5. `上下文入口文件`：明确 `context/asset_manifest.json` 和 `context/latest_handoff.md` 路径，以及下一跳建议。
6. `冲突检查结果`：如存在冲突，列出冲突字段、旧值、新值、受影响文件、建议处理选项，并暂停等待用户确认。

## 收尾要求

- 明确指出本轮落盘覆盖到了哪一阶段。
- 明确指出哪些文件仍待上游 skill 产出后再补。
- 如果更新了 `context/asset_manifest.json` 和 `context/latest_handoff.md`，必须在收尾中明确“后续 skill 或命令应先从这两个文件回读上下文，再读取 manifest 指向的业务资产文件”。
- 如果发现本轮输入与旧资产冲突，必须先停住并把冲突清单交给用户确认，不允许静默覆盖。
- 让目录结构服务长期维护，而不是只服务当前一次对话。
