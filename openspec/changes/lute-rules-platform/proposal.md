## Why

公司内部需要可治理的规则配置能力，且遵循 **数据在哪、处理就在哪**：业务数据与规则计算留在业务系统，规则定义与发布集中在平台。避免 KIE 过重方案，统一 **Spring Boot 4 + Kotlin + Kogito**。

## What Changes

- 新建 **Gradle（Kotlin DSL）** 多模块 `lute-rules`，发布至 Nexus
- **lute-rules-core**：Kogito 封装（加载、编译、执行），平台与业务 **共用**
- **lute-rules-web**：Vue3 + NaiveUI；Spring Boot 4 后端（规则管理、发布、**规则包下载**、测试台试算）
- **lute-rules-client**：从 **Nexus** 拉取已发布规则包构件（业务不连平台库）
- **lute-rules-spring-boot-starter**：业务内嵌引擎、同步规则包、**本地 `RuleEngine` 执行**
- **不采用**生产环境远程 execute；**不采用** Quarkus
- Docker 部署平台；业务系统仍用 Spring Boot + starter

## Capabilities

### New Capabilities

- `rule-runtime`: 规则包模型、Kogito 加载/编译/执行（core）
- `rule-publish`: 版本生命周期、发布/回滚、**发布规则包至 Nexus**
- `rule-test-api`: 平台测试台试算 API（仅 UI/运维，非业务生产）
- `rule-admin-ui`: 管理界面（低代码 + DRL + 测试台）
- `spring-platform`: 平台 Spring Boot 应用（管理 + 分发 + 试算）
- `client-sdk`: 规则包拉取 client + 业务侧 starter（本地执行）

### Modified Capabilities

- `rule-execute-api`: 由「业务远程 execute」改为「仅平台测试台试算」——见该 spec 的 MODIFIED/REMOVED

### Removed Capabilities

- `quarkus-extension`: 不使用 Quarkus

## Impact

- 业务 JVM 引入 Kogito（通过 starter），需统一 BOM
- 平台 PostgreSQL **仅平台连接**；业务 **不连** 平台库
- Nexus：发布 `core` / `client` / `starter` **以及** `com.lute.rules.pkg:*` 规则包；业务从 Nexus 取规则
