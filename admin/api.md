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
- 轻量管理页：`GET /epp/agno/admin`（及 `/admin/`），返回静态 HTML，无需鉴权；
  页面引导访问者输入 `AGENTOS_SECURITY_KEY` 并存入浏览器 localStorage，再以同源
  Bearer token 调用 `/epp/agno/*`；
- 官方控制面 `https://os.agno.com` 也直接请求本服务，endpoint 填
  `https://<接口域名>/epp/agno`、Security Key 填 `AGENTOS_SECURITY_KEY`。
