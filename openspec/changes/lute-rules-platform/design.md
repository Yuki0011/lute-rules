## Context

绿field 项目 `lute-rules`，面向公司内部多业务线的规则配置与执行。技术栈 **Spring Boot 4 + Kotlin + Kogito**。

**设计原则：数据在哪，处理就在哪。**

- **规则数据**（DRL、决策表、版本）在平台 → **规则的编译、发布、测试台试算**在平台。
- **业务数据**（订单、用户、交易）在业务库 → **基于业务 facts 的规则执行**在业务进程内完成，facts 不依赖平台远程算。

## Goals / Non-Goals

**Goals:**

- 模块：`core`、`web`（ui + api）、`client`（拉取规则包）、`spring-boot-starter`（业务内嵌引擎 + 本地执行）
- 平台：规则 CRUD、发布、回滚、规则包下载 API、测试台（平台内试算）
- 业务：引入 starter，同步已发布规则包，注入 `RuleEngine` 在本地 `execute(facts)`
- Gradle + Nexus + Docker Compose

**Non-Goals:**

- MVP 不做生产环境「业务 facts 发到平台远程 execute」
- 不做 Quarkus；不做 BPMN 设计器；不做 native 镜像
- 平台不连接业务库、不根据 orderId 代查业务数据

## Decisions

### 0. 数据与处理同域（核心原则）

| 数据 | 存放位置 | 处理位置 |
|------|----------|----------|
| 规则定义、版本 | 平台 PostgreSQL | 平台（编译、发布、测试台） |
| 业务主数据 | 各业务库 | 各业务服务 |
| 单次请求的 facts | 业务内存 | **业务进程内** Kogito 执行 |
| 规则执行结果写回 | 业务库 | 业务服务 |

### 1. 运行时：Spring Boot 4 + Kotlin + Kogito

- **平台 `web-api`**：管理规则、发布、提供规则包下载；测试台使用 `core` 做试算。
- **业务 `starter`**：依赖 `core` + Kogito Spring Boot，加载本地下载/缓存的规则包并执行。

### 2. 模块划分

```
lute-rules/
├── lute-rules-core/                 # 规则包模型、Kogito 加载/编译/执行（平台与业务共用）
├── lute-rules-client/               # 从 Nexus 拉规则包（可选 HTTP 拉取作备用）
├── lute-rules-spring-boot-starter/  # 业务：同步规则包 + 注册 RuleEngine（本地执行）
├── lute-rules-web/
│   ├── lute-rules-web-ui/
│   └── lute-rules-web-api/          # 平台：管理 API + 规则包 API + 测试台 API
├── settings.gradle.kts
└── build.gradle.kts
```

### 3. 业务系统集成：本地执行 + 从 Nexus 获取规则包

- **选择（MVP）**：业务 **不连接** 平台 PostgreSQL，也 **不依赖** 平台 HTTP 拉规则作为唯一通道；发布时将 **已发布规则包** 以 Maven 构件形式 **deploy 到公司 Nexus**，业务通过已有 **Nexus 仓库** 拉取。
- **业务配置示例**：
  ```yaml
  lute:
    rules:
      repository-url: https://nexus.company/repository/rules-releases/
      packages:
        - coordinate: com.lute.rules.pkg:order-discount:1.0.+
  ```
- **starter 行为**：启动 + 定时检查 Nexus `maven-metadata.xml` / 坐标版本变化 → 下载规则包（zip 或 jar 内 resources）→ 热加载 `RuleEngine`。
- **理由**：业务侧零新增数据库；复用现有 Nexus 与依赖治理；平台宕机时业务仍可用本地已缓存规则包。
- **备选**：平台 HTTP `GET .../package` —— 可作为补充或内网调试，**非业务主路径**。

**重要澄清：**

| 组件 | 是否连平台 DB |
|------|----------------|
| 规则平台 `web-api` | ✅ 连（仅存规则、做 UI） |
| 业务订单/风控等服务 | ❌ **绝不连** |
| 业务服务 | ✅ 只连 **自己的业务库** + **Nexus**（拉规则包） |

### 4. 发布与分发（平台 → Nexus → 业务）

```
UI 点发布
   ▼
平台：编译校验 → 写 PostgreSQL（治理、审计、回滚）
   ▼
平台：组装 rule-pack 构件
   coordinate: com.lute.rules.pkg:{ruleKey}:{version}
   内容: DRL / 决策表 / kmodule 等
   ▼
mvn publish → 公司 Nexus（rules-releases 仓库）
   ▼
业务 starter：从 Nexus 解析/下载 → 本地 Kogito 加载
```

**“通知业务更新”**：不单独推送到业务 DB；通过 **Nexus 上出现新版本** + 业务 **轮询 metadata**（或 CI 触发业务滚动发布 pin 新版本）。

| 方式 | 说明 |
|------|------|
| MVP 轮询 | starter 每 N 秒读 Nexus metadata，版本变大则拉新包 |
| 固定版本 | 业务 `build.gradle.kts` 写死 `1.0.5`，发版随应用发布（最稳） |
| Phase 2 | 平台发布后发 MQ / Webhook，业务收到后再 refresh（可选加速） |

### 5. 平台对外 API 边界

- **提供**：规则管理、发布（触发 Nexus deploy）、回滚、测试台 `test-execute`
- **可选**：`GET .../package` 供运维/调试，**不是**业务生产主路径
- **不提供**：生产远程 execute；**不要求**业务访问平台数据库

### 6. 规则存储、部署、构建

- **PostgreSQL**：仅 **平台** 用于编辑期与发布治理（业务不连）。
- **Nexus**：`core` / `starter` **Java 库** + **`com.lute.rules.pkg:*` 规则包构件**。
- Docker Compose 部署平台；Gradle + `maven-publish`。

## Risks / Trade-offs

| 风险 | 缓解 |
|------|------|
| 各业务进程嵌入 Kogito，依赖与内存 | 统一 BOM；starter 对齐版本；文档约定资源 |
| 规则包同步延迟 | Nexus metadata 轮询；或业务 pin 版本随应用发版 |
| Nexus 与平台 DB 双写一致性 | 发布事务：DB 成功后再 deploy Nexus；失败则回滚发布状态 |
| 多业务规则版本不一致 | 规则包带 version；业务日志打印当前 version |
| 平台与业务 core 版本漂移 | 同仓库同版本发布 client/core/starter |

## Migration Plan

1. Gradle 多模块 + Nexus。
2. `core` + 平台 `web-api`（管理 + 规则包下载 + 测试台）。
3. `web-ui` 闭环。
4. `starter`：同步规则包 + 本地 `RuleEngine` + 示例业务项目。
5. docker-compose + README（强调本地执行）。

## Open Questions

- 规则包构件格式：zip vs jar（resources 内 DRL）
- Nexus 仓库划分：`rules-releases` 专用 vs 复用 maven-releases
- Kogito + Spring Boot 4 BOM 版本（实现 spike）
- 鉴权、多租户 `projectId`、决策表 Excel
