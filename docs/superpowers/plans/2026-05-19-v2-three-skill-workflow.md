# V2 Three Skill Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create `skills/v2/` with three concise Chinese skills for code analysis assets, real business log collection, and fixture/test generation.

**Architecture:** Keep the old five skills untouched and add a new v2 lane. Each v2 skill is a short role card in Chinese, initialized with `skill-creator`, and shared protocols live once under `skills/v2/references/`. Stage 1 outputs one merged analysis document and uses PlantUML as the main visual expression instead of tables.

**Tech Stack:** Markdown `SKILL.md`, YAML `agents/openai.yaml`, `skill-creator` Python scripts, PlantUML syntax examples, shell verification commands.

---

## File Structure

Create these files:

- `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md`  
  Chinese role card for stage 1: analyze source code and create one merged analysis document.
- `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml`  
  UI metadata for the stage 1 skill.
- `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md`  
  Chinese role card for stage 2: locate real external calls and design log collection.
- `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml`  
  UI metadata for the stage 2 skill.
- `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md`  
  Chinese role card for stage 3: turn real logs into fixtures and tests.
- `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml`  
  UI metadata for the stage 3 skill.
- `/Users/permission/Downloads/project/skills/v2/references/workflow-contract.md`  
  Cross-stage contract and merged analysis document shape.
- `/Users/permission/Downloads/project/skills/v2/references/api-trace-log-protocol.md`  
  `[API_TRACE] + task_id` protocol.
- `/Users/permission/Downloads/project/skills/v2/references/asset-handoff.md`  
  Handoff rules replacing the old recorder-as-core-skill pattern.

Do not modify these old files:

- `/Users/permission/Downloads/project/skills/real-biz-test-orchestrator/SKILL.md`
- `/Users/permission/Downloads/project/skills/real-biz-test-generator/SKILL.md`
- `/Users/permission/Downloads/project/skills/external-api-trace-planner/SKILL.md`
- `/Users/permission/Downloads/project/skills/real-sample-to-fixture/SKILL.md`
- `/Users/permission/Downloads/project/skills/test-asset-recorder/SKILL.md`
- `/Users/permission/Downloads/project/skills/README.md`

---

### Task 1: Initialize v2 Skill Folders With skill-creator

**Files:**
- Create: `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md`
- Create: `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml`
- Create: `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md`
- Create: `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml`
- Create: `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md`
- Create: `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml`

- [ ] **Step 1: Inspect current v2 directory**

Run:

```bash
find /Users/permission/Downloads/project/skills/v2 -mindepth 1 -maxdepth 2 -print 2>/dev/null || true
```

Expected: either no output, or only files from a prior interrupted v2 attempt. If there are prior v2 files, read them before editing and do not delete user work without explicit approval.

- [ ] **Step 2: Create parent directory**

Run:

```bash
mkdir -p /Users/permission/Downloads/project/skills/v2
```

Expected: command exits with status 0.

- [ ] **Step 3: Initialize `analyze-code-test-assets`**

Run:

```bash
python3 /Users/permission/.codex/skills/.system/skill-creator/scripts/init_skill.py analyze-code-test-assets \
  --path /Users/permission/Downloads/project/skills/v2 \
  --interface 'display_name=代码分析资产' \
  --interface 'short_description=从代码生成合并分析资产' \
  --interface 'default_prompt=Use $analyze-code-test-assets 基于目标函数生成一个 PlantUML 驱动的合并分析文档。'
```

Expected: creates `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/`.

- [ ] **Step 4: Initialize `collect-real-business-logs`**

Run:

```bash
python3 /Users/permission/.codex/skills/.system/skill-creator/scripts/init_skill.py collect-real-business-logs \
  --path /Users/permission/Downloads/project/skills/v2 \
  --interface 'display_name=真实日志采集' \
  --interface 'short_description=设计 API_TRACE 真实采集方案' \
  --interface 'default_prompt=Use $collect-real-business-logs 基于合并分析文档设计真实业务日志采集方案。'
```

Expected: creates `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/`.

- [ ] **Step 5: Initialize `generate-fixtures-and-tests`**

Run:

```bash
python3 /Users/permission/.codex/skills/.system/skill-creator/scripts/init_skill.py generate-fixtures-and-tests \
  --path /Users/permission/Downloads/project/skills/v2 \
  --interface 'display_name=Fixture 与测试生成' \
  --interface 'short_description=由真实日志生成 fixture 和测试' \
  --interface 'default_prompt=Use $generate-fixtures-and-tests 基于真实业务日志生成 fixture 和 API/业务级测试代码。'
```

