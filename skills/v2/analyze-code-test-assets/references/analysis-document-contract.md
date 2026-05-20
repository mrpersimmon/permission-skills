# Analysis Document Contract

适用条件：需要生成阶段 1 合并分析文档，或需要确认 PlantUML 主表达、下一阶段交接字段。

## 输出约定

阶段 1 只输出一个主分析文档，建议路径：

```text
analysis/<method_name>_business_test_analysis.md
```

这个文档是后续日志采集和 fixture 生成的主入口。不要把依赖台账、场景树、SFMEA 和测试矩阵拆成多个主要文档。

## 文档结构

使用短段落、列表和 PlantUML。不要用表格承载核心分析结果。

必须包含：

- 目标函数、代码位置、核心入参和核心实体。
- 项目内依赖闭包和合法停止边界。
- PlantUML 调用链图。
- PlantUML 跨函数场景树。
- PlantUML 状态流转或关键路径图。
- SFMEA，使用列表表达失效模式、影响、检测方式和建议用例。
- 错误码说明，使用列表表达触发条件和用户可见结果。
- 测试用例矩阵，使用分组列表表达用例 ID、路径、前置条件、输入、期望和覆盖点。
- 真实环境执行清单。
- 下一阶段日志采集输入摘要。

## PlantUML 骨架

调用链图：

```plantuml
@startuml
title 目标函数项目内调用链
rectangle "入口函数" as entry
rectangle "项目内 service/helper" as service
rectangle "项目内 adapter/client wrapper" as adapter
cloud "外部 HTTP/RPC/SDK" as external
entry --> service : 同步/异步调用
service --> adapter : 组装请求或状态推进
adapter --> external : 真实出站调用
@enduml
```

## 场景树绘制规则

跨函数场景树使用 PlantUML activity diagram。它不是普通流程图，而是“从入口函数到项目内依赖叶子节点”的测试路径图。

绘制时遵守这些规则：

- 根节点必须是目标函数入口，写清核心入参和核心实体。
- 每个项目内函数调用都必须继续展开，直到叶子或合法停止边界。
- 合法停止边界只有源码缺失、第三方/框架内部、动态派发无法静态确认。
- 每个 `if/elif/else`、隐式 `else`、guard return、`match/case`、`try/except/finally` 都必须在图中出现。
- 每个 action 后都必须有明确去向：成功、失败、异常、提前返回或状态终止。
- 每条可测试路径都必须走到 `stop`，不能悬空。
- 外部 HTTP/RPC/SDK 依赖在阶段 1 只标成“外部依赖候选”，不设计 `[API_TRACE]` 补点。
- 状态变更节点要写清“变更对象 + 变更字段 + 目标状态”。
- 错误码或异常返回节点要写清“触发条件 + 返回结果”。
- 用例 ID 应该能从场景树路径直接派生，例如 `TC-001: 校验失败路径`。

推荐节点写法：

```text
:函数名.动作说明;
if (条件，来自源码哪一行/哪类判断?) then (是)
  :成功动作;
else (否)
  :失败动作 / 错误码 / 提前返回;
  stop
endif
```

推荐场景树骨架：

```plantuml
@startuml
title 跨函数场景树
start
:入口函数: 读取核心入参和核心实体;
if (前置校验通过?) then (是)
  :入口函数: 调用项目内 service/helper;
  if (项目内依赖分支 A 命中?) then (是)
    :service/helper: 执行业务动作;
    if (外部依赖候选需要调用?) then (是)
      :adapter/client wrapper: 标记外部依赖候选;
      :核心实体: 状态字段 -> 目标状态;
      stop
    else (否)
      :无外部依赖路径: 直接推进状态或返回;
      stop
    endif
  else (否)
    :service/helper: 分支 B 处理;
    if (异常或错误码触发?) then (是)
      :返回错误码或异常结果;
      stop
    else (否)
      :正常返回备用结果;
      stop
    endif
  endif
else (否)
  :入口函数: 返回校验失败错误码;
  stop
endif
@enduml
```

try/except/finally 路径示例：

```plantuml
@startuml
title 异常路径场景树片段
start
:调用项目内依赖函数;
if (try 块执行成功?) then (是)
  :记录成功状态或继续后续分支;
  stop
else (except 捕获异常)
  :映射异常为错误码或失败状态;
  if (finally 有状态清理?) then (是)
    :执行 finally 清理或释放资源;
    stop
  else (否)
    stop
  endif
endif
@enduml
```

状态流转：

```plantuml
@startuml
title 核心实体状态流转
[*] --> 初始
初始 --> 处理中 : 入口校验通过
处理中 --> 成功 : 外部依赖成功
处理中 --> 失败 : 外部依赖异常
成功 --> [*]
失败 --> [*]
@enduml
```

## 交接给日志采集阶段

文档末尾输出：

- 合并分析文档路径。
- 测试用例 ID 列表。
- 每个用例对应的场景路径。
- 候选外部依赖位置。
- 真实环境执行清单。
- 仍未闭合的依赖或冲突。
