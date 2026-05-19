# V2 三段式真实业务测试 Skill 设计

## 背景

当前真实业务测试体系已经从原始的 5 个核心 skill 瘦身过一次，但实际心智模型仍然可以继续收敛。用户希望从零开始设计一套更清晰的 v2 skill：只保留 3 个核心阶段，分别对应“代码分析”“真实日志采集”“fixture 与测试生成”。

新设计放在 `skills/v2/`，不修改旧版 5 个 skill。旧版继续作为历史参考和兼容入口。

## 目标

- 新建 3 个独立 skill，覆盖完整真实业务测试闭环。
- 每个 `SKILL.md` 使用中文编写，内容明确、克制、思路清晰。
- frontmatter 的 `name` 使用英文 hyphen-case，保证 skill 触发和校验稳定。
- 使用 `skill-creator` 的初始化和校验流程创建 skill。
- 避免重新引入长文档、重复协议、过度模板和隐藏编排器。
- 阶段 1 的分析资产合并为一个文档，并用 PlantUML 图作为主要表达。

## 非目标

- 不重写旧版 `skills/` 下的 5 个 skill。
- 不创建新的 orchestrator skill。
- 不创建新的 recorder skill。
- 不在每个 `SKILL.md` 里复制完整共享协议。
- 不创建 README、CHANGELOG、安装指南等额外说明文件。
- 不在本轮设计里实现具体业务项目的测试代码。
- 不用表格承载阶段 1 的核心分析结果。

## 架构

采用 3 个自包含 skill。每个 skill 只引用自己目录内的 `references/`，避免跨 skill 目录依赖：

```text
skills/v2/
├── analyze-code-test-assets/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       └── analysis-document-contract.md
├── collect-real-business-logs/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       └── api-trace-log-protocol.md
└── generate-fixtures-and-tests/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        └── fixture-test-contract.md
```

`SKILL.md` 只保留执行角色卡；细节协议放入该 skill 自己的 `references/`。不要使用 `skills/v2/references/` 这种不属于任何 skill 的共享目录。

## 三个 Skill

### 1. analyze-code-test-assets

职责：基于目标函数和原始代码生成分析资产。

核心动作：

- 定位入口函数、核心入参、项目内依赖代码和候选测试。
- 递归展开项目内可达调用链，直到叶子或合法停止边界。
- 生成一个合并分析文档，集中承载依赖台账、跨函数场景树、SFMEA、错误码表和测试用例矩阵。
- 用 PlantUML 表达调用链、场景树、状态流转和用例覆盖关系。
- 从场景树导出测试用例矩阵和真实环境执行清单。

最小输出：

- 一个合并分析文档。
- 文档内包含依赖台账完整性结论。
- 文档内包含 PlantUML 跨函数场景树。
- 文档内包含 PlantUML 状态流转或关键路径图。
- 文档内包含 SFMEA、错误码说明、测试用例矩阵和真实环境执行清单。
- 文档末尾包含下一阶段日志采集输入摘要。

禁区：

- 不用表格作为核心分析结果的主表达方式。
- 不把依赖台账、场景树、SFMEA、测试矩阵拆成多个主要文档。
- 不设计 `[API_TRACE]` 补点。
- 不整理真实日志。
- 不生成最终测试代码。

### 2. collect-real-business-logs

职责：基于分析资产设计真实业务日志采集方案。

核心动作：

- 校验第 1 阶段资产是否足以支撑日志采集。
- 沿每条用例路径追到真实 HTTP/RPC/SDK 出站调用点。
- 设计 `[API_TRACE] + task_id` 日志补点。
- 明确入口实体快照、状态变更快照、调用前后和异常日志。
- 输出用户真实执行后的回传要求。

最小输出：

- 补点前置条件校验。
- 真实出站调用点清单。
- 日志事件表。
- `task_id` 与日志区间回传要求。
- 仅新增日志、不改业务逻辑声明。

禁区：

- 不把 wrapper 当成真实出站点。
- 不修改业务逻辑、返回值、异常处理或调用顺序。
- 不生成 fixture。
- 不生成最终测试代码。

### 3. generate-fixtures-and-tests

职责：基于真实业务日志生成 fixture，并生成 API/业务级测试代码。

