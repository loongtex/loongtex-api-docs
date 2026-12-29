# 管理员接口

平台的后台管理接口没有集中在单一前缀下，而是按业务域分散在各自的 `/admin`
路由或业务路由中。本页汇总这些接口，作为后台前端联调的索引；接口实现仍以各业务域
代码为准（`routers/article/`、`routers/blog/`、`routers/order/`、`routers/logs.py`、
`routers/user/stats.py`）。

## 鉴权约定

业务域的管理员接口统一使用 `Authorization: Bearer <JWT>`，由
`routers/deps.py::get_super_user` 校验：

- token 缺失、无效或过期：`401`；
- token 有效但 `is_superuser` 为 `false`：`403`，`{"detail": "权限不足，管理员权限才可访问"}`。

没有角色表，只有用户表上的 `is_superuser` 布尔字段。管理员接口与普通用户接口的关键
区别是**不校验资源归属**：例如管理员编译、下载 PDF 可直接操作任意项目。

这些接口多数是历史写法，错误响应为 FastAPI 默认的 `{"detail": "错误描述"}`，
不是通用的 `{"detail": {"code", "message", "meta"}}` 业务错误信封。

AgentOS 控制面另有独立鉴权，见文末「AgentOS 管理接口」一节。

## 前端错误日志

`GET /epp/logs/error/list/`

按 `timestamp` 倒序返回最近 100 条，无分页参数，无查询参数。响应为数组：

```json
[
  {
    "id": 1024,
    "timestamp": "2026-12-28T09:30:00",
    "error_data": {"message": "TypeError: ...", "stack": "..."},
    "url": "https://app.loongtex.com/article/xxx",
    "user_agent": "Mozilla/5.0 ...",
    "ip_address": "203.0.113.10",
    "user_id": "c6cf9a58-568a-11ee-abc1-0242ac120002",
    "handled": false
  }
]
```

`url`、`user_agent`、`ip_address`、`user_id` 均可能为 `null`。

同一域下的上报接口 `POST /epp/logs/error/` 无需鉴权，供前端主动上报错误日志，
请求体字段为 `error_data`（必填对象）、`url`、`user_agent`、`ip_address`、`user_id`。

## 文件历史统计

`GET /epp/article/admin/files/history/records`

统计最近 100 天 `FileHistory` 的每日记录数（按日期升序），供管理后台展示文件历史
数据量趋势。响应：

```json
{
  "total_count": 12345,
  "daily_stats": [
    {"date": "2026-09-20", "count": 120},
    {"date": "2026-09-21", "count": 135}
  ],
  "date_range": {
    "start_date": "2026-09-19",
    "end_date": "2026-12-28"
  }
}
```

只返回有记录的日期，不补零。查询异常返回 `500`，`detail` 为 `查询失败: ...`。

## 管理员编译

`POST /epp/article/compile/admin/{article_id}`

对任意未删除项目执行编译，不校验项目归属，复用统一编译流水线
`services/article/compile.py::stream_compile_pipeline()`（与普通编译共用同一把文章级
编译锁，不会并发冲突）。完成后把结果同步到前端预览区 `tmp/`。

- 项目不存在、项目没有配置、配置不完整（`configuration_issues` 校验失败）时，分别返回
  `404` / `404` / `400`，错误体为 `{"detail": "..."}`。
- 编译过程以 `text/event-stream` 流式返回，每帧为：

```
data: {"code": 200, "data": "[INFO] ..."}

```

`code` 含义与普通编译一致：

| code | 含义 |
|---|---|
| 200 | 正常日志行，或编译成功（`status` 为 `200` 时 `data` 固定为 `[INFO] Command executed, PDF generated. Happy LaTeXing.`） |
| 303 | 编译超时（`[WARN] Compilation timed out...`） |
| 304 | 编译失败（`[ERROR] Compilation failed...`）、系统异常（`[SYSTEM ERROR] ...`） |

- 该项目已有编译进行中时，会先返回一帧 `code=304`、`data` 为
  `[SYSTEM ERROR] 该项目正在编译中，请稍后重试` 后结束。
- `rsync` / `docker` 日志、`log_analysis` 等非 `status` 行原样以 `code=200` 透传。
- 与普通编译接口（立即返回、进度走 Redis / WebSocket 事件）不同，此接口不发布
  `loongtex/compile*` WS 事件，日志只通过 SSE 返回。

## 管理员下载编译 PDF

`GET /epp/article/compile/admin/stream/pdf/{article_id}/`

流式读取任意未删除项目最近一次编译生成的 PDF（`compile_pdf_path`），支持 `Range`
分段请求：

- 带合法 `Range` 头时返回 `206`，并附带 `Content-Range`、`Content-Length`、
  `Accept-Ranges: bytes`；
