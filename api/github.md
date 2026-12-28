# GitHub 集成 API

所有接口统一前缀 `/epp`，按使用顺序分为三部分：账号绑定 → 项目仓库绑定 / 状态 / 解绑 → 手动 Push / Pull。

**阶段说明**

- 当前阶段支持「项目 `files/` ↔ GitHub `main`」的**手动 Push / Pull**；**不做 Webhook / 定时自动同步、Git LFS、以本地覆盖远端**。
- Pull 会先把工作区改动自动提交到本地 `main`：可快进时快进；本地与远端分叉时先尝试三方合并，无冲突则生成本地 merge 提交并落盘。
- 合并存在冲突时**不覆盖工作区、不改远端 `main`**：手动 Pull 会把本地 `main` 推送到 GitHub 冲突分支（`loongtex-conflict-<时间戳>`），返回 `conflict` 与冲突文件列表；用户在 GitHub 把该分支合并进 `main` 后再次 Pull 即可快进完成。
- 同一远端提交上的重复冲突复用已有冲突分支，不重复新建分支。
- 打开编辑器建立 WebSocket 后会自动触发一次 Pull（冷却 `GITHUB_AUTO_PULL_COOLDOWN_SECONDS`，默认 60 秒）；自动 Pull 允许快进与无冲突合并，有冲突时**不推送分支、不改工作区**，只记录 `pull:conflict` 并向 WS 推送 `loongtex/githubConflictDetected` 事件提示用户手动 Pull。未绑定、锁占用、冷却中或 Redis 不可用静默跳过，失败不影响编辑器连接。
- 单项目绑定单仓库，同步分支固定为 `main`。
- Git 使用独立 remote 名称 `github`，不占用也不覆盖项目已有的 `origin`（可能是 Gogs）。
- 新建仓库固定 `auto_init=false`，避免远端产生初始提交。
- 解绑会删除本地关联，并清理该项目的 Redis 同步状态与 `files/.git` 中的 `github` remote、`refs/remotes/github/*`（兼容清理历史 `refs/backups/{article_id}/*`）；不删除远端仓库、本地提交历史、GitHub 上已发布的冲突分支与 `origin`。
- 接口不会返回 access token；token 也不会写入日志、响应、命令行、remote URL 或 `.git/config`。

**通用约定**

- 所有接口均需请求头 `Authorization: Bearer <JWT>`。
- GitHub 业务错误统一为：`{"detail": {"code": "业务码", "message": "错误描述", "meta": {}}}`。
- 认证失败沿用 FastAPI 默认结构：`{"detail": "认证凭证无效或已过期"}`。
- 请求体格式错误（422）沿用 FastAPI 默认校验错误结构：`{"detail": [...]}`。
- 项目级接口会校验 `article.author_id == 当前用户.id`；访问他人项目返回 403，项目不存在返回 404。
- 错误码表中以 `HTTP 状态码 / 业务码` 表示。

**资源 ID 来源**

| ID | 从哪里获取 | 用于 |
|----|-----------|------|
| article_uuid | 项目列表中的项目 ID，或创建项目时返回的 ID | 所有项目级 GitHub 接口 |
| state | `GET /epp/user/github/bind/url` 返回的授权地址中由 GitHub 回传 | 账号绑定回调 |
| repository_full_name | 绑定接口返回的 `repository_full_name`，格式 `owner/repo` | 状态展示、手动 Push |
| task_id | 前端为本次 Push / Pull 生成的 UUID；同一 `task_id` 重复提交幂等 | 手动 Push / Pull |

**调用链**

账号绑定 → 项目绑定仓库（新建或绑定已有）→ 查询同步状态 → 手动 Push / Pull → 解绑项目仓库 / 解绑账号。

---

## 一、GitHub 账号绑定

### 1. 获取 GitHub 授权地址

- **URL**：`/epp/user/github/bind/url`
- **请求方法**：GET
- **功能介绍**：生成一次性 OAuth `state` 并返回 GitHub 授权地址

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| authorize_url | string | GitHub OAuth 授权地址，前端跳转到该地址 |
| expires_in | int | `state` 有效期（秒），默认 600 |

**响应示例：**