核心动作：

- 读取用户按用例回传的 `task_id`、日志区间、`[API_TRACE]` 日志和状态样本。
- 按用例 ID 对齐真实日志与测试矩阵。
- 归一化请求、响应、异常和实体状态为 fixture。
- 识别缺失样本、冲突样本和不可稳定断言字段。
- 生成 API/业务级测试代码。
- 校验测试代码是否覆盖原测试用例矩阵。

最小输出：

- fixture 文件规划。
- 用例覆盖核对表。
- 缺口与冲突报告。
- 生成或建议生成的测试代码。
- 下一轮补采或修正建议。

禁区：

- 不重新设计场景树。
- 不伪造真实业务日志。
- 不把不稳定字段硬编码为断言。

## 共享 Reference

### analyze-code-test-assets/references/analysis-document-contract.md

定义阶段 1 合并分析文档结构、PlantUML 骨架和交接给日志采集阶段的字段。

### collect-real-business-logs/references/api-trace-log-protocol.md

定义 `[API_TRACE] + task_id` 日志事件、必填字段、推荐事件名、回传格式和交接给 fixture 生成阶段的字段。

### generate-fixtures-and-tests/references/fixture-test-contract.md

定义 fixture 归一化规则、日志事件含义、测试生成契约和最终交接字段。

## 数据流

```text
目标函数 + 原始代码
  -> analyze-code-test-assets
  -> 一个合并分析文档：依赖台账 / PlantUML 场景树 / SFMEA / 测试矩阵 / 真实执行清单
  -> collect-real-business-logs
  -> 采集资产：补点方案 / API_TRACE 日志协议 / task_id 回传要求
  -> 用户真实环境执行并回传日志
  -> generate-fixtures-and-tests
  -> fixture / 覆盖核对 / API 或业务级测试代码
```

## 错误处理

- 输入缺少目标函数时，暂停并要求用户补充。
- 第 1 阶段无法闭合项目内依赖台账时，不能进入第 2 阶段。
- 第 2 阶段无法定位真实出站点时，不能用 wrapper 日志替代。
- 第 3 阶段真实日志缺失、冲突或无法对齐用例 ID 时，输出缺口报告，而不是生成假 fixture。
- 任一阶段发现本轮输入与旧资产冲突时，列出冲突并暂停确认。

## Skill 写作约束

- `SKILL.md` 正文使用中文。
- 每个 `SKILL.md` 使用统一结构：
  - `Purpose`
  - `Required inputs`
  - `Core actions`
  - `Stop conditions`
  - `Minimum output`
  - `Conditional references`
  - `Do not`
- 每个 `SKILL.md` 保持短小，目标少于 90 行。
- 只写当前 skill 的职责，不解释其他 skill 的完整实现。
- 每个 skill 的 reference 必须属于该 skill 目录本身。
- 不创建 `skills/v2/references/` 这种无 owner 的共享 reference 目录。
- frontmatter 只包含 `name` 和 `description`。
- `analyze-code-test-assets` 明确要求阶段 1 使用 PlantUML 图，不使用表格作为核心表达。

## 创建与验证

创建时使用 `skill-creator`：

1. 用 `scripts/init_skill.py` 初始化 3 个 skill 到 `skills/v2/`。
2. 编辑 3 个 `SKILL.md` 和必要 reference。
3. 删除无用占位内容。
4. 用 `scripts/quick_validate.py` 校验每个 skill。
5. 检查 `SKILL.md` 没有 TODO 占位。
6. 检查每个 skill 都按需引用共享 reference。
7. 检查 `SKILL.md` 行数符合短 role card 目标。

## 验收标准

- `skills/v2/` 下存在 3 个核心 skill。
- 3 个 skill 均通过 `quick_validate.py`。
- 3 个 `SKILL.md` 正文均为中文。
- 旧版 5 个 skill 未被修改。
- 不存在新的 README、CHANGELOG 或长说明文档。
- 阶段 1 输出被定义为单一合并分析文档。
- 阶段 1 的调用链、场景树、状态流转和覆盖关系使用 PlantUML 表达。
- 三阶段数据流可以被人类从文件结构和 `SKILL.md` 中直接读懂。