Expected: creates `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/`.

- [ ] **Step 6: Verify generated files exist**

Run:

```bash
test -f /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md
test -f /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml
test -f /Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md
test -f /Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml
test -f /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md
test -f /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml
```

Expected: no output and exit status 0.

---

### Task 2: Add Shared v2 References

**Files:**
- Create: `/Users/permission/Downloads/project/skills/v2/references/workflow-contract.md`
- Create: `/Users/permission/Downloads/project/skills/v2/references/api-trace-log-protocol.md`
- Create: `/Users/permission/Downloads/project/skills/v2/references/asset-handoff.md`

- [ ] **Step 1: Add shared reference files**

Use `apply_patch`:

```patch
*** Begin Patch
*** Add File: /Users/permission/Downloads/project/skills/v2/references/workflow-contract.md
+# V2 Workflow Contract
+
+适用条件：需要确认三个 v2 skill 的阶段边界、交接字段，或需要阶段 1 合并分析文档的输出骨架。
+
+## 三阶段契约
+
+阶段 1 `analyze-code-test-assets` 接收目标函数和原始代码，输出一个合并分析文档。这个文档是后续阶段的唯一主入口。
+
+阶段 2 `collect-real-business-logs` 接收合并分析文档，输出日志补点方案和真实执行回传要求。
+
+阶段 3 `generate-fixtures-and-tests` 接收合并分析文档、日志补点方案、真实日志和状态样本，输出 fixture、覆盖核对和测试代码。
+
+## 阶段 1 合并分析文档
+
+文档建议命名为：
+
+```text
+analysis/<method_name>_business_test_analysis.md
+```
+
+文档必须使用短段落、列表和 PlantUML。不要用表格承载核心分析结果。
+
+必须包含这些部分：
+
+- 目标函数、代码位置、核心入参和核心实体。
+- 项目内依赖闭包和合法停止边界。
+- PlantUML 调用链图。
+- PlantUML 跨函数场景树。
+- PlantUML 状态流转或关键路径图。
+- SFMEA，使用列表表达失效模式、影响、检测方式和建议用例。
+- 错误码说明，使用列表表达触发条件和用户可见结果。
+- 测试用例矩阵，使用分组列表表达用例 ID、路径、前置条件、输入、期望和覆盖点。
+- 真实环境执行清单。
+- 下一阶段日志采集输入摘要。
+
+## PlantUML 骨架
+
+调用链图：
+
+```plantuml
+@startuml
+title 目标函数项目内调用链
+rectangle "入口函数" as entry
+rectangle "项目内 service/helper" as service
+rectangle "项目内 adapter/client wrapper" as adapter
+cloud "外部 HTTP/RPC/SDK" as external
+entry --> service : 同步/异步调用
+service --> adapter : 组装请求或状态推进
+adapter --> external : 真实出站调用
+@enduml
+```
+
+场景树：
+
+```plantuml
+@startuml
+title 跨函数场景树
+start
+:进入目标函数;
+if (前置校验通过?) then (是)
+  :执行核心业务动作;
+  if (外部依赖成功?) then (是)
+    :推进状态;
+    stop
+  else (否)
+    :进入失败处理;
+    stop
+  endif
+else (否)
+  :返回校验失败;
+  stop
+endif
+@enduml
+```
+
+状态流转：
+
+```plantuml
+@startuml
+title 核心实体状态流转
+[*] --> 初始
+初始 --> 处理中 : 入口校验通过
+处理中 --> 成功 : 外部依赖成功
+处理中 --> 失败 : 外部依赖异常
+成功 --> [*]
+失败 --> [*]
+@enduml
+```
+
+## 阶段 2 必须接收的信息
+
+- 合并分析文档路径。
+- 测试用例 ID 列表。
+- 每个用例对应的场景路径。
+- 候选外部依赖位置。
+- 真实环境执行清单。
+- 仍未闭合的依赖或冲突。
+
+## 阶段 3 必须接收的信息
+
+- 合并分析文档路径。
+- 日志补点方案路径或摘要。
+- `用例ID -> task_id -> 日志区间` 映射。
+- `[API_TRACE]` 日志原文。
+- 入口实体和关键状态变更样本。
+- 项目测试框架和现有测试风格。
*** Add File: /Users/permission/Downloads/project/skills/v2/references/api-trace-log-protocol.md
+# API Trace Log Protocol
+
+适用条件：需要设计或解释 `[API_TRACE] + task_id` 日志补点和真实执行回传。
+
+## 原则
+
+只新增日志，不改变业务逻辑、返回值、异常处理、状态推进或调用顺序。
+
+所有事件必须包含 `task_id`。`task_id` 由真实执行时传入或在入口处生成，并贯穿同一次业务调用。
+
+不要把 wrapper 前后的日志当成真实出站调用日志。必须追到真正发起 HTTP、RPC 或 SDK 请求的位置。
+
+## 推荐事件
+
+入口实体快照：
+
+```json
+{"tag":"API_TRACE","event":"input_entity_snapshot","task_id":"<task-id>","case_id":"<case-id>","method":"<method>","entity":{}}
+```
+
+状态变更前：
+
+```json
+{"tag":"API_TRACE","event":"entity_before_change","task_id":"<task-id>","case_id":"<case-id>","entity_id":"<id>","state":{}}
+```
+
+状态变更后：
+
+```json
+{"tag":"API_TRACE","event":"entity_after_change","task_id":"<task-id>","case_id":"<case-id>","entity_id":"<id>","state":{}}
+```
+
+真实外部调用前：
+
+```json
+{"tag":"API_TRACE","event":"before_call","task_id":"<task-id>","case_id":"<case-id>","real_call_expr":"<client.call()>","patch_target":"<module.client.call>","request":{}}
+```
+
+真实外部调用后：
+
+```json
+{"tag":"API_TRACE","event":"after_call","task_id":"<task-id>","case_id":"<case-id>","real_call_expr":"<client.call()>","response":{}}
+```
+
+真实外部调用异常：
+
+```json
+{"tag":"API_TRACE","event":"call_exception","task_id":"<task-id>","case_id":"<case-id>","real_call_expr":"<client.call()>","exception":{"type":"<type>","message":"<message>"}}
+```
+
+## 必填字段
+
+每条日志必须包含：
+
+- `tag`，固定为 `API_TRACE`。
+- `event`，使用上面的事件名。
+- `task_id`，同一次真实执行业务链路保持一致。
+- `case_id`，对应阶段 1 的测试用例 ID。
+- `method` 或 `real_call_expr`，说明日志来自哪个入口或真实出站调用。
+
+外部调用日志还必须包含：
+
+- `patch_target`，后续测试中可 mock 的精确目标。
+- `request`、`response` 或 `exception` 中至少一个。
+
+## 用户回传格式
+
+要求用户按用例回传：
+
+```text
+用例ID: <case-id>
+task_id: <task-id>
+日志区间: <start-time> ~ <end-time>
+日志来源: <service/pod/file/query>
+补充状态样本: <DB/Redis/entity snapshot path or inline excerpt>
+```
+
+如果缺少 `task_id` 或用例 ID，不能进入 fixture 生成阶段。
*** Add File: /Users/permission/Downloads/project/skills/v2/references/asset-handoff.md
+# Asset Handoff
+
+适用条件：某个阶段需要把结果交给下一个 v2 skill，或需要建议用户如何落盘阶段产物。
+
+## 原则
+
+v2 不再设置独立 recorder skill。每个业务 skill 只输出清晰的 handoff 摘要，由用户或后续流程决定是否落盘。
+
+handoff 摘要要短，优先列路径、阶段、缺口和下一步。不要复制大段正文。
+
+## 推荐目录
+
+```text
+asset_root/
+  analysis/
+    <method_name>_business_test_analysis.md
+  trace/
+    <method_name>_api_trace_plan.md
+  logs/
+    <case_id>_<task_id>.log
+  fixtures/
+    <case_id>.json
+  tests/
+    <test_file>
+  context/
+    latest_handoff.md
+```
+
+## Handoff 摘要格式
+
+```markdown
+# Latest Handoff
+
+当前阶段：<stage-name>
+目标函数：<method-full-name>
+主资产：<path>
+可继续阶段：<next-skill-name>
+
+## 已完成
+- <short completed item>
+
+## 阻塞项
+- <short blocker or "无">
+
+## 下一步输入
+- <path or concrete value>
+```
+
+## 阶段交接规则
+
+阶段 1 交给阶段 2：
+
+- 合并分析文档路径。
+- 真实执行清单。
+- 需要追踪的外部依赖候选。
+- 未闭合依赖和冲突。
+
+阶段 2 交给阶段 3：
+
+- 日志补点方案。
+- `case_id`、`task_id` 和日志区间回传要求。
+- `patch_target` 和 `real_call_expr`。
+- 仍需补采的日志或状态样本。
+
+阶段 3 输出最终资产：
+
+- fixture 路径。
+- 测试代码路径。
+- 覆盖核对结果。
+- 无法生成或需要人工确认的断言。
*** End Patch
```

