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

## 交接给日志采集阶段

文档末尾输出：

- 合并分析文档路径。
- 测试用例 ID 列表。
- 每个用例对应的场景路径。
- 候选外部依赖位置。
- 真实环境执行清单。
- 仍未闭合的依赖或冲突。
