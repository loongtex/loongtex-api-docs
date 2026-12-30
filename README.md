# LoongTeX 接口文档

面向前端与联调方的接口文档入口，按后端业务域组织。本目录同时会被自动同步到
[loongtex-api-docs](https://github.com/loongtex/loongtex-api-docs) 供前端查阅；
修改请提交到本仓库 `docs/`，合入 `staging` 后自动同步。

## 通用约定

- 所有业务接口统一前缀 `/epp`，按业务域划分（见下表）。
- HTTP 接口认证使用请求头 `Authorization: Bearer <JWT>`；WebSocket 从 query 参数 `token` 取 JWT，握手被拒使用 4401 / 4403 关闭码。
- 业务错误统一为 `{"detail": {"code": "业务码", "message": "错误描述", "meta": {}}}`；请求体校验失败（422）沿用 FastAPI 默认结构。文献 `create` / `files` 两组接口是历史例外，错误为 `{"detail": "错误描述"}`，以该域文档为准。
- WebSocket 事件为 JSON-RPC 风格：`{"jsonrpc": "1.0", "method": "loongtex/...", "params": {...}}`。
- 分页接口统一使用 `page`（从 1 开始）与 `page_size`，各域文档会说明默认值与上限。

## 文档索引

| 业务域 | 接口前缀 | 文档 | 内容 |
|---|---|---|---|
| 项目（article） | `/epp/article` | [article/api.md](article/api.md) | 项目列表、打包下载、文件读取与下载、Git 历史 |
| | | [article/word-count-popup.md](article/word-count-popup.md) | 字数统计弹窗交互原型 |
| 文献（literature） | `/epp/literature` | [literature/api.md](literature/api.md) | 导入与管理、原文与批注、折叠任务与结果、prime 解析、翻译、论文问答、BibTeX 导出 |
| | | [literature/reader-frontend.md](literature/reader-frontend.md) | 词级阅读器前端契约（`loongtex/literature-reader` v2） |
| | | [literature/internals.md](literature/internals.md) | 文献域功能备忘：解析档位、缓存、删除清理 |
| GitHub 集成 | `/epp/user/github`、`/epp/article/github` | [github/api.md](github/api.md) | 账号绑定、项目仓库绑定、手动 Push / Pull、自动 Pull 与冲突处理 |
| 笔记（blog） | `/epp/blog` | [blog/api.md](blog/api.md) | 笔记访问历史 |
| 标签（tags） | `/epp/tags` | [tags/api.md](tags/api.md) | 项目 / 笔记 / 文献统一标签库与目标挂载 |
| AgentOS | `/epp/agno`、`/epp/admin/agentos` | [agentos/api.md](agentos/api.md) | 控制面（安全密钥）、前端管理代理（管理员 JWT）、第一批只读接口与响应结构 |
| 管理员（跨域） | 各域 `/admin`、`/epp/logs`、`/epp/user/stats`、`/epp/admin/workbench` | [admin/api.md](admin/api.md) | 管理员鉴权、前端错误日志、文件历史统计、管理员编译与 PDF 下载、笔记 / 订单 / 注册统计、工作台部署与回滚 |

### 暂未整理的域

以下业务域已有后端接口但尚未形成文档，需要时以对应路由代码为准：

| 业务域 | 接口前缀 | 代码位置 |
|---|---|---|
| 助手（assistant） | `/epp/assistant` | `routers/assistant/`（SSE 对话、公式识别） |
| 符号（symbol） | `/epp/symbol` | `routers/symbol.py` |

## 维护约定

- 新增/修改接口时同步更新对应业务域的 `api.md`，保持与代码同一提交。
- 目录按业务域划分：接口字段放 `<域>/api.md`，前端契约放 `<域>/reader-frontend.md` 这类独立文件，后端实现备忘放 `<域>/internals.md`。
- 文档内引用仓库文件时使用相对路径（从本文件所在目录起算）。
