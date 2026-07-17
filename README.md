## Polar: 智能时代的计费平台

将使用量转化为收入。Polar 是新一代智能软件的金融层，专为需要对 token、agent 和计算资源收费的 AI 初创公司打造，无需从零构建计费基础设施。

- **半天内上线任何定价模式**：使用量计费、订阅、席位、积分、试用和折扣，可任意组合。
- **计量关键指标**：精确到事件级别的 token、API 调用、agent 运行、GPU 秒数和存储计费。
- **高转化率的结账流程**、实时指标，全球税务自动处理。
- **我们作为收款方**，处理账单样板（收据、客户账户、催款）和头疼问题（销售税、增值税）。

### 专为 AI 工作负载打造

- **AI 补全**：用计量 token 计费包装任何模型，每次调用都计费。
- **自主 Agent**：按运行次数收费，支持步骤级粒度，重试不会重复计费。
- **GPU & 计算**：按秒计量微调、托管推理和训练运行。

## 项目架构

```
polar-web/
├── server/                    # Python/FastAPI 后端
│   ├── polar/                 # 核心业务模块
│   │   ├── auth/              # 认证与授权
│   │   ├── product/           # 产品管理
│   │   ├── subscription/      # 订阅管理
│   │   ├── checkout/          # 结账流程
│   │   ├── customer/          # 客户管理
│   │   ├── compass/           # 数据分析仪表盘
│   │   ├── benefit/           # 福利/权益管理
│   │   ├── discount/          # 折扣管理
│   │   ├── payout/            # 付款管理
│   │   └── ...                # 其他模块
│   ├── models/                # SQLAlchemy 数据库模型
│   ├── migrations/            # Alembic 数据库迁移
│   └── emails/                # 邮件模板
├── clients/                   # Turborepo + pnpm 前端
│   ├── apps/
│   │   ├── web/               # Next.js 网页应用
│   │   ├── app/               # Expo/React Native 移动应用
│   │   └── orbit/             # Orbit 设计系统展示
│   └── packages/
│       ├── ui/                # 共享 UI 组件
│       ├── client/            # 生成的 API 客户端
│       ├── orbit/             # 设计系统
│       └── checkout/          # 结账包
├── dev/                       # 开发脚本和工具
├── docs/                      # 用户/开发者文档 (Mintlify)
├── sdk/                       # SDK 和代码生成器
└── infra/                     # 基础设施配置
```

## 技术栈

### 后端

| 组件 | 技术 |
|------|------|
| 语言 | Python 3.14 |
| 框架 | FastAPI |
| 数据库 | PostgreSQL |
| 缓存/队列 | Redis |
| 对象存储 | S3 / MinIO |
| ORM | SQLAlchemy |
| 任务队列 | Dramatiq |
| 迁移 | Alembic |
| 依赖管理 | uv |

### 前端

| 组件 | 技术 |
|------|------|
| 框架 | Next.js 15 |
| 语言 | TypeScript |
| 样式 | Orbit Design System + Tailwind CSS |
| 状态管理 | Zustand |
| 数据获取 | TanStack Query |
| 构建工具 | Turborepo |
| 包管理 | pnpm |

### 集成服务

- **Stripe**：支付和订阅处理
- **GitHub**：认证和仓库功能
- **Slack**：工作区集成和通知
- **Sentry**：错误追踪

## 核心模块

### 后端模块

| 模块 | 功能描述 |
|------|----------|
| `auth` | 用户认证、OAuth2、SSO、双因素认证 |
| `product` | 产品创建、定价、媒体管理 |
| `subscription` | 订阅创建、管理、计费周期 |
| `checkout` | 结账流程、支付处理 |
| `customer` | 客户管理、客户门户 |
| `compass` | 数据分析、AI 助手、指标检测 |
| `benefit` | 福利权益管理（许可证、积分等） |
| `discount` | 折扣代码创建和管理 |
| `payout` | 付款账户、付款处理 |
| `wallet` | 钱包、积分余额管理 |
| `webhook` | Webhook 端点和事件分发 |
| `tax` | 税务计算和验证 |

### 前端页面

#### 公共页面
- 首页 / 登录 / 注册
- 定价页面
- 功能介绍页面
- 博客

#### 仪表盘页面
- 组织概览
- 产品管理（创建、编辑、定价）
- 订阅管理
- 销售分析
- 财务报告
- 客户管理
- 福利权益管理
- 设置（成员、账单、SSO、Webhook）

#### 客户门户
- 订单历史
- 订阅管理
- 钱包余额
- 使用量查看

#### 结账页面
- 产品结账
- 发票支付
- 折扣码应用

## API 接口

### 核心接口端点

