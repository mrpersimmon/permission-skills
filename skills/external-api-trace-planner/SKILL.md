---
name: external-api-trace-planner
description: "在已经有跨函数场景树、测试用例矩阵和子函数遍历覆盖台账后，沿每条用例路径追到真正发起外部 HTTP/RPC/SDK 请求的函数/adapter/client，并为方法入口关键实体、核心状态变更点、真实出站调用点设计 `[API_TRACE] + task_id` 日志补点方案和“用例ID、必采日志事件、task_id 回传要求”对齐表；如果用户提供 asset_root，则先从 `context/asset_manifest.json`、`context/latest_handoff.md` 和 manifest 指向资产回读上下文，遇到本轮输入与旧资产冲突时先暂停确认。用于用户准备按测试用例去真实环境采样、需要定位真实外部调用位置和入参实体快照、或只允许通过“新增日志而不改业务逻辑”的方式补点时。只负责补点规划和安全改法，不负责 fixture 提取、资产落盘或最终测试代码生成。"
---

# External API Trace Planner

## 目标

基于“跨函数场景树 + 测试用例矩阵 + 代码调用链”识别方法入口关键实体、关键状态变更点和真正发起外部 HTTP/RPC/SDK 请求的调用点，按用例路径设计最小化、可检索、可回传的日志补点方案，让用户按测试用例去真实环境执行后，能直接拿到后续固化 fixture 和 mock 外部接口所需的真实请求/响应证据。

## 只负责什么

- 沿内部 helper 继续向下追踪，识别真正发起外部 HTTP/RPC/SDK 请求的函数、adapter 或 client 调用点及其业务影响。
- 为每个真实出站调用点给出 `real_call_expr` 和建议 `patch_target`，让后续 UT mock 位置可以和日志补点位置一一对应。
- 基于测试用例矩阵逐条反推“这条用例路径必须采集哪些实体快照、哪些外部调用 before/after/exception 日志、回传时应提供哪个 `task_id` 和日志区间”。
- 识别目标方法入参里的核心业务实体，并设计方法入口实体快照日志。
- 识别核心实体在方法内的关键状态变更点，并设计变更前/变更后快照日志。
- 设计 `[API_TRACE]` 的日志事件、字段和补点位置。
- 说明用户如何按 `[API_TRACE] + task_id` 回传日志。
- 在需要时给出“只新增日志”的补丁建议或伪代码。

## 不负责什么

- 不修改业务逻辑、分支条件、返回值、异常处理、状态推进、DB 写入、Redis 写入或调用顺序。
- 不顺手修业务问题。
- 不把日志直接整理成 fixture。
- 不生成最终测试代码。

## 必守规则

- 让所有特殊日志统一带 `[API_TRACE]`。
- 让所有特殊日志至少带 `task_id`。
- 让字段命名稳定、结构化、可检索。
- 为了后续按真实日志生成 UT mock，默认保留原始 request/response 字段值，不做脱敏处理。
- 让方法入口至少补一条 `input_entity_snapshot`，记录核心入参实体的稳定主键、状态字段、关键业务字段，以及本方法会读取/改写的字段。
- 让核心状态变更点优先补 `entity_before_change` 和 `entity_after_change`，用于后续验证“入参实体初始态 -> 方法执行后终态”的真实迁移。
- 让每个关键接口优先覆盖三类事件：`before_call`、`after_call`、`call_exception`。
- 让补点前置条件包含“子函数遍历覆盖台账已完整”：只有当主函数到真实出站点之间的所有项目内 wrapper/helper/service/adapter 都已展开到叶子或合法停止边界后，才允许输出最终补点方案。
- 让补点前置条件同时包含“关键字段影响台账已完整”和“枚举维度覆盖表已完整”：只有当关键字段状态快照、字段驱动分支、枚举值驱动分支都已被分析清楚后，才允许输出最终补点方案。
- 让 `before_call` / `after_call` / `call_exception` 尽量加在“真正调用第三方 SDK、HTTP client、RPC client、消息发送 client”的函数内部或最近一层 adapter 中，而不是只包在业务主函数调用内部 helper 的前后；如果主函数调用的是项目内部方法，必须继续向下追到真实出站调用位置。
- 让补点设计以“测试用例路径可还原”为验收标准：测试用例矩阵里的每条根到结束圆圈路径，都应该能通过 `input_entity_snapshot`、`entity_before_change`、`entity_after_change`、`before_call`、`after_call`、`call_exception` 中的最小必要组合还原这条路径的真实执行证据。
- 如果运行时日志里无法自然带 `test_case_id`，不要强改业务逻辑硬塞用例标识；改为要求用户真实执行时单独记录 `用例ID -> task_id -> 日志时间范围` 映射，并在输出里明确这个回传要求。
- 让方法签名、核心入参实体名称/类型/字段语义优先根据目标方法全路径定位源码后自动解析，不把 `backup_prepare(task: Task)`、`task` 这类信息默认要求用户手填；只有源码定位失败、动态派发无法静态确认、或主实体多候选歧义时才暂停确认。
- 让参考测试默认按目标方法路径自动搜索候选测试文件/测试类并提炼日志风格、patch 风格和断言关注点；用户显式提供参考测试时作为覆盖输入。若无候选或多候选歧义，再暂停确认。
- 如果用户提供了 `asset_root`，先回读 `asset_root/context/asset_manifest.json` 和 `asset_root/context/latest_handoff.md`，再按 manifest 指向的场景树、测试用例矩阵、方法分析、依赖分析、已有 log_plan 等资产文件补齐默认上下文。
- 如果本轮用户输入和 `asset_root` 中旧场景树、旧测试用例矩阵、旧目标方法、旧补点方案冲突，先列出冲突点并暂停让用户确认，不静默覆盖。
- 不直接写 `asset_root` 下的日志补点资产；只输出补点设计、建议更新的文件类型、下一跳建议，由 `test-asset-recorder` 统一落盘。