```json
{
  "authorize_url": "https://github.com/login/oauth/authorize?client_id=xxx&scope=repo&state=xxx",
  "expires_in": 600
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 503 / GITHUB_NOT_CONFIGURED | GitHub OAuth 未配置 | 服务端缺少 `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` |
| 503 / GITHUB_UNAVAILABLE | Redis 不可用 | 无法保存一次性 `state` |

---

### 2. 绑定 GitHub 账号

- **URL**：`/epp/user/github/bind`
- **请求方法**：POST
- **功能介绍**：使用 GitHub 回调的 `code` + `state` 换取 access token 并保存绑定

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| code | body | string | 是 | GitHub 回调携带的授权码，1-512 字符 |
| state | body | string | 是 | 授权地址中签发的一次性 state，1-256 字符 |

> `state` 由服务端写入 Redis 且只能使用一次；重复提交同一个 `state` 会返回 `INVALID_STATE`。同一用户重复绑定视为刷新 token。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| bound | bool | 是否已绑定 |
| g_id | int \| null | GitHub 用户 ID |
| g_username | string \| null | GitHub 登录名 |
| g_email | string \| null | GitHub 邮箱 |
| avatar_url | string \| null | 头像地址，实时从 GitHub 读取 |
| scopes | string[] | 当前 token 的授权范围，如 `["repo"]` |
| token_valid | bool \| null | token 是否有效；null 表示暂时无法校验 |

**响应示例：**

```json
{
  "bound": true,
  "g_id": 1234567,
  "g_username": "lowenve",
  "g_email": "lowenve@example.com",
  "avatar_url": "https://avatars.githubusercontent.com/u/1234567",
  "scopes": ["repo"],
  "token_valid": true
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 400 / INVALID_STATE | 授权状态失效 | `state` 不存在、已使用或不属于当前用户 |
| 400 / OAUTH_FAILED | GitHub 授权失败 | `code` 无效或 GitHub 返回错误 |
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 429 / GITHUB_RATE_LIMITED | 调用频率超限 | GitHub API 限流 |
| 502 / GITHUB_UNAVAILABLE | GitHub 不可用 | 连接 GitHub 失败或响应格式异常 |
| 503 / GITHUB_NOT_CONFIGURED | GitHub OAuth 未配置 | 服务端缺少 OAuth 应用配置 |

---

### 3. 查询 GitHub 绑定状态

- **URL**：`/epp/user/github/bind`
- **请求方法**：GET
- **功能介绍**：查询当前用户的 GitHub 账号绑定状态

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| bound | bool | 是否已绑定；未绑定时其余字段为默认值 |
| g_id | int \| null | GitHub 用户 ID |
| g_username | string \| null | GitHub 登录名 |
| g_email | string \| null | GitHub 邮箱 |
| avatar_url | string \| null | 头像地址 |
| scopes | string[] | token 授权范围 |
| token_valid | bool \| null | token 是否有效；null 表示 GitHub 暂时不可用，不能据此判定需要重新绑定 |

> token 有效性结果缓存 5 分钟（`GITHUB_TOKEN_CACHE_TTL`）。接口不会返回 access token。
> 一旦 GitHub 返回 401，绑定状态会持久化为 `token_valid=false`（Redis 键 `github:token:info:{user_id}`，保留 7 天），
> 所有取 token 的入口会直接返回 `GITHUB_TOKEN_INVALID`，直到用户重新绑定成功。状态中只保存 token 的 SHA-256 短指纹；
> 重新绑定后新 token 的指纹与旧标记不同，旧标记会自动失效，不会阻塞新 token。
> 编辑页自动 Pull 遇到失效时还会向 `ws:article:{article_id}` 推送 `loongtex/githubTokenInvalid` 事件，前端应提示重新授权。

**未绑定响应示例：**

```json
{
  "bound": false,
  "g_id": null,
  "g_username": null,
  "g_email": null,
  "avatar_url": null,
  "scopes": [],
  "token_valid": null
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |

---

### 4. 解绑 GitHub 账号

- **URL**：`/epp/user/github/bind`
- **请求方法**：DELETE
- **功能介绍**：解绑当前用户的 GitHub 账号，并解除其名下所有项目的仓库关联

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |

> 解绑是唯一行为，没有“仅检查”“保留关联”等选项：删除当前用户名下所有项目的 `GithubInfo` 关联，并清理这些项目的 GitHub 专属状态——Redis 中的最近同步记录、冲突状态、自动 Pull 冷却与通知节流，以及本地 `files/.git` 中的 `github` remote、`refs/remotes/github/*` 和历史 `refs/backups/{article_id}/*` 引用。**不会删除远端仓库、GitHub 上已发布的冲突分支，也不会删除本地提交历史与 `origin`（可能是 Gogs）**。解绑前会抢占各项目的同步锁（`github:sync:lock:{article_id}`）：任一项目正在同步时返回 409；Redis 不可用、无法确认锁状态时返回 503。账号本身未绑定时返回 `unbound=false`，但仍会清理该用户名下残留的项目关联。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| unbound | bool | 本次是否删除了账号绑定 |
| unlinked_projects | int | 本次解除关联的项目数量 |
| token_revoked | bool | 远端授权是否已撤销 |

**响应示例：**

```json
{
  "unbound": true,
  "unlinked_projects": 2,
  "token_revoked": true
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 409 / SYNC_IN_PROGRESS | 项目正在同步 | 任一关联项目存在同步锁 |
| 503 / SYNC_UNAVAILABLE | 无法抢占同步锁 | Redis 不可用 |

**409 响应示例：**

```json
{
  "detail": {
    "code": "SYNC_IN_PROGRESS",
    "message": "项目正在同步，请等待同步结束后再解绑",
    "meta": {}
  }
}
```

---

## 二、项目 GitHub 仓库

### 5. 为项目创建或绑定仓库

- **URL**：`/epp/article/github/repository/bind/{article_uuid}`
- **请求方法**：POST
- **功能介绍**：`mode=create` 在 GitHub 新建仓库并绑定；`mode=existing` 绑定已有仓库

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| article_uuid | path | string | 是 | 项目 ID；必须是当前用户的项目 |
| mode | body | string | 是 | `create` 新建仓库；`existing` 绑定已有仓库 |
| repository_name | body | string | create 必填 | 新仓库名，只能包含字母、数字、`-`、`_`、`.`，长度 1-100，不能是 `.` 或 `..` |
| is_private | body | bool | 否 | 新建仓库是否私有，默认 `true` |
| description | body | string | 否 | 新建仓库描述，最多 350 字符 |
| existing_full_name | body | string | existing 必填 | 已有仓库的 `owner/repo`；只允许该形式，禁止协议、URL 和空格 |

> `mode=create` 时忽略 `existing_full_name`；`mode=existing` 时忽略 `repository_name`。已有仓库必须当前 token 可访问，且默认分支为 `main` 或存在 `main` 分支，否则拒绝绑定。同一项目重复绑定返回 409。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| binding_id | string | `GithubInfo` 记录主键（UUID） |
| article_id | string | 项目 ID（UUID） |
| repository_full_name | string | 仓库 `owner/repo` |
| html_url | string \| null | 仓库网页地址 |
| clone_url | string \| null | 仓库克隆地址（不落库，仅本次返回） |
| branch | string | 同步分支，固定 `main` |
| bound | bool | 是否已绑定，固定 `true` |

**请求示例（新建仓库）：**

```json
{
  "mode": "create",
  "repository_name": "paper-2026",
  "is_private": true,
  "description": "LoongTeX 项目同步仓库"
}
```

**请求示例（绑定已有仓库）：**

```json
{
  "mode": "existing",
  "existing_full_name": "owner/paper"
}
```

**响应示例：**

```json
{
  "binding_id": "3a4bb0e2-4a3f-11f0-9c2d-0242ac120002",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper-2026",
  "html_url": "https://github.com/owner/paper-2026",
  "clone_url": "https://github.com/owner/paper-2026.git",
  "branch": "main",
  "bound": true
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 401 / GITHUB_TOKEN_INVALID | GitHub 授权失效 | 已绑定的 token 被撤销或过期 |
| 403 / ARTICLE_FORBIDDEN | 无权访问项目 | `article.author_id != 当前用户.id` |
| 403 / GITHUB_FORBIDDEN | GitHub 无权操作 | token 权限不足（通常缺少 `repo` scope） |
| 404 / ARTICLE_NOT_FOUND | 项目不存在 | 项目 ID 不存在或已软删除 |
| 404 / REPOSITORY_NOT_FOUND | 仓库不可访问 | 仓库不存在，或当前 token 无权访问私有仓库 |
| 409 / REPOSITORY_ALREADY_BOUND | 重复绑定 | 项目已存在 `GithubInfo` 关联 |
| 409 / REPOSITORY_CREATE_FAILED | 仓库创建失败 | GitHub 返回 422，通常是仓库名已被占用 |
| 409 / REPOSITORY_BRANCH_UNAVAILABLE | 缺少 main 分支 | 已有仓库默认分支不是 `main` 且不存在 `main` 分支 |
| 409 / GITHUB_NOT_BOUND | 未绑定 GitHub 账号 | 当前用户没有 `UserGithubInfo` |
| 422 | 参数校验失败 | 缺少必填字段、仓库名或 `owner/repo` 格式不合法 |
| 429 / GITHUB_RATE_LIMITED | 调用频率超限 | GitHub API 限流 |
| 502 / GITHUB_UNAVAILABLE | GitHub 不可用 | 网络失败或 GitHub 返回异常响应 |

---

### 6. 查询项目同步状态

- **URL**：`/epp/article/github/repository/status/{article_uuid}`
- **请求方法**：GET
- **功能介绍**：查询项目仓库绑定与本地 / 远端同步基础状态

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| article_uuid | path | string | 是 | 项目 ID；必须是当前用户的项目 |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| bound | bool | 项目是否已绑定仓库；未绑定不返回 404 |
| repository_full_name | string \| null | 仓库 `owner/repo` |
| html_url | string \| null | 仓库网页地址 |
| branch | string | 同步分支，固定 `main` |
| remote_reachable | bool \| null | GitHub API 是否可访问该仓库；未绑定为 null |
| remote_default_branch | string \| null | 远端仓库默认分支 |
| local_repository_initialized | bool | `files/.git` 是否存在 |
| local_clean | bool \| null | 本地是否无未提交改动；未初始化时为 null |
| local_head | string \| null | 本地 HEAD 提交 SHA；无提交时为 null |
| remote_head | string \| null | 本地记录的 `github/main` SHA；**不做 fetch**，可能落后于远端 |
| local_ahead | int \| null | 本地领先远端的提交数；缺少可比引用时为 null |
| remote_ahead | int \| null | 远端领先本地的提交数；缺少可比引用时为 null |
| conflict_count | int \| null | 未合并冲突文件数；读取失败时为 null |
| last_synced_at | string \| null | 最近一次 Push / Pull 的时间（ISO 8601）；没有记录或 Redis 不可用时为 null |
| last_result | string \| null | 最近一次结果，格式 `push:completed` / `pull:conflict` / `pull:failed` 等；无记录时为 null |
| message | string \| null | 部分状态不可用时的说明，多项以 `；` 分隔 |

> 状态查询只执行只读 Git 命令（`status` / `rev-parse` / `rev-list`），不执行 `fetch`、`merge`、`reset`、`checkout`，不会改动工作区。Git 或 GitHub 读取失败不会导致 500，原因写入 `message`。`conflict_count` 来自 `git status --porcelain=v1 --untracked-files=all` 中的 unmerged path。`last_synced_at` / `last_result` 来自 Redis `github:sync:last:{article_id}`（保留 7 天），由最近一次 Push / Pull 写入；Redis 不可用时保持 null 并在 `message` 中说明。

**响应示例（已绑定且本地已初始化）：**

```json
{
  "bound": true,
  "repository_full_name": "owner/paper",
  "html_url": "https://github.com/owner/paper",
  "branch": "main",
  "remote_reachable": true,
  "remote_default_branch": "main",
  "local_repository_initialized": true,
  "local_clean": false,
  "local_head": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "remote_head": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "local_ahead": 2,
  "remote_ahead": 0,
  "conflict_count": 0,
  "last_synced_at": "2026-11-19T10:00:00+00:00",
  "last_result": "push:completed",
  "message": null
}
```

**响应示例（未绑定且本地无 `.git`）：**

```json
{
  "bound": false,
  "repository_full_name": null,
  "html_url": null,
  "branch": "main",
  "remote_reachable": null,
  "remote_default_branch": null,
  "local_repository_initialized": false,
  "local_clean": null,
  "local_head": null,
  "remote_head": null,
  "local_ahead": null,
  "remote_ahead": null,
  "conflict_count": null,
  "last_synced_at": null,
  "last_result": null,
  "message": "项目尚未绑定 GitHub 仓库；本地文件目录尚未初始化为 Git 仓库"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 403 / ARTICLE_FORBIDDEN | 无权访问项目 | 非项目作者 |
| 404 / ARTICLE_NOT_FOUND | 项目不存在 | 项目 ID 不存在或已软删除 |

> 已绑定但 GitHub token 失效、限流或网络失败时，接口仍返回 200，`remote_reachable=false` 并在 `message` 中说明。

---

### 7. 解绑项目仓库

- **URL**：`/epp/article/github/repository/bind/{article_uuid}`
- **请求方法**：DELETE
- **功能介绍**：删除项目与 GitHub 仓库的本地关联

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| article_uuid | path | string | 是 | 项目 ID；必须是当前用户的项目 |

> 删除 `GithubInfo` 记录，并清理该项目的 GitHub 专属状态：Redis 中的最近同步记录、冲突状态、自动 Pull 冷却与通知节流，以及本地 `files/.git` 中的 `github` remote、`refs/remotes/github/*` 和历史 `refs/backups/{article_id}/*` 引用。**不删除远端仓库、GitHub 上已发布的冲突分支，也不删除本地提交历史与 `origin`**。未绑定时按幂等成功返回，不抛 404；解绑前会抢占同步锁，同步中返回 409，Redis 不可用返回 503。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| unbound | bool | 本次是否删除了绑定 |
| article_id | string | 项目 ID（UUID） |
| repository_full_name | string \| null | 被解绑的仓库 `owner/repo`；未绑定时为 null |

**响应示例（已绑定）：**

```json
{
  "unbound": true,
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper"
}
```

**响应示例（未绑定，幂等）：**

```json
{
  "unbound": false,
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": null
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 403 / ARTICLE_FORBIDDEN | 无权访问项目 | 非项目作者 |
| 404 / ARTICLE_NOT_FOUND | 项目不存在 | 项目 ID 不存在或已软删除 |
| 409 / SYNC_IN_PROGRESS | 项目正在同步 | 项目存在同步锁 |
| 503 / SYNC_UNAVAILABLE | 无法抢占同步锁 | Redis 不可用 |

---

## 三、手动 Push

### 8. 手动推送项目到 GitHub

- **URL**：`/epp/article/github/sync/push/{article_uuid}`
- **请求方法**：POST
- **功能介绍**：把项目 `files/` 提交并推送到 GitHub `main`

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| article_uuid | path | string | 是 | 项目 ID；必须是当前用户的项目 |
| task_id | body | string(UUID) | 是 | 本次同步任务 ID；同一 `task_id` 重复提交直接返回已有结果 |
| commit_message | body | string | 否 | 有新变更时使用的提交信息，默认 `Update project from LoongTeX`，1-500 字符 |

**同步流程：**

1. 校验 Redis 可用、`task_id` 幂等、项目已绑定仓库、用户已绑定 GitHub。
2. 检查 `files/` 大小限制：单文件 50MB、项目总计 500MB；超限返回 413。
3. 获取项目锁 `github:sync:lock:{article_id}`（`SET NX EX`）；同项目并发返回 409。
4. 本地 `files/.git` 不存在时以 `main` 初始化；存在时直接复用，不重置历史。
5. 确保独立 remote `github` 指向 `https://github.com/{full_name}.git`，不修改 `origin`。
6. fetch `github/main`：
   - 远端无 `main`：允许首次 Push；
   - 远端领先或历史分叉：返回 `needs_pull`，不自动 Pull；
   - 本地与远端一致且无变更：返回 `no_change`；
   - 无工作区变更但本地有未推送提交：继续 Push。
7. `add` 全部变更；只有树内容变化时才创建提交，使用请求中的 `commit_message`。
8. Push `refs/heads/main`，不使用 force。
9. 结果写入 Redis `github:sync:task:{task_id}`（保留 7 天），随后释放项目锁。

> 只同步 `files/`，不会同步同级的 `compile/`、`tmp/`、`agent/`。Git 操作在线程池执行，超时 300 秒。token 只通过 `pygit2.RemoteCallbacks` 提供给 GitHub，不写入 remote URL 与 `.git/config`。
>
> Push 返回 `needs_pull` 时，若本地也有未推送提交（分叉），Pull 会先尝试三方合并：无冲突则自动合并；有冲突时把本地版本发布到 GitHub 冲突分支（`status=conflict`），不覆盖本地工作区，解决方式是到 GitHub 合并该分支后再 Pull。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| task_id | string | 同步任务 ID |
| status | string | `completed`：已推送；`no_change`：无变更；`needs_pull`：远端领先，需先 Pull；`failed`：执行失败（失败结果会按 `task_id` 记录，重复提交可读到） |
| direction | string | 固定 `push` |
| article_id | string | 项目 ID |
| repository_full_name | string | 仓库 `owner/repo` |
| local_commit_before | string \| null | Push 前本地 `main` 提交 SHA；首次 Push 为 null |
| local_commit_after | string \| null | Push 后本地 `main` 提交 SHA |
| remote_commit_before | string \| null | Push 前远端 `main` 提交 SHA；远端为空时为 null |
| remote_commit_after | string \| null | Push 后远端 `main` 提交 SHA |
| pushed_files | string[] | 本次推送涉及的变更文件；`no_change` / `needs_pull` 时为空 |
| commit_created | bool | 本次是否创建了新提交 |
| message | string \| null | 结果说明 |

**请求示例：**

```json
{
  "task_id": "8a1f5c92-4b6e-4f3a-9c2d-7e5b1a0c9d31",
  "commit_message": "Update project from LoongTeX"
}
```

**响应示例（已推送）：**

```json
{
  "task_id": "8a1f5c92-4b6e-4f3a-9c2d-7e5b1a0c9d31",
  "status": "completed",
  "direction": "push",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "remote_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "pushed_files": ["main.tex", "chapters/intro.tex"],
  "commit_created": true,
  "message": "已推送到 GitHub"
}
```

**响应示例（无变更）：**

```json
{
  "task_id": "8a1f5c92-4b6e-4f3a-9c2d-7e5b1a0c9d31",
  "status": "no_change",
  "direction": "push",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "remote_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "remote_commit_after": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "pushed_files": [],
  "commit_created": false,
  "message": "本地与远端均无变更"
}
```

**响应示例（远端领先）：**

```json
{
  "task_id": "8a1f5c92-4b6e-4f3a-9c2d-7e5b1a0c9d31",
  "status": "needs_pull",
  "direction": "push",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "remote_commit_before": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "pushed_files": [],
  "commit_created": false,
  "message": "远端存在本地未包含的提交，请先 Pull 后再 Push"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 401 / GITHUB_TOKEN_INVALID | GitHub 授权失效 | 已绑定的 token 被撤销或过期，需重新绑定 |
| 403 / ARTICLE_FORBIDDEN | 无权访问项目 | 非项目作者 |
| 404 / ARTICLE_NOT_FOUND | 项目不存在 | 项目 ID 不存在或已软删除 |
| 409 / REPOSITORY_NOT_BOUND | 项目未绑定仓库 | 项目没有 `GithubInfo` 关联 |
| 409 / GITHUB_NOT_BOUND | 用户未绑定 GitHub | 当前用户没有 `UserGithubInfo` 或 token 为空 |
| 409 / SYNC_IN_PROGRESS | 项目正在同步 | 项目锁 `github:sync:lock:{article_id}` 已被占用 |
| 409 / TASK_ID_CONFLICT | task_id 冲突 | 同一 `task_id` 已被其他用户或项目使用 |
| 413 / SYNC_SIZE_LIMIT_EXCEEDED | 超出大小限制 | 单文件超过 50MB 或项目总计超过 500MB |
| 422 | 参数校验失败 | `task_id` 不是合法 UUID、`commit_message` 为空或超长 |
| 502 / SYNC_FAILED | Git 同步失败 | fetch / commit / push 失败（不含 token） |
| 503 / SYNC_UNAVAILABLE | 同步服务不可用 | Redis 不可用，无法安全加锁 |
| 504 / SYNC_TIMEOUT | 同步超时 | Git 操作超过 300 秒 |

> 同步执行阶段（Git 操作失败或超时）的失败结果同样写入 `github:sync:task:{task_id}`。使用同一 `task_id` 重试会直接返回 `status=failed` 的记录；需要重新执行时请生成新的 `task_id`。
> 如果 Git 认证失败（token 被撤销或过期），返回 `401 GITHUB_TOKEN_INVALID`，同时把 `github:token:info:{user_id}` 标记为 invalid；在用户重新绑定前，后续 Push / Pull 会直接返回同一错误，不再请求 GitHub。

---

## 四、手动 Pull

### 9. 手动拉取 GitHub 项目

- **URL**：`/epp/article/github/sync/pull/{article_uuid}`
- **请求方法**：POST
- **功能介绍**：自动提交 `files/` 工作区改动后，把 GitHub `main` 快进或三方合并到本地；有冲突时把本地版本发布到 GitHub 冲突分支，由用户在 GitHub 合并解决

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| article_uuid | path | string | 是 | 项目 ID；必须是当前用户的项目 |
| task_id | body | string(UUID) | 是 | 本次同步任务 ID；同一 `task_id` 重复提交直接返回已有结果 |
| commit_message | body | string | 否 | 自动提交工作区改动时使用的提交信息，默认 `Update project from LoongTeX`，1-500 字符 |

> 不再接收 `resolution` 参数；Pull 不会以远端覆盖本地工作区。分叉冲突必须按 Overleaf 方式在 GitHub 上合并冲突分支解决。

**拉取流程：**

1. 校验 Redis 可用、`task_id` 幂等、项目已绑定仓库、用户已绑定 GitHub。
2. 获取与 Push 共用的项目锁 `github:sync:lock:{article_id}`（`SET NX EX`）；同项目 Push / Pull 不能并发。
3. `files/.git` 不存在时，仅当 `files/` 为空才以 `main` 初始化；目录非空则返回 `blocked`，不覆盖任何用户文件。已有 `.git` 时要求当前检出分支为 `main`，否则同样返回 `blocked`。
4. fetch `github/main`；远端没有 `main` 时返回 `no_change`，不做自动提交。若远端存在 `main`，累计目标 tree 的 blob 大小：单文件超过 50MB 或总计超过 500MB 返回 413 `SYNC_SIZE_LIMIT_EXCEEDED`。
5. **自动提交**：把 `files/` 中可跟踪的未提交 / 未跟踪改动提交到本地 `main`，使用请求中的 `commit_message` 与 Push 相同的提交身份；无变化时不建空提交。
6. 自动提交后如果仍有被 `.gitignore` 忽略或无法提交的文件，返回 `dirty`，**不做任何覆盖**。
7. 比较本地 `main` 与远端 `main`：
   - 两者一致，或本地已包含远端：`no_change`；
   - 远端包含本地（含本地尚无提交）：直接快进；
   - 双方各有对方没有的提交（分叉）：先尝试三方合并：
     - **无冲突**：以共用祖先为 base 合并两边 tree，在本地生成 merge 提交（父提交为本地 `main` 与远端 `main`，提交信息 `Merge GitHub changes`），落盘后返回 `completed`、`diverged=true`；
     - **有冲突**（或无共同祖先）：不改工作区、不改远端 `main`，把本地 `main` 推到 GitHub 新分支 `loongtex-conflict-<UTC 时间戳>`（非 force），返回 `conflict`、`conflict_files` 与 `conflict_branch`。同一远端提交上的重复冲突（本地继续前进）复用已有冲突分支做快进更新，不重复新建分支。
8. 用户在 GitHub 上把冲突分支合并进 `main`（例如开 PR 解决冲突）后，再次 Pull：远端 `main` 已包含本地提交，自动走快进，返回 `completed` 并清除冲突状态。
9. 快进 / 无冲突合并使用 `GIT_CHECKOUT_SAFE` 更新 `files/`，然后把 `refs/heads/main` 更新到目标提交（快进为远端提交，合并为新的 merge 提交）。
10. 结果写入 Redis `github:sync:task:{task_id}` 与 `github:sync:last:{article_id}`；冲突分支信息写入 `github:sync:conflict:{article_id}`（保留 7 天，成功拉取或解绑时清除），随后释放项目锁。

> 本地有未提交改动且远端已前进时，自动提交会让本地 `main` 与远端分叉；若两边修改不重叠会自动合并；若重叠则进入冲突流程。用户的改动已保存在本地提交并随冲突分支发布到 GitHub，不会丢失。
>
> 冲突分支只包含本地 `main` 的提交（含本次自动提交），不会改动远端 `main`，也不使用 force。本地工作区在冲突时保持原样，可继续编辑；再次手动 Pull 会更新同一个冲突分支。
>
> 安全约束：绝不丢弃本地提交、绝不 force push、绝不 `reset --hard`、绝不以远端覆盖本地工作区。自动提交会保存可跟踪改动，但不会强制提交被 `.gitignore` 忽略的文件；存在这类文件时会拒绝 Pull。只操作 `files/`，不触碰 `compile/`、`tmp/`、`agent/`，也不修改 `origin`（Gogs remote）。token 只通过 `pygit2.RemoteCallbacks` 传递，不进入日志、响应、命令行、remote URL 或 `.git/config`。
>
> 编辑页自动拉取：WS 会话抢占成功、文件树 / Git 状态 watchers 启动后，后台触发一次 Pull（`publish_conflict=false`）。自动路径不阻塞握手，冷却窗口（`GITHUB_AUTO_PULL_COOLDOWN_SECONDS`，默认 60 秒）内的重连直接跳过；项目锁被占用、项目或用户未绑定 GitHub 时静默跳过。自动 Pull 允许快进与无冲突合并；**有冲突时不推送分支、不改工作区**，只记录 `pull:conflict` 并向 `ws:article:{article_id}` 推送 `loongtex/githubConflictDetected` 事件（10 分钟节流），提示用户手动 Pull 后再在 GitHub 解决。Pull 落盘后的 `files/` 变化由现有 `FileTreeWatcher`（inotify）与 `GitStatusWatcher`（轮询）推送给前端。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| task_id | string | 同步任务 ID |
| status | string | `completed`：已快进或已无冲突合并；`no_change`：无需拉取（可能已自动提交）；`conflict`：存在冲突，本地版本已发布（或等待手动发布）到 GitHub 冲突分支；`dirty`：自动提交后仍有 ignored/无法提交的文件；`blocked`：缺少 `.git` 或当前不是 `main`；`failed`：执行失败 |
| direction | string | 固定 `pull` |
| article_id | string | 项目 ID |
| repository_full_name | string | 仓库 `owner/repo` |
| local_commit_before | string \| null | Pull 前本地 `main` 提交 SHA |
| local_commit_after | string \| null | Pull 后本地 `main` 提交 SHA；冲突时可能只前进了一个自动提交；无冲突合并时为新 merge 提交 |
| remote_commit_before | string \| null | Pull 前远端 `main` 提交 SHA |
| remote_commit_after | string \| null | Pull 后远端 `main` 提交 SHA；Pull 不修改远端 `main` |
| pulled_files | string[] | 本次实际合并 / 快进更新的文件；`no_change` / `conflict` / `dirty` / `blocked` 时为空 |
| diverged | bool | 本次同步前本地与远端是否已分叉；自动合并成功与冲突时均为 `true` |
| commit_created | bool | Pull 前是否自动提交了工作区改动 |
| conflict_files | string[] | 存在冲突的文件路径；非冲突时为空数组 |
| conflict_branch | string \| null | 冲突时已发布本地版本的 GitHub 分支名，如 `loongtex-conflict-20261215T120000123456Z`；无冲突或自动 Pull 时为 null |
| message | string \| null | 结果说明（`conflict` / `dirty` / `blocked` 时会说明原因与后续操作） |

**请求示例：**

```json
{
  "task_id": "1d6c3b84-7f21-4f9a-8d3e-5b0a9c2e1f47",
  "commit_message": "Update project from LoongTeX"
}
```

**响应示例（快进成功）：**

```json
{
  "task_id": "1d6c3b84-7f21-4f9a-8d3e-5b0a9c2e1f47",
  "status": "completed",
  "direction": "pull",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_before": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "pulled_files": ["chapters/intro.tex", "main.tex"],
  "diverged": false,
  "commit_created": false,
  "conflict_files": [],
  "conflict_branch": null,
  "message": "已从 GitHub 拉取最新内容"
}
```

**响应示例（分叉无冲突，自动合并）：**

```json
{
  "task_id": "1d6c3b84-7f21-4f9a-8d3e-5b0a9c2e1f47",
  "status": "completed",
  "direction": "pull",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "9e53ad22773ab1849afc7b6613508caee6c79360",
  "remote_commit_before": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "pulled_files": ["chapters/intro.tex", "main.tex"],
  "diverged": true,
  "commit_created": false,
  "conflict_files": [],
  "conflict_branch": null,
  "message": "已自动合并 GitHub 上的变更"
}
```

**响应示例（存在冲突，已发布本地版本到冲突分支）：**

```json
{
  "task_id": "1d6c3b84-7f21-4f9a-8d3e-5b0a9c2e1f47",
  "status": "conflict",
  "direction": "pull",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "remote_commit_before": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "pulled_files": [],
  "diverged": true,
  "commit_created": false,
  "conflict_files": ["main.tex"],
  "conflict_branch": "loongtex-conflict-20261215T120000123456Z",
  "message": "本地与 GitHub 存在冲突（1 个文件），已将本地版本发布到 GitHub 分支 loongtex-conflict-20261215T120000123456Z；请在 GitHub 上把该分支合并到 main 后再次 Pull"
}
```

**响应示例（自动提交后仍有 ignored 文件）：**

```json
{
  "task_id": "1d6c3b84-7f21-4f9a-8d3e-5b0a9c2e1f47",
  "status": "dirty",
  "direction": "pull",
  "article_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "repository_full_name": "owner/paper",
  "local_commit_before": "bf1a900e3fe7661b61067362c89ff9f852e574af",
  "local_commit_after": "9e53ad22773ab1849afc7b6613508caee6c79360",
  "remote_commit_before": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "remote_commit_after": "3c9d2f1a7b5e4c6d8f0a1b2c3d4e5f60718293a4",
  "pulled_files": [],
  "diverged": false,
  "commit_created": true,
  "conflict_files": [],
  "conflict_branch": null,
  "message": "已自动提交可跟踪改动（9e53ad22773ab1849afc7b6613508caee6c79360）；仍有 1 个被忽略或无法提交的本地文件，Pull 不会覆盖它们；请先备份或移走后再重试"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 401 / GITHUB_TOKEN_INVALID | GitHub 授权失效 | 已绑定的 token 被撤销或过期，需重新绑定 |
| 403 / ARTICLE_FORBIDDEN | 无权访问项目 | 非项目作者 |
| 404 / ARTICLE_NOT_FOUND | 项目不存在 | 项目 ID 不存在或已软删除 |
| 409 / REPOSITORY_NOT_BOUND | 项目未绑定仓库 | 项目没有 `GithubInfo` 关联 |
| 409 / GITHUB_NOT_BOUND | 用户未绑定 GitHub | 当前用户没有 `UserGithubInfo` 或 token 为空 |
| 409 / SYNC_IN_PROGRESS | 项目正在同步 | Push 或 Pull 正持有 `github:sync:lock:{article_id}` |
| 409 / TASK_ID_CONFLICT | task_id 冲突 | 同一 `task_id` 已被其他用户、项目或同步方向使用 |
| 413 / SYNC_SIZE_LIMIT_EXCEEDED | 待拉取内容超限 | fetch 后目标 tree 单文件超过 50MB 或总计超过 500MB |
| 422 | 参数校验失败 | `task_id` 不是合法 UUID、`commit_message` 为空或超长 |
| 502 / SYNC_FAILED | Git 同步失败 | fetch / 合并 / 自动提交 / checkout / 引用更新 / 推送冲突分支失败（不含 token） |
| 503 / SYNC_UNAVAILABLE | 同步服务不可用 | Redis 不可用，无法安全加锁 |
| 504 / SYNC_TIMEOUT | 同步超时 | Git 操作超过 300 秒 |

> `conflict`、`dirty`、`blocked` 属于正常的业务结果，HTTP 状态为 200，调用方应根据 `status` 决定后续操作。`conflict` 时本地工作区不变，用户需在 GitHub 上合并 `conflict_branch` 到 `main` 后再次 Pull；`dirty` 表示自动提交后仍有 ignored / 无法提交的文件，需要先备份或移走。同步执行阶段的失败结果会写入 `github:sync:task:{task_id}`；同一 `task_id` 重试会返回已记录的结果，需要重新执行时请生成新的 `task_id`。
