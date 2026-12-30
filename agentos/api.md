# AgentOS 接口文档

AgentOS 相关接口分两条访问链路：

- **控制面** `/epp/agno`：Agno AgentOS 原生 REST / WebSocket 接口，供官方控制面
  `https://os.agno.com` 等使用，鉴权为 `Authorization: Bearer <AGENTOS_SECURITY_KEY>`；
- **前端管理代理** `/epp/admin/agentos`：面向平台管理页的只读代理，使用平台管理员
  JWT 鉴权，后端代填安全密钥，前端不接触 `AGENTOS_SECURITY_KEY`。

代码实现：控制面挂载见 `core/agentos.py`，管理代理见 `routers/agentos.py`。

---

## 控制面接口（`/epp/agno`）

Agno AgentOS 子应用挂载在 `/epp/agno`（实现见 `core/agentos.py`），鉴权与平台用户
JWT（`is_superuser`）完全独立：

- 鉴权使用 `Authorization: Bearer <AGENTOS_SECURITY_KEY>`，密钥来自环境变量
  `AGENTOS_SECURITY_KEY`（必填，缺失时服务拒绝启动），不是用户 JWT；
- 公开路由：`/epp/agno`、`/epp/agno/`、`/epp/agno/info`、`/epp/agno/health`、
  `/epp/agno/docs`、`/epp/agno/redoc`、`/epp/agno/openapi.json`、
  `/epp/agno/docs/oauth2-redirect`；
- 其余接口（agents、sessions、runs、metrics、traces 等）均需 Bearer 安全密钥，
  具体路径与字段以 `/epp/agno/openapi.json` 为准；
- 官方控制面 `https://os.agno.com` 也直接请求本服务，endpoint 填
  `https://<接口域名>/epp/agno`、Security Key 填 `AGENTOS_SECURITY_KEY`。

## 前端管理代理（`/epp/admin/agentos`）

前端管理页不直接持有 `AGENTOS_SECURITY_KEY`，改为调用 `/epp/admin/agentos/*`
只读代理接口。实现见 `routers/agentos.py`。

### 通用约定

- **前缀**：`/epp/admin/agentos`
- **鉴权**：`Authorization: Bearer <平台管理员 JWT>`，经 `get_super_user` 校验，
  与平台管理员接口一致；不是 `AGENTOS_SECURITY_KEY`。
- **转发**：后端注入 `AGENTOS_SECURITY_KEY` 后请求 `/epp/agno` 子应用；查询参数
  原样透传，响应体与 HTTP 状态码原样返回。AgentOS 侧以安全密钥（无用户范围限制）
  查询，因此管理员可以看到所有用户的会话与运行记录。
- **时间**：`created_at` / `updated_at` 等为 ISO 8601 UTC 字符串；Run 的
  `created_at` 可能是 Unix 秒时间戳（以实际返回为准）。
- **数据来源标识**：文章助手每轮按文章动态创建 Agent（`name = article_uuid`，
  `metadata.article_uuid = article_uuid`），论文问答 Agent 的 `name = literature_uuid`
  （`metadata.literature_uuid`、`metadata.file_id`）。因此会话列表里的
  `agent_id` 通常就是文章 / 文献 UUID，`component_id` 过滤参数也按它匹配。

请求示例：

```bash
curl -H "Authorization: Bearer <平台管理员 JWT>" \
  "https://epp.loongtex.com/epp/admin/agentos/sessions?limit=20&page=1"
```

### 错误响应

除业务错误由 AgentOS 原样返回 `{"detail": "..."}` 外，代理层可能返回：

| 状态码 | 来源 | 说明 |
|---|---|---|
| `401` | 平台鉴权 | 未提供 JWT、JWT 无效或已过期 |
| `403` | 平台鉴权 | 已登录但不是管理员（`is_superuser=false`） |
| `404` | AgentOS | Agent / Session / Run 不存在，`{"detail": "..."}` |
| `422` | AgentOS | 查询参数校验失败 |
| `502` | 代理层 | 转发到 AgentOS 时发生 HTTP 异常 |
| `503` | 代理层 | AgentOS 未初始化或未配置安全密钥 |

---

## 第一批接口（基础 / Agents / Sessions）

### 板块 1：基础与概览

#### `GET /epp/admin/agentos/info`

实例信息。无参数。响应示例：