推荐同时带上这些字段：

- `method`
- `stage`
- `api_name`
- `event`
- `request_id`（如果调用链里天然存在）
- `real_call_expr`：真实出站调用表达式，例如 `requests.post(...)`、`client.create_backup(...)`
- `patch_target`：建议 mock patch 路径，按“被测代码运行时实际查找该符号的模块路径”书写，例如 `app.clients.backup_client.requests.post`

## 读取输入

优先读取这些输入：

- `asset_root` 用户指定资产目录；若已提供，优先读取 `asset_root/context/asset_manifest.json`、`asset_root/context/latest_handoff.md`，再按 manifest 指向路径回读场景树、测试用例矩阵、方法分析、依赖分析、已有日志补点方案。
- `dependency_analysis/<method_name>_dependencies.md` 子函数遍历覆盖台账；若已存在，优先据此校验主函数到真实出站点之间的项目内调用链是否已完整展开。
- `method_analysis/<method_name>_input_entities.md` 关键字段影响台账；若已存在，优先据此识别关键字段、字段影响分支、字段快照重点。
- `scenarios/<method_name>_branch_coverage_check.md` 枚举维度覆盖表；若已存在，优先据此识别枚举维度、枚举值、默认分支、对应场景路径。
- 目标方法全路径。若用户只给了函数全路径，优先按模块路径自动定位源码文件和函数定义，再解析方法签名、入参对象类型、核心入参实体字段语义，以及哪些字段会被当前方法读取/改写。
- 源码内容。若用户未直接贴源码，先自动读取入口函数和项目内 helper/service/adapter 源码；只有源码缺失、符号多候选、动态派发无法静态确认时才请用户补充。
- 直接依赖或调用点源码。
- 已有跨函数场景树、SFMEA、错误码/异常输出表、测试用例矩阵和真实环境用例执行清单。
- 任务主键字段，例如 `task_id`。
- 项目当前日志风格和 logger 用法。
- 参考测试或测试风格是可选输入；未提供时默认按目标方法路径自动搜索候选测试文件/测试类，不要求用户手动填写。
- 已知外部接口、SDK、RPC、HTTP、消息投递、第三方客户端信息。

## 资产上下文回读与冲突处理

- 如果 `asset_root/context/asset_manifest.json` 存在，优先从 `assets.input_entities`、`assets.dependency_analysis`、`assets.scenario_tree`、`assets.scenario_tree_nodes`、`assets.branch_coverage_check`、`assets.test_case_matrix`、`assets.method_analysis`、`assets.log_patch_plan` 回读当前默认上下文。
- 如果 `asset_root/context/latest_handoff.md` 存在，优先读取其中的“下一步推荐 skill、阻塞项、刚更新文件”，判断当前补点规划是否应在旧资产基础上增量更新。
- 如果本轮用户输入与旧资产在目标方法、用例矩阵、场景路径、实体字段、patch_target、日志事件命名上不一致，输出冲突清单并暂停等待用户确认；用户未确认前不要继续给出最终补点方案。
- 如果 manifest 里的 `method_full_name/method_name` 与本轮目标方法全路径及其尾段自动推导值不一致，先按冲突协议暂停确认，不要直接沿用旧补点资产。
- 如果 manifest 指向的场景树或测试用例矩阵缺失，先明确要求补跑 `real-biz-test-generator` 的前置用例设计模式，不要基于不完整旧资产直接规划补点。
- 如果子函数遍历覆盖台账缺失，或台账里仍有“项目内子函数未展开且 stop_reason 为空或不合法”的行，先明确阻塞并回退到 `real-biz-test-generator` 的前置用例设计模式，不继续产最终补点方案。
- 如果关键字段影响台账缺失，或仍有关键字段没有完整的读/校验/写入位置和分支映射，先明确阻塞并回退到前置分析。
- 如果枚举维度覆盖表缺失，或仍有枚举维度没有完整值列表/默认分支/场景路径映射，先明确阻塞并回退到前置分析。