| 端点 | 功能 |
|------|------|
| `/v1/users` | 用户管理 |
| `/v1/organizations` | 组织管理 |
| `/v1/products` | 产品 CRUD |
| `/v1/subscriptions` | 订阅管理 |
| `/v1/customers` | 客户管理 |
| `/v1/orders` | 订单管理 |
| `/v1/checkouts` | 结账流程 |
| `/v1/benefits` | 福利权益 |
| `/v1/discounts` | 折扣管理 |
| `/v1/payouts` | 付款管理 |
| `/v1/wallets` | 钱包管理 |
| `/v1/webhooks` | Webhook 配置 |
| `/v1/compass` | 数据分析 |
| `/v1/auth` | 认证接口 |
| `/v1/oauth2` | OAuth2 接口 |

### 集成接口

| 端点 | 功能 |
|------|------|
| `/v1/integrations/stripe` | Stripe Webhook |
| `/v1/integrations/github` | GitHub 集成 |
| `/v1/integrations/slack` | Slack 集成 |

### 客户门户接口

| 端点 | 功能 |
|------|------|
| `/v1/customer-portal/*` | 客户自助服务 |
| `/v1/customer-sessions` | 客户会话 |
| `/v1/seats` | 席位管理 |

## 快速开始

### 环境要求

- Docker（运行 PostgreSQL、Redis、MinIO）
- uv（Python 依赖管理）
- pnpm（JavaScript 依赖管理）
- Node.js（前端运行环境）

### 使用 dev 工具一键启动

```bash
# 安装 dev 命令（首次运行）
./dev/cli/install

# 设置并启动整个环境
dev up

# 可选：创建测试组织
dev seed --new-org <组织名称>
```

`dev up` 命令将：
- 安装缺失的依赖（Homebrew、Docker、uv、pnpm、Node.js）
- 生成环境文件并启动基础设施（PostgreSQL、Redis、MinIO）
- 安装 Python 和 JS 依赖，构建包
- 引导完成 GitHub App 和 Stripe 设置
- 运行数据库迁移，构建邮件模板和后台管理

启动后服务：

```bash
dev api              # 启动后端 API 服务器 (http://127.0.0.1:8000)
dev worker           # 启动后台任务 worker
dev web              # 启动前端 Next.js 开发服务器 (http://127.0.0.1:3000)
dev stripe           # 启动 Stripe webhook 监听器
```

### 手动启动

#### 后端

```bash
cd server

# 启动基础设施容器
docker compose up -d

# 安装 Python 依赖
uv sync

# 构建邮件模板
uv run task emails

# 应用数据库迁移
uv run task db_migrate

# 启动 API 服务器
uv run task api

# 在另一个终端启动 worker
uv run task worker
```

#### 前端

```bash
cd clients

# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
```

### 环境变量配置

运行以下命令自动生成环境文件：

```bash
./dev/setup-environment
```

如需配置 GitHub App 登录：

```bash
./dev/setup-environment --setup-github-app --backend-external-url https://yourdomain.ngrok.dev
```

如需配置 Stripe 支付，在 `~/.config/polar/secrets.env` 中添加：

```
POLAR_STRIPE_SECRET_KEY=sk_test_...
POLAR_STRIPE_PUBLISHABLE_KEY=pk_test_...
POLAR_STRIPE_WEBHOOK_SECRET=whsec_...
POLAR_STRIPE_CONNECT_WEBHOOK_SECRET=whsec_...
```

## 开发指南

### 代码规范

- **后端**：使用 `uv run task lint` 进行代码检查，`uv run task lint_types` 进行类型检查
- **前端**：使用 `pnpm lint` 进行代码检查，`pnpm typecheck` 进行类型检查

### 数据库迁移

```bash
# 生成迁移
uv run alembic revision --autogenerate -m "描述"

# 应用迁移
uv run alembic upgrade head
```

### API 客户端生成

修改后端 API 后，在 `clients/packages/client` 目录运行：

```bash
pnpm run generate
```

### 测试

```bash
# 后端测试
uv run task test

# 前端测试
pnpm test
```

## Docker 开发环境

对于完全容器化的开发环境，支持热重载：

```bash
# 启动所有服务
dev docker up

# 后台模式
dev docker up -d

# 查看日志
dev docker logs

# 停止服务
dev docker down
```

## 首次登录

1. 访问登录页面
2. 输入邮箱地址（使用 `admin@polar.sh` 作为测试管理员）
3. 点击登录按钮
4. 查看 API 服务器终端获取 OTP 验证码
5. 输入验证码完成登录

## 贡献

欢迎贡献代码！请阅读 [DEVELOPMENT.md](./DEVELOPMENT.md) 了解开发环境配置。

## 许可证

[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)