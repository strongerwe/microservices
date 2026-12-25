# 编码实验环境

[学习首页](../README.md) · [第一阶段实验](../springboot/README.md)

以下是对照 Fluxcore 得到的版本快照。新实验按需使用同一组版本，源码、断点和测试必须对应实际运行的依赖。练习仓库应能独立构建，不依赖本机另一个仓库的路径或私有构件。

## Java 与构建

| 项目 | 对齐值 | 依据 |
| --- | --- | --- |
| JDK | 25 | 根 `pom.xml` 的 `release=25` 和 Enforcer 的 `[25,26)` |
| 编译选项 | UTF-8、`parameters=true` | 根 POM |
| Maven 插件 | Compiler 3.14.1、Surefire 3.5.4、Jar 3.4.2、Enforcer 3.6.2 | 根 POM |
| Spring Boot Maven Plugin | 3.5.11 | 根 POM |
| Build Helper Maven Plugin | 3.6.1 | 根 POM，涉及附加源码目录时再用 |

核对时本机 `java -version` 与 `mvn -v` 都使用 OpenJDK 25.0.2，Maven 为 3.9.9。这是本机记录，POM 没有限定 Maven 发行版或 JDK 25 的补丁号。IDE 的项目 SDK、运行配置和 Maven 运行 JDK 也要一致。

## 应用依赖

以 `fluxcore-dependencies/pom.xml` 为准。按表中顺序导入前三个 BOM，保留其余显式版本管理。预览版后缀也要保留。

| 组件 | 版本 | Maven 构件 |
| --- | --- | --- |
| Spring Boot | 3.5.11 | `spring-boot-dependencies` |
| Spring Cloud | 2025.0.1 | `spring-cloud-dependencies` |
| Spring Cloud Alibaba | 2025.0.0.0-preview | `spring-cloud-alibaba-dependencies` |
| MyBatis-Plus | 3.5.16 | `mybatis-plus-spring-boot3-starter` |
| MySQL Connector/J | 8.0.33 | `mysql-connector-j` |
| Nimbus JOSE + JWT | 9.47 | `nimbus-jose-jwt` |
| Apache RocketMQ | 5.3.2 | `rocketmq-client`、`rocketmq-common`、`rocketmq-remoting`、`rocketmq-acl` |

**容易看错的两个版本。** Boot BOM 中的 MySQL 版本属性为 `9.6.0`，Alibaba BOM 中的 RocketMQ 版本属性为 `5.3.1`。Fluxcore 对上表相应构件另行指定版本。引入这些依赖时检查解析结果，尤其要检查四个 RocketMQ 构件是否混用版本。

源码导航可先从 Boot BOM 的 Spring Framework `6.2.16`、JUnit Jupiter `5.12.2`、Tomcat `10.1.52` 入手。它们由上游管理，不额外锁定。Fluxcore 的内部模块不作为学习前提，涉及相应机制时自己实现最小版本。

## 按阶段启用的本地服务

服务端镜像标签补充参考 Fluxcore 的 `compose.yaml`，与上面的 Java 客户端版本分开记录。第一阶段只用本地模拟实现。

| 用途 | 镜像标签 |
| --- | --- |
| 交易库 | `mysql:8.4` |
| 缓存 | `redis:7.4-alpine` |
| 注册与配置 | `nacos/nacos-server:v3.0.3-slim` |
| 消息服务 | `apache/rocketmq:5.3.2`，NameServer 和 Broker 共用 |
| 可选检索实验 | `elasticsearch:8.19.26` |

只复用版本信息。为实验单独建网络、数据卷和模拟凭据，避免连接工作环境。Dubbo、观测后端等未在指定 BOM 中直接锁定的组件，进入相应专题时再核对可用版本并记录依据。

## 引入或升级依赖时

1. 对照 Fluxcore 当前根 POM、依赖 BOM 和本页。发现变化先标明新旧值和影响的实验，保留旧实验可复现的版本信息。
2. 建立实验 POM 后，在对应模块运行 `mvn help:effective-pom` 和 `mvn dependency:tree`，分别检查最终管理配置和实际依赖。只有实际引入的构件才会出现在依赖树中。
3. 确认 IDE 挂载同版本的源码包，再跑 `mvn test`。日报仅保留关键版本、测试命令和结果，不粘贴整份本地配置。
