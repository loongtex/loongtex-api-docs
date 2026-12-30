# 项目 API

## 项目列表

`GET /epp/article/manage/my`

返回当前用户的项目，按 `modified_time` 倒序分页；每个项目直接带上标签，前端无需再调 batch。`modified_time` 作为“最近使用时间”：进入项目（编辑器 WS 建连成功）时更新一次，编辑保存过程中不重复写入。

### 查询参数

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `page` | int | 1 | 页码，从 1 开始 |
| `page_size` | int | 100 | 每页数量，最大 700 |
| `filed` | bool | 不传 | `true` 只看归档，`false` 只看未归档 |
| `include_deleted` | bool | false | 是否包含已软删除项目 |
| `tag_uuid` | UUID | 不传 | 只看带该标签的项目 |

`tag_uuid` 只能是自己或公共标签；他人标签返回 `403 / TAG_FORBIDDEN`。

### 响应

```json
{
  "items": [
    {
      "id": "1ce4b97e-be12-11ef-ada4-0242ac120005",
      "project_name": "论文项目",
      "author_id": "c6cf9a58-568a-11ee-abc1-0242ac120002",
      "filed": false,
      "is_delete": false,
      "is_collaborator": false,
      "create_time": "2026-11-01T10:00:00",
      "modified_time": "2026-12-01T14:00:00",
      "tags": [
        {"uuid": "0f8f...", "name": "重要", "slug": null, "color": "red"}
      ]
    }
  ],
  "total": 1,
  "page": 1,
  "page_size": 100
}
```

### 权限与筛选

- 只返回 `author_id` 等于当前用户的项目；`is_collaborator` 仅原样返回，协作项目暂不在此接口展开；
- 软删除项目默认不返回，传 `include_deleted=true` 才包含；
- 标签筛选在服务端完成，先按标签过滤再分页，`total` 是过滤后的总数。

### 错误

| HTTP | code | 场景 |
|---|---|---|
| 404 | `TAG_NOT_FOUND` | `tag_uuid` 不存在 |
| 403 | `TAG_FORBIDDEN` | `tag_uuid` 属于其他用户 |

## 项目打包下载

`GET /epp/article/manage/download/zip/{article_uuid}`

把项目的 `files/` 目录打包成 zip 下载。需要 Bearer JWT，且只有项目作者本人可下载。

- 只打包唯一可信源 `files/`，不包含 `compile/`、`tmp/`、`agent/`；
- 跳过 `.git` 目录、`.env` 类敏感文件和符号链接；其余 `.` 开头的文件（如 `.gitignore`）正常打包；
- PDF、图片、zip 等已压缩格式直接存储（STORE），其余文件使用 DEFLATE；
- 未压缩总大小或文件数超过上限时返回 `413`：默认 `ARTICLE_ZIP_MAX_BYTES=500MB`、`ARTICLE_ZIP_MAX_FILES=20000`；
- 压缩在线程池执行，临时 zip 放在项目目录下与 `files/` 同级的 `download_tmp/`（不进入编译用的 `tmp/`），响应结束后删除，并在每次打包前清理超过 6 小时的残留文件。

### 路径参数

| 参数 | 类型 | 说明 |
|---|---|---|
| `article_uuid` | string | 项目 ID |

### 响应

`application/zip` 附件，文件名 `{project_name}.zip`。

### 错误

| HTTP | 场景 |
|---|---|
| 401 | 缺少或无效的 Bearer JWT |
| 403 | 非项目作者 |
| 404 | 项目不存在或已软删除 |
| 413 | 项目未压缩总大小或文件数超过上限 |

## 项目文件读取与下载

文件内容从项目对应的 TeXLab 编辑器容器（`texlab-{article_uuid}`）中读取，不经过宿主机文件系统。

`file_url` 是容器内路径，支持 `file://` scheme 和百分号编码；相对路径按容器工作目录 `/workspace` 解析。解析后的路径必须位于 `/workspace` 下，否则返回 `400`。

> `/epp/article/file/...` 与 `/epp/article/files/...` 是同一组路由的历史别名，下文只写前者。

### 读取 / 预览文件

`GET /epp/article/file/content/{article_uuid}`

用于编辑器读取文件和浏览器预览，**不需要 Authorization**，便于 `<iframe>` / `<img>` 直接加载。

#### 查询参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `file_url` | string | 是 | 文件在容器内的路径 |

#### 响应

- `.eps`：在容器内用 `epstopdf` 转成 PDF 后 `inline` 返回；
- 其他文件：返回原字节流，`Content-Disposition: inline`，媒体类型按扩展名推断（如 `.tex` → `text/x-tex`），无法识别时用 `application/octet-stream`。

#### 错误

| HTTP | 场景 |
|---|---|
| 400 | `file_url` 解析后不在 `/workspace` 下 |

### 下载原文件

`GET /epp/article/file/download/{article_uuid}`

按原格式下载文件，EPS 不会被转换。需要 Bearer JWT，且只有项目作者本人可下载。

#### 查询参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `file_url` | string | 是 | 文件在容器内的路径，规则同上 |