```json
{
  "os_id": "903b6fb2-053f-5586-aa3c-3f58ee8ef100",
  "name": "LoongTeX AgentOS",
  "os_version": "1.0.0",
  "agno_version": "3.0.7",
  "agent_count": 1,
  "team_count": 0,
  "workflow_count": 0,
  "mcp": {"enabled": false, "path": null, "oauth": null},
  "auth_mode": "security_key"
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `os_id` | string | AgentOS 实例 ID |
| `name` | string \| null | 实例名称 |
| `os_version` | string | AgentOS 服务版本 |
| `agno_version` | string | agno 框架版本 |
| `agent_count` / `team_count` / `workflow_count` | int | 已注册数量 |
| `mcp` | object | MCP 配置摘要 |
| `auth_mode` | string | 当前 AgentOS 鉴权模式（本服务为 `security_key`） |

#### `GET /epp/admin/agentos/health`

健康检查。无参数。响应示例：

```json
{"status": "ok", "instantiated_at": "2026-12-29T03:08:46.784571Z"}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `status` | string | 固定 `ok` |
| `instantiated_at` | string | AgentOS 实例创建时间 |

#### `GET /epp/admin/agentos/config`

AgentOS 配置摘要。无参数。主要字段：

```json
{
  "os_id": "903b6fb2-053f-5586-aa3c-3f58ee8ef100",
  "available_models": [{"id": "deepseek-v4-flash", "provider": "DeepSeek"}],
  "os_database": "1dc54157-dc52-4f32-bf02-13d86ba1df0c",
  "databases": ["1dc54157-dc52-4f32-bf02-13d86ba1df0c"],
  "session": {"dbs": [{"db_id": "...", "tables": ["agno_sessions"]}]},
  "metrics": {"dbs": [{"db_id": "...", "tables": ["agno_metrics"]}]},
  "memory": {"dbs": [{"db_id": "...", "tables": ["agno_memories"]}]},
  "traces": {"dbs": ["..."]}
}
```

`available_models` 为组件使用的模型去重列表；`os_database` 为 AgentOS 主数据库 ID；
`databases` 为各组件使用的数据库列表；`session` / `metrics` / `memory` / `traces`
等为各域绑定的表信息，字段随 AgentOS 版本可能扩展。

### 板块 2：Agents 只读

所有 Agent 接口返回 `AgentResponse` 结构；列表为空时返回 `[]`。

#### `GET /epp/admin/agentos/agents`

无参数。返回已注册 Agent 数组，示例：

```json
[
  {
    "id": "loongtex-assistant",
    "name": "LoongTeX Assistant",
    "db_id": "1dc54157-dc52-4f32-bf02-13d86ba1df0c",
    "description": "LoongTeX 控制台助手……",
    "is_factory": false,
    "model": {"name": "DeepSeek", "model": "deepseek-v4-flash", "provider": "DeepSeek"},
    "sessions": {"session_table": "agno_sessions", "add_history_to_context": true, "num_history_runs": 5},
    "reasoning": {"reasoning": false},
    "system_message": {"markdown": true, "add_datetime_to_context": true},
    "is_component": false
  }
]
```

常用字段：`id`、`name`、`db_id`、`description`、`model`、`sessions`、`reasoning`、
`system_message`、`tools`、`knowledge`、`memory`、`is_component`。

#### `GET /epp/admin/agentos/agents/{agent_id}`

路径参数：

- `agent_id`：Agent 的 `id`（如 `loongtex-assistant`）。

返回单个 `AgentResponse`；不存在时返回 `404 {"detail": "Agent not found"}`。

#### `GET /epp/admin/agentos/agents/{agent_id}/runs`

路径参数：

- `agent_id`：Agent ID。

查询参数：

| 参数 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `session_id` | 是 | string | 该会话内的运行记录；**不传会返回 422** |
| `status` | 否 | string | 按运行状态过滤：`PENDING` / `RUNNING` / `COMPLETED` / `ERROR` |

返回 `RunSchema` 数组（非分页）。Agent 不存在或 Session 不存在返回 `404`。
注意该接口要求 `session_id`，只按 Agent 维度列全部运行请改用会话接口或先查会话。

#### `GET /epp/admin/agentos/agents/{agent_id}/runs/{run_id}`

路径参数：`agent_id`、`run_id`。

查询参数：

