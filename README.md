# Anything AI Proxy

一个功能完善的 Anything AI 反向代理服务，提供与 Anthropic Messages API 完全兼容的接口。支持多账号池化管理、智能负载均衡、Outlook 批量自动登录、Token 用量追踪与成本估算等企业级特性。

---

## 目录

- [功能特性](#功能特性)
- [架构概览](#架构概览)
- [快速开始](#快速开始)
- [环境变量](#环境变量)
- [API 参考](#api-参考)
- [模型支持](#模型支持)
- [管理后台](#管理后台)
- [数据库](#数据库)
- [Redis（可选）](#redis可选)
- [部署](#部署)
- [项目结构](#项目结构)
- [开发与测试](#开发与测试)
- [许可证](#许可证)
- [免责声明](#免责声明)

---

## 功能特性

| 分类 | 特性 |
|------|------|
| **API 兼容** | 完全兼容 Anthropic Messages API，可直接对接 Anthropic SDK / Claude Code |
| **多账号管理** | 账号池化、智能轮询、故障自动跳过、配额感知选择 |
| **流式响应** | 支持 SSE 流式输出，兼容 `stream: true` |
| **Extended Thinking** | 支持 `thinking` 参数，返回模型思考过程 |
| **Tool Use** | 支持 Anthropic 格式的 `tools` / `tool_choice` 参数 |
| **会话绑定** | 同一 session 自动绑定同一账号，保证上下文一致 |
| **Token 计量** | 基于 tiktoken 精确统计输入/输出 Token，支持 Prompt Cache 估算 |
| **成本估算** | 内置各模型官方定价，实时计算请求费用 |
| **API Key 管理** | 支持创建多个 API Key，独立权限控制 |
| **Outlook 批量登录** | 通过 Microsoft Graph API 读取 Magic Link 邮件，全自动获取 Token |
| **余额检查** | 自动查询账号信用余额，配额耗尽时自动跳过 |
| **Token 自动刷新** | 自动维护 access_token 有效性 |
| **数据持久化** | 支持 SQLite（开箱即用）和 PostgreSQL（生产推荐） |
| **Redis 缓存** | 可选 Redis 支持会话状态共享，适合多进程部署 |
| **Web 管理后台** | 可视化管理账号、查看用量统计、监控请求日志 |

---

## 架构概览

```
客户端 (Anthropic SDK / Claude Code / curl)
        │
        ▼
┌───────────────────────────────────┐
│       Anything AI Proxy           │
│   FastAPI + Uvicorn (:3000)       │
│                                   │
│  ┌─────────┐    ┌──────────────┐  │
│  │ /v1/    │    │ /admin/      │  │
│  │ messages │    │ 管理后台      │  │
│  │ models   │    │ 账号管理      │  │
│  │ health   │    │ 用量统计      │  │
│  └────┬────┘    └──────────────┘  │
│       │                           │
│  ┌────▼─────────────────────┐     │
│  │     Account Pool         │     │
│  │  轮询 · 故障检测 · 配额感知  │     │
│  └────┬─────────────────────┘     │
│       │                           │
│  ┌────▼─────────────────────┐     │
│  │   AnythingClient         │     │
│  │  GraphQL + WebSocket     │     │
│  └────┬─────────────────────┘     │
└───────┼───────────────────────────┘
        │
        ▼
   Anything AI API
  (GraphQL + Subscriptions)
```

---

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

> **Python 版本要求**: Python 3.10+

### 2. 配置环境变量

```bash
cp .env.example .env
# 编辑 .env，填入必需的凭证
```

### 3. 获取 Anything AI 凭证

1. 登录 [Anything.com](https://www.anything.com)
2. 打开浏览器开发者工具（**F12**）
3. 切换到 **Network** 标签，刷新页面
4. 找到任意发往 `/api/graphql` 的请求
5. 从请求头复制 `Authorization` 的值 → 填入 `ACCESS_TOKEN`
6. 切换到 **Application → Cookies**，找到 `qid`（或 `refresh_token`）→ 填入 `REFRESH_TOKEN`
7. 在页面 URL 或 GraphQL 响应中找到 `projectGroupId` → 填入 `PROJECT_GROUP_ID`

### 4. 启动服务

```bash
python main.py
```

服务将在 `http://localhost:3000` 启动。

- API 端点: `http://localhost:3000/v1/messages`
- 管理后台: `http://localhost:3000/admin/`
- 健康检查: `http://localhost:3000/health`

---

## 环境变量

| 变量名 | 必填 | 默认值 | 说明 |
|--------|------|--------|------|
| `ACCESS_TOKEN` | 首次运行时需要 | - | Anything AI 访问令牌 |
| `REFRESH_TOKEN` | 首次运行时需要 | - | Anything AI 刷新令牌 |
| `PROJECT_GROUP_ID` | 首次运行时需要 | - | 项目组 ID |
| `API_KEY` | 否 | - | 保护代理接口的 API 密钥 |
| `HOST` | 否 | `0.0.0.0` | 监听地址 |
| `PORT` | 否 | `3000` | 监听端口 |
| `ADMIN_PASSWORD` | 否 | `admin` | 管理后台登录密码 |
| `DATABASE_URL` | 否 | - | PostgreSQL 连接字符串（留空则使用 SQLite） |
| `DB_PATH` | 否 | `data/anything_proxy.db` | SQLite 数据库文件路径 |
| `DB_POOL_MIN_SIZE` | 否 | `1` | PostgreSQL 连接池最小连接数 |
| `DB_POOL_MAX_SIZE` | 否 | `10` | PostgreSQL 连接池最大连接数 |
| `DB_SCHEMA` | 否 | `anything_proxy` | PostgreSQL schema 名称 |
| `AUTO_MIGRATE_SQLITE_TO_POSTGRES` | 否 | `true` | 切换到 PostgreSQL 时自动迁移 SQLite 数据 |
| `REDIS_URL` | 否 | - | Redis 连接字符串 |
| `REDIS_PREFIX` | 否 | `anything_proxy` | Redis key 前缀 |
| `PROXY_URL` | 否 | - | HTTP 代理地址 |
| `ANYTHING_BASE_URL` | 否 | `https://www.anything.com/api/graphql` | Anything API 地址 |
| `POLL_INTERVAL` | 否 | `2.0` | 轮询响应间隔（秒） |
| `POLL_TIMEOUT` | 否 | `120.0` | 轮询响应超时（秒） |
| `MS_CLIENT_ID` | 否 | - | Microsoft Graph 应用 Client ID |
| `MS_CLIENT_SECRET` | 否 | - | Microsoft Graph 应用 Client Secret |
| `MS_TENANT_ID` | 否 | `common` | Azure AD 租户 ID |
| `MS_REDIRECT_URI` | 否 | - | OAuth 回调地址 |

> 首次启动时，`.env` 中的 `ACCESS_TOKEN` / `REFRESH_TOKEN` / `PROJECT_GROUP_ID` 会被自动迁移到数据库中作为默认账号。后续可通过管理后台添加更多账号。

---

## API 参考

### POST `/v1/messages`

主代理端点，兼容 [Anthropic Messages API](https://docs.anthropic.com/en/api/messages) 格式。

**请求头**:
```
Authorization: Bearer <your-api-key>
Content-Type: application/json
```

**请求体**:
```json
{
  "model": "claude-opus-4-6",
  "max_tokens": 4096,
  "stream": false,
  "messages": [
    {"role": "user", "content": "你好！"}
  ],
  "system": "你是一个有帮助的助手。",
  "temperature": 0.7,
  "thinking": {"type": "enabled", "budget_tokens": 10000},
  "tools": [],
  "tool_choice": {"type": "auto"}
}
```

**使用 Anthropic SDK**:
```python
import anthropic

client = anthropic.Anthropic(
    api_key="your-api-key",
    base_url="http://localhost:3000/v1"
)

# 普通请求
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}]
)

# 流式请求
with client.messages.stream(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "写一首诗"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

**使用 curl**:
```bash
curl http://localhost:3000/v1/messages \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-4-6",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### POST `/v1/messages/count_tokens`

估算消息的 Token 数量（兼容 Anthropic count_tokens 端点）。

### GET `/v1/models`

返回支持的模型列表，格式兼容 OpenAI / Anthropic models 端点。

### GET `/health`

健康检查端点，返回服务状态和可用账号数。

---

## 模型支持

| 模型名称 | 映射目标 | 提供方 |
|----------|---------|--------|
| `claude-opus-4-6` | ANTHROPIC_CLAUDE_OPUS_4_6 | Anthropic |
| `claude-sonnet-4-6` | ANTHROPIC_CLAUDE_SONNET_4 | Anthropic |
| `claude-sonnet-4-5` | ANTHROPIC_CLAUDE_SONNET_4_5 | Anthropic |
| `claude-haiku-4-5` | ANTHROPIC_CLAUDE_SONNET_4_5 | Anthropic |
| `gpt-5.4` | CHAT_GPT | OpenAI |

还支持带后缀的变体（如 `claude-opus-4-6[1m]`、`claude-opus-4-6-thinking`），会自动映射到对应的基础模型。

---

## 管理后台

访问 `http://localhost:3000/admin/` 进入管理后台（默认密码: `admin`，可通过 `ADMIN_PASSWORD` 环境变量修改）。

### 核心功能

- **账号管理**: 添加、编辑、删除、启用/禁用账号
- **批量导入**: 支持批量导入账号（格式: `name----access_token----refresh_token----project_group_id`）
- **余额检查**: 单个或批量查询账号信用余额
- **Token 刷新**: 手动或批量刷新 access_token
- **API Key 管理**: 创建和管理 API 访问密钥
- **用量统计**: 按时间、模型、账号维度查看请求量和 Token 消耗
- **请求日志**: 查看详细的请求记录，支持按状态筛选

### Outlook 批量自动登录

通过 Microsoft Graph API 实现全自动账号注册与登录：

1. **导入 Outlook 账号** — 每行一个，格式：
   ```
   email----password----client_id----ms_refresh_token
   ```
2. **触发自动登录** — 系统自动完成以下步骤：
   - 向 Anything AI 发送 Magic Link 登录请求
   - 通过 Microsoft Graph API 读取 Outlook 邮箱中的 Magic Link 邮件
   - 自动跟随链接并提取 Token
   - 保存账号到数据库并加载到账号池

#### Microsoft Graph API 配置

如需使用 Outlook 批量登录功能，请在 [Azure Portal](https://portal.azure.com/) 创建应用注册，然后配置：

```env
MS_CLIENT_ID=your_client_id
MS_CLIENT_SECRET=your_client_secret
MS_TENANT_ID=common
MS_REDIRECT_URI=http://localhost:3000/admin/oauth/callback
```

---

## 数据库

### SQLite（默认）

零配置即可使用，数据存储在 `data/anything_proxy.db`，适合单机 / 开发环境。

### PostgreSQL（推荐生产环境）

```env
DATABASE_URL=postgresql://user:password@host:5432/dbname
AUTO_MIGRATE_SQLITE_TO_POSTGRES=true
```

首次启动时，如果检测到已有 SQLite 数据，会自动迁移到 PostgreSQL。

---

## Redis（可选）

多进程部署或需要共享会话状态时推荐使用 Redis：

```env
REDIS_URL=redis://localhost:6379/0
REDIS_PREFIX=anything_proxy
```

Redis 用于存储：会话-账号绑定、Prompt Cache、Working Set 等运行时状态。不配置 Redis 时自动退回到内存存储。

---

## 部署

### Docker

```bash
docker build -t anything-proxy .
docker run -d -p 3000:3000 --env-file .env anything-proxy
```

### Systemd

创建 `/etc/systemd/system/anything-proxy.service`：

```ini
[Unit]
Description=Anything AI Proxy
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/path/to/anything-proxy
Environment="PATH=/path/to/venv/bin"
ExecStart=/path/to/venv/bin/python main.py
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now anything-proxy
```

### Windows

使用自带的批处理脚本：

```cmd
# 首次环境配置
setup_windows_env.bat

# 启动服务
start_server.bat
```

---

## 项目结构

```
anything-proxy/
├── main.py                    # FastAPI 应用入口 & 生命周期管理
├── config.py                  # Pydantic Settings 配置管理
├── anything_client.py         # Anything AI GraphQL + WebSocket 客户端
├── requirements.txt           # Python 依赖
├── .env.example               # 环境变量模板
│
├── routes/                    # API 路由层
│   ├── proxy.py               #   /v1/messages, /v1/models, /health
│   ├── admin_auth.py          #   管理后台认证
│   ├── admin_accounts.py      #   账号 & API Key CRUD
│   ├── admin_login_flow.py    #   Outlook 批量登录流程
│   ├── admin_usage.py         #   用量统计 & 日志查询
│   └── admin_pages.py         #   管理后台页面渲染
│
├── services/                  # 业务逻辑层
│   ├── account_pool.py        #   账号池：轮询、故障检测、配额感知
│   ├── anything_login.py      #   Magic Link 自动登录
│   ├── outlook_client.py      #   Microsoft Graph 邮件客户端
│   ├── pricing.py             #   模型定价 & 成本估算
│   ├── token_counter.py       #   Token 统计 & Prompt Cache
│   └── runtime_state.py       #   Redis / 内存运行时状态
│
├── database/                  # 数据层
│   ├── connection.py          #   SQLite / PostgreSQL 双后端连接
│   ├── schema.py              #   表结构定义 & 自动建表
│   └── migrate_sqlite_to_postgres.py  #  数据迁移工具
│
├── static/                    # 前端静态资源
│   ├── css/style.css
│   └── js/
│
├── templates/                 # Jinja2 HTML 模板
│   ├── base.html
│   ├── accounts.html          #   管理后台主页面
│   └── login.html             #   登录页面
│
└── tests/                     # 测试
    └── test_error_handling.py
```

---

## 开发与测试

```bash
# 安装依赖
pip install -r requirements.txt

# 运行测试
pytest tests/

# 启动开发服务器
python main.py
```

---

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！

## 免责声明

本项目仅供学习交流使用，请遵守 Anything AI 的服务条款。使用本项目产生的任何后果由使用者自行承担。
