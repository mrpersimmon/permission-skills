# 使用说明

## 一、默认使用方式

这组 SKILL 现在采用“1 个默认入口 + 4 个专业技能”的结构。

默认情况下，只需要调用：

1. `biz-test-pilot`

并提供：

- `目标函数`
- `资产目录`
- `参考测试（可选）`

`biz-test-pilot` 会根据资产目录里的 `context/asset_manifest.json` 和 `context/latest_handoff.md` 自动判断下一步该进入哪个专业 skill。

整组 SKILL 只支持一种正式证据模式：

- **真实日志单一模式**

唯一可信证据链固定为：

`静态分析 -> 场景树/用例矩阵 -> 真实日志补点 -> 用户真实环境执行并回传日志 -> fixture 固化 -> 测试生成 -> 资产沉淀`

如果没有真实日志：

- 可以完成前置分析、场景树、测试用例矩阵、真实日志补点方案
- **不能宣称已经完成最终真实 API UT**

---

## 二、推荐顺序

### 场景 A：还没有真实日志

1. `biz-test-pilot`
2. `biz-test-architect`
3. `test-asset-recorder`
4. `biz-test-real-evidence`：先产真实日志补点方案和回传要求
5. 用户按用例去真实环境执行，并回传 `用例ID -> task_id -> 日志时间范围 -> [API_TRACE] 日志`
6. `biz-test-real-evidence`：把真实日志固化成 evidence bundle
7. `test-asset-recorder`
8. `biz-test-builder`
9. `test-asset-recorder`

### 场景 B：已经有真实日志，但还没有完整分析

1. `biz-test-pilot`
2. `biz-test-architect`
3. `test-asset-recorder`
4. `biz-test-real-evidence`：固化 evidence bundle
5. `test-asset-recorder`
6. `biz-test-builder`
7. `test-asset-recorder`

### 场景 C：只想做真实日志补点

1. `biz-test-real-evidence`

### 场景 D：已经有真实日志，想直接固化 fixture / evidence bundle

1. `biz-test-real-evidence`

### 场景 E：已经有完整真实 evidence bundle，想直接生成 API UT

1. `biz-test-builder`

### 场景 F：只想把当前产物落盘

1. `test-asset-recorder`

---

## 三、canonical SKILL

### `biz-test-pilot`

唯一默认入口。只负责：

- 读取 `asset_root/context/asset_manifest.json`
- 读取 `asset_root/context/latest_handoff.md`
- 判断当前阶段
- 决定下一步 skill
- 在需要时自动接力

不负责深度分析、补点、fixture 固化或测试生成。

### `biz-test-architect`

只负责静态分析。输出：

- 调用闭包与项目内可达子函数追踪
- 关键字段影响链
- 枚举维度覆盖
- 场景树
- 测试用例矩阵
- 真实环境执行清单

无真实日志时，分析工作停在这里，不直接生成最终测试代码。

### `biz-test-real-evidence`

只负责真实日志链路。输出：

- 真实日志补点方案
- 用户真实执行回传要求
- 日志到用例路径映射
- 日志到真实出站调用映射
- evidence bundle / fixture bundle

它不支持任何替代性的非真实日志证据模式。

### `biz-test-builder`

只负责消费真实 evidence bundle，生成最终 API UT。

没有真实 evidence bundle 时，必须阻塞并回退，不允许生成最终高置信测试代码。

### `test-asset-recorder`

唯一落盘者。负责：

- 写核心资产
- 维护 manifest / handoff
- 处理旧资产与新协议的兼容映射

---

## 四、核心资产

canonical 资产收敛为 10 个核心文件：

```text
<asset_root>/
  context/
    asset_manifest.json
    latest_handoff.md
  analysis/
    <method_name>_overview.md
    <method_name>_coverage_map.md
  scenarios/
    <method_name>_scenario_tree.md
    <method_name>_test_case_matrix.md
  evidence/
    <method_name>_real_log_plan.md
    <method_name>_real_log_bundle.json
  tests/
    test_<method_name>.py
  risks/
    <method_name>_risk_backlog.md
```

说明如下：

- `analysis/<method_name>_overview.md`
  - 方法职责、输入输出、副作用、依赖概览
- `analysis/<method_name>_coverage_map.md`
  - 合并承载：
  - 子函数遍历覆盖
  - 关键字段影响链
  - 枚举维度覆盖
  - 分支/动作失败映射
- `scenarios/<method_name>_scenario_tree.md`
  - 合并承载：
  - Mermaid 场景树
  - 节点/边说明
  - SFMEA
  - 错误码映射
- `scenarios/<method_name>_test_case_matrix.md`
  - 合并承载：
  - 测试用例矩阵
  - 真实环境执行清单
- `evidence/<method_name>_real_log_plan.md`
  - 真实日志补点方案
- `evidence/<method_name>_real_log_bundle.json`
  - 合并承载：
  - 用例日志映射
  - 样本摘要
  - 归一化规则
  - fixture 数据
  - patch target 元数据

---

## 五、兼容别名

下面这些旧 skill 名仍然保留，但只作为兼容 shim：

- `real-biz-test-orchestrator` -> `biz-test-pilot`
- `real-biz-test-generator` -> `biz-test-architect` 或 `biz-test-builder`
- `external-api-trace-planner` -> `biz-test-real-evidence`
- `real-sample-to-fixture` -> `biz-test-real-evidence`

如果用户继续使用旧名称，shim 需要把请求导到 canonical skill，而不是继续承载完整旧逻辑。

---

## 六、典型输入模板

### 1. 默认入口

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请自动搜索候选测试文件/测试类

请先读取上述资产目录中的 `context/asset_manifest.json` 和 `context/latest_handoff.md`。
如果当前缺少分析资产，请进入 `biz-test-architect`。
如果当前缺少真实日志补点方案，请进入 `biz-test-real-evidence` 的 trace-plan 阶段。
如果当前已经有真实日志和回传映射，请进入 `biz-test-real-evidence` 的 evidence-bundle 阶段。
如果当前已经有 `evidence/<method_name>_real_log_bundle.json`，请进入 `biz-test-builder`。
每个阶段完成后请先交给 `test-asset-recorder` 落盘，再决定下一步。
```

### 2. 只做静态分析

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请自动搜索候选测试文件/测试类

请进入 `biz-test-architect`。
请构建项目内可达调用闭包，补齐 coverage map、scenario tree、test case matrix。
注意：当前没有真实日志，所以不要生成最终 API UT。
```

### 3. 只做真实日志补点

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare

请进入 `biz-test-real-evidence` 的 trace-plan 阶段。
请基于 coverage map、scenario tree、test case matrix 设计最小但足够的真实日志补点方案。
```

### 4. 已有真实日志，固化 evidence bundle

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare

下面是用户真实环境回传的 `用例ID -> task_id -> 日志时间范围 -> [API_TRACE] 日志`。
请进入 `biz-test-real-evidence` 的 evidence-bundle 阶段，把真实证据固化为 `evidence/<method_name>_real_log_bundle.json`。
```

### 5. 生成最终 API UT

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请自动搜索候选测试文件/测试类

请进入 `biz-test-builder`。
请读取 `evidence/<method_name>_real_log_bundle.json`，只基于真实 evidence bundle 生成最终 API UT。
如果 evidence bundle 缺失或证据不完整，请阻塞并回退。
```

---

## 七、设计原则

- 默认只暴露 1 个入口
- 1 个 skill 只负责 1 个主职责
- 1 个资产只允许 1 个 owner skill
- README 只保留用户视角流程
- 详细铁律只保留在对应 SKILL.md
- 最终 API UT 不能脱离真实日志证据链
