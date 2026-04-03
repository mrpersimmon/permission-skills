---
name: real-biz-test-orchestrator
description: "对单个关键业务方法编排真实业务测试建设流程，判断当前阶段，并在输入已满足时自动打开并接力执行下一个子 skill。用于用户围绕某个方法建设“分析 -> 补点 -> 采样 -> fixture -> 测试 -> 资产沉淀”链路时，尤其适合以下触发：还没有真实日志、已经拿到真实日志但不知道下一步、希望减少手动切换 skill、需要根据现有产物在 `external-api-trace-planner`、`real-sample-to-fixture`、`real-biz-test-generator`、`test-asset-recorder` 之间自动路由。"
---

# Real Biz Test Orchestrator

## 目标

围绕单个目标方法输出一份清晰的阶段判断和行动路线图，并在条件允许时直接读取并执行下一个子 skill，而不是只提示用户手动切换。

## 只负责什么

- 判断当前处于哪一阶段。
- 盘点已具备输入、缺失输入和阶段性产出。
- 指定下一步最合适的子 skill，并在不需要用户补输入时直接打开对应 `SKILL.md` 继续执行。
- 给出足够启动下一步的摘要，不展开替代子 skill 的细节产出。

## 不负责什么

- 不深入设计 `[API_TRACE]` 字段和日志补点细节；把这部分交给 `external-api-trace-planner`。
- 不把真实日志直接整理成 fixture；把这部分交给 `real-sample-to-fixture`。
- 不直接展开完整测试代码实现；把这部分交给 `real-biz-test-generator`。
- 不把所有资产直接整理落盘；把这部分交给 `test-asset-recorder`。

## 全局铁律

- 让核心业务逻辑尽量真实执行，不默认大面积 mock 核心路径。
- 让数据库优先走 `tests.util.base.DbBaseTestCase`。
- 让 Redis 优先走项目现有 `fakeredis`。
- 让外部接口遵循“先识别，再补日志，再拿真实样本，最后再 patch”的顺序。
- 让日志补点阶段只新增日志，不修改业务逻辑。
- 让特殊日志统一带 `[API_TRACE]`，并至少带 `task_id`。
- 让方法入口的关键业务实体必须有 `[API_TRACE]` 快照日志；如果方法签名类似 `backup_prepare(task: Task)`，就把 `task` 视为核心入参实体，优先记录其稳定主键、状态字段、关键业务字段和后续会被方法改写的字段。
- 让外部接口日志和后续 mock patch 都尽量落在真正发起 HTTP/RPC/SDK 请求的函数/adapter 上，而不是只包在主流程函数调用内部 helper 的前后；如果当前只看到 wrapper 调用，必须继续向下追源码。
- 让测试断言覆盖结果载荷、DB 状态、Redis 状态和关键派生值。
- 让过程中形成的分析、样本、场景和测试资产可沉淀、可复用。

## 阶段判断

- `阶段 1：前置分析`
  - 识别方法职责、关键依赖和外部接口。
  - 如果还没有真实日志，优先读取 `../external-api-trace-planner/SKILL.md` 并直接继续做补点规划。
- `阶段 2：日志补点与采样准备`
  - 输出日志补点方案和日志回传要求。
  - 只有当必须等待用户去真实环境执行任务并回传日志时才停住；在此之前不要要求用户手动切 skill。
- `阶段 3：样本提取与 fixture 固化`
  - 在已有真实日志的前提下，读取 `../real-sample-to-fixture/SKILL.md` 并直接继续提取 fixture。
- `阶段 4：测试生成`
  - 在已有 fixture、样本摘要或明确场景矩阵的前提下，读取 `../real-biz-test-generator/SKILL.md` 并直接继续生成测试。
- `阶段 5：资产沉淀`
  - 在任意阶段都可以启动，但通常在阶段 3 或阶段 4 后读取 `../test-asset-recorder/SKILL.md` 并直接继续整理资产。

## 读取输入

优先收集这些信息：

- 目标方法全路径和源码。
- 方法签名、入参对象类型，以及核心入参实体的关键字段语义；例如 `backup_prepare(task: Task)` 里的 `task.id`、`task.status`、任务类型、资源标识、租户字段等。
- 参考测试或目标测试风格。
- 当前已有产物：日志补点方案、真实日志、样本摘要、fixture、场景矩阵、测试代码、资产目录。
- 约束条件：数据库方案、Redis 方案、已有 patch 习惯、日志字段保留原值要求。

如果缺少源码或关键上下文，先明确缺口，再给出最小下一步，不要假装进入后续阶段。

## 输出格式

始终按下面结构输出，保持可交接：

1. `当前阶段`
2. `已具备输入`
3. `缺失输入`
4. `下一步动作`
5. `建议调用的子 skill`
6. `是否已自动接力执行`
7. `本阶段应交付的产物`

## 路由规则

- 如果没有真实日志，且目标源码已足够分析：直接打开 `../external-api-trace-planner/SKILL.md` 继续补点规划，不要只输出“建议调用某某 skill”。
- 如果已经有 `[API_TRACE] + task_id` 日志：直接打开 `../real-sample-to-fixture/SKILL.md` 继续提取 fixture。
- 如果已经有可用 fixture 或稳定样本：直接打开 `../real-biz-test-generator/SKILL.md` 继续生成测试。
- 如果用户只想沉淀当前产物或已经指定资产目录：直接打开 `../test-asset-recorder/SKILL.md` 继续整理落盘方案。
- 只有在缺少用户必须补充的输入，或必须等待用户去真实环境跑任务/回传日志时，才暂停自动接力。

## 收尾要求

- 明确说明为什么当前停在这个阶段。
- 明确说明下一步需要用户补什么，或者下一个 skill 应该继续做什么。
- 如果已经满足下一步输入，默认直接继续执行对应子 skill；不要把“手动切换 skill”当作常规操作。
- 明确区分“当前已完成”与“后续待完成”，避免把 README 中的整条链路再次揉成一份大而全说明。
