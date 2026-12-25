# 第一阶段 · 从启动事件到支付渠道 Starter

[完整计划](../docs/roadmap.md) · [环境基线](../docs/environment.md) · [日报](../docs/daily/TEMPLATE.md)

**状态**　待开始。下文描述要写的代码、待验证的预期和验收方式。当前尚未创建 Maven 工程，也没有实验结果。

以一个模拟 HIS 应用为消费端。启动时加载支付渠道目录，业务应用可配置、禁用或替换默认实现。四周持续演进同一例子，只在验证 Starter 时拆出独立消费端。

## 第 1 周 · 为什么打印了 Started，预热却没结束？

先用非 Web 进程隔离 Spring 启动事件，再用 Web 进程观察端口和就绪状态。暂时不引入数据库、注册中心或真实 SDK。

| 日期 | 要亲手完成的事 | 当天留下的证据 |
| --- | --- | --- |
| 周一 · 90 分钟 | 建最小 Maven 工程。写一个模拟渠道目录、一个 `ApplicationRunner` 和事件记录器。通过 `SpringApplication.addListeners` 在运行前注册监听器 | 依赖版本、能单独执行的正常启动测试、预测与实测顺序 |
| 周二 · 90 分钟 | 用闩锁控制预热何时结束。在独立任务中启动应用，等到 Runner 进入后检查事件，再释放闩锁 | 一条在预热前后分别断言状态的测试。等待设上限，结束时释放闩锁并关闭上下文 |
| 周三 · 90 分钟 | 沿下表打断点。记录日志打印、启动事件、Runner 和就绪事件分别由谁触发 | 手绘一张时序图，能指出哪个栈帧在等待、哪些事件还未发生 |
| 周四 · 90 分钟 | 将预热改成抛出可识别的异常。先预测，再断言失败事件、异常原因和就绪事件是否出现 | 正常、阻塞、失败三组测试。解释失败和仍在等待如何区分 |
| 周五 · 60 分钟 | 不看源码口述启动过程，给出两种预热策略，选一条最容易被质疑的结论复测 | 3 分钟口述提纲、一次纠错或尚未解决的问题 |
| 周末 · 180 分钟 | 在 Web 模式用随机端口重复实验。分别检查端口、简单 HTTP 路径、应用就绪状态和真实业务前置条件 | 四项观测的时间线，一份“何时允许接流量”的决策记录。若分两天完成，各写当天日报 |

**首晚只有 60 分钟时**，只完成工程、一个 Runner 和一次正常启动测试。把精细的事件采集放到第二天。时间充裕时，添加第二个 Runner，预测并验证执行顺序。

### 对照源码的断点

先保留自己的预测，跑完再看分支。以下入口已对照本地同版本源码包，实际栈和日志留待实验记录。

| 想回答的问题 | 入口或断点 | 观察项 |
| --- | --- | --- |
| 配置和容器是在什么时候准备的？ | Boot 3.5.11 的 `SpringApplication.run(String... args)`，从 `prepareEnvironment` 到 `refreshContext` | 环境、上下文类型、启动监听器列表 |
| 容器刷新完成意味着什么？ | Framework 6.2.16 的 `AbstractApplicationContext.refresh`、`finishRefresh` | 单例初始化、生命周期回调与返回位置 |
| 为什么日志和就绪信号可能不同步？ | `SpringApplication.run` 内的 `logStarted`、`listeners.started`、`callRunners`、`listeners.ready` | 记录各位置的先后和执行线程，特别看异常时走哪条路径 |
| 事件与应用可用状态是否同时变化？ | `EventPublishingRunListener.started`、`ready`、`failed` | 对比监听器回调中和回调结束后的状态。区分事件、状态与外部实际流量 |

### 预先写好的验收问题

1. 正常启动时，能否让测试断言 `ApplicationStartedEvent`、Runner 进入与退出、`ApplicationReadyEvent` 的相对顺序？
2. Runner 尚未放行时，如何证明进程仍在运行且尚未完成预热？怎样排除线程已经异常退出？
3. 预热抛错时，能否从第一处业务异常解释启动失败？测试能否在没有固定休眠、没有人工操作时稳定结束？
4. 如果渠道目录是正确路由交易的前提，而展示用图标可以稍后加载，两类预热分别如何处理？异步加载后，如何避免过早接收交易？

## 第 2 周 · 默认实现为什么消失了？

写 `ChannelDirectory` 接口、默认实现和医院定制实现。把开关定义成“是否提供默认目录”。先用 `ApplicationContextRunner` 隔离条件匹配，再通过真实应用验证自动发现。

| 配置开关 | 已提供定制实现 | 预期目录 Bean |
| --- | --- | --- |
| 未配置 | 否 | 仅默认实现 |
| 开启 | 是 | 仅定制实现 |
| 关闭 | 否 | 无 |
| 关闭 | 是 | 仅定制实现 |

对照 `AutoConfigurationImportSelector.getAutoConfigurationEntry`、`OnPropertyCondition` 和 `OnBeanCondition.getMatchOutcome`。从 `ConditionEvaluationReport` 找出条件的匹配依据。刻意把自动配置放到错误的扫描范围，比较显式加载与自动发现的结果。

## 第 3 周 · 配置明明改了，为什么超时还没变？

为渠道目录增加 `Duration` 类型的超时设置。使用配置文件与命令行分别提供值，再组合提供冲突值。补充缺省、非法格式和非正数三个用例，明确哪些由转换失败触发，哪些需要业务校验。

跟进 `ConfigDataEnvironmentPostProcessor.postProcessEnvironment`、`ConfigurationPropertiesBindingPostProcessor` 与 `Binder.bind`。用属性源、绑定对象和实际传入模拟客户端的参数三处证据排除“配置文件看起来正确”的误判。

## 第 4 周 · 为什么组件单测通过，接入方却拿不到 Bean？

把自动配置与默认实现打包，由另一个应用只通过依赖接入。消费端与组件使用独立包路径，避免扫描碰巧引入配置。对照两种测试方式。

- **显式加载测试**验证配置类本身。保留第 2 周的条件矩阵。
- **消费端测试**验证交付物。检查 JAR 内 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，移除声明后重新构建并运行消费端，再恢复声明复测。

验收时给出最短排查路径，区分依赖未引入、声明未打包、条件未匹配、业务已有实现四种情况。最后回答一个架构问题——若有十家医院要分批升级，如何兼容已有定制实现并支持单家回退？
