# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此仓库中工作时提供指引。

## 项目概览

HuLa-Server 是基于 **Spring Cloud 2024**、**Spring Boot 3.x**、**Netty**、**MyBatis-Plus** 和 **RocketMQ** 构建的微服务即时通讯后端，拆分为两个顶层 Maven 多模块项目：

- **`luohuo-util/`** — 公共库、各类 starter 和工具类（必须先构建，安装到本地 Maven 仓库）
- **`luohuo-cloud/`** — 实际微服务（依赖 `luohuo-util`）

两者均使用 Java 17（compiler source/target），项目版本 `3.0.6`。

## 构建命令

### 第一步：构建 `luohuo-util`（必须先于 cloud）
```bash
cd luohuo-util
mvn clean install -Dmaven.javadoc.skip=true -Dgpg.skip=true -Dmaven.source.skip=true -DskipTests=true -f pom.xml
```

### 第二步：构建 `luohuo-cloud`
```bash
cd luohuo-cloud
mvn clean install -Dmaven.javadoc.skip=true -Dgpg.skip=true -Dmaven.source.skip=true -DskipTests=true -f pom.xml
```

### 只构建单个服务（以 luohuo-im 为例）
```bash
cd luohuo-cloud
mvn clean install -pl luohuo-im -am -DskipTests
```

### 运行指定模块的测试
```bash
mvn test -pl luohuo-cloud/luohuo-im/luohuo-im-server
```

### 统一升级所有模块版本号
```bash
mvn versions:set -DnewVersion="3.0.6" -DskipTests -DgenerateBackupPoms=false -f luohuo-util/pom.xml
mvn versions:set -DnewVersion="3.0.6" -DskipTests -DgenerateBackupPoms=false -f luohuo-cloud/pom.xml
```

## 基础设施前置条件

所有服务启动时都需向 **Nacos**（默认 `127.0.0.1:8848`，web 端口 `8080`）注册并从中拉取配置，同时依赖 **MySQL**、**Redis**、**RocketMQ**。

一键 Docker Compose 启动脚本在 `docs/install/docker/docker-compose.yml`。启动后还需：
1. 导入 `docs/install/mysql-schema.sql` 到 MySQL（Nacos 启动依赖此库）
2. 导入 `docs/install/sql/luohuo_dev.sql` 和 `docs/install/sql/luohuo_im_01.sql`
3. 导入 Nacos 命名空间配置：`docs/install/nacos/nacos_config.zip`

本地开发环境配置在 `luohuo-cloud/src/main/filters/config-dev.properties`，构建前需修改 `nacos.ip`、`nacos.local-ip` 及数据库连接信息。

## 架构说明

### 服务模块（`luohuo-cloud/`）

| 模块 | 职责 | 启动类 |
|---|---|---|
| `luohuo-gateway` | API 网关，WebFlux，JWT 鉴权，SA-Token，XSS 过滤 | `GatewayServerApplication` |
| `luohuo-oauth` | 认证服务：账号/短信/邮箱/扫码登录，Token 颁发 | `OauthServerApplication` |
| `luohuo-im` | IM 核心：消息、群组、好友、朋友圈 | `ImServerApplication` |
| `luohuo-ws` | WebSocket 服务（Netty + WebFlux），连接管理，消息推送，WebRTC | `WsServerApplication` |
| `luohuo-base` | 多租户管理，组织架构，RBAC 权限 | `BaseServerApplication` |
| `luohuo-system` | 后台管理：系统配置，用户管理，统计，内容审计 | — |
| `luohuo-ai` | 多模态 AI：对话/文生图/TTS/文生视频，集成 20+ 平台 | `AiServerApplication` |
| `luohuo-support` | Spring Boot Admin 监控 | `MonitorServerApplication` |
| `luohuo-generator` | 代码生成器 | `GeneratorServerApplication` |
| `luohuo-public` | 被其他服务引用的公共 SDK 配置 | — |

### 每个服务内部的子模块分层规律

每个服务都遵循统一的子模块拆分：
- `*-entity` — 实体类、DTO、枚举
- `*-biz` — 业务逻辑、Mapper、Service、缓存、MQ 消费者
- `*-controller` — REST 控制器
- `*-server` — Spring Boot 启动入口，含 `bootstrap.yml`
- `*-facade/` — 服务间接口契约：
  - `*-api` — Feign 接口定义
  - `*-cloud-impl` — 微服务模式下的 Feign 实现
  - `*-boot-impl` — 单体模式下的本地实现

### 公共工具模块（`luohuo-util/`）

云服务依赖的核心 starter：
- `luohuo-cache-starter` — Redis 缓存抽象
- `luohuo-mq-starter` — RocketMQ 集成
- `luohuo-xss-starter` — XSS 过滤
- `luohuo-cloud-starter` — Feign + Nacos 注册发现
- `luohuo-databases` — MyBatis-Plus + 动态数据源（多租户分库）
- `luohuo-log-starter` — 操作日志
- `luohuo-uid` — 分布式 ID 生成
- `luohuo-tenant` — 多租户支持

### 消息推送流程

1. 客户端 → 网关（`luohuo-gateway`，端口 `18760`）→ IM 服务
2. IM 持久化消息 → 调用 `PushService` → 查路由表获取目标用户所在 WS 节点
3. IM 向目标节点专属 RocketMQ Topic 发消息：`PUSH_TOPIC_{nodeId}`
4. 目标 WS 节点的 `PushConsumer` 消费消息 → 查本地 `SessionManager` → 推送至客户端 WebSocket
5. 客户端返回 ACK → 消息标记为已送达

### Nacos 配置加载

每个服务的 `bootstrap.yml` 启动时从 Nacos 拉取共享配置：
- `common.yml` — 通用应用配置
- `redis.yml` — Redis 连接
- `mysql.yml`（或 `oracle.yml`/`sqlserver.yml`）— 数据库（由 filter 配置文件中的 `database.type` 控制）
- `rocketmq.yml` — MQ 连接

开发命名空间：`bfa0d426-e281-4da0-b830-c3962ed883d1`。

### AI 模块（`luohuo-ai`）

`AiModelFactory` / `AiModelFactoryImpl` 动态创建各平台的模型客户端，统一抽象为四个接口：`ChatModel`、`ImageModel`、`AudioModel`、`VideoModel`。图片/音频/视频生成均为异步任务，通过状态轮询获取结果。集成 TinyFlow 工作流引擎用于编排复杂 AI 业务场景。

### 关键设计模式

- **频率控制**：`AbstractFrequencyControlService`，在 `luohuo-im-biz` 中提供令牌桶和滑动窗口两种实现
- **游标分页**：`CursorUtils`（`luohuo-im-biz`）
- **缓存抽象**：`AbstractLocalCache`（本地）和 `AbstractRedisStringCache`（Redis），位于 `luohuo-im-biz`
- **WS 节点身份**：每个 WS 节点通过 `NodeIdEnvironmentProcessor` 注入唯一 `luohuo.node-id`，消息路由使用 CLUSTERING 模式的节点专属 Topic，避免消息风暴