- [ ] **Step 2: Verify reference files exist**

Run:

```bash
test -f /Users/permission/Downloads/project/skills/v2/references/workflow-contract.md
test -f /Users/permission/Downloads/project/skills/v2/references/api-trace-log-protocol.md
test -f /Users/permission/Downloads/project/skills/v2/references/asset-handoff.md
```

Expected: no output and exit status 0.

- [ ] **Step 3: Commit shared references**

Run:

```bash
git add /Users/permission/Downloads/project/skills/v2/references
git commit -m "docs: add v2 skill shared references"
```

Expected: commit succeeds with the three reference files.

---

### Task 3: Replace Generated Templates With Chinese Skill Role Cards

**Files:**
- Modify: `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md`
- Modify: `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml`
- Modify: `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md`
- Modify: `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml`
- Modify: `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md`
- Modify: `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml`

- [ ] **Step 1: Replace all three `SKILL.md` files and metadata**

Use `apply_patch`:

```patch
*** Begin Patch
*** Delete File: /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md
*** Add File: /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md
+---
+name: analyze-code-test-assets
+description: "基于目标函数和原始业务代码生成真实业务测试分析资产。用于从零分析代码、递归展开项目内依赖、输出一个合并分析文档，并用 PlantUML 表达调用链、场景树、状态流转和测试覆盖。"
+---
+
+# Analyze Code Test Assets
+
+## 目的
+
+基于目标函数和原始代码生成阶段 1 分析资产。默认输出一个合并分析文档，用 PlantUML 表达主要结构，让人先看图，再读短说明。
+
+## 必要输入
+
+- 目标函数全路径或可定位的源码位置。
+- 项目源码和可搜索的项目内依赖代码。
+- 可选参考测试；没有时先自动搜索候选测试。
+- 可选 `asset_root` 或旧分析文档；有则先检查目标函数是否一致。
+
+## 核心动作
+
+1. 定位入口函数、核心入参、核心实体和候选测试。
+2. 递归展开项目内可达调用链，直到叶子或合法停止边界。
+3. 识别分支、异常路径、状态变更、外部依赖候选和错误码。
+4. 用 PlantUML 输出调用链、跨函数场景树、状态流转或关键路径图。
+5. 在同一个合并分析文档内写入 SFMEA、错误码说明、测试用例矩阵和真实环境执行清单。
+6. 在文档末尾给出下一阶段日志采集输入摘要。
+
+## 停止条件
+
+- 目标函数无法唯一定位。
+- 项目内依赖源码缺失，且缺失部分会影响主要分支判断。
+- 动态派发、反射或配置路由导致关键调用无法静态确认。
+- 旧资产与本轮目标函数冲突，且用户未确认继续方式。
+
+## 最小输出
+
+- 一个合并分析文档，建议路径为 `analysis/<method_name>_business_test_analysis.md`。
+- PlantUML 调用链图。
+- PlantUML 跨函数场景树。
+- PlantUML 状态流转或关键路径图。
+- 依赖闭包完整性结论。
+- SFMEA、错误码说明、测试用例矩阵和真实环境执行清单。
+- 下一阶段 `collect-real-business-logs` 所需输入摘要。
+
+## 条件引用
+
+- 需要阶段契约或合并文档骨架时，读取 [../references/workflow-contract.md](../references/workflow-contract.md)。
+- 需要建议落盘或交接下一阶段时，读取 [../references/asset-handoff.md](../references/asset-handoff.md)。
+
+## 禁止事项
+
+- 不用表格作为阶段 1 核心分析结果的主表达方式。
+- 不把依赖台账、场景树、SFMEA、测试矩阵拆成多个主要文档。
+- 不设计 `[API_TRACE]` 补点。
+- 不整理真实业务日志。
+- 不生成最终测试代码。
*** Delete File: /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml
*** Add File: /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml
+interface:
+  display_name: "代码分析资产"
+  short_description: "从代码生成合并分析资产"
+  default_prompt: "Use $analyze-code-test-assets 基于目标函数生成一个 PlantUML 驱动的合并分析文档。"
*** Delete File: /Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md
*** Add File: /Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md
+---
+name: collect-real-business-logs
+description: "基于阶段 1 合并分析文档设计真实业务日志采集方案。用于沿测试用例路径定位真实 HTTP/RPC/SDK 出站调用点，新增 API_TRACE + task_id 日志，并给出真实环境执行和日志回传要求。"
+---
+
+# Collect Real Business Logs
+
+## 目的
+
+把阶段 1 的用例路径追到真实外部调用点，设计最小日志补点方案，让用户在真实环境执行后能回传可用于 fixture 的证据。
+
+## 必要输入
+
+- 阶段 1 合并分析文档。
+- 测试用例 ID、场景路径和真实环境执行清单。
+- 入口函数到外部依赖候选位置的源码。
+- 项目允许新增日志的位置和日志格式约束。
+- 可选 `asset_root`、旧补点方案或历史日志。
+
+## 核心动作
+
+1. 校验合并分析文档是否足以支撑日志采集。
+2. 沿每条用例路径追到真实 HTTP、RPC 或 SDK 出站调用点。
+3. 输出入口函数到真实出站点的调用链说明。
+4. 设计入口实体快照、状态变更前后快照、调用前、调用后和调用异常日志。
+5. 为每个真实出站点给出 `real_call_expr`、`patch_target` 和建议补点位置。
+6. 规定用户按 `用例ID -> task_id -> 日志区间` 回传真实执行证据。
+7. 明确本阶段只新增日志，不改变业务逻辑。
+
+## 停止条件
+
+- 缺少阶段 1 合并分析文档或测试用例路径。
+- 阶段 1 依赖闭包未闭合，且缺口影响外部调用定位。
+- 无法从源码定位真实出站调用点。
+- 只能看到 wrapper，无法继续追到 HTTP、RPC 或 SDK 调用。
+- 旧补点方案与当前用例路径冲突，且用户未确认继续方式。
+
+## 最小输出
+
+- 补点前置条件校验。
+- 真实出站调用点清单。
+- 入口实体与状态变更快照方案。
+- `[API_TRACE] + task_id` 日志事件设计。
+- `real_call_expr` 和 `patch_target`。
+- 用户真实执行和日志区间回传要求。
+- 下一阶段 `generate-fixtures-and-tests` 所需输入摘要。
+
+## 条件引用
+
+- 需要阶段输入输出契约时，读取 [../references/workflow-contract.md](../references/workflow-contract.md)。
+- 需要日志事件字段或回传格式时，读取 [../references/api-trace-log-protocol.md](../references/api-trace-log-protocol.md)。
+- 需要建议落盘或交接下一阶段时，读取 [../references/asset-handoff.md](../references/asset-handoff.md)。
+
+## 禁止事项
+
+- 不把 wrapper 日志当成真实出站调用日志。
+- 不修改业务逻辑、返回值、异常处理、状态推进或调用顺序。
+- 不生成 fixture。
+- 不生成最终测试代码。
+- 不伪造真实执行日志。
*** Delete File: /Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml
*** Add File: /Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml
+interface:
+  display_name: "真实日志采集"
+  short_description: "设计 API_TRACE 真实采集方案"
+  default_prompt: "Use $collect-real-business-logs 基于合并分析文档设计真实业务日志采集方案。"
*** Delete File: /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md
*** Add File: /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md
+---
+name: generate-fixtures-and-tests
+description: "基于真实业务日志、task_id、日志区间和状态样本生成 fixture，并生成 API 或业务级测试代码。用于把 API_TRACE 真实执行证据归一化为可回放测试资产，并检查测试矩阵覆盖闭环。"
+---
+
+# Generate Fixtures And Tests
+
+## 目的
+
+把真实业务执行证据转成稳定 fixture，再生成 API 或业务级测试代码。优先保证证据可追溯、断言稳定、覆盖矩阵闭环。
+
+## 必要输入
+
+- 阶段 1 合并分析文档。
+- 阶段 2 日志补点方案。
+- 用户回传的 `用例ID -> task_id -> 日志区间`。
+- `[API_TRACE]` 日志原文。
+- 入口实体快照、状态变更样本、DB 或 Redis 状态样本。
+- 项目测试框架、现有测试风格和可 mock 的 `patch_target`。
+
+## 核心动作
+
+1. 按用例 ID 对齐测试矩阵、`task_id`、日志区间和真实日志。
+2. 提取请求、响应、异常、入口实体和状态变更样本。
+3. 归一化动态字段，保留真实业务字段。
+4. 生成 fixture 文件规划或 fixture 内容。
+5. 基于 fixture、`patch_target` 和现有测试风格生成 API 或业务级测试代码。
+6. 核对测试代码是否覆盖阶段 1 测试用例矩阵。
+7. 输出缺失样本、冲突样本和不可稳定断言字段。
+
+## 停止条件
+
+- 缺少 `task_id`、日志区间或用例 ID。
+- 日志无法与阶段 1 测试用例矩阵对齐。
+- 关键 `[API_TRACE]` 事件缺失，导致无法还原请求、响应或异常。
+- 样本之间互相冲突，且无法判断哪一个来自目标用例。
+- 项目测试框架或 mock 目标无法确认。
+
+## 最小输出
+
+- fixture 文件规划或 fixture 内容。
+- 用例覆盖核对结果。
+- 缺口与冲突报告。
+- API 或业务级测试代码。
+- 不稳定字段处理说明。
+- 下一轮补采或修正建议。
+
+## 条件引用
+
+- 需要阶段输入输出契约时，读取 [../references/workflow-contract.md](../references/workflow-contract.md)。
+- 需要解析日志事件字段时，读取 [../references/api-trace-log-protocol.md](../references/api-trace-log-protocol.md)。
+- 需要建议落盘或最终交接时，读取 [../references/asset-handoff.md](../references/asset-handoff.md)。
+
+## 禁止事项
+
+- 不重新设计阶段 1 场景树。
+- 不伪造真实业务日志。
+- 不把时间戳、随机 ID、trace ID 等不稳定字段硬编码为断言。
+- 不在缺少关键证据时强行生成看似完整的测试。
*** Delete File: /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml
*** Add File: /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml
+interface:
+  display_name: "Fixture 与测试生成"
+  short_description: "由真实日志生成 fixture 和测试"
+  default_prompt: "Use $generate-fixtures-and-tests 基于真实业务日志生成 fixture 和 API/业务级测试代码。"
*** End Patch
```

