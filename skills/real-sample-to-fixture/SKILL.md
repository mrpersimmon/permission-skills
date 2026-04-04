---
name: real-sample-to-fixture
description: "读取用户按测试用例逐条执行真实环境后回传的“用例ID、task_id、日志区间”映射、`[API_TRACE] + task_id` 日志、方法入口关键实体快照、实体变更前后快照，以及可用的 DB/Redis 状态样本，保留原始业务字段并做必要归一化后固化为按用例对齐的 fixture 和样本资产；如果用户提供 asset_root，则先从 `context/asset_manifest.json`、`context/latest_handoff.md` 和旧样本/fixture 资产回读默认上下文，遇到本轮输入与旧资产冲突时先暂停确认。用于用户已经拿到真实日志、想把线上证据转换成可复用测试输入、检查哪些场景树用例还缺样本、或需要给 `real-biz-test-generator` 提供稳定样本时。"
---

# Real Sample To Fixture

## 目标

把真实环境回传的日志和状态样本转换成可复用的测试资产，让后续测试生成依赖的是“可解释、可追溯、可维护”的 fixture，而不是一次性的原始日志碎片。

## 只负责什么

- 从 `[API_TRACE] + task_id` 相关日志中提取请求、响应、异常和状态样本。
- 从 `input_entity_snapshot`、`entity_before_change`、`entity_after_change` 中提取方法入口核心实体初始态和执行后的关键终态。
- 基于用户回传的 `用例ID -> task_id -> 日志区间` 映射逐条归档真实样本，并检查测试用例矩阵里哪些用例已经采到证据、哪些仍缺样本。
- 如果上游已经有场景树或测试用例矩阵，把每份 fixture 绑定到对应 `场景树路径`、`叶子节点`、`用例ID` 和 `task_id`，避免样本资产和测试设计脱钩。
- 保留真实请求、真实响应和实体字段原始值，便于后续直接生成 mock 和断言。
- 对动态数据执行归一化。
- 按单一业务场景拆分 fixture，并给出命名和使用说明。

## 不负责什么

- 不重新设计日志补点；把这部分交给 `external-api-trace-planner`。
- 不直接展开最终测试代码；把这部分交给 `real-biz-test-generator`。
- 不把全部资产目录结构一次性落盘；把这部分交给 `test-asset-recorder`。

## 必守规则

- 让样本提取优先基于 `[API_TRACE] + task_id` 做最小闭环。
- 让流程遵循“先提取，保留原始业务字段，再归一化动态值，再固化”。
- 让一份 fixture 尽量只服务一个明确业务场景。
- 让一份 fixture 优先对应一个 `用例ID + 场景树路径 + task_id`，不要把多个用例日志混到同一份 fixture 里。
- 让动态字段的归一化规则被显式记录。
- 如果日志不足以形成可用样本，明确指出缺失项，不凭空补造关键事实。
- 如果用户提供了 `asset_root`，先回读 `asset_root/context/asset_manifest.json` 和 `asset_root/context/latest_handoff.md`，再按 manifest 指向的测试用例矩阵、日志补点方案、样本映射、已有 fixture、归一化规则等资产文件补齐默认上下文。
- 如果本轮用户输入和 `asset_root` 中旧用例矩阵、旧日志映射、旧 fixture、旧归一化规则冲突，先列出冲突项并暂停让用户确认，不静默覆盖。
- 让目标方法名、方法签名、核心入参实体名称/类型/字段语义优先根据目标方法全路径、旧 manifest 资产、`input_entity_snapshot` 日志和源码自动解析；只有目标函数缺失、日志字段不足、或主实体多候选歧义时才让用户补充。
- 让参考测试默认按目标方法路径自动搜索候选测试文件/测试类并提炼 fixture 命名与断言风格；用户显式提供参考测试时作为覆盖输入。若无候选或多候选歧义，再暂停确认。
- 不直接写 `asset_root` 下的 fixture/样本资产文件；只输出可落盘内容、建议更新文件类型、覆盖核对结论和下一跳建议，由 `test-asset-recorder` 统一落盘。

## 读取输入

优先收集这些输入：

- `asset_root` 用户指定资产目录；若已提供，优先读取 `asset_root/context/asset_manifest.json`、`asset_root/context/latest_handoff.md`，再按 manifest 指向路径回读测试用例矩阵、log_plan、samples、fixtures、normalization_rules、case_task_log_mapping。
- 目标方法全路径。若用户未直接提供但 manifest 里已有 `method_full_name`，优先沿用 manifest；若用户只给了函数全路径，自动从函数尾段推导 `method_name`，并按源码和日志快照解析核心入参实体。
- 源码内容或旧方法分析资产。若用户未贴源码，先按目标方法路径和 manifest 指向的方法分析文件自动补齐；只有源码缺失或动态派发无法确认时才请用户补充。
- 真实运行日志。
- 关键任务标识，例如 `task_id`。
- 核心入参实体初始态/终态字段语义优先从 `input_entity_snapshot`、`entity_before_change`、`entity_after_change` 和源码自动解析；不要默认要求用户手填方法签名或实体名。
- 外部接口日志补点方案。
- 场景树、SFMEA、错误码表、测试用例矩阵草案（如已有）。
- 参考测试或测试风格是可选输入；未提供时默认按目标方法路径自动搜索候选测试文件/测试类。
- 用户真实环境执行映射：`用例ID -> task_id -> 日志时间范围`。
- 真实 DB 初始/最终状态样本。
- 真实 Redis 初始/最终状态样本。
- 现有 fixture 组织方式或目录约定。

