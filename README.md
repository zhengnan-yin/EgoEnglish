# EgoEnglish

EgoEnglish 是一个面向英语学习场景的全栈应用，围绕词汇学习、课程内容、学习记录和 AI 对话提供统一的学习入口。

> **项目定位**
>
> 本仓库是一个生产级项目的 MVP 版本，用于展示核心产品闭环、工程结构和关键技术方案。受项目保密和展示范围限制，仓库不会公开生产环境中的全部功能、业务规则、运营配置和数据。

## 目录

- [项目简介](#项目简介)
- [核心能力](#核心能力)
- [技术架构](#技术架构)
- [目录结构](#目录结构)
- [本地运行须知](#本地运行须知)
- [常用命令](#常用命令)
- [开发约定](#开发约定)
- [展示范围说明](#展示范围说明)

## 项目简介

EgoEnglish 通过 Web 端提供英语学习服务，当前公开的 MVP 版本包含以下能力：

- 用户注册、登录和个人资料管理。
- 单词库浏览、搜索、学习记录和掌握状态维护。
- 课程列表、课程学习和购买流程的基础闭环。
- 基于大模型的 AI 对话能力，并支持流式响应。
- WebSocket 实时通信能力，用于用户在线状态和实时交互场景。
- 学习数据、页面访问、用户行为、性能和前端错误的埋点采集。
- 基于 PostgreSQL 的持久化数据管理，以及 Redis、MinIO、邮件服务等基础设施接入。

项目采用前后端分离和 monorepo 管理方式，便于共享类型、配置和业务协议，也便于后续拆分服务与独立部署。

## 核心能力

### 学习端

- 首页和学习入口。
- 词库页面，支持按考试或学习标签组织词汇。
- 课程浏览、课程详情和课程学习页面。
- 学习设置和个人信息管理。

### AI 能力

- AI Chat 对话页面。
- LangChain 及 LangGraph 相关能力接入。
- DeepSeek 模型配置接入。
- 基于 BullMQ 的异步摘要任务处理。

### 业务基础设施

- JWT 鉴权和用户模块。
- Prisma ORM 与数据库迁移。
- 支付宝沙箱支付配置。
- MinIO 对象存储配置。
- Nodemailer 邮件服务配置。
- Socket.IO 实时通信。
- 内置 Tracker SDK，采集 UV、PV、事件、性能和错误数据。

## 技术架构

### 架构概览

```text
浏览器
  │
  ├─ Vue 3 + Vite Web 应用（默认端口 8080）
  │    ├─ /api/* 代理到业务服务
  │    └─ /ai/*  代理到 AI 服务
  │
  ├─ NestJS 业务服务（默认端口 3000）
  │    ├─ 用户、鉴权、词库、课程、学习、支付
  │    ├─ Socket.IO 实时通信
  │    └─ Tracker 埋点接口
  │
  ├─ NestJS AI 服务（默认端口 3001）
  │    ├─ Chat 对话
  │    ├─ Prompt 管理
  │    └─ BullMQ 摘要任务
  │
  └─ 基础设施
       ├─ PostgreSQL：业务数据和 AI 相关数据
       ├─ Redis：队列和缓存相关能力
       └─ MinIO：对象存储
```

### 技术栈

| 分层 | 技术 | 用途 |
| --- | --- | --- |
| 前端 | Vue 3、TypeScript、Vite | 构建单页 Web 应用 |
| 前端状态 | Pinia、pinia-plugin-persistedstate | 管理用户和页面状态 |
| 前端 UI | Element Plus、Tailwind CSS | 页面组件和样式体系 |
| 前端交互 | Vue Router、Axios、Socket.IO Client | 路由、HTTP 请求和实时通信 |
| 3D 与动画 | Three.js、GSAP | 登录页和首页的视觉交互 |
| 后端 | NestJS、TypeScript | 业务 API 和 AI 服务 |
| 数据访问 | Prisma 7、PostgreSQL | 数据模型、迁移和查询 |
| AI | LangChain、LangGraph、DeepSeek | 对话、Prompt 和异步处理 |
| 异步任务 | BullMQ、Redis | 摘要等后台任务队列 |
| 存储与集成 | MinIO、Nodemailer、支付宝 SDK | 文件、邮件和支付能力 |
| 监测 | `@en/tracker`、Web Vitals | UV、PV、行为、性能和错误采集 |

### 服务接口约定

- 业务服务默认使用 `http://localhost:3000/api/v1`。
- AI 服务默认使用 `http://localhost:3001/ai/v1`。
- 前端开发服务器通过 Vite proxy 转发 `/api` 和 `/ai` 请求。
- 业务服务和 AI 服务均使用 URI 版本号，默认版本为 `v1`。

## 目录结构

```text
.
├─ apps/
│  ├─ web/                 # Vue 3 Web 应用
│  └─ tracker/             # 前端埋点 SDK
├─ packages/
│  ├─ common/              # 前后端共享类型和业务协议
│  └─ config/              # 端口等共享配置
├─ server/
│  ├─ apps/server/         # 业务 API 服务
│  ├─ apps/ai/             # AI 服务
│  ├─ libs/shared/         # Prisma、鉴权、邮件、存储等共享模块
│  └─ prisma/              # Schema、迁移和种子数据
├─ package.json            # monorepo 根脚本
├─ pnpm-workspace.yaml     # pnpm workspace 配置
└─ README.md
```

## 本地运行须知

### 环境要求

- Node.js `22.18.0` 及以上，或 Node.js `24.12.0` 及以上。
- pnpm `12.16.1`。
- PostgreSQL。业务服务和 AI 相关配置均使用 PostgreSQL 连接串。
- Redis。BullMQ 摘要任务和相关缓存能力需要使用 Redis。
- MinIO。涉及文件上传或对象存储的功能需要配置 MinIO。
- DeepSeek API Key。运行 AI 对话和相关任务时需要配置。

邮件服务和支付宝沙箱属于可选集成。启用注册邮件、支付流程时，需要补充对应配置。

### 安装依赖

在仓库根目录执行：

```bash
pnpm install
```

### 配置环境变量

创建 `server/.env`，至少配置数据库连接和服务密钥。可以按下面的分组补充其他服务配置：

```dotenv
# 数据库和鉴权
DATABASE_URL="postgresql://user:password@localhost:5432/ego_english"
SECRET_KEY="replace-with-a-local-secret"

# Redis
REDIS_HOST="127.0.0.1"
REDIS_PORT="6379"

# AI
DEEPSEEK_API_KEY="replace-with-your-api-key"
DEEPSEEK_API_MODEL="deepseek-chat"
DEEPSEEK_REASONER_API_MODEL="deepseek-reasoner"
AI_DATABASE_URL="postgresql://user:password@localhost:5432/ego_english_ai"
BOCHA_SEARCH_URL=""
BOCHA_API_KEY=""

# MinIO
MINIO_ENDPOINT="127.0.0.1"
MINIO_PORT="9000"
MINIO_USE_SSL="false"
MINIO_ACCESS_KEY="minioadmin"
MINIO_SECRET_KEY="minioadmin"
MINIO_BUCKET="ego-english"
```

支付和邮件配置请根据本地联调需求补充以下变量：

```dotenv
# 支付宝沙箱
ALIPAY_APP_ID=""
ALIPAY_GATEWAY=""
ALIPAY_PUBLIC_KEY=""
ALIPAY_PRIVATE_KEY=""
ALIPAY_NOTIFY_URL=""

# 邮件服务
EMAIL_HOST=""
EMAIL_PORT=""
EMAIL_USER=""
EMAIL_PASSWORD=""
EMAIL_FROM=""
EMAIL_USE_SSL="false"
```

请勿将真实密钥、支付私钥或生产数据库连接信息提交到 Git。根目录 `.gitignore` 已忽略 `.env` 文件。

### 初始化数据库

确认 PostgreSQL 已启动，并且 `DATABASE_URL` 指向可用数据库后，在仓库根目录执行：

```bash
pnpm --dir server exec prisma migrate deploy
```

需要导入项目内置的考试词库时，可以继续执行：

```bash
pnpm --dir server exec prisma db seed
```

### 启动开发环境

可以分别启动三个服务，便于查看各自日志：

```bash
# Web，默认 http://localhost:8080
pnpm run web

# 业务 API，默认 http://localhost:3000
pnpm run server

# AI 服务，默认 http://localhost:3001
pnpm run ai
```

也可以在一个终端中同时启动三个服务：

```bash
pnpm run all
```

浏览器访问 [http://localhost:8080](http://localhost:8080)。前端请求会通过 Vite 代理转发到业务服务和 AI 服务。

### 构建前端和后端

```bash
# 构建 Web 应用并执行类型检查
pnpm --filter @en/web run build

# 构建 NestJS 服务
pnpm --dir server run build
```

## 常用命令

```bash
# Web 开发服务器
pnpm run web

# 业务 API 开发服务器
pnpm run server

# AI 服务开发服务器
pnpm run ai

# 全部服务
pnpm run all

# 后端单元测试
pnpm --dir server run test

# 后端端到端测试
pnpm --dir server run test:e2e

# 后端测试覆盖率
pnpm --dir server run test:cov

# 后端代码检查
pnpm --dir server run lint

# 构建 Tracker SDK
pnpm --filter @en/tracker run build
```

## 开发约定

- 前端代码位于 `apps/web`，页面按领域拆分在 `src/views` 和 `src/router` 下。
- 业务服务位于 `server/apps/server`，AI 服务位于 `server/apps/ai`。
- 可复用的数据库、鉴权、响应、邮件和对象存储能力放在 `server/libs/shared`。
- 前后端共享的类型和配置放在 `packages/common` 与 `packages/config`。
- 数据模型变更请同步提交 Prisma migration，并在本地执行迁移验证。
- 提交前建议完成类型检查、Lint 和相关测试。

## 展示范围说明

本项目用于展示生产级系统的 MVP 实现，公开代码覆盖核心用户路径和主要工程骨架。生产版本还包含未在本仓库完整展示的功能模块、权限策略、运营配置、数据治理、监控告警和部署细节。相关功能因保密要求和演示范围限制不会在 README 或公开仓库中全部展开。

因此，本 README 中的启动方式适用于本地开发和功能演示。生产部署仍需要根据实际环境补充密钥管理、数据库高可用、对象存储策略、队列容量、日志监控和安全配置。

## License

当前仓库未声明开源许可证。除非获得项目维护者的明确授权，请勿将代码、模型资源或业务数据用于商业分发。