- [ ] **Step 2: Verify each skill has the expected frontmatter name**

Run:

```bash
rg -n '^name: (analyze-code-test-assets|collect-real-business-logs|generate-fixtures-and-tests)$' \
  /Users/permission/Downloads/project/skills/v2/*/SKILL.md
```

Expected: three matching lines, one per `SKILL.md`.

- [ ] **Step 3: Verify old five skill files were not staged**

Run:

```bash
git diff --cached --name-only | rg '^skills/(real-biz-test-orchestrator|real-biz-test-generator|external-api-trace-planner|real-sample-to-fixture|test-asset-recorder)/SKILL.md|^skills/README.md$' || true
```

Expected: no output.

- [ ] **Step 4: Commit v2 skill role cards**

Run:

```bash
git add /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets \
        /Users/permission/Downloads/project/skills/v2/collect-real-business-logs \
        /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests
git commit -m "feat: add v2 three skill workflow"
```

Expected: commit succeeds with three skill folders and their `agents/openai.yaml` files.

---

### Task 4: Validate Skills and Scope

**Files:**
- Test: `/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md`
- Test: `/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md`
- Test: `/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md`
- Test: `/Users/permission/Downloads/project/skills/v2/references/workflow-contract.md`
- Test: `/Users/permission/Downloads/project/skills/v2/references/api-trace-log-protocol.md`
- Test: `/Users/permission/Downloads/project/skills/v2/references/asset-handoff.md`