## 资产上下文回读与冲突处理

- 如果 manifest 中已有 `assets.test_case_matrix`、`assets.log_patch_plan`、`assets.case_task_log_mapping`、`assets.fixtures`、`assets.sample_summary`，先把这些文件作为默认场景归档依据，再叠加本轮新日志。
- 如果 `latest_handoff.md` 里记录了待补样本用例、阻塞项或下一跳建议，先对照这些内容决定本轮优先补哪些 `用例ID`。
- 如果本轮用户上传的 `用例ID -> task_id` 映射、日志区间、字段归一化要求与旧资产不一致，输出冲突清单并暂停等待用户确认；未确认前不要重新归档 fixture。
- 如果 manifest 里的 `method_full_name/method_name` 与本轮目标方法全路径及其尾段自动推导值不一致，先按冲突协议暂停确认，不要把新日志样本错归档到旧目标方法目录。
- 如果旧 manifest 指向的 fixture 或 case_task_log_mapping 缺失/损坏，先指出缺口，再建议用户补跑真实环境或修正资产目录。

## 执行步骤

1. 优先按用户提供的 `用例ID -> task_id -> 日志时间范围` 映射分组，再用 `[API_TRACE]` 和 `task_id` 筛出每条用例对应的最小日志集合；如果只有 `task_id` 没有 `用例ID`，先按 `task_id` 暂分组，并在缺口里说明无法稳定回挂到场景树路径。
2. 按 `用例ID + 场景树路径 + 关键调用链` 分组，不把多个场景混成一个大样本。
3. 提取方法入口核心实体初始态、关键状态变更前后快照、外部接口请求/响应/异常，以及可用的 DB/Redis 状态快照。
4. 保留原始请求、原始响应、实体字段和错误信息，不因为“敏感字段”主动改写业务值。
5. 仅归一化会导致 UT 不稳定的动态值，例如时间戳、UUID、随机值、无关顺序字段和噪声字段。
6. 产出 fixture 命名、场景归属、入参实体初始态、期望实体终态、真实外部依赖请求/响应、数据结构和使用说明。
7. 如果已有场景树或测试用例矩阵，补充 `fixture -> 场景树路径/叶子节点/用例ID/task_id` 映射表。
8. 基于测试用例矩阵输出“fixture 覆盖核对表”，明确哪些用例已采到完整证据、哪些用例缺入口实体终态、缺外部响应、缺异常日志或缺 DB/Redis 终态。

## 输出格式

至少输出以下几部分：

1. `样本提取结果摘要`
2. `方法入口核心实体初始态与终态样本`
3. `外部接口请求/响应/异常样本`
4. `DB 初始/最终状态样本`
5. `Redis 初始/最终状态样本`
6. `归一化规则`
7. `fixture 设计建议`
8. `可直接落盘的 fixture 数据`
9. `fixture 与场景树/用例ID/task_id 映射表`
10. `测试用例 fixture 覆盖核对表`
11. `当前样本缺口`
12. `建议交给 test-asset-recorder 的增量落盘摘要`：若有 `asset_root`，说明建议更新的 samples/fixtures/context 文件、下一跳 skill、阻塞项。

## 固化要求

- 让 fixture 名称能看出场景语义，而不是只用流水号。
- 让样本说明能追溯到原始日志区间或原始任务标识。
- 让 fixture 显式区分“入参核心实体初始态”“方法执行后期望终态”“外部依赖返回”和“DB/Redis 状态快照”。
- 让 fixture 元数据显式携带 `scenario_tree_path`、`scenario_leaf_node`、`test_case_id`、`task_id`、`log_time_range`（如果上游已有场景树/用例矩阵和真实执行映射）。
- 让字段保留业务语义，不把所有值都匿名成不可读结构。
- 让归一化后的数据稳定、可重复使用、适合断言。

## 收尾要求

- 明确说明哪些字段来自真实证据原值，哪些字段仅因动态不稳定而被归一化。
- 明确说明哪些关键状态还缺样本，避免后续测试生成误以为数据完整。
- 如果某些测试用例矩阵里的用例还没有对应 fixture，必须按 `用例ID/场景树路径` 列出缺口，提醒用户回到真实环境补跑该用例并回传 `task_id` 日志。
- 把后续测试生成的工作明确交给 `real-biz-test-generator`，不要在当前 skill 中继续展开完整测试实现。
- 如果存在 `asset_root`，收尾时必须说明已回读哪些 context/资产文件、建议 recorder 更新哪些 samples/fixtures 文件、`latest_handoff.md` 下一跳建议；如果存在未确认冲突，先停住不继续固化 fixture。