## 执行步骤

1. 先根据目标方法全路径定位源码并解析方法签名，再结合方法体字段读写和状态推进逻辑识别核心入参实体；如果目标方法主要围绕某个实体执行状态推进，例如 `backup_prepare(task: Task)`，就把 `task` 作为必须打快照的主实体。若多个入参实体都被重度改写且主实体不唯一，先列候选和依据让用户确认。
2. 先读取并校验子函数遍历覆盖台账，确认“主函数 -> 项目内 wrapper/helper/service/adapter -> 真实出站调用”的整条内部调用链已完整展开；若仍存在未展开且无合法停止边界的项目内调用链段，先阻塞并回退到前置分析。
3. 再读取并校验关键字段影响台账，确认所有关键实体的必填字段、关键状态字段、关键业务字段都已有完整影响链；若仍有字段只识别了语义但没有读/校验/写入位置和分支映射，先阻塞并回退到前置分析。
4. 再读取并校验枚举维度覆盖表，确认所有枚举态来源都已有“维度 -> 值 -> 分支 -> 场景路径”的映射；若仍有枚举值或默认分支未落到场景/用例路径，先阻塞并回退到前置分析。
5. 在这些台账都完整的前提下，沿目标方法调用链继续核对内部 helper，直到定位真正发起外部请求的 HTTP/RPC/SDK client 调用处，并同时识别关键状态变更点。
6. 输出“内部调用链到真实出站点”的映射，明确从哪一个主函数节点，经由哪些项目内 wrapper/helper/service/adapter，最终到达哪个真实出站调用表达式；不允许只从主函数外层 wrapper 直接跳到补点结论。
7. 输出“关键字段 -> 影响分支/日志事件”的映射，明确每个关键字段需要在哪些节点做 `input_entity_snapshot`、`entity_before_change`、`entity_after_change`、以及哪些分支证据必须被日志覆盖。
8. 输出“枚举维度/枚举值 -> 内部调用链节点 -> 真实出站调用”的映射，明确枚举值如何影响内部分支、进而决定外部调用和日志采样点。
9. 将测试用例矩阵的每条 `用例ID + 场景树路径` 对齐到“方法入口实体快照、状态变更快照、真实出站调用点和异常分支”，优先找出哪些用例路径目前缺可采集证据。
10. 按“业务影响”“异常分支覆盖价值”“是否能支撑某条用例路径回放和 mock”筛选关键接口，不把低价值噪声调用全部打点。
11. 为方法入口实体快照、状态变更前后快照、真实外部调用前/后/异常这三类补点分别定义事件名、原始字段、示例值、覆盖的 `用例ID/场景树路径`。
12. 输出“用例ID -> 场景树路径 -> 必采日志事件 -> real_call_expr/patch_target -> task_id/日志区间回传要求”的对齐表，并说明用户如何在真实环境按用例逐条执行、检索、回传日志。
13. 明确声明“本次改动仅新增日志，不修改业务逻辑”。

## 输出格式

至少输出以下几部分：

1. `关键外部接口清单`
2. `每个接口的业务影响与采样必要性`
3. `方法入口关键实体快照方案`
4. `核心状态变更前后快照方案`
5. `内部调用链到真实出站点映射`
6. `关键字段 -> 影响分支/日志事件映射`
7. `枚举维度/枚举值 -> 内部调用链节点 -> 真实出站调用映射`
8. `真实外部调用点定位与补点事件设计`
9. `按用例ID对齐的补点覆盖表`
10. `日志字段定义`
11. `真实环境按用例执行与日志回传要求`
12. `仅新增日志、不改业务逻辑的声明`
13. `建议交给 test-asset-recorder 的增量落盘摘要`：若有 `asset_root`，说明建议更新的 log_plan/patch_points 文件、下一跳 skill、阻塞项和 handoff 摘要。

## 真实外部调用点输出要求

对每个外部接口补点，额外输出一行“真实调用 -> 建议 patch target”的映射表，字段至少包括：

- `api_name`
- `real_call_module`
- `real_call_func`
- `real_call_expr`
- `patch_target`
- `为什么这里是最靠近真实出站的补点/patch 位置`

确定 `patch_target` 时，按 Python mock 规则优先 patch“被测代码实际查找符号的模块路径”，而不是盲目 patch 函数定义所在原始模块：