- 不带 `Range` 返回完整 `200` PDF；
- `Range` 非法或越界返回 `416`；
- 项目不存在 / 无配置、PDF 不存在返回 `404`，`{"msg": "Article not found"}` /
  `{"msg": "PDF file not found"}`。

## 笔记总数

`GET /epp/blog/admin/count`

```json
{"total_count": 321}
```

统计全部笔记（不区分作者、公开状态、软删状态）。

## 最近订单

`GET /epp/order/admin/recent`

返回最近 5 笔 `status="completed"` 的订单（按 `created_at` 倒序），以及最近 30 天
所有状态的订单数：

```json
{
  "count_30_days": 42,
  "orders": [
    {
      "id": 1001,
      "created_at": "2026-12-27T10:00:00+00:00",
      "content": "会员套餐 ...",
      "price": 99.0,
      "status": "completed",
      "wxpay_callback": {"...": "..."},
      "out_trade_no": "LT202612270001",
      "membership_days": 30,
      "author": {
        "id": "c6cf9a58-568a-11ee-abc1-0242ac120002",
        "username": "alice",
        "email": "alice@example.com",
        "first_name": "",
        "last_name": "",
        "picture": null,
        "brief": null,
        "vip_date": "2027-01-26",
        "date_joined": "2025-03-01T08:00:00"
      }
    }
  ]
}
```

`author` 可能为 `null`。

## 用户注册统计

`GET /epp/user/stats/registrations`

统计窗口固定为服务端定义的近 90 天（`services/user/stats.py`），不接收参数：

```json
{
  "total_users": 5120,
  "today_users": 7,
  "daily_registrations": [
    {"day": "2026-12-28", "count": 7},
    {"day": "2026-12-27", "count": 12}
  ]
}
```

- `total_users`：历史注册用户总数；
- `today_users`：今日注册数；
- `daily_registrations`：近 90 天内每日注册数，按日期倒序，只包含有注册的日期，不补零。

## 工作台部署与回滚

用于更新后台托管的 LoongTeX 工作台静态站点（nginx 直接托管
`/var/www/loongtex-workbench`）。接口均在 `/epp/admin/workbench` 下，需要管理员
JWT（`get_super_user`），错误统一为
`{"detail": {"code": "...", "message": "...", "meta": {}}}`。

### 上传压缩包

`POST /epp/admin/workbench/upload`

请求为 `multipart/form-data`，字段 `file` 为前端构建好的 `dist` 压缩包（zip）。
后端只把包存入暂存区并校验，**不会立即替换线上文件**：

- 若包内所有文件都在同一个顶层目录下（如 `dist/index.html`），自动剥掉该层，
  使 `index.html` 等直接落在目标目录；忽略 `__MACOSX/` 与 `.DS_Store`。
- 校验失败或超限时返回 `400` / `413`，错误码如 `workbench_invalid_zip`、
  `workbench_unsafe_zip`、`workbench_empty_zip`、`workbench_zip_too_large`、
  `workbench_zip_too_many_files`、`workbench_extracted_too_large`。
- 默认限制：压缩包 ≤ 100MB、解压后 ≤ 500MB、文件数 ≤ 10000；未确认的上传 24
  小时后自动清理。

响应 `201`：

```json
{
  "upload_id": "0123456789abcdef0123456789abcdef",
  "filename": "dist.zip",
  "size_bytes": 1234567,
  "sha256": "…",
  "file_count": 128,
  "extracted_bytes": 4567890,
  "entries_preview": ["index.html", "assets/app.js"],
  "uploaded_at": "2026-12-28T06:00:00+00:00",
  "uploaded_by": "c6cf9a58-568a-11ee-abc1-0242ac120002"
}
```

`entries_preview` 最多展示前 50 个解压后的相对路径。

### 确认部署

`POST /epp/admin/workbench/confirm`

```json
{"upload_id": "0123456789abcdef0123456789abcdef"}
```

解压到目标目录同级的临时目录后，把旧目录移入备份、把新目录移入
`/var/www/loongtex-workbench`；任何一步失败都会恢复旧目录，不会留下空站点。
确认成功后暂存包被清理，旧版本保留为备份。响应结构与 `status` 一致。

### 查看部署状态与备份

`GET /epp/admin/workbench/status`

```json
{
  "target_dir": "/var/www/loongtex-workbench",
  "current": {
    "upload_id": "0123456789abcdef0123456789abcdef",
    "filename": "dist.zip",
    "sha256": "…",
    "uploaded_at": "2026-12-28T06:00:00+00:00",
    "deployed_at": "2026-12-28T06:01:00+00:00",
    "restored_from_backup": null
  },
  "backups": [
    {
      "backup_id": "20261228-140000-123456-abcd",
      "created_at": "2026-12-28T06:01:00+00:00",
      "reason": "deploy",
      "snapshot": {
        "upload_id": null,
        "filename": null,
        "sha256": null,
        "uploaded_at": null,
        "deployed_at": null,
        "restored_from_backup": null
      }
    }
  ]
}
```