- [ ] **Step 1: Ensure PyYAML is available for `quick_validate.py`**

Run:

```bash
python3 -c "import yaml; print(yaml.__version__)" || python3 -m pip install --user PyYAML
python3 -c "import yaml; print(yaml.__version__)"
```

Expected: final command prints a PyYAML version and exits with status 0.

- [ ] **Step 2: Run `skill-creator` validation for each skill**

Run:

```bash
python3 /Users/permission/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets
python3 /Users/permission/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/permission/Downloads/project/skills/v2/collect-real-business-logs
python3 /Users/permission/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests
```

Expected: each command prints `Skill is valid!`.

- [ ] **Step 3: Verify skill files are short**

Run:

```bash
wc -l /Users/permission/Downloads/project/skills/v2/*/SKILL.md
```

Expected: each individual `SKILL.md` count is under 90 lines.

- [ ] **Step 4: Verify generated templates have been fully replaced**

Run:

```bash
rg -n "TO""DO|TB""D|FIX""ME|Replace this|Describe what this skill does|## Overview" /Users/permission/Downloads/project/skills/v2 || true
```

Expected: no output.

- [ ] **Step 5: Verify stage 1 PlantUML and no-table guidance exists**

Run:

```bash
rg -n "PlantUML|合并分析文档|不用表格" /Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md /Users/permission/Downloads/project/skills/v2/references/workflow-contract.md
```