| 参数 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `session_id` | 是 | string | 该 run 所属会话 ID，不传返回 422 |

返回单个运行详情对象（结构与下方 `RunSchema` 基本一致，实际为 AgentOS 原始
run 字典）。Agent 或 Run 不存在返回 `404 {"detail": "Run not found"}`。

### 板块 3：Sessions / Runs 只读

#### `GET /epp/admin/agentos/sessions`

查询参数：

| 参数 | 必填 | 类型 | 默认值 | 说明 |
|---|---|---|---|---|
| `type` | 否 | string | 全部 | `agent` / `team` / `workflow` |
| `component_id` | 否 | string | — | 按组件 ID 过滤；本项目通常传文章 UUID 或文献 UUID |
| `user_id` | 否 | string | — | 按用户 UUID 过滤 |
| `session_name` | 否 | string | — | 按会话名模糊匹配 |
| `limit` | 否 | int | `20` | 每页条数，`>= 1` |
| `page` | 否 | int | `1` | 页码，从 1 开始 |
| `sort_by` | 否 | string | `created_at` | 排序字段 |
| `sort_order` | 否 | string | `desc` | `asc` / `desc` |
| `db_id` | 否 | string | 默认库 | 指定数据库 ID |
| `table` | 否 | string | `agno_sessions` | 指定表名 |

返回分页结构：

```json
{
  "data": [
    {
      "session_id": "858ddbf3-3555-40b5-b936-138429a2e6a1",
      "session_name": "间隔问题追加一页题目",
      "session_state": {},
      "created_at": "2026-12-28T07:08:52Z",
      "updated_at": "2026-12-28T07:11:06Z",
      "session_type": "agent",
      "user_id": "ddfa70ee-52df-11ee-8658-0242ac120002",
      "agent_id": "6f3cd9de-ddde-11f1-bd05-17affc3da9e7",
      "metrics": {
        "input_tokens": 457802,
        "output_tokens": 19850,
        "total_tokens": 477652,
        "reasoning_tokens": 17021,
        "cache_read_tokens": 441856
      },
      "total_tokens": 477652,
      "metadata": {"article_uuid": "6f3cd9de-ddde-11f1-bd05-17affc3da9e7"}
    }
  ],
  "meta": {
    "page": 1,
    "limit": 1,
    "total_pages": 444,
    "total_count": 444,
    "search_time_ms": 0.0
  }
}
```

`SessionSchema` 常用字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `session_id` | string | 会话 ID |
| `session_name` | string | 会话名（未自动命名时 AgentOS 会回退生成） |
| `session_type` | string | `agent` / `team` / `workflow` |
| `user_id` | string \| null | 所属用户 UUID |
| `agent_id` | string \| null | Agent 会话的 Agent ID（本项目通常为文章 / 文献 UUID） |
| `team_id` / `workflow_id` | string \| null | 其他类型会话对应 ID |
| `session_state` | object \| null | 会话状态 |
| `metrics` | object \| null | 会话累计指标（输入 / 输出 / total tokens 等） |
| `total_tokens` | int \| null | 会话累计 token 数 |
| `metadata` | object \| null | 会话附加信息（如 `article_uuid`） |
| `created_at` / `updated_at` | string | 创建 / 更新时间 |

`meta`（`PaginationInfo`）：`page`、`limit`、`total_pages`、`total_count`、
`search_time_ms`。

#### `GET /epp/admin/agentos/sessions/{session_id}`

路径参数：`session_id`。

查询参数（一般不需要传）：

| 参数 | 必填 | 说明 |
|---|---|---|
| `type` | 否 | 会话类型，缺省自动识别 |
| `user_id` | 否 | 指定用户范围 |
| `db_id` / `table` | 否 | 指定数据库 / 表 |

返回会话详情（`AgentSessionDetailSchema`）：

```json
{
  "user_id": "ddfa70ee-52df-11ee-8658-0242ac120002",
  "agent_session_id": "858ddbf3-3555-40b5-b936-138429a2e6a1",
  "session_id": "858ddbf3-3555-40b5-b936-138429a2e6a1",
  "session_name": "间隔问题追加一页题目",
  "session_state": {},
  "agent_id": "6f3cd9de-ddde-11f1-bd05-17affc3da9e7",
  "total_tokens": 477652,
  "agent_data": {"name": "...", "model": {"id": "deepseek-flash", "provider": "DeepSeek"}},
  "metrics": {"input_tokens": 457802, "output_tokens": 19850, "total_tokens": 477652},
  "metadata": {"article_uuid": "6f3cd9de-ddde-11f1-bd05-17affc3da9e7"},
  "chat_history": [
    {"role": "user", "content": "……", "created_at": 1798441733}
  ]
}
```

