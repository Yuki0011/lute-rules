## 1. 工程骨架

- [ ] 1.1 创建 Gradle 多模块工程：`settings.gradle.kts`、root `build.gradle.kts`、子模块（core、client、spring-boot-starter、web-ui、web-api）
- [ ] 1.2 配置 Kotlin、Spring Boot 4、Kogito BOM、`maven-publish` 与 Nexus
- [ ] 1.3 添加 CI（`./gradlew build test publish`）

## 2. lute-rules-core

- [ ] 2.1 定义规则包模型（ruleKey、version、contentType、content）
- [ ] 2.2 实现 Kogito 加载、编译校验、执行服务（供平台试算与业务本地执行共用）
- [ ] 2.3 单元测试（有效/无效 DRL）

## 3. lute-rules-web-api（平台）

- [ ] 3.1 初始化 Spring Boot 4 + PostgreSQL + 迁移
- [ ] 3.2 规则 CRUD、草稿、发布、回滚 API
- [ ] 3.3 发布流程：组装 rule-pack 并 deploy 至 Nexus（`com.lute.rules.pkg:{key}:{version}`）
- [ ] 3.3b 可选：规则包下载 API（`GET .../package`，仅供调试）
- [ ] 3.4 测试台 API（`test-execute`，仅 UI 试算）
- [ ] 3.5 Actuator、OpenAPI、鉴权占位
- [ ] 3.6 集成测试（Testcontainers）

## 4. lute-rules-web-ui

- [ ] 4.1 Vite + Vue3 + NaiveUI + API 客户端
- [ ] 4.2 规则列表、搜索、详情
- [ ] 4.3 DRL 编辑器与编译错误展示
- [ ] 4.4 低代码条件向导 MVP
- [ ] 4.5 测试台（JSON facts → 调平台 test-execute）
- [ ] 4.6 发布与回滚 UI

## 5. lute-rules-client 与 spring-boot-starter（业务本地执行）

- [ ] 5.1 实现从 Nexus 拉取规则包的 client（坐标、metadata 轮询）
- [ ] 5.2 starter：Nexus 同步（启动 + 定时检查新版本）、本地 RuleEngine Bean
- [ ] 5.3 starter 集成 `core` + Kogito Spring Boot
- [ ] 5.4 示例业务项目：订单 facts 本地 `ruleEngine.execute` 后写库

## 6. 部署与文档

- [ ] 6.1 Dockerfile + docker-compose（平台 + PostgreSQL）
- [ ] 6.2 README：原则说明、starter 配置、本地执行示例、规则包 API
- [ ] 6.3 端到端：平台发布 → 业务同步 → 本地执行（facts 不出业务进程）