Expected: matching lines from both the stage 1 skill and `workflow-contract.md`.

- [ ] **Step 6: Verify no extra documentation files were created**

Run:

```bash
find /Users/permission/Downloads/project/skills/v2 \( -name README.md -o -name CHANGELOG.md -o -name INSTALLATION_GUIDE.md -o -name QUICK_REFERENCE.md \) -print
```

Expected: no output.

- [ ] **Step 7: Verify patch cleanliness for v2 files**

Run:

```bash
git diff --check -- /Users/permission/Downloads/project/skills/v2
```

Expected: no output.

---

### Task 5: Final Review and Handoff

**Files:**
- Test: `/Users/permission/Downloads/project/skills/v2`
- Read: `/Users/permission/Downloads/project/docs/superpowers/specs/2026-05-19-v2-three-skill-workflow-design.md`

- [ ] **Step 1: Confirm created v2 tree**

Run:

```bash
find /Users/permission/Downloads/project/skills/v2 -maxdepth 3 -type f | sort
```

Expected output:

```text
/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/SKILL.md
/Users/permission/Downloads/project/skills/v2/analyze-code-test-assets/agents/openai.yaml
/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/SKILL.md
/Users/permission/Downloads/project/skills/v2/collect-real-business-logs/agents/openai.yaml
/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/SKILL.md
/Users/permission/Downloads/project/skills/v2/generate-fixtures-and-tests/agents/openai.yaml
/Users/permission/Downloads/project/skills/v2/references/api-trace-log-protocol.md
/Users/permission/Downloads/project/skills/v2/references/asset-handoff.md
/Users/permission/Downloads/project/skills/v2/references/workflow-contract.md
```

