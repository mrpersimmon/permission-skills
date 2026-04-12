# 使用说明

## 一、默认入口

`skills/v2` 是一套全新的新版组合。

默认只需要调用：

1. `biz-test-pilot`

并提供：

- `目标函数`
- `资产目录`
- `参考测试`，可选

这套新版只支持一种正式证据模式：

- **真实日志单模式**

唯一可信证据链固定为：

`静态分析 -> 场景树与用例矩阵 -> 真实日志补点 -> 用户真实环境执行并回传日志 -> evidence bundle 固化 -> 最终 API UT 生成 -> 资产沉淀`

如果没有真实日志：

- 可以完成静态分析、场景树、测试用例矩阵、真实日志补点方案
- 不能宣称已经完成最终 API UT

## 二、5 个技能的职责

### `biz-test-pilot`

唯一默认入口，只负责：

- 读取 `context/asset_manifest.json`
- 读取 `context/latest_handoff.md`
- 判断当前阶段
- 指定下一步 skill
- 触发自动接力

### `biz-test-architect`

只负责静态分析，输出：

- 方法概览
- 覆盖图
- 场景树
- 测试用例矩阵
- 真实环境执行清单

### `biz-test-real-evidence`

只负责真实日志链路，输出：

- 真实日志补点方案
- 真实执行回传要求
- 日志到用例路径映射
- evidence bundle

### `biz-test-builder`

只负责消费真实 evidence bundle，生成最终 API UT。

没有真实 evidence bundle 时必须阻塞。

### `test-asset-recorder`

唯一落盘者，只负责：

- 写核心资产
- 更新 manifest
- 更新 handoff

## 三、核心资产

新版收敛为 10 个核心文件：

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

- `analysis/*_overview.md`
  - 方法职责、输入输出、副作用、依赖概览
- `analysis/*_coverage_map.md`
  - 合并承载：
  - 子函数遍历覆盖
  - 关键字段影响链
  - 枚举维度覆盖
  - 分支与动作失败映射
- `scenarios/*_scenario_tree.md`
  - 合并承载：
  - Mermaid 场景树
  - 节点与边说明
  - SFMEA
  - 错误码映射
- `scenarios/*_test_case_matrix.md`
  - 合并承载：
  - 测试用例矩阵
  - 真实环境执行清单
- `evidence/*_real_log_plan.md`
  - 真实日志补点方案与回传要求
- `evidence/*_real_log_bundle.json`
  - 合并承载：
  - 用例日志映射
  - 样本摘要
  - 归一化规则
  - fixture 数据
  - patch target 元数据
  - evidence 完整度

## 四、推荐顺序

### 场景 A：还没有真实日志

1. `biz-test-pilot`
2. `biz-test-architect`
3. `test-asset-recorder`
4. `biz-test-real-evidence`，trace-plan 阶段
5. 用户按清单去真实环境执行，并回传日志
6. `biz-test-real-evidence`，evidence-bundle 阶段
7. `test-asset-recorder`
8. `biz-test-builder`
9. `test-asset-recorder`

### 场景 B：已经有真实日志

1. `biz-test-pilot`
2. `biz-test-architect`，如果静态资产还不完整
3. `biz-test-real-evidence`
4. `test-asset-recorder`
5. `biz-test-builder`
6. `test-asset-recorder`

### 场景 C：只想做静态分析

1. `biz-test-architect`

### 场景 D：只想做真实日志补点或证据固化

1. `biz-test-real-evidence`

### 场景 E：已经有完整真实 evidence bundle，想直接生成测试

1. `biz-test-builder`

### 场景 F：只想落盘

1. `test-asset-recorder`

## 五、典型输入模板

### 1. 默认入口

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请自动搜索候选测试文件或测试类

请先读取上述资产目录中的 context/asset_manifest.json 和 context/latest_handoff.md。
如果当前缺少 analysis 资产，请进入 biz-test-architect。
如果当前缺少真实日志补点方案，请进入 biz-test-real-evidence 的 trace-plan 阶段。
如果当前已经有真实日志回传，但还没有 evidence bundle，请进入 biz-test-real-evidence 的 evidence-bundle 阶段。
如果当前已经有 evidence/<method_name>_real_log_bundle.json，请进入 biz-test-builder。
每个阶段完成后，请先交给 test-asset-recorder 落盘，再决定下一步。
```

### 2. 只做静态分析

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选

请进入 biz-test-architect。
请构建调用闭包、覆盖图、场景树、测试用例矩阵和真实环境执行清单。
当前没有真实日志，所以不要生成最终 API UT。
```

### 3. 只做真实日志补点

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare

请进入 biz-test-real-evidence 的 trace-plan 阶段。
请基于 analysis 和 scenarios 资产生成最小但足够的真实日志补点方案。
```

### 4. 已有真实日志，固化 evidence bundle

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare

下面是用户真实环境回传的 用例ID -> task_id -> 日志时间范围 -> [API_TRACE] 日志。
请进入 biz-test-real-evidence 的 evidence-bundle 阶段，并固化 evidence/<method_name>_real_log_bundle.json。
```

### 5. 生成最终 API UT

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选

请进入 biz-test-builder。
请读取 evidence/<method_name>_real_log_bundle.json，只基于真实 evidence bundle 生成最终 API UT。
如果 evidence bundle 缺失或证据不完整，请阻塞并说明原因。
```
