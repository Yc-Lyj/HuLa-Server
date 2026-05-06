# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HuLa-Server is a microservices-based instant messaging backend built on **Spring Cloud 2024**, **Spring Boot 3.x**, **Netty**, **MyBatis-Plus**, and **RocketMQ**. It is split into two top-level Maven multi-module projects:

- **`luohuo-util/`** — shared library starters and utilities (must be built first; published to local Maven repo)
- **`luohuo-cloud/`** — the actual microservices (depends on `luohuo-util`)

Both use Java 17 (compiler source/target) with Spring Boot 3.x. The project version is `3.0.6`.

## Build Commands

### Build `luohuo-util` (always first)
```bash
cd luohuo-util
mvn clean install -Dmaven.javadoc.skip=true -Dgpg.skip=true -Dmaven.source.skip=true -DskipTests=true -f pom.xml
```

### Build `luohuo-cloud`
```bash
cd luohuo-cloud
mvn clean install -Dmaven.javadoc.skip=true -Dgpg.skip=true -Dmaven.source.skip=true -DskipTests=true -f pom.xml
```

### Build a single service (e.g., luohuo-im)
```bash
cd luohuo-cloud
mvn clean install -pl luohuo-im -am -DskipTests
```

### Run tests for a specific module
```bash
mvn test -pl luohuo-cloud/luohuo-im/luohuo-im-server
```

### Update all module versions at once
```bash
mvn versions:set -DnewVersion="3.0.6" -DskipTests -DgenerateBackupPoms=false -f luohuo-util/pom.xml
mvn versions:set -DnewVersion="3.0.6" -DskipTests -DgenerateBackupPoms=false -f luohuo-cloud/pom.xml
```

## Infrastructure Prerequisites

All services register with **Nacos** (default: `127.0.0.1:8848`, web port `8080`) and pull their configuration from it. You also need **MySQL**, **Redis**, and **RocketMQ** running before starting any service.

One-command Docker Compose setup is in `docs/install/docker/docker-compose.yml`. After starting:
1. Import `docs/install/mysql-schema.sql` into MySQL (required for Nacos to start)
2. Import `docs/install/sql/luohuo_dev.sql` and `docs/install/sql/luohuo_im_01.sql` into MySQL

Local dev settings are in `luohuo-cloud/src/main/filters/config-dev.properties`. Edit `nacos.ip`, `nacos.local-ip`, and database credentials there before building.

## Architecture

### Service Modules (`luohuo-cloud/`)

| Module | Description | Spring Boot App |
|---|---|---|
| `luohuo-gateway` | API gateway, WebFlux, JWT auth, SA-Token, XSS filter | `GatewayServerApplication` |
| `luohuo-oauth` | Authentication: password/SMS/email/QR code login, token issuance | `OauthServerApplication` |
| `luohuo-im` | IM business logic: messages, groups, friends, feed/moments | `ImServerApplication` |
| `luohuo-ws` | WebSocket server (Netty + WebFlux), session/connection management, WS push, WebRTC | `WsServerApplication` |
| `luohuo-base` | Multi-tenant management, org structure, RBAC | `BaseServerApplication` |
| `luohuo-system` | Admin/backend: config, user management, stats, content audit | — |
| `luohuo-ai` | Multi-modal AI: chat, text-to-image, TTS, text-to-video; 20+ platform integrations | `AiServerApplication` |
| `luohuo-support` | Spring Boot Admin monitor | `MonitorServerApplication` |
| `luohuo-generator` | Code generator | `GeneratorServerApplication` |
| `luohuo-public` | Shared SDK configs pulled by other services | — |

### Within each service module

Each service follows a layered sub-module pattern:
- `*-entity` — domain objects, DTOs, enums
- `*-biz` — business logic, mappers, services, caches, MQ consumers
- `*-controller` — REST controllers
- `*-server` — Spring Boot entry point with `bootstrap.yml`
- `*-facade/` — inter-service API contracts:
  - `*-api` — interface definitions (Feign client interfaces)
  - `*-cloud-impl` — Feign implementations for microservice mode
  - `*-boot-impl` — local implementations for standalone/monolith mode

### Utility Modules (`luohuo-util/`)

Key starters consumed by cloud services:
- `luohuo-cache-starter` — Redis cache abstraction
- `luohuo-mq-starter` — RocketMQ integration
- `luohuo-xss-starter` — XSS filter
- `luohuo-cloud-starter` — Feign + Nacos bootstrap
- `luohuo-databases` — MyBatis-Plus + dynamic datasource (multi-tenant sharding)
- `luohuo-log-starter` — operation log
- `luohuo-uid` — distributed ID generation
- `luohuo-tenant` — multi-tenant support

### Message Delivery Flow

1. Client → Gateway (`luohuo-gateway`, port `18760`) → IM service
2. IM persists message → calls `PushService` → queries routing table for target user's WS node
3. IM publishes to per-node RocketMQ topic: `PUSH_TOPIC_{nodeId}`
4. Target WS node's `PushConsumer` receives message → looks up local `SessionManager` → pushes to device via WebSocket
5. Client sends ACK → message marked delivered

### Configuration

Every service's `bootstrap.yml` pulls shared configs from Nacos at startup:
- `common.yml` — shared application config
- `redis.yml` — Redis connection
- `mysql.yml` (or `oracle.yml`/`sqlserver.yml`) — database (controlled by `database.type` in filter properties)
- `rocketmq.yml` — MQ connection

Nacos namespace for dev: `bfa0d426-e281-4da0-b830-c3962ed883d1`. The Nacos config ZIP for import is at `docs/install/nacos/nacos_config.zip`.

### AI Module (`luohuo-ai`)

`AiModelFactory` / `AiModelFactoryImpl` dynamically instantiates platform-specific model clients. The four model interfaces are `ChatModel`, `ImageModel`, `AudioModel`, `VideoModel`. Image/audio/video generation is async with task-status polling. TinyFlow workflow engine is integrated for complex AI pipelines.

### Key Design Patterns

- **Frequency control**: `AbstractFrequencyControlService` with token-bucket and sliding-window implementations in `luohuo-im-biz`
- **Cursor-based pagination**: `CursorUtils` in `luohuo-im-biz`
- **Cache abstraction**: `AbstractLocalCache` (local) and `AbstractRedisStringCache` (Redis) in `luohuo-im-biz`
- **WS node identity**: Each WS node has a unique `luohuo.node-id` injected via `NodeIdEnvironmentProcessor`; message routing uses per-node RocketMQ CLUSTERING topics to avoid message storms