- `current` 在从未部署过时为 `null`；
- `backups` 按时间倒序排列，`reason` 为 `deploy` 或 `rollback`；
- `snapshot` 是产生该备份时被替换版本的部署信息，首次部署前就存在的目录为
  `null` 或信息不全的字段；
- 备份存放在 `/var/www/.loongtex-workbench/backups/<backup_id>/`，默认保留最近
  5 份，超出自动清理最旧的。

### 回滚

`POST /epp/admin/workbench/rollback`

请求体可省略或为空对象；也可以指定要恢复的备份：

```json
{"backup_id": "20261228-140000-123456-abcd"}
```

不传 `backup_id` 时回滚到最近一份备份。回滚前会把当前版本也存为一份备份，
因此回滚操作本身可以再次回滚回去。响应结构与 `status` 一致。

- 没有任何备份或指定的 `backup_id` 不存在：`404`，错误码
  `workbench_backup_not_found`。

## AgentOS 管理接口

Agno AgentOS 子应用挂载在 `/epp/agno`（实现见 `core/agentos.py`），鉴权与上面的
`is_superuser` 完全独立：

- 鉴权使用 `Authorization: Bearer <AGENTOS_SECURITY_KEY>`，密钥来自环境变量
  `AGENTOS_SECURITY_KEY`（必填，缺失时服务拒绝启动），不是用户 JWT；
- 公开路由：`/epp/agno`、`/epp/agno/`、`/epp/agno/info`、`/epp/agno/health`、
  `/epp/agno/docs`、`/epp/agno/redoc`、`/epp/agno/openapi.json`、
  `/epp/agno/docs/oauth2-redirect`；
- 其余接口（agents、sessions、runs、metrics、traces 等）均需 Bearer 安全密钥，
  具体路径与字段以 `/epp/agno/openapi.json` 为准；
- 官方控制面 `https://os.agno.com` 也直接请求本服务，endpoint 填
  `https://<接口域名>/epp/agno`、Security Key 填 `AGENTOS_SECURITY_KEY`。

## AgentOS 管理代理

前端管理页不直接持有 `AGENTOS_SECURITY_KEY`，改为调用 `/epp/admin/agentos/*`
只读代理接口；鉴权与上面的管理员接口一致，使用 `Authorization: Bearer <JWT>`
并经 `get_super_user` 校验。后端注入安全密钥后转发到 `/epp/agno` 子应用，响应
原样透传（包括 AgentOS 的错误体）。

| 接口 | 对应 AgentOS 接口 | 说明 |
|---|---|---|
| `GET /epp/admin/agentos/info` | `/info` | 实例信息、agent / 会话数 |
| `GET /epp/admin/agentos/health` | `/health` | 健康检查 |
| `GET /epp/admin/agentos/config` | `/config` | 配置摘要 |
| `GET /epp/admin/agentos/agents` | `/agents` | 已注册 Agent 列表 |
| `GET /epp/admin/agentos/agents/{agent_id}` | `/agents/{agent_id}` | Agent 详情 |
| `GET /epp/admin/agentos/agents/{agent_id}/runs` | `/agents/{agent_id}/runs` | Agent 运行记录 |
| `GET /epp/admin/agentos/agents/{agent_id}/runs/{run_id}` | `/agents/{agent_id}/runs/{run_id}` | 运行详情 |
| `GET /epp/admin/agentos/sessions` | `/sessions` | 会话分页列表，支持 `limit` / `page` / `session_name` / `component_id` 等查询参数 |
| `GET /epp/admin/agentos/sessions/{session_id}` | `/sessions/{session_id}` | 会话详情 |
| `GET /epp/admin/agentos/sessions/{session_id}/runs` | `/sessions/{session_id}/runs` | 会话运行记录 |
| `GET /epp/admin/agentos/sessions/{session_id}/runs/{run_id}` | `/sessions/{session_id}/runs/{run_id}` | 运行详情 |
| `GET /epp/admin/agentos/metrics` | `/metrics` | 按天聚合的 runs / sessions / users / tokens |
| `GET /epp/admin/agentos/traces/filter-schema` | `/traces/filter-schema` | 链路筛选项定义 |
| `GET /epp/admin/agentos/traces` | `/traces` | 链路列表，支持 `limit` / `page` 等 |
| `GET /epp/admin/agentos/traces/{trace_id}` | `/traces/{trace_id}` | 链路详情 |

- 查询参数原样透传给 AgentOS，字段含义以 `/epp/agno/openapi.json` 为准；
- 当前只开放只读 GET 接口，会话删除 / 重命名等写操作未暴露；
- 鉴权失败返回 `401` / `403`（平台管理员错误格式）；AgentOS 不可用返回 `503`，
  转发异常返回 `502`。