#### 响应

- 原文件字节流，`Content-Disposition: attachment; filename*=UTF-8''...`；
- 媒体类型按扩展名推断，无法识别时用 `application/octet-stream`。

#### 错误

| HTTP | code | 场景 |
|---|---|---|
| 400 | — | `file_url` 不在 `/workspace` 下 |
| 401 | — | 缺少或无效的 Bearer JWT |
| 403 | — | 非项目作者 |
| 404 | — | 项目不存在或已软删除 |

> 当前实现不预先检查文件是否存在；容器内文件不存在或容器未运行时，读取进程会失败，可能返回空的 `200` 响应。调用方应先确保编辑器容器已启动。

## 项目 Git 历史查询

只读查询本地 `files/.git`，不访问远端，也不依赖具体托管服务（GitHub / GitLab 等）。全部接口需要 Bearer JWT，且只有项目作者可访问；项目不存在或已软删除返回 `404`，非作者返回 `403`。

提交列表与搜索的 `path` 支持 `main.tex` 和 `files/main.tex` 两种写法，最终规范化为仓库相对路径。

### 提交历史

`GET /epp/article/git/history/{article_uuid}`

#### 查询参数

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `limit` | int | 20 | 返回提交数，1-50 |
| `offset` | int | 0 | 跳过的提交数，用于翻页 |
| `path` | string | — | 只看涉及该文件的提交 |
| `author` | string | — | 按作者名或邮箱过滤 |
| `since` / `until` | string | — | 时间范围，如 `2025-01-01` |
| `branch` | string | `HEAD` | 分支名或版本号；`all` 表示所有分支 |
| `follow` | bool | false | 追踪文件重命名，需同时提供 `path` |

响应字段：`branch`、`path`、`offset`、`count`、`has_more`、`commits[]`（`hash`、`short_hash`、`author`、`author_date`、`commit_date`、`parents`、`subject`、`body`、`body_truncated`）。

### 提交详情

`GET /epp/article/git/history/{article_uuid}/commits/{commit}`

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `include_diff` | bool | true | 是否返回差异文本 |
| `max_chars` | int | 12000 | 差异文本字符上限，500-20000 |

响应字段：`commit`、`is_merge`、`changed_files[]`、`diff`、`diff_truncated`。

### 版本对比

`GET /epp/article/git/history/{article_uuid}/diff`

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `from` | string | 是 | 起始版本 |
| `to` | string | 否 | 目标版本，默认 `HEAD` |
| `path` | string | 否 | 只比较该文件 |
| `include_diff` | bool | 否 | 是否返回差异文本，默认 true |
| `max_chars` | int | 否 | 差异文本字符上限，默认 12000 |

响应字段：`from`、`to`（各自含 `revision`、`commit`）、`path`、`has_changes`、`stat`、`stat_truncated`、`diff`、`diff_truncated`。

### 搜索历史

`GET /epp/article/git/history/{article_uuid}/search`

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `query` | string | 是 | 搜索内容，1-200 字符 |
| `search_in` | string | 否 | `messages`（默认，提交说明）、`code`（代码增删 `-S`）或 `regex`（`-G`） |
| `limit` / `offset` / `path` / `branch` / `follow` | — | 否 | 同提交历史 |

响应字段：`query`、`search_in`、`branch`、`path`、`offset`、`count`、`has_more`、`commits[]`。

### 文件 blame

`GET /epp/article/git/history/{article_uuid}/blame`

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `path` | string | 是 | 仓库相对文件路径 |
| `start_line` | int | 否 | 起始行号，从 1 开始 |
| `end_line` | int | 否 | 结束行号 |
| `max_lines` | int | 否 | 单次最多返回行数，1-300，默认 100 |
| `revision` | string | 否 | 版本号；缺省读取工作区 |

响应字段：`file`、`start_line`、`end_line`、`count`、`lines[]`、`truncated`。

### 读取历史版本文件

`GET /epp/article/git/history/{article_uuid}/file`

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `path` | string | 是 | 仓库相对文件路径 |
| `revision` | string | 否 | 版本号，默认 `HEAD` |
| `max_chars` | int | 否 | 内容字符上限，500-20000，默认 12000 |

响应字段：`path`、`revision`、`commit`、`content`、`char_count`、`truncated`；二进制文件返回 `binary=true`、`content=null`。

### 错误

统一格式 `{"detail": {"code", "message", "meta"}}`。

| HTTP | code | 场景 |
|---|---|---|
| 400 | `GIT_REPO_UNAVAILABLE` | 项目 `files/` 不是可用 git 仓库 |
| 400 | `GIT_INVALID_ARGUMENT` | 版本号 / 路径 / 查询参数非法，或 `search_in` 不支持 |
| 404 | `GIT_REVISION_NOT_FOUND` | 版本号无法解析 |
| 404 | `GIT_FILE_UNAVAILABLE` | 指定版本 / blame 下文件不可读 |
| 500 | `GIT_COMMAND_FAILED` | git 命令执行失败或超时 |