- [ ] **Step 2: Check spec coverage manually**

Read:

```bash
sed -n '1,230p' /Users/permission/Downloads/project/docs/superpowers/specs/2026-05-19-v2-three-skill-workflow-design.md
```

Confirm these statements are true:

- There are exactly three core v2 skill folders.
- Each `SKILL.md` body is Chinese.
- Stage 1 outputs one merged analysis document.
- Stage 1 requires PlantUML for the primary diagrams.
- Stage 1 rejects tables as the main expression.
- Old five skill files were not edited by these tasks.
- Shared rules live in `skills/v2/references/`.

- [ ] **Step 3: Show final git state for v2 and plan**

Run:

```bash
git status --short -- /Users/permission/Downloads/project/skills/v2 /Users/permission/Downloads/project/docs/superpowers/plans/2026-05-19-v2-three-skill-workflow.md
```

Expected: no uncommitted `skills/v2` changes after Tasks 2 and 3 commits. The plan file may be clean if already committed by the planning session, or untracked if the implementation session did not commit it.

---

## Self-Review Mapping

Spec requirement coverage:

- New `skills/v2/` lane: Tasks 1, 2, and 3.
- Three core skills only: Task 3 and Task 5.
- Chinese `SKILL.md` body: Task 3.
- English hyphen-case frontmatter names: Task 3 and Task 4.
- `skill-creator` initialization: Task 1.
- `quick_validate.py` validation: Task 4.
- Stage 1 one merged document: Task 3 and `workflow-contract.md`.
- Stage 1 PlantUML primary expression: Task 2, Task 3, and Task 4.
- Stage 1 no-table guidance: Task 2, Task 3, and Task 4.
- Shared references without repeated protocol text: Task 2.
- No old five skill edits: Task 3 staging check and exact scoped patches.
- No extra README or long docs: Task 4.

Plan consistency checks:

- All file paths are absolute.
- Every new file has concrete content.
- All validation commands include expected output.
- No implementation step edits files outside `/Users/permission/Downloads/project/skills/v2`.