详情比列表多出 `agent_data`、`chat_history`（消息记录）、`session_summary` 等；
`chat_history` 可能很大，列表页不要调用详情接口批量拉取。

会话不存在返回 `404 {"detail": "Session with ID <id> not found"}`。

#### `GET /epp/admin/agentos/sessions/{session_id}/runs`

路径参数：`session_id`。

查询参数：

| 参数 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `type` | 否 | string | 会话类型，缺省自动识别 |
| `user_id` | 否 | string | 指定用户范围 |
| `created_after` | 否 | int | 只返回该 Unix 时间戳（秒）之后创建的 run |
| `created_before` | 否 | int | 只返回该 Unix 时间戳（秒）之前创建的 run |
| `db_id` / `table` | 否 | string | 指定数据库 / 表 |

返回 `RunSchema` 数组（非分页），按调用顺序一次返回该会话全部 run。示例：

```json
[
  {
    "run_id": "206cc022-4804-449a-8593-7ea770f7033a",
    "parent_run_id": "",
    "agent_id": "6f3cd9de-ddde-11f1-bd05-17affc3da9e7",
    "user_id": "ddfa70ee-52df-11ee-8658-0242ac120002",
    "status": "COMPLETED",
    "run_input": "interval-exam.tex\n\n再出一页类似的题目",
    "content": "好的，我在 `interval-exam.tex` 里再加一整页同类题目……",
    "run_response_format": "text",
    "reasoning_content": "Let me look at the file first...",
    "metrics": {"input_tokens": 123, "output_tokens": 456, "total_tokens": 579},
    "tools": [],
    "created_at": "2026-12-28T07:09:00Z"
  }
]
```

`RunSchema` 常用字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `run_id` | string | 运行 ID |
| `parent_run_id` | string \| null | 父运行 ID（嵌套运行） |
| `agent_id` | string \| null | 执行该 run 的 Agent ID |
| `user_id` | string \| null | 所属用户 |
| `status` | string | `PENDING` / `RUNNING` / `COMPLETED` / `ERROR` 等 |
| `run_input` | string \| null | 用户输入 |
| `content` | string \| object \| null | 模型最终输出 |
| `run_response_format` | string \| null | `text` / `json` |
| `reasoning_content` | string \| null | 思考内容（如开启推理） |
| `metrics` | object \| null | token、耗时等指标 |
| `messages` | array \| null | 本次运行的消息记录 |
| `tools` | array \| null | 本次运行调用的工具 |
| `events` | array \| null | 运行事件流 |
| `created_at` | string / number | 创建时间 |
| `session_state` | object \| null | 运行结束时的会话状态 |

会话不存在返回 `404 {"detail": "Session with ID <id> not found"}`；会话没有 run
时返回 `[]`。

#### `GET /epp/admin/agentos/sessions/{session_id}/runs/{run_id}`

路径参数：`session_id`、`run_id`。

查询参数：`type`、`user_id`、`db_id`、`table`（均非必填，一般不传）。

返回单个 run 对象（结构同 `RunSchema`）。会话或 run 不存在返回 `404`。

---

## 后续批次接口（已预置，文档待补充）

以下接口代理已存在，正式对接时再逐批细化字段说明：

| 接口 | 对应 AgentOS 接口 | 说明 |
|---|---|---|
| `GET /epp/admin/agentos/metrics` | `/metrics` | 按天聚合的 runs / sessions / users / tokens |
| `GET /epp/admin/agentos/traces/filter-schema` | `/traces/filter-schema` | 链路筛选项定义 |
| `GET /epp/admin/agentos/traces` | `/traces` | 链路列表，支持 `limit` / `page` 等 |
| `GET /epp/admin/agentos/traces/{trace_id}` | `/traces/{trace_id}` | 链路详情 |

- 当前只开放只读 GET 接口，会话删除 / 重命名等写操作未暴露。
- 字段含义以 `/epp/agno/openapi.json` 为准。
