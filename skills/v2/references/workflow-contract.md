# V2 Workflow Contract

适用条件：需要确认三个 v2 skill 的阶段边界、交接字段，或需要阶段 1 合并分析文档的输出骨架。

## 三阶段契约

阶段 1 `analyze-code-test-assets` 接收目标函数和原始代码，输出一个合并分析文档。这个文档是后续阶段的唯一主入口。

阶段 2 `collect-real-business-logs` 接收合并分析文档，输出日志补点方案和真实执行回传要求。

阶段 3 `generate-fixtures-and-tests` 接收合并分析文档、日志补点方案、真实日志和状态样本，输出 fixture、覆盖核对和测试代码。

## 阶段 1 合并分析文档

文档建议命名为：

```text
analysis/<method_name>_business_test_analysis.md
```

文档必须使用短段落、列表和 PlantUML。不要用表格承载核心分析结果。

必须包含这些部分：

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

场景树：

```plantuml
@startuml
title 跨函数场景树
start
:进入目标函数;
if (前置校验通过?) then (是)
  :执行核心业务动作;
  if (外部依赖成功?) then (是)
    :推进状态;
    stop
  else (否)
    :进入失败处理;
    stop
  endif
else (否)
  :返回校验失败;
  stop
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

## 阶段 2 必须接收的信息

- 合并分析文档路径。
- 测试用例 ID 列表。
- 每个用例对应的场景路径。
- 候选外部依赖位置。
- 真实环境执行清单。
- 仍未闭合的依赖或冲突。

## 阶段 3 必须接收的信息

- 合并分析文档路径。
- 日志补点方案路径或摘要。
- `用例ID -> task_id -> 日志区间` 映射。
- `[API_TRACE]` 日志原文。
- 入口实体和关键状态变更样本。
- 项目测试框架和现有测试风格。