- 如果代码里是 `import requests` 后调用 `requests.post(...)`，优先 patch `当前 adapter 模块.requests.post`。
- 如果代码里是 `from app.clients.backup import create_backup` 后直接调用 `create_backup(...)`，优先 patch `当前 adapter 模块.create_backup`。
- 如果代码里是 `client = BackupClient(); client.create_backup(...)`，优先 patch `BackupClient.create_backup` 在当前运行时解析到的类/实例方法路径，并在输出中解释依据。

## 日志模板

优先使用结构化日志，示例如下：

### 方法入口实体快照

```python
logger.info(
    "[API_TRACE] input_entity_snapshot",
    extra={
        "task_id": task.id,
        "method": "backup_prepare",
        "stage": "method_entry",
        "event": "input_entity_snapshot",
        "entity_name": "task",
        "entity_snapshot": {
            "id": task.id,
            "status": task.status,
            "task_type": task.task_type,
            "cluster_id": task.cluster_id,
            "tenant_id": task.tenant_id,
        },
    },
)
```

### 实体变更前后快照

```python
logger.info(
    "[API_TRACE] entity_before_change",
    extra={
        "task_id": task.id,
        "method": "backup_prepare",
        "stage": "<stage>",
        "event": "entity_before_change",
        "entity_name": "task",
        "entity_snapshot": {
            "id": task.id,
            "status": task.status,
            "step": task.step,
        },
    },
)
```

```python
logger.info(
    "[API_TRACE] entity_after_change",
    extra={
        "task_id": task.id,
        "method": "backup_prepare",
        "stage": "<stage>",
        "event": "entity_after_change",
        "entity_name": "task",
        "entity_snapshot": {
            "id": task.id,
            "status": task.status,
            "step": task.step,
        },
    },
)
```

### 外部调用前

```python
logger.info(
    "[API_TRACE] before_call",
    extra={
        "task_id": task_id,
        "method": "<method_name>",
        "stage": "<stage>",
        "api_name": "<api_name>",
        "event": "before_call",
        "request": request_payload,
        "real_call_module": "<module_path>",
        "real_call_func": "<function_name>",
        "real_call_expr": "<call_expression>",
        "patch_target": "<runtime_lookup_patch_target>",
    },
)
```

### 外部调用后

```python
logger.info(
    "[API_TRACE] after_call",
    extra={
        "task_id": task_id,
        "method": "<method_name>",
        "stage": "<stage>",
        "api_name": "<api_name>",
        "event": "after_call",
        "response": response_payload,
        "real_call_module": "<module_path>",
        "real_call_func": "<function_name>",
        "real_call_expr": "<call_expression>",
        "patch_target": "<runtime_lookup_patch_target>",
    },
)
```

### 外部调用异常

```python
logger.exception(
    "[API_TRACE] call_exception",
    extra={
        "task_id": task_id,
        "method": "<method_name>",
        "stage": "<stage>",
        "api_name": "<api_name>",
        "event": "call_exception",
        "error_type": type(exc).__name__,
        "error_message": str(exc),
        "real_call_module": "<module_path>",
        "real_call_func": "<function_name>",
        "real_call_expr": "<call_expression>",
        "patch_target": "<runtime_lookup_patch_target>",
    },
)
```

## 收尾要求

- 优先输出最少但足够的补点，不追求“所有调用都打满日志”。
- 如果已经给出目标方法全路径，但仍因源码定位失败、动态派发、核心入参实体多候选或缺少 `task_id` 线索而无法稳定补点，先指出具体阻塞原因，再给最小补充建议；不要把“方法签名/核心入参实体”默认当作必须手填项。
- 如果子函数遍历覆盖台账显示主函数到真实出站点之间仍有未完成深度追踪的项目内调用链段，先阻塞并回退到前置分析，不要继续输出最终补点方案。
- 如果关键字段影响台账显示仍有关键字段未映射到分支节点或日志事件，先阻塞并回退到前置分析，不要继续输出最终补点方案。
- 如果枚举维度覆盖表显示仍有枚举值或默认分支未映射到场景路径和内部调用链，先阻塞并回退到前置分析，不要继续输出最终补点方案。
- 如果缺少场景树或测试用例矩阵，可以先基于源码输出“待补点候选清单”，但必须明确提醒下一步先回到 `real-biz-test-generator` 的前置用例设计模式补齐场景树和用例路径，再做最终补点收口。
- 如果当前只能在主流程函数里看到内部 helper 调用，必须继续展开 helper 源码；不要把“wrapper 前后日志”误当成真实外部调用补点。
- 把后续样本提取的工作明确交给 `real-sample-to-fixture`，不要在当前 skill 中继续展开。
- 如果存在 `asset_root`，收尾时必须说明已回读哪些 context/资产文件、建议 recorder 更新哪些补点资产和 handoff；若存在冲突且未确认，先停住等待用户确认。
