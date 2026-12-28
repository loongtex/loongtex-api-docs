# 文献折叠 API

所有接口统一前缀 `/epp`，按用户实际使用顺序分组：文献导入与管理 → 打开原文 → 触发折叠 → 查询/控制任务 → 读取折叠结果（含 prime 解析产物）→ 阅读辅助。

**通用约定**

- 所有 HTTP 接口均需请求头 `Authorization: Bearer <JWT>`；WebSocket 接口从 query 参数 `token` 取 JWT。
- 文献归属按当前登录用户校验；访问他人文献一律按资源不存在处理（404）。
- `create.py` / `files.py` 的业务错误沿用 FastAPI 默认结构：`{"detail": "错误描述"}`。
- `fold.py` 的业务错误统一为：`{"detail": {"code": "业务码", "message": "错误描述", "meta": {}}}`；错误码表中以 `HTTP 状态码 / 业务码` 表示。
- 折叠等级固定为五级：`topic` → `takeaway` → `key` → `brief` → `full`。

**资源 ID 来源**

| ID | 从哪里获取 | 用于 |
|----|-----------|------|
| literature_uuid | 创建接口返回的 `uuid`，或 `GET /epp/literature/list` 的 `[].uuid` | 所有文献级接口 |
| literature_file_uuid | `GET /epp/literature/{uuid}/files/list` 的 `[].uuid` | PDF 流式读取 |
| file_id | 同上，即附件 UUID | 启动折叠时指定源文件 |
| section_id | `GET /epp/literature/{uuid}/fold/sections` 的 `sections[].id`，或折叠文档中的 `sections[].id` | 单节读取、单节 token 视图 |
| figure_id | 折叠文档/单节读取传 `include=figures` 后返回的 `figures[].id`；`flow[].id`（`type=figure`）同值 | 图片详情 |
| asset_id | `figures[].asset_id` | 图片二进制 |
| variant | 枚举值：`original` / `display` / `thumb` | 图片二进制 |
| prime sha256 | prime 分页响应的 `source_sha256`，或状态响应的 `source_sha256` | prime 图片二进制 |
| prime image name | prime 分页响应的 `items[].images[].name` | prime 图片二进制 |

**调用链**

创建/导入 → 列表/详情 → 附件列表 →（阅读 PDF / 同步批注）→ 启动折叠 → 状态查询或 WS → 读取文档/章节/token/图集 → 图片资产；翻译接口可随时调用。

prime 解析产物是独立支线：启动 prime → 轮询 status → 按页读取 pages →（可选）全文 markdown / 图片资产。

- 文件类参数（`file`、`Range`、`content`）由用户本地文件或阅读器交互产生。
- 枚举类参数（`level`、`include`、`variant`、`force`、`retry_failed`、`partial`、`type`）由前端当前视图或用户操作决定。
- 分页参数（`page`、`page_size`）由前端当前视口或预取策略决定。
- 所有 ID 类参数的获取入口见上表，各接口的“功能介绍”中也标注了对应来源接口。

---

## 场景一：文献导入与管理

### 1. 上传 PDF 创建文献

- **URL**：`/epp/literature`
- **请求方法**：POST
- **功能介绍**：上传 PDF 文件并创建文献记录

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| file | body | file | 是 | 由用户在本地选择并提交的 PDF 文件，multipart/form-data；文件名后缀须为 `.pdf`，文件头须包含 `%PDF-`，大小不超过 200MB |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| uuid | string | 文献唯一标识（UUID）；后续文献级接口的 `literature_uuid` 即使用该值 |
| bibkey | string | 文献唯一标识（BibTeX key），自动生成 `lit_xxxxxxxx` |
| title | string | 文献标题，取上传文件名 |
| author | string \| null | 作者字符串，多作者以 ` and ` 连接 |
| journal | string \| null | 期刊名称 |
| year | int \| null | 出版年份 |
| volume | string \| null | 卷号 |
| number | string \| null | 期号 |
| pages | string \| null | 页码范围，如 `100-120` |
| doi | string \| null | DOI |
| abstract | string \| null | 摘要 |
| keywords | string \| null | 关键词 |
| publisher | string \| null | 出版社 |
| issn | string \| null | ISSN |
| isbn | string \| null | ISBN |
| url | string \| null | 原文链接 |
| note | string \| null | 备注 |
| entry_type | string \| null | 文献类型，默认 `article` |
| language | string \| null | 语言代码，默认 `en` |
| user_id | string | 归属用户 ID（UUID） |
| created_at | string | 创建时间（ISO 8601） |
| updated_at | string | 更新时间（ISO 8601） |
| user | object | 归属用户信息 |
| user.id | string | 用户 ID |
| user.username | string | 用户名 |
| user.email | string | 用户邮箱 |
| user.first_name | string \| null | 用户名 |

**响应示例：**

```json
{
  "uuid": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "bibkey": "lit_8f3c2a1b",
  "title": "attention-is-all-you-need.pdf",
  "author": null,
  "journal": null,
  "year": null,
  "volume": null,
  "number": null,
  "pages": null,
  "doi": null,
  "abstract": null,
  "keywords": null,
  "publisher": null,
  "issn": null,
  "isbn": null,
  "url": null,
  "note": null,
  "entry_type": "article",
  "language": "en",
  "user_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
  "created_at": "2026-11-18T09:12:33",
  "updated_at": "2026-11-18T09:12:33",
  "user": {
    "id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
    "username": "lowenve",
    "email": "lowenve@example.com",
    "first_name": "Wen"
  }
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 400 | 文件类型不合法 | 文件名后缀不是 `.pdf`，或文件头不含 `%PDF-` |
| 400 | 文件为空 | 上传的是空文件 |
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 413 | 文件超出大小限制 | 文件超过 `MAX_UPLOAD_SIZE`（200MB） |
| 422 | 参数校验失败 | 未携带 `file` 字段（multipart 解析失败） |
| 500 | 服务端错误 | 文件写盘或数据库写入失败（已回滚） |

---

### 2. 元数据创建文献

- **URL**：`/epp/literature/upload`
- **请求方法**：POST
- **功能介绍**：通过元数据创建文献记录

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| uuid | body | string | 否 | 文献 UUID，通常由外部书目导入数据携带；缺省自动生成（UUID1），与已有记录重复会导致创建失败 |
| bibkey | body | string | 否 | 来自 BibTeX/书目导入数据的文献标识，缺省生成 `lit_xxxxxxxx`；全局唯一 |
| title | body | string | 是 | 文献标题 |
| author | body | string | 否 | 作者字符串，多作者以 ` and ` 连接 |
| journal | body | string | 否 | 期刊名称 |
| year | body | int | 否 | 出版年份 |
| volume | body | string | 否 | 卷号 |
| number | body | string | 否 | 期号 |
| pages | body | string | 否 | 页码范围 |
| doi | body | string | 否 | DOI |
| abstract | body | string | 否 | 摘要 |
| keywords | body | string | 否 | 关键词 |
| publisher | body | string | 否 | 出版社 |
| issn | body | string | 否 | ISSN |
| isbn | body | string | 否 | ISBN |
| url | body | string | 否 | 原文链接 |
| note | body | string | 否 | 备注 |
| entry_type | body | string | 否 | 文献类型，默认 `article` |
| language | body | string | 否 | 语言代码，默认 `en` |
| user_id | body | string | 是 | 归属用户 ID；仅用于满足 Schema 校验，服务端会强制覆盖为当前登录用户的值，应填当前用户 ID |

> 请求体字段来自 BibTeX / DOI 等外部书目数据或导入工具；除 `title`、`user_id` 外均可选。若只想创建空白记录，`bibkey` 也应省略以免与已有文献冲突。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| uuid | string | 文献唯一标识（UUID）；后续文献级接口的 `literature_uuid` 即使用该值 |
| bibkey | string | 文献唯一标识（BibTeX key） |
| title | string | 文献标题 |
| author | string \| null | 作者字符串 |
| journal | string \| null | 期刊名称 |
| year | int \| null | 出版年份 |
| volume | string \| null | 卷号 |
| number | string \| null | 期号 |
| pages | string \| null | 页码范围 |
| doi | string \| null | DOI |
| abstract | string \| null | 摘要 |
| keywords | string \| null | 关键词 |
| publisher | string \| null | 出版社 |
| issn | string \| null | ISSN |
| isbn | string \| null | ISBN |
| url | string \| null | 原文链接 |
| note | string \| null | 备注 |
| entry_type | string \| null | 文献类型 |
| language | string \| null | 语言代码 |
| user_id | string | 归属用户 ID |
| created_at | string | 创建时间（ISO 8601） |
| updated_at | string | 更新时间（ISO 8601） |
| user | object | 归属用户信息 |
| user.id | string | 用户 ID |
| user.username | string | 用户名 |
| user.email | string | 用户邮箱 |
| user.first_name | string \| null | 用户名 |

**响应示例：**

```json
{
  "uuid": "6a2f8d1c-4c2e-11ef-8b31-0242ac120003",
  "bibkey": "vaswani2017attention",
  "title": "Attention Is All You Need",
  "author": "Vaswani, Ashish and Shazeer, Noam and Parmar, Niki",
  "journal": "NeurIPS",
  "year": 2017,
  "volume": null,
  "number": null,
  "pages": "5998-6008",
  "doi": null,
  "abstract": "The dominant sequence transduction models are based on complex recurrent or convolutional neural networks.",
  "keywords": "attention; transformer",
  "publisher": null,
  "issn": null,
  "isbn": null,
  "url": "https://arxiv.org/abs/1706.03762",
  "note": null,
  "entry_type": "inproceedings",
  "language": "en",
  "user_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
  "created_at": "2026-11-18T09:15:02",
  "updated_at": "2026-11-18T09:15:02",
  "user": {
    "id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
    "username": "lowenve",
    "email": "lowenve@example.com",
    "first_name": "Wen"
  }
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 400 | Bibkey 已存在 | 请求体 `bibkey` 与已有文献重复 |
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 422 | 参数校验失败 | `title` 或 `user_id` 缺失、字段类型不符 |
| 500 | 服务端错误 | 数据库写入失败（如唯一约束冲突未提前拦截） |

---

### 3. 获取文献列表

- **URL**：`/epp/literature/list`
- **请求方法**：GET
- **功能介绍**：获取当前用户的文献列表

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |

**返回值说明：**

响应体为文献数组，数组项字段如下：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| [].uuid | string | 文献唯一标识（UUID）；用于后续文献级接口的 `literature_uuid` |
| [].bibkey | string | 文献唯一标识（BibTeX key） |
| [].title | string | 文献标题 |
| [].author | string \| null | 作者字符串 |
| [].journal | string \| null | 期刊名称 |
| [].year | int \| null | 出版年份 |
| [].volume | string \| null | 卷号 |
| [].number | string \| null | 期号 |
| [].pages | string \| null | 页码范围 |
| [].doi | string \| null | DOI |
| [].abstract | string \| null | 摘要 |
| [].keywords | string \| null | 关键词 |
| [].publisher | string \| null | 出版社 |
| [].issn | string \| null | ISSN |
| [].isbn | string \| null | ISBN |
| [].url | string \| null | 原文链接 |
| [].note | string \| null | 备注 |
| [].entry_type | string \| null | 文献类型 |
| [].language | string \| null | 语言代码 |
| [].user_id | string | 归属用户 ID |
| [].created_at | string | 创建时间（ISO 8601） |
| [].updated_at | string | 更新时间（ISO 8601） |
| [].user | object | 归属用户信息 |
| [].user.id | string | 用户 ID |
| [].user.username | string | 用户名 |
| [].user.email | string | 用户邮箱 |
| [].user.first_name | string \| null | 用户名 |

**响应示例：**

```json
[
  {
    "uuid": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
    "bibkey": "lit_8f3c2a1b",
    "title": "attention-is-all-you-need.pdf",
    "author": null,
    "journal": null,
    "year": null,
    "volume": null,
    "number": null,
    "pages": null,
    "doi": null,
    "abstract": null,
    "keywords": null,
    "publisher": null,
    "issn": null,
    "isbn": null,
    "url": null,
    "note": null,
    "entry_type": "article",
    "language": "en",
    "user_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
    "created_at": "2026-11-18T09:12:33",
    "updated_at": "2026-11-18T09:12:33",
    "user": {
      "id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
      "username": "lowenve",
      "email": "lowenve@example.com",
      "first_name": "Wen"
    }
  }
]
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |

---

### 4. 获取文献详情

- **URL**：`/epp/literature/{literature_uuid}`
- **请求方法**：GET
- **功能介绍**：获取单篇文献详情

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| uuid | string | 文献唯一标识（UUID）；后续文献级接口的 `literature_uuid` 即使用该值 |
| bibkey | string | 文献唯一标识（BibTeX key） |
| title | string | 文献标题 |
| author | string \| null | 作者字符串 |
| journal | string \| null | 期刊名称 |
| year | int \| null | 出版年份 |
| volume | string \| null | 卷号 |
| number | string \| null | 期号 |
| pages | string \| null | 页码范围 |
| doi | string \| null | DOI |
| abstract | string \| null | 摘要 |
| keywords | string \| null | 关键词 |
| publisher | string \| null | 出版社 |
| issn | string \| null | ISSN |
| isbn | string \| null | ISBN |
| url | string \| null | 原文链接 |
| note | string \| null | 备注 |
| entry_type | string \| null | 文献类型 |
| language | string \| null | 语言代码 |
| user_id | string | 归属用户 ID |
| created_at | string | 创建时间（ISO 8601） |
| updated_at | string | 更新时间（ISO 8601） |
| user | object | 归属用户信息 |
| user.id | string | 用户 ID |
| user.username | string | 用户名 |
| user.email | string | 用户邮箱 |
| user.first_name | string \| null | 用户名 |

**响应示例：**

```json
{
  "uuid": "6a2f8d1c-4c2e-11ef-8b31-0242ac120003",
  "bibkey": "vaswani2017attention",
  "title": "Attention Is All You Need",
  "author": "Vaswani, Ashish and Shazeer, Noam and Parmar, Niki",
  "journal": "NeurIPS",
  "year": 2017,
  "volume": null,
  "number": null,
  "pages": "5998-6008",
  "doi": null,
  "abstract": "The dominant sequence transduction models are based on complex recurrent or convolutional neural networks.",
  "keywords": "attention; transformer",
  "publisher": null,
  "issn": null,
  "isbn": null,
  "url": "https://arxiv.org/abs/1706.03762",
  "note": null,
  "entry_type": "inproceedings",
  "language": "en",
  "user_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
  "created_at": "2026-11-18T09:15:02",
  "updated_at": "2026-11-18T09:15:02",
  "user": {
    "id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
    "username": "lowenve",
    "email": "lowenve@example.com",
    "first_name": "Wen"
  }
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 5. 更新文献信息

- **URL**：`/epp/literature/{literature_uuid}`
- **请求方法**：PATCH
- **功能介绍**：更新文献元数据

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| title | body | string | 否 | 文献标题 |
| author | body | string | 否 | 作者字符串 |
| bibkey | body | string | 否 | BibTeX key；修改后仍需保证唯一 |
| journal | body | string | 否 | 期刊名称 |
| year | body | int | 否 | 出版年份 |
| volume | body | string | 否 | 卷号 |
| number | body | string | 否 | 期号 |
| pages | body | string | 否 | 页码范围 |
| doi | body | string | 否 | DOI |
| abstract | body | string | 否 | 摘要 |
| keywords | body | string | 否 | 关键词 |
| publisher | body | string | 否 | 出版社 |
| issn | body | string | 否 | ISSN |
| isbn | body | string | 否 | ISBN |
| url | body | string | 否 | 原文链接 |
| note | body | string | 否 | 备注 |
| entry_type | body | string | 否 | 文献类型 |
| language | body | string | 否 | 语言代码 |

> 请求体字段由用户编辑表单或书目数据同步产生。仅更新显式出现的字段；`uuid`、`user_id` 不可通过本接口修改。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| uuid | string | 文献唯一标识（UUID）；后续文献级接口的 `literature_uuid` 即使用该值 |
| bibkey | string | 文献唯一标识（BibTeX key） |
| title | string | 文献标题 |
| author | string \| null | 作者字符串 |
| journal | string \| null | 期刊名称 |
| year | int \| null | 出版年份 |
| volume | string \| null | 卷号 |
| number | string \| null | 期号 |
| pages | string \| null | 页码范围 |
| doi | string \| null | DOI |
| abstract | string \| null | 摘要 |
| keywords | string \| null | 关键词 |
| publisher | string \| null | 出版社 |
| issn | string \| null | ISSN |
| isbn | string \| null | ISBN |
| url | string \| null | 原文链接 |
| note | string \| null | 备注 |
| entry_type | string \| null | 文献类型 |
| language | string \| null | 语言代码 |
| user_id | string | 归属用户 ID |
| created_at | string | 创建时间（ISO 8601） |
| updated_at | string | 更新时间（ISO 8601） |
| user | object | 归属用户信息 |
| user.id | string | 用户 ID |
| user.username | string | 用户名 |
| user.email | string | 用户邮箱 |
| user.first_name | string \| null | 用户名 |

**响应示例：**

```json
{
  "uuid": "6a2f8d1c-4c2e-11ef-8b31-0242ac120003",
  "bibkey": "vaswani2017attention",
  "title": "Attention Is All You Need (NeurIPS 2017)",
  "author": "Vaswani, Ashish and Shazeer, Noam and Parmar, Niki",
  "journal": "NeurIPS",
  "year": 2017,
  "volume": null,
  "number": null,
  "pages": "5998-6008",
  "doi": null,
  "abstract": "The dominant sequence transduction models are based on complex recurrent or convolutional neural networks.",
  "keywords": "attention; transformer",
  "publisher": null,
  "issn": null,
  "isbn": null,
  "url": "https://arxiv.org/abs/1706.03762",
  "note": "经典 Transformer 论文",
  "entry_type": "inproceedings",
  "language": "en",
  "user_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
  "created_at": "2026-11-18T09:15:02",
  "updated_at": "2026-11-18T10:02:17",
  "user": {
    "id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31",
    "username": "lowenve",
    "email": "lowenve@example.com",
    "first_name": "Wen"
  }
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 422 | 参数校验失败 | UUID 非法或请求体字段类型错误 |
| 500 | 服务端错误 | 唯一约束冲突或数据库更新失败 |

---

### 6. 为文献补传 PDF

- **URL**：`/epp/literature/{literature_uuid}/upload`
- **请求方法**：POST
- **功能介绍**：为已有文献补传 PDF 文件

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| file | body | file | 是 | 由用户本地选择并提交的 PDF 文件，multipart/form-data；后缀、文件头和大小的校验规则同创建接口 |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| uuid | string | 文献文件唯一标识（UUID） |
| literature_id | string | 所属文献 UUID |
| file | string | 文件在服务端的存储路径 |
| file_type | string | 文件类型，固定为 `main` |
| description | string \| null | 文件描述，固定为 `Uploaded PDF` |
| author_id | string \| null | 上传者用户 ID |

**响应示例：**

```json
{
  "uuid": "9c1f2b3a-5d4e-11ef-9f10-0242ac120004",
  "literature_id": "6a2f8d1c-4c2e-11ef-8b31-0242ac120003",
  "file": "/srv/loongtex/literature/8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31/3d2a7c9e-8b10-4e5f-9a6b-1c2d3e4f5a6b.pdf",
  "file_type": "main",
  "description": "Uploaded PDF",
  "author_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 400 | 文件类型不合法 | 文件名后缀不是 `.pdf`，或文件头不含 `%PDF-` |
| 400 | 文件为空 | 上传的是空文件 |
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 | 文献不存在 | UUID 不存在，或不属于当前用户（越权请求不落盘） |
| 413 | 文件超出大小限制 | 文件超过 200MB |
| 422 | 参数校验失败 | UUID 非法或未携带 `file` 字段 |
| 500 | 服务端错误 | 文件写盘失败或数据库写入失败（已删除刚保存的文件） |

---

### 7. 删除文献

- **URL**：`/epp/literature/{literature_uuid}`
- **请求方法**：DELETE
- **功能介绍**：删除文献及其磁盘文件

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

无响应体，成功返回 HTTP 204。

**响应示例：**

```json
{}
```

> 成功时为 204 No Content，无响应体；此处仅示意。

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

## 场景二：打开原文与批注

### 8. 获取文献附件列表

- **URL**：`/epp/literature/{literature_uuid}/files/list`
- **请求方法**：GET
- **功能介绍**：获取文献的附件列表

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

响应体为附件数组，数组项字段如下：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| [].uuid | string | 文件唯一标识（UUID）；用于 PDF 流式读取的 `literature_file_uuid` 或启动折叠的 `file_id` |
| [].literature_id | string | 所属文献 UUID |
| [].file | string | 文件在服务端的存储路径 |
| [].file_type | string | 文件类型，如 `main` |
| [].description | string \| null | 文件描述 |
| [].author_id | string \| null | 上传者用户 ID |

**响应示例：**

```json
[
  {
    "uuid": "9c1f2b3a-5d4e-11ef-9f10-0242ac120004",
    "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
    "file": "/srv/loongtex/literature/8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31/3d2a7c9e-8b10-4e5f-9a6b-1c2d3e4f5a6b.pdf",
    "file_type": "main",
    "description": "Uploaded PDF file",
    "author_id": "8f14e45f-ea2b-4c1d-9c2a-6f1f0f5e9d31"
  }
]
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 9. 流式读取 PDF 原文

- **URL**：`/epp/literature/files/{literature_file_uuid}`
- **请求方法**：GET
- **功能介绍**：流式读取 PDF 原文

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_file_uuid | path | string | 是 | 文献文件 UUID；来自附件列表 `GET /epp/literature/{uuid}/files/list` 的 `[].uuid` |
| Range | header | string | 否 | 字节范围，如 `bytes=0-499`；由 PDF 阅读器按当前页/滚动位置生成，用于分段加载 |

**返回值说明：**

响应体为 PDF 二进制流，相关响应头如下：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| Content-Type | string | 固定 `application/pdf` |
| Content-Length | int | 本次响应体的字节数 |
| Accept-Ranges | string | 固定 `bytes`，表示支持分段请求 |
| Content-Range | string | 仅带 Range 请求时返回，格式 `bytes start-end/total` |
| Access-Control-Expose-Headers | string | 暴露 `Accept-Ranges, Content-Range` 给前端 |

**响应示例：**

```json
{
  "status": 206,
  "headers": {
    "Content-Type": "application/pdf",
    "Content-Length": "524288",
    "Accept-Ranges": "bytes",
    "Content-Range": "bytes 0-524287/2097152",
    "Access-Control-Expose-Headers": "Accept-Ranges, Content-Range"
  },
  "body": "<PDF 二进制流>"
}
```

> 无 Range 请求头时返回 200；带 Range 时返回 206。

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 400 | 文件类型不合法 | 文件后缀不是 `.pdf` |
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 | 文件不存在 | 文件 UUID 不存在、不属于当前用户、不是 `main` 类型或磁盘文件丢失 |
| 422 | 参数校验失败 | `literature_file_uuid` 不是合法 UUID |

---

### 10. 保存 PDF 批注

- **URL**：`/epp/literature/files/update`
- **请求方法**：WebSocket
- **功能介绍**：接收并保存 PDF 批注增量

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| token | query | string | 是 | 登录后签发的 JWT；WebSocket 握手时通过 query 传递 |
| uuid | message | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid`，用于确定批注文件归属 |
| type | message | string | 是 | 消息类型，当前仅支持 `changeByte`；由前端 WS 协议固定填写 |
| content | message | bytes | 是 | 批注增量二进制数据，由前端 PDF 阅读器在用户批注操作后产生；服务端按 4 字节大端长度前缀追加写入 |

> 消息体为 MessagePack 二进制帧，客户端通过 `websocket.send_bytes()` 发送。

**返回值说明：**

服务端不返回业务数据，仅保持连接；收到的合法增量会追加写入 `{用户ID}/{文献UUID}.dat`。

| 字段名 | 类型 | 说明 |
|--------|------|------|
| close.code | int | 4401 表示 token 无效；4403 表示文献不存在或不属于当前用户 |

**响应示例：**

```json
{
  "close": {
    "code": 4401,
    "reason": ""
  }
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 4401 | 未认证 | `token` 缺失、无效或过期 |
| 4403 | 无权访问 | 消息中的文献 UUID 不存在或不属于当前用户 |

> `uuid` 非法、`type` 未知或 `content` 不是二进制时，该帧被直接忽略，连接不关闭。

---

## 场景三：触发与控制折叠任务

### 11. 启动折叠任务

- **URL**：`/epp/literature/{literature_uuid}/fold`
- **请求方法**：POST
- **功能介绍**：启动或复用文献折叠任务

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| file_id | body | string | 否 | 源文件 UUID；来自附件列表 `[].uuid`。缺省取该文献**最早上传**的 `main` 文件（补传新 PDF 后仍会命中旧文件，需显式传新文件 ID） |
| force | body | boolean | 否 | 强制重新解析与折叠，忽略已有结果，默认 `false`；由前端“重新折叠”操作传入 |
| retry_failed | body | boolean | 否 | 跳过“直接复用”判断，重新执行失败/未完成的节，默认 `false`；由前端“重试失败章节”操作传入 |

> 请求体本身可省略。若已有完整且与当前 prompt/模型/解析器版本一致的结果，服务端直接复用并返回 200。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| literature_id | string | 文献 UUID |
| document_id | string | 解析文档 ID，当前固定 `d1` |
| fold_id | string | 折叠结果 ID，当前固定 `f1` |
| status | string | 任务状态；新建为 `queued`，复用为 `finished` |
| reused | boolean | 是否复用了已有结果 |
| channel | string | Redis 事件频道，格式 `ws:literature:{uuid}`；与第 12 个接口订阅的频道一致 |
| status_url | string | 状态查询地址；可直接用于第 13 个接口 |

**响应示例：**

```json
{
  "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "document_id": "d1",
  "fold_id": "f1",
  "status": "queued",
  "reused": false,
  "channel": "ws:literature:0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "status_url": "/epp/literature/0b7e4c2a-3f6d-11ef-9a1b-0242ac120002/fold/status"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 无 `main` 文件、文件不在文献目录下或磁盘文件缺失 |
| 409 / fold_already_running | 折叠任务运行中 | 同一文献已有未结束的任务 |
| 422 | 参数校验失败 | UUID、`file_id` 非法或请求体字段类型错误 |

---

### 12. 订阅折叠进度

- **URL**：`/epp/literature/{literature_uuid}/fold/ws`
- **请求方法**：WebSocket
- **功能介绍**：订阅折叠任务实时进度

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| token | query | string | 是 | 登录后签发的 JWT；WebSocket 握手时通过 query 传递 |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

连接成功后，服务端先发送一条当前状态快照，随后转发 Redis 中的 JSON-RPC 事件。所有消息字段如下：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| jsonrpc | string | 固定 `1.0` |
| method | string | 事件方法名，取值见下表 |
| params | object | 事件参数，随 `method` 变化 |

**method 与 params：**

| method | 触发时机 | params 主要字段 |
|--------|----------|-----------------|
| loongtex/literatureFoldStatus | 连接后立即发送 | 与状态查询接口一致；无记录时 `status: "none"` |
| loongtex/literatureFoldStart | 解析完成、开始逐节折叠 | `event`、`literature_id`、`document_id`、`fold_id`、`total_sections`、`reused_document`、`model` |
| loongtex/literatureFoldProgress | 解析或图集抽取有进度 | `event`、`stage`（`parse`/`figures`）、`done`、`total`、`current_page`（图集阶段） |
| loongtex/literatureFoldSection | 单节折叠完成 | `event`、`section_id`、`status`、`done`、`partial`、`total`、`units`、`units_total`、`units_fallback`、`units_soft_fallback`、`parts`、`warnings` |
| loongtex/literatureFoldWarning | 出现非致命问题 | `event`、`code`、`message`，可能含 `section_id`、`page` |
| loongtex/literatureFoldEnd | 任务结束 | `event`、`literature_id`、`document_id`、`fold_id`、`status`、`sections_done`、`sections_partial`、`sections_failed`、`units_total`、`units_fallback`、`units_soft_fallback`、`figures_found`、`figures_failed`、`figures_expected`、`figures_missing`、`figures_reused`、`figures_warnings`、`usage`、`elapsed_seconds` |
| loongtex/literatureFoldError | 任务失败 | `event`、`literature_id`、`code`、`message` |
| loongtex/literatureFoldCanceled | 任务被取消 | `event`、`literature_id`、`fold_id` |

**响应示例：**

```json
{"jsonrpc":"1.0","method":"loongtex/literatureFoldStatus","params":{"literature_id":"0b7e4c2a-3f6d-11ef-9a1b-0242ac120002","document_id":"d1","fold_id":"f1","status":"running","stage":"fold","done":3,"total":8,"percent":37,"current_section":"S3","started_at":1763457153.42,"updated_at":1763457168.11,"ended_at":null,"sections_done":3,"sections_partial":0,"sections_failed":0,"units_total":42,"units_fallback":1,"units_soft_fallback":2,"figures_found":0,"figures_failed":0,"figures_reused":false,"current_page":0,"warnings":[],"error":null}}
```

```json
{"jsonrpc":"1.0","method":"loongtex/literatureFoldSection","params":{"event":"section","section_id":"S3","status":"done","done":4,"partial":0,"total":8,"units":6,"units_total":6,"units_fallback":0,"units_soft_fallback":0,"parts":1,"warnings":[]}}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 4401 | 未认证 | `token` 缺失、无效或过期 |
| 4403 | 无权访问 | 文献不存在或不属于当前用户 |

---

### 13. 查询折叠状态

- **URL**：`/epp/literature/{literature_uuid}/fold/status`
- **请求方法**：GET
- **功能介绍**：查询折叠任务状态

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| literature_id | string | 文献 UUID |
| document_id | string | 解析文档 ID |
| fold_id | string | 折叠结果 ID |
| status | string | 状态：`queued` / `parsing` / `running` / `canceling` / `finished` / `failed` / `canceled` / `interrupted` |
| stage | string | 当前阶段：`queued` / `parse` / `fold` / `figures` / `done` / `error` / `canceled` / `interrupted` |
| done | int | 已完成节数（图集阶段为图进度时另有字段区分） |
| total | int | 可折叠总节数 |
| percent | int | 完成百分比，`done / total` |
| current_section | string \| null | 当前处理的章节 ID |
| started_at | float \| null | 开始时间（Unix 秒） |
| updated_at | float \| null | 最近更新时间（Unix 秒） |
| ended_at | float \| null | 结束时间（Unix 秒） |
| sections_done | int | 成功完成的节数 |
| sections_partial | int | 部分完成的节数 |
| sections_failed | int | 失败的节数 |
| units_total | int | 参与折叠的正文单元总数 |
| units_fallback | int | 使用硬兜底的单元数 |
| units_soft_fallback | int | 使用软兜底（短标签/图注等）的单元数 |
| figures_found | int | 抽取到的图片数 |
| figures_failed | int | 抽取失败的图片数 |
| figures_reused | boolean | 图集是否复用 |
| current_page | int | 图集抽取的当前页码 |
| warnings | array | 警告列表，元素通常为 `{code, message}` 对象 |
| warnings[].code | string | 警告码 |
| warnings[].message | string | 警告描述 |
| error | object \| null | 失败信息；无错误时为 `null` |
| error.code | string | 错误码 |
| error.message | string | 错误描述 |

**响应示例：**

```json
{
  "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "document_id": "d1",
  "fold_id": "f1",
  "status": "running",
  "stage": "fold",
  "done": 3,
  "total": 8,
  "percent": 37,
  "current_section": "S3",
  "started_at": 1763457153.42,
  "updated_at": 1763457168.11,
  "ended_at": null,
  "sections_done": 3,
  "sections_partial": 0,
  "sections_failed": 0,
  "units_total": 42,
  "units_fallback": 1,
  "units_soft_fallback": 2,
  "figures_found": 0,
  "figures_failed": 0,
  "figures_reused": false,
  "current_page": 0,
  "warnings": [],
  "error": null
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | Redis 与本地 status.json 均无记录 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 14. 取消折叠任务

- **URL**：`/epp/literature/{literature_uuid}/fold/cancel`
- **请求方法**：POST
- **功能介绍**：取消正在运行的折叠任务

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| literature_id | string | 文献 UUID |
| cancelled | boolean | 是否已发出取消信号 |
| status | string | 取消后的状态，固定 `canceling` |

**响应示例：**

```json
{
  "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "cancelled": true,
  "status": "canceling"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 409 / fold_not_running | 没有运行中的任务 | 当前无 `queued` / `running` / `parsing` / `canceling` 状态任务 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 15. 删除折叠结果

- **URL**：`/epp/literature/{literature_uuid}/fold`
- **请求方法**：DELETE
- **功能介绍**：删除折叠结果数据

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

无响应体，成功返回 HTTP 204；同时清理 Redis 中的状态与取消标记。

**响应示例：**

```json
{}
```

> 成功时为 204 No Content，无响应体；此处仅示意。

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 409 / fold_already_running | 折叠运行中 | 任务尚未结束，禁止删除 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

## 场景四：读取折叠结果

### 16. 读取整篇折叠文档

- **URL**：`/epp/literature/{literature_uuid}/fold`
- **请求方法**：GET
- **功能介绍**：读取整篇折叠文档

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| level | query | string | 否 | 折叠等级：`topic` / `takeaway` / `key` / `brief` / `full`，由前端当前缩放层级决定；缺省返回全部字段 |
| section | query | string | 否 | 只读取指定章节 ID，如 `S2`；来自章节列表或折叠文档的 `sections[].id` |
| partial | query | boolean | 否 | 是否允许返回未完成内容，默认 `false`；前端在折叠进行中预览时传 `true`，此时不因缺节返回 409 |
| include | query | string | 否 | 逗号分隔的附加内容：`figures`（图集与资产）、`tables`（表格），由前端按视图需要选择；任一出现时附带阅读顺序 `flow` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| format | string | 固定 `loongtex/literature-fold` |
| version | int | 契约版本，当前 `1` |
| document_id | string | 解析文档 ID |
| fold_id | string | 折叠结果 ID |
| literature_id | string | 文献 UUID |
| lang | string | 文档语言，如 `en` / `zh` |
| title | string | 文档标题 |
| authors | array | 作者名列表 |
| levels | array | 支持的折叠等级：`topic`、`takeaway`、`key`、`brief`、`full` |
| written | array | 由模型生成的三级：`topic`、`takeaway`、`key` |
| partial | boolean | 是否包含未完成内容 |
| provenance | object | 生成来源信息 |
| provenance.made_with | string | 生成器标识，如 `loongtex-literature-fold 1.0` |
| provenance.exported | string | 导出时间（UTC，ISO 8601） |
| provenance.ai_generated | boolean | 是否包含模型生成结果 |
| provenance.model | string | 使用的模型名；纯本地兜底时为空串 |
| provenance.local | boolean | 是否完全由本地兜底生成 |
| stats | object | 文档解析统计 |
| stats.sections | int | 章节数 |
| stats.units | int | 正文单元数 |
| stats.sentences | int | 句子数 |
| stats.chars | int | 正文字符数 |
| stats.foldable_units | int | 可折叠单元数 |
| stats.blocks | int | PDF 内容块数 |
| stats.tables | int | 表格数 |
| stats.equations | int | 公式数 |
| stats.footnotes | int | 脚注数 |
| stats.captions | int | 图注/表注数 |
| stats.figure_texts_skipped | int | 被跳过的图框内文字行数 |
| stats.figure_zones_rejected | int | 被判为非图的区域数 |
| warnings | array | 文档级警告列表 |
| warnings[].code | string | 警告码 |
| warnings[].message | string | 警告描述 |
| sections | array | 章节列表 |
| sections[].id | string | 章节 ID，如 `S1`；用于单节读取接口与单节 token 视图接口的 `section_id` |
| sections[].number | string | 章节编号，如 `1` |
| sections[].title | string | 章节标题 |
| sections[].depth | int | 标题层级 |
| sections[].kind | string | 章节类型，通常为 `section` |
| sections[].status | string | 折叠状态：`done` / `partial` / `local_fallback` / `local`（无模型结果时的本地兜底，仅未完成内容会出现） |
| sections[].takeaway | string | 章节级 takeaway |
| sections[].topic | string | 章节级 topic |
| sections[].topic_source | string | topic 来源：`verbatim` / `fallback` / `empty` |
| sections[].units | array | 正文单元列表，内容随 `level` 变化 |
| sections[].units[].id | string | 单元 ID |
| sections[].units[].kind | string | 单元类型，如 `paragraph` / `caption` / `table` / `equation` |
| sections[].units[].foldable | boolean | 是否参与折叠 |
| sections[].units[].role | string | 论证角色：`context` / `gap` / `claim` / `method` / `setup` / `result` / `analysis` / `limitation` |
| sections[].units[].full | string | 原文全文 |
| sections[].units[].sentences | array | 句子列表；每项含 `i`（序号）、`text`、`start`、`end` |
| sections[].units[].evidence | array | 作为 brief 依据的句子下标 |
| sections[].units[].brief | array | 证据句原文列表 |
| sections[].units[].key | string | Key 级摘要 |
| sections[].units[].takeaway | string | Takeaway 级摘要 |
| sections[].units[].topic | string | Topic 级标签 |
| sections[].units[].topic_source | string | topic 来源 |
| sections[].units[].fallback | boolean | 是否使用本地兜底 |
| sections[].units[].suppressed | boolean | 可选；目录/脚注等不折叠内容被抑制时为 `true` |
| sections[].units[].soft_fallback | boolean | 可选；短标签等软兜底时为 `true` |
| figures | array | 图集列表；仅 `include=figures` 时非空 |
| figures[].id | string | 图片 ID，如 `F1`；用于图片详情接口的 `figure_id` |
| figures[].label | string | 图号，如 `Figure 1` |
| figures[].kind | string | `figure` 或 `table` |
| figures[].section_id | string | 所属章节 ID |
| figures[].caption_unit_id | string | 图注单元 ID |
| figures[].anchor_unit_id | string \| null | 锚定单元 ID |
| figures[].order | int | 章节内顺序 |
| figures[].page | int | 页码 |
| figures[].bbox | array | 归一化坐标 `[x0, y0, x1, y1]` |
| figures[].asset_id | string | 内容寻址资产 ID（SHA-256）；用于图片二进制接口的 `asset_id` |
| figures[].provenance | object | 图片来源信息 |
| figures[].warnings | array | 图片级警告 |
| assets | object | 资产元数据映射，键为 `asset_id` |
| assets.{id}.asset_id | string | 资产 ID |
| assets.{id}.mime | string | 原始图片 MIME |
| assets.{id}.width | int | 原图宽度 |
| assets.{id}.height | int | 原图高度 |
| assets.{id}.bytes | int | 原始字节数 |
| assets.{id}.variants | object | 变体信息，含 `original` / `display` / `thumb` |
| assets.{id}.created_at | string | 资产创建时间（UTC） |
| tables | array | 表格列表；仅 `include=tables` 时非空 |
| tables[].id | string | 表格单元 ID |
| tables[].kind | string | 固定 `table` |
| tables[].label | string | 表号，如 `TABLE II` |
| tables[].caption_unit_id | string \| null | 关联的表注单元 ID |
| tables[].page | int | 页码 |
| tables[].bbox | array | 归一化坐标 |
| tables[].boxes | array | 跨页表格的多段坐标 |
| tables[].page_start | int | 起始页 |
| tables[].page_end | int | 结束页 |
| tables[].rows | int | 行数 |
| tables[].cols | int | 列数 |
| tables[].full | string | 行文本，每行 `cell \| cell` |
| tables[].html | string | 白名单清洗后的表格 HTML |
| flow | array | 阅读顺序；`include` 含 `figures` 或 `tables` 时返回 |
| flow[].type | string | 块类型：`unit` / `figure` / `table` |
| flow[].id | string | 对应单元/图片/表格 ID；图片 ID 可直接作为图片详情接口的 `figure_id` |
| figures_status | string | 图集状态：`pending` / `partial` / `ready` |
| figure_set_version | string | 图集契约版本，如 `fs1` |

> `level` 会裁剪 `sections[].units`：`topic` 时 `units` 为空数组；`takeaway` 时每项只含 `id`、`takeaway`；`brief` 时含 `id`、`kind`、`foldable`、`evidence`、`brief`；`key` 时含 `id`、`kind`、`foldable`、`key`；`full` 时含 `id`、`kind`、`foldable`、`full`、`sentences`；缺省（不传 `level`）时返回上述全部字段。非可折叠单元在低层级下仍原样返回 `full`。
>
> `section` 指定时响应中的 `partial` 固定为 `true`；但若该节尚未完成且未显式传 `partial=true`，仍会返回 409 `section_not_ready`。

**响应示例：**

```json
{
  "format": "loongtex/literature-fold",
  "version": 1,
  "document_id": "d1",
  "fold_id": "f1",
  "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "lang": "en",
  "title": "Attention Is All You Need",
  "authors": ["Ashish Vaswani", "Noam Shazeer"],
  "levels": ["topic", "takeaway", "key", "brief", "full"],
  "written": ["topic", "takeaway", "key"],
  "partial": false,
  "provenance": {
    "made_with": "loongtex-literature-fold 1.0",
    "exported": "2026-11-18T09:20:00Z",
    "ai_generated": true,
    "model": "deepseek-flash",
    "local": false
  },
  "stats": {
    "sections": 8,
    "units": 24,
    "sentences": 96,
    "chars": 32768,
    "foldable_units": 20,
    "blocks": 31,
    "tables": 1,
    "equations": 2,
    "footnotes": 3,
    "captions": 4,
    "figure_texts_skipped": 0,
    "figure_zones_rejected": 1
  },
  "warnings": [],
  "sections": [
    {
      "id": "S1",
      "number": "1",
      "title": "Introduction",
      "depth": 1,
      "kind": "section",
      "status": "done",
      "takeaway": "Recurrent models are limited by sequential computation.",
      "topic": "Recurrent models",
      "topic_source": "verbatim",
      "units": [
        {
          "id": "S1-U1",
          "kind": "paragraph",
          "foldable": true,
          "role": "claim",
          "full": "Recurrent neural networks, long short-term memory and gated recurrent neural networks in particular, have been firmly established as state of the art approaches in sequence modeling.",
          "sentences": [
            {
              "i": 0,
              "text": "Recurrent neural networks, long short-term memory and gated recurrent neural networks in particular, have been firmly established as state of the art approaches in sequence modeling.",
              "start": 0,
              "end": 194
            }
          ],
          "evidence": [0],
          "brief": [
            "Recurrent neural networks, long short-term memory and gated recurrent neural networks in particular, have been firmly established as state of the art approaches in sequence modeling."
          ],
          "key": "Recurrent models dominate sequence modeling but are inherently sequential.",
          "takeaway": "Recurrent models dominate sequence modeling but are inherently sequential.",
          "topic": "Recurrent models",
          "topic_source": "verbatim",
          "fallback": false
        }
      ]
    }
  ],
  "figures": [],
  "assets": {},
  "tables": [],
  "flow": [],
  "figures_status": "",
  "figure_set_version": ""
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | 尚未执行折叠 |
| 404 / section_not_found | 章节不存在 | `section` 指定的章节 ID 不存在 |
| 409 / fold_not_ready | 折叠尚未完成 | 存在未完成的节且 `partial=false`；`meta` 含 `missing`、`done`、`total` |
| 409 / section_not_ready | 章节尚未完成 | 指定章节未折叠且 `partial=false` |
| 422 / invalid_level | 折叠等级非法 | `level` 不在五个合法值内 |
| 422 | 参数校验失败 | UUID 非法或 `partial` 不是布尔值 |

---

### 17. 获取折叠章节列表

- **URL**：`/epp/literature/{literature_uuid}/fold/sections`
- **请求方法**：GET
- **功能介绍**：获取折叠章节列表

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| literature_id | string | 文献 UUID |
| fold_id | string | 折叠结果 ID |
| sections | array | 章节列表 |
| sections[].id | string | 章节 ID；用于单节读取与单节 token 视图接口的 `section_id` |
| sections[].number | string | 章节编号 |
| sections[].title | string | 章节标题 |
| sections[].depth | int | 标题层级 |
| sections[].kind | string | 章节类型 |
| sections[].status | string | 折叠状态：`done` / `partial` / `local_fallback` / `pending` / `skipped` |
| sections[].units_count | int | 章节内的正文单元总数 |

**响应示例：**

```json
{
  "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "fold_id": "f1",
  "sections": [
    {
      "id": "S1",
      "number": "1",
      "title": "Introduction",
      "depth": 1,
      "kind": "section",
      "status": "done",
      "units_count": 12
    },
    {
      "id": "S2",
      "number": "2",
      "title": "Background",
      "depth": 1,
      "kind": "section",
      "status": "pending",
      "units_count": 8
    }
  ]
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | 尚未执行折叠 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 18. 读取单个章节

- **URL**：`/epp/literature/{literature_uuid}/fold/sections/{section_id}`
- **请求方法**：GET
- **功能介绍**：读取单个章节折叠结果

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| section_id | path | string | 是 | 章节 ID，如 `S2`；来自章节列表 `sections[].id`、折叠文档 `sections[].id` 或 token 地图 `sections[].id` |
| level | query | string | 否 | 折叠等级：`topic` / `takeaway` / `key` / `brief` / `full`，由前端当前缩放层级决定 |
| partial | query | boolean | 否 | 是否允许返回未完成章节，默认 `false`；前端在折叠进行中预览时传 `true` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | string | 章节 ID |
| number | string | 章节编号 |
| title | string | 章节标题 |
| depth | int | 标题层级 |
| kind | string | 章节类型 |
| status | string | 折叠状态：`done` / `partial` / `local_fallback` / `local`（无模型结果时的本地兜底，仅未完成内容会出现） |
| takeaway | string | 章节级 takeaway |
| topic | string | 章节级 topic |
| topic_source | string | topic 来源：`verbatim` / `fallback` / `empty` |
| units | array | 正文单元列表，字段随 `level` 变化 |
| units[].id | string | 单元 ID |
| units[].kind | string | 单元类型 |
| units[].foldable | boolean | 是否参与折叠 |
| units[].role | string | 论证角色 |
| units[].full | string | 原文全文 |
| units[].sentences | array | 句子列表，每项含 `i`、`text`、`start`、`end` |
| units[].evidence | array | 证据句下标 |
| units[].brief | array | 证据句原文 |
| units[].key | string | Key 级摘要 |
| units[].takeaway | string | Takeaway 级摘要 |
| units[].topic | string | Topic 级标签 |
| units[].topic_source | string | topic 来源 |
| units[].fallback | boolean | 是否本地兜底 |
| units[].suppressed | boolean | 可选；内容被抑制时为 `true` |
| units[].soft_fallback | boolean | 可选；软兜底时为 `true` |

**响应示例：**

```json
{
  "id": "S2",
  "number": "2",
  "title": "Background",
  "depth": 1,
  "kind": "section",
  "status": "done",
  "takeaway": "Prior work reduces sequential computation with convolutional architectures.",
  "topic": "Background",
  "topic_source": "verbatim",
  "units": [
    {
      "id": "S2-U1",
      "kind": "paragraph",
      "foldable": true,
      "role": "context",
      "full": "The goal of reducing sequential computation also forms the foundation of the Extended Neural GPU, ByteNet and ConvS2S.",
      "sentences": [
        {
          "i": 0,
          "text": "The goal of reducing sequential computation also forms the foundation of the Extended Neural GPU, ByteNet and ConvS2S.",
          "start": 0,
          "end": 128
        }
      ],
      "evidence": [0],
      "brief": [
        "The goal of reducing sequential computation also forms the foundation of the Extended Neural GPU, ByteNet and ConvS2S."
      ],
      "key": "Convolutional models also aim to reduce sequential computation.",
      "takeaway": "Convolutional models also aim to reduce sequential computation.",
      "topic": "Convolutional models",
      "topic_source": "verbatim",
      "fallback": false
    }
  ]
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | 尚未执行折叠 |
| 404 / section_not_found | 章节不存在 | `section_id` 不在文档章节中 |
| 409 / section_not_ready | 章节尚未完成 | 该节未折叠且 `partial=false` |
| 422 / invalid_level | 折叠等级非法 | `level` 不在五个合法值内 |
| 422 | 参数校验失败 | UUID 非法或 `partial` 不是布尔值 |

---

### 19. 获取章节 token 地图

- **URL**：`/epp/literature/{literature_uuid}/fold/reader`
- **请求方法**：GET
- **功能介绍**：获取章节 token 地图

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| format | string | 固定 `loongtex/literature-reader` |
| version | int | 契约版本，当前 `2` |
| document_id | string | 解析文档 ID |
| fold_id | string | 折叠结果 ID |
| fold_revision | string | 折叠内容版本摘要；任一节重折、换模型或换 prompt 都会变化 |
| tokenizer_version | string | 分词器版本，如 `tk-1` |
| literature_id | string | 文献 UUID |
| lang | string | 文档语言 |
| title | string | 文档标题 |
| authors | array | 作者名列表 |
| levels | array | 支持的折叠等级 |
| written | array | 模型生成的三级 |
| partial | boolean | 是否存在未完成的节 |
| sections | array | 章节地图列表 |
| sections[].id | string | 章节 ID；用于单节 token 视图接口的 `section_id` |
| sections[].number | string | 章节编号 |
| sections[].title | string | 章节标题 |
| sections[].depth | int | 标题层级 |
| sections[].kind | string | 章节类型 |
| sections[].page_start | int \| null | 起始页 |
| sections[].page_end | int \| null | 结束页 |
| sections[].status | string | 折叠状态：`done` / `partial` / `local_fallback` / `pending` / `skipped` |
| sections[].units_total | int | 可折叠单元数 |
| sections[].units_fallback | int | 使用硬兜底的单元数 |
| sections[].tokenizer_version | string | 该视图的分词器版本 |
| sections[].reader | object | 章节级 token 视图 |
| sections[].reader.take | array | takeaway 的 token 流 |
| sections[].reader.topic | array | topic 的 token 流，token 带 `k` 映射 |
| sections[].units | array | 地图模式下固定为空数组 |
| sections[].tables | array | 地图模式下固定为空数组 |

> token 对象字段：`t`（文本）、`s`（为 1 表示其后有空格）、`x`（公式内容）、`m`（映射到的原文 token 下标）、`k`（映射到的 takeaway token 下标）。

**响应示例：**

```json
{
  "format": "loongtex/literature-reader",
  "version": 2,
  "document_id": "d1",
  "fold_id": "f1",
  "fold_revision": "a1b2c3d4e5f60718",
  "tokenizer_version": "tk-1",
  "literature_id": "0b7e4c2a-3f6d-11ef-9a1b-0242ac120002",
  "lang": "en",
  "title": "Attention Is All You Need",
  "authors": ["Ashish Vaswani", "Noam Shazeer"],
  "levels": ["topic", "takeaway", "key", "brief", "full"],
  "written": ["topic", "takeaway", "key"],
  "partial": false,
  "sections": [
    {
      "id": "S1",
      "number": "1",
      "title": "Introduction",
      "depth": 1,
      "kind": "section",
      "page_start": 1,
      "page_end": 2,
      "status": "done",
      "units_total": 12,
      "units_fallback": 0,
      "tokenizer_version": "tk-1",
      "reader": {
        "take": [
          {"t": "Recurrent", "s": 1},
          {"t": "models", "s": 1},
          {"t": "dominate", "s": 1},
          {"t": "sequence", "s": 1},
          {"t": "modeling", "s": 1},
          {"t": "but", "s": 1},
          {"t": "are", "s": 1},
          {"t": "inherently", "s": 1},
          {"t": "sequential", "s": 1},
          {"t": "."}
        ],
        "topic": [
          {"t": "Recurrent", "k": 0},
          {"t": "models", "k": 1}
        ]
      },
      "units": [],
      "tables": []
    }
  ]
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | 尚未执行折叠 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 20. 读取单节 token 视图

- **URL**：`/epp/literature/{literature_uuid}/fold/reader/sections/{section_id}`
- **请求方法**：GET
- **功能介绍**：读取单节词级 token 视图

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| section_id | path | string | 是 | 章节 ID，如 `S2`；来自章节列表 `sections[].id`、折叠文档 `sections[].id` 或 token 地图 `sections[].id` |
| include | query | string | 否 | 逗号分隔的附加内容；`figures` 表示附带该节图集与资产，由前端在图集视图下传入 |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | string | 章节 ID |
| number | string | 章节编号 |
| title | string | 章节标题 |
| depth | int | 标题层级 |
| kind | string | 章节类型 |
| page_start | int \| null | 起始页 |
| page_end | int \| null | 结束页 |
| status | string | 折叠状态：`done` / `partial` / `local_fallback` / `pending` / `skipped` |
| units_total | int | 可折叠单元数 |
| units_fallback | int | 使用硬兜底的单元数 |
| fold_revision | string | 折叠内容版本摘要 |
| tokenizer_version | string | 分词器版本 |
| reader | object | 章节级 token 视图 |
| reader.take | array | takeaway 的 token 流 |
| reader.topic | array | topic 的 token 流 |
| units | array | 词级正文单元列表 |
| units[].id | string | 单元 ID |
| units[].kind | string | 单元类型 |
| units[].foldable | boolean | 是否参与折叠 |
| units[].page | int \| null | 页码 |
| units[].bbox | array \| null | 归一化坐标 `[x0, y0, x1, y1]` |
| units[].boxes | array | 跨页/多段坐标列表 |
| units[].page_start | int \| null | 起始页 |
| units[].page_end | int \| null | 结束页 |
| units[].role | string | 论证角色 |
| units[].fallback | boolean | 是否本地兜底 |
| units[].suppressed | boolean | 可选；内容被抑制时为 `true` |
| units[].soft_fallback | boolean | 可选；软兜底时为 `true` |
| units[].reader | object | 单元的 token 视图 |
| units[].reader.toks | array | 原文 token 流 |
| units[].reader.sents | array | 句子 token 区间，每项 `[start, end]` |
| units[].reader.ev | array | 证据句下标 |
| units[].reader.key | array | Key 的 token 流，token 的 `m` 指回原文 token |
| units[].reader.tn | int | Key 中 takeaway 部分的 token 数 |
| units[].reader.topic | array | topic token 流，token 的 `k` 指回 Key token |
| tables | array | 该节表格原子块，字段同整篇接口的 `tables` |
| flow | array | 该节阅读顺序 |
| flow[].type | string | 块类型：`unit` / `figure` / `table` |
| flow[].id | string | 对应单元/图片/表格 ID；图片 ID 可直接作为图片详情接口的 `figure_id` |
| figures | array | 该节图集；仅 `include=figures` 时非空，子字段见第 16 个接口的 `figures[]` |
| assets | object | 资产元数据映射；仅 `include=figures` 时非空，子字段见第 16 个接口的 `assets` |
| figures_status | string | 图集状态：`pending` / `partial` / `ready` |
| figure_set_version | string | 图集契约版本 |

**响应示例：**

```json
{
  "id": "S1",
  "number": "1",
  "title": "Introduction",
  "depth": 1,
  "kind": "section",
  "page_start": 1,
  "page_end": 2,
  "status": "done",
  "units_total": 12,
  "units_fallback": 0,
  "fold_revision": "a1b2c3d4e5f60718",
  "tokenizer_version": "tk-1",
  "reader": {
    "take": [
      {"t": "Recurrent", "s": 1},
      {"t": "models", "s": 1},
      {"t": "dominate", "s": 1},
      {"t": "sequence", "s": 1},
      {"t": "modeling"}
    ],
    "topic": [
      {"t": "Recurrent", "k": 0},
      {"t": "models", "k": 1}
    ]
  },
  "units": [
    {
      "id": "S1-U1",
      "kind": "paragraph",
      "foldable": true,
      "page": 1,
      "bbox": [0.12, 0.18, 0.88, 0.32],
      "boxes": [[0.12, 0.18, 0.88, 0.32]],
      "page_start": 1,
      "page_end": 1,
      "role": "claim",
      "fallback": false,
      "reader": {
        "toks": [
          {"t": "Recurrent", "s": 1},
          {"t": "neural", "s": 1},
          {"t": "networks", "s": 1},
          {"t": "dominate", "s": 1},
          {"t": "sequence", "s": 1},
          {"t": "modeling", "s": 1},
          {"t": "but", "s": 1},
          {"t": "are", "s": 1},
          {"t": "sequential"}
        ],
        "sents": [[0, 9]],
        "ev": [0],
        "key": [
          {"t": "Recurrent", "s": 1, "m": 0},
          {"t": "models", "s": 1, "m": 1},
          {"t": "are", "s": 1, "m": 7},
          {"t": "sequential", "m": 8},
          {"t": "."}
        ],
        "tn": 4,
        "topic": [
          {"t": "Recurrent", "k": 0},
          {"t": "models", "k": 1}
        ]
      }
    }
  ],
  "tables": [],
  "flow": [{"type": "unit", "id": "S1-U1"}],
  "figures": [],
  "assets": {},
  "figures_status": "ready",
  "figure_set_version": "fs1"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | 尚未执行折叠 |
| 404 / section_not_found | 章节不存在 | `section_id` 不在文档章节中 |
| 422 | 参数校验失败 | UUID 非法 |

---

### 21. 获取图片详情

- **URL**：`/epp/literature/{literature_uuid}/fold/figures/{figure_id}`
- **请求方法**：GET
- **功能介绍**：获取图片元数据与图注

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| figure_id | path | string | 是 | 图片 ID，如 `F1`；取自整篇/单节读取结果中的 `figures[].id` |

> `figure_id` 的获取方式：调用第 16 个接口时传 `include=figures`（整篇）或调用第 20 个接口时传 `include=figures`（单节），响应中的 `figures[].id` 即为本接口所需的 ID；阅读顺序 `flow[]` 中 `type` 为 `figure` 的 `id` 也是同一值。图片二进制请使用同一条 figure 的 `asset_id` 调用第 22 个接口。

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | string | 图片 ID |
| label | string | 图号，如 `Figure 1` |
| kind | string | `figure` 或 `table` |
| section_id | string | 所属章节 ID |
| caption_unit_id | string | 图注单元 ID |
| anchor_unit_id | string \| null | 锚定单元 ID |
| order | int | 章节内顺序 |
| page | int | 页码 |
| bbox | array | 归一化坐标 `[x0, y0, x1, y1]` |
| asset_id | string | 资产 ID（SHA-256）；用于图片二进制接口的 `asset_id` |
| provenance | object | 图片来源信息 |
| provenance.source | string | 来源，如 `mineru` / `mineru_panels` |
| provenance.extractor | string | 抽取器 |
| provenance.confidence | float | 置信度 |
| provenance.extractor_version | string | 抽取器版本 |
| warnings | array | 图片级警告，元素含 `code`、`message` |
| caption | string | 图注原文 |
| asset | object \| null | 资产元数据 |
| asset.asset_id | string | 资产 ID |
| asset.mime | string | 原始图片 MIME |
| asset.width | int | 原图宽度 |
| asset.height | int | 原图高度 |
| asset.bytes | int | 原始字节数 |
| asset.variants | object | 变体信息 |
| asset.variants.original.file | string | 原始文件名 |
| asset.variants.original.mime | string | 原始 MIME |
| asset.variants.original.bytes | int | 原始字节数 |
| asset.variants.display.file | string | 展示版文件名 |
| asset.variants.display.mime | string | 展示版 MIME |
| asset.variants.display.bytes | int | 展示版字节数 |
| asset.variants.thumb.file | string | 缩略图文件名 |
| asset.variants.thumb.mime | string | 缩略图 MIME |
| asset.variants.thumb.bytes | int | 缩略图字节数 |
| asset.created_at | string | 资产创建时间（UTC） |

**响应示例：**

```json
{
  "id": "F1",
  "label": "Figure 1",
  "kind": "figure",
  "section_id": "S3",
  "caption_unit_id": "S3-U9",
  "anchor_unit_id": "S3-U8",
  "order": 3,
  "page": 3,
  "bbox": [0.11, 0.62, 0.89, 0.91],
  "asset_id": "3f79bb7b435b05321651daefd374cdc681dc06f40f5e7a2c3f9b0e0d4c7a1b2c",
  "provenance": {
    "source": "mineru",
    "extractor": "mineru",
    "confidence": 0.95,
    "extractor_version": "fig-4"
  },
  "warnings": [],
  "caption": "Figure 1: The Transformer - model architecture.",
  "asset": {
    "asset_id": "3f79bb7b435b05321651daefd374cdc681dc06f40f5e7a2c3f9b0e0d4c7a1b2c",
    "mime": "image/png",
    "width": 1600,
    "height": 900,
    "bytes": 184320,
    "variants": {
      "original": {"file": "original.png", "mime": "image/png", "bytes": 184320},
      "display": {"file": "display.webp", "mime": "image/webp", "bytes": 92160},
      "thumb": {"file": "thumb.webp", "mime": "image/webp", "bytes": 4096}
    },
    "created_at": "2026-11-18T09:18:12Z"
  }
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 文献缺少可用的 `main` 文件 |
| 404 / fold_not_found | 折叠记录不存在 | 尚未执行折叠 |
| 404 / figures_not_found | 图集不存在 | 尚未抽取图片 |
| 404 / figure_not_found | 图片不存在 | `figure_id` 不在图集中 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 22. 获取图片资产

- **URL**：`/epp/literature/{literature_uuid}/assets/{asset_id}/{variant}`
- **请求方法**：GET
- **功能介绍**：获取图片二进制资产

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID；来自创建接口返回的 `uuid` 或文献列表的 `[].uuid` |
| asset_id | path | string | 是 | 资产 ID，64 位小写十六进制 SHA-256；取自 `figures[].asset_id` |
| variant | path | string | 是 | 变体枚举：`original`（原图）/ `display`（最长边 1600px）/ `thumb`（最长边 320px），由前端按展示场景选择 |

**返回值说明：**

响应体为图片二进制流，相关响应头如下：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| Content-Type | string | 图片 MIME，如 `image/webp` / `image/png` |
| Content-Length | int | 响应体字节数 |
| ETag | string | 资产 ID 的强校验值，格式 `"{asset_id}"` |
| Cache-Control | string | 固定 `private, max-age=86400` |
| X-Content-Type-Options | string | 固定 `nosniff` |

**响应示例：**

```json
{
  "status": 200,
  "headers": {
    "Content-Type": "image/webp",
    "Content-Length": "92160",
    "ETag": "\"3f79bb7b435b05321651daefd374cdc681dc06f40f5e7a2c3f9b0e0d4c7a1b2c\"",
    "Cache-Control": "private, max-age=86400",
    "X-Content-Type-Options": "nosniff"
  },
  "body": "<图片二进制流>"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / asset_not_found | 资产不存在 | 资产 ID 非法、未被该文献引用、变体名非法或文件缺失 |
| 422 | 参数校验失败 | `literature_uuid` 不是合法 UUID |

---

### 23. 启动 prime 解析

- **URL**：`/epp/literature/{literature_uuid}/prime`
- **请求方法**：POST
- **功能介绍**：对当前文献的 PDF 启动 BigModel prime 异步解析；`force=false` 且已有完整产物时直接复用

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID |
| file_id | body | string | 否 | 源 PDF 的附件 UUID；缺省取 `file_type="main"` 的文件 |
| force | body | boolean | 否 | 为 `true` 时忽略缓存重新解析，默认 `false` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| literature_id | string | 文献 UUID |
| file_id | string | 实际使用的附件 UUID |
| status | string | `queued`（新任务）或 `finished`（缓存复用） |
| reused | boolean | 是否直接复用已有产物 |
| source_sha256 | string | 源 PDF 的 SHA-256，也是产物目录与缓存键 |
| status_url | string | 状态轮询地址 |
| pages_url | string | 分页读取地址 |
| markdown_url | string | 全文 Markdown 地址 |

**响应示例：**

```json
{
  "literature_id": "0f6a...",
  "file_id": "7c2e...",
  "status": "queued",
  "reused": false,
  "source_sha256": "9b1d...",
  "status_url": "/epp/literature/0f6a.../prime/status",
  "pages_url": "/epp/literature/0f6a.../prime/pages",
  "markdown_url": "/epp/literature/0f6a.../prime/markdown"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / literature_file_not_found | 文献文件不存在 | 附件记录或磁盘文件缺失 |
| 409 / prime_already_running | 解析进行中 | 同一文献同一文件已有运行中的任务 |
| 413 / pdf_too_large | PDF 过大 | 超过 prime 的 100MB 上限 |
| 422 / prime_unsupported_file | 文件类型不支持 | 源文件不是 PDF |
| 503 / prime_not_configured | 未配置 | 缺少 `BIGMODEL_API_KEY` |

> BigModel 鉴权失败、限流、远端解析失败与超时发生在后台任务里，不从这个
> 启动接口返回；任务启动后通过第 24 节 `status.error` 获取具体错误码。

---

### 24. 查询 prime 解析状态

- **URL**：`/epp/literature/{literature_uuid}/prime/status`
- **请求方法**：GET
- **功能介绍**：轮询 prime 任务状态；没有记录时返回 `idle`

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID |
| file_id | query | string | 否 | 附件 UUID；缺省取 main 文件 |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| status | string | `idle` / `queued` / `running` / `finished` / `failed` / `canceled` |
| stage | string | `queued` / `submitting` / `parsing` / `indexing` / `done` / `error` |
| task_id | string | BigModel 远端任务 ID |
| source_sha256 | string | 源 PDF 的 SHA-256 |
| page_count | int | 解析出的页数 |
| reused | boolean | 本次启动是否命中缓存 |
| started_at / updated_at / ended_at | number | Unix 时间戳 |
| error | object | `{code, message}`；成功时为 `null` |
| artifacts | array | 已下载产物清单：`path` / `kind` / `bytes` |
| status_url / pages_url / markdown_url | string | 完成时返回的后续地址 |

**响应示例：**

```json
{
  "literature_id": "0f6a...",
  "file_id": "7c2e...",
  "status": "finished",
  "stage": "done",
  "task_id": "task_123456789",
  "source_sha256": "9b1d...",
  "page_count": 22,
  "reused": false,
  "started_at": 1796200000.0,
  "updated_at": 1796200030.0,
  "ended_at": 1796200030.0,
  "error": null,
  "artifacts": [
    {"path": "raw/xxx/xxx_md_full.md", "kind": "markdown", "bytes": 73661}
  ],
  "status_url": "/epp/literature/0f6a.../prime/status",
  "pages_url": "/epp/literature/0f6a.../prime/pages",
  "markdown_url": "/epp/literature/0f6a.../prime/markdown"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |

---

### 25. 按页读取 prime 产物

- **URL**：`/epp/literature/{literature_uuid}/prime/pages`
- **请求方法**：GET
- **功能介绍**：按文档页分页返回 OCR 元素、该页 Markdown 与图片 URL

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID |
| page | query | int | 否 | 页码，从 1 开始，默认 1 |
| page_size | query | int | 否 | 每页条数，默认 10，最大 50 |
| file_id | query | string | 否 | 附件 UUID；缺省取 main 文件 |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| source_sha256 | string | 源 PDF 的 SHA-256 |
| page / page_size | int | 当前分页参数 |
| total / page_count | int | 总页数 |
| items[].page | int | 原 PDF 页码，从 1 开始 |
| items[].width / height | number | 页面像素尺寸 |
| items[].markdown | string | 该页元素文本按 `index` 拼接 |
| items[].elements[] | array | `index` / `type` / `text` / `level` / `bbox`（0–1 归一化）/ `image_url` / `group_id` / `group_type` |
| items[].images[] | array | `name` / `url`；`url` 指向图片资产接口 |

**响应示例：**

```json
{
  "literature_id": "0f6a...",
  "file_id": "7c2e...",
  "source_sha256": "9b1d...",
  "page": 1,
  "page_size": 10,
  "total": 22,
  "page_count": 22,
  "items": [
    {
      "page": 1,
      "width": 1836,
      "height": 2376,
      "markdown": "# Title\n\nBody text.",
      "elements": [
        {
          "index": 0,
          "type": "title",
          "text": "# Title",
          "level": 0,
          "bbox": [0.0735, 0.0602, 0.8992, 0.1292],
          "image_url": null,
          "group_id": -1,
          "group_type": ""
        }
      ],
      "images": [
        {"name": "fig-1.png", "url": "/epp/literature/0f6a.../prime/assets/9b1d.../fig-1.png"}
      ]
    }
  ]
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / prime_not_found | 产物不存在 | 尚未成功解析 |
| 422 | 参数校验失败 | `page` / `page_size` 越界 |
| 502 / prime_result_invalid | 产物不完整 | 产物文件缺失，需要重新解析 |

---

### 26. 读取 prime 全文 Markdown

- **URL**：`/epp/literature/{literature_uuid}/prime/markdown`
- **请求方法**：GET
- **功能介绍**：返回 prime 产出的 `*_md_full.md` 全文

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID |
| file_id | query | string | 否 | 附件 UUID；缺省取 main 文件 |

**返回值说明：**

响应体为 `text/markdown; charset=utf-8`；`ETag` 为源 PDF 的 SHA-256。

**响应示例：**

```markdown
# 基于特征贡献度加权的改进孤立森林异常检测方法

## Abstract

...
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / prime_not_found | 产物不存在 | 尚未成功解析 |
| 502 / prime_result_invalid | 产物不完整 | 缺少 Markdown 文件 |

---

### 27. 获取 prime 图片资产

- **URL**：`/epp/literature/{literature_uuid}/prime/assets/{sha256}/{name}`
- **请求方法**：GET
- **功能介绍**：返回 prime 产物中的一张图片

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | string | 是 | 文献 UUID |
| sha256 | path | string | 是 | 产物 SHA-256，取自分页响应的 `source_sha256` |
| name | path | string | 是 | 图片文件名，取自分页响应的 `items[].images[].name` |

**返回值说明：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| Content-Type | string | 图片 MIME |
| ETag | string | `"{sha256}-{name}"` |
| Cache-Control | string | 固定 `private, max-age=86400` |
| X-Content-Type-Options | string | 固定 `nosniff` |

**响应示例：**

```json
{
  "status": 200,
  "headers": {
    "Content-Type": "image/png",
    "ETag": "\"9b1d...-fig-1.png\"",
    "Cache-Control": "private, max-age=86400",
    "X-Content-Type-Options": "nosniff"
  },
  "body": "<图片二进制流>"
}
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 404 / prime_not_found | 产物不存在 | SHA-256 对应的产物不存在 |
| 404 / prime_asset_not_found | 图片不存在 | 文件名未登记或文件缺失 |

---

## 场景五：阅读辅助

### 28. 划词翻译

- **URL**：`/epp/literature/translate/chat`
- **请求方法**：POST
- **功能介绍**：流式翻译划选文本

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| content | body | string | 是 | 用户在 PDF 阅读器中划选的单词或句子 |
| session_id | body | string | 否 | 会话 ID（预留给多轮对话，当前未使用） |
| stream | body | boolean | 否 | 是否流式输出，默认 `true`；当前接口始终按 SSE 流式返回 |

**返回值说明：**

响应为 `text/event-stream`，每行以 `data: ` 开头，内容为模型返回的 chunk JSON：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | string | chunk 唯一标识 |
| object | string | 固定 `chat.completion.chunk` |
| created | int | 生成时间（Unix 秒） |
| model | string | 模型名，如 `deepseek-flash` |
| choices | array | 候选结果列表 |
| choices[].index | int | 候选序号 |
| choices[].delta | object | 增量内容 |
| choices[].delta.content | string | 本次增量文本；结束包可能不含该字段 |
| choices[].finish_reason | string \| null | 结束原因；生成中为 `null`，结束为 `stop` |
| error | string | 仅上游失败时出现，表示错误描述 |

**响应示例：**

```
data: {"id":"chatcmpl-9f2a1c3d","object":"chat.completion.chunk","created":1763457600,"model":"deepseek-flash","choices":[{"index":0,"delta":{"content":"此外"},"finish_reason":null}]}

data: {"id":"chatcmpl-9f2a1c3d","object":"chat.completion.chunk","created":1763457601,"model":"deepseek-flash","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

**错误码：**

| 错误码 | 含义 | 触发场景 |
|--------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 422 | 参数校验失败 | `content` 缺失或字段类型不符 |
| 500 | 服务端错误 | 构建流式响应时发生未预期异常 |
| 504 | 上游超时 | 建立翻译请求时上游超时 |

> 流建立后的上游错误不会改变 HTTP 状态码，而是以 `data: {"error": "..."}` 事件返回。

### 29. 整段翻译

- **URL**：`/epp/literature/translation`
- **请求方法**：POST
- **功能介绍**：将一段英文文本完整翻译为简体中文，非流式一次返回完整译文。

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| text | body | string | 是 | 待翻译文本，不能为空，最多 8000 字符 |

**请求示例：**

```json
{
  "text": "Attention mechanisms allow models to focus on relevant tokens [12], where softmax(QK^T/sqrt(d_k))V is computed."
}
```

**响应示例：**

```json
{
  "translation": "注意力机制使模型能够关注相关词元 [12]，其中计算 softmax(QK^T/sqrt(d_k))V。"
}
```

**错误码：**

| HTTP 状态码 / code | 含义 | 触发场景 |
|--------------------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 400 / translation_text_empty | 文本为空 | `text` 为空字符串或仅包含空白 |
| 400 / translation_text_too_long | 文本超长 | `text` 超过 8000 字符 |
| 422 | 参数校验失败 | `text` 缺失或字段类型不符 |
| 503 / deepseek_not_configured | 翻译能力未开通 | 未配置 `DEEPSEEK_API_KEY` 或 `DEEPSEEK_API_URL` |
| 502 / translation_upstream_error | 上游失败 | DeepSeek 返回非 200 或连接失败 |
| 502 / translation_bad_reply | 响应异常 | 模型响应结构异常、被截断或译文为空 |
| 504 / translation_timeout | 上游超时 | DeepSeek 调用超时 |

### 30. 论文问答（Agno + prime）

- **URL**：`/epp/literature/{literature_uuid}/qa/chat`
- **请求方法**：POST
- **功能介绍**：对某篇文献提问，服务端按该文献当前的 prime 解析产物装配只读 Agno Agent，通过只读工具（overview / search_pages / read_page / read_page_range）检索原文，以 SSE 流式返回带页码引用的简体中文回答。多轮上下文由 Agno 会话（`session_id`）承担，请求体不携带 history。

**前置条件：** 该文献必须先完成 prime 解析。未解析时先调用 `POST /epp/literature/{literature_uuid}/prime` 并轮询状态至 `finished`；未解析返回 404 `qa_prime_not_found`，解析进行中返回 409 `qa_prime_running`。

**30.1 发起论文问答**

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | UUID | 是 | 文献 UUID |
| file_id | query | UUID | 否 | 源 PDF 附件 UUID，缺省取 main 文件 |
| message | body | string | 是 | 用户本轮问题，1~2000 字符 |
| session_id | body | string | 否 | 会话 ID，多轮对话时复用；不传则由服务端生成并通过 `event: session` 返回 |

**请求示例：**

```json
{
  "message": "这篇论文的核心贡献是什么？",
  "session_id": null
}
```

**响应格式：** `text/event-stream`。事件格式与文章助手一致：

- `event: session`：仅在请求未传 `session_id` 时，于首个 `agent` 事件前发送一条，前端保存后用于续会话：

```
event: session
data: {"session_id": "3f2c1a9e-..."}
```

- `event: agent`：Agno 流式事件，`data` 为 chunk 对象的字符串表示（`vars(chunk)`）；答案中的原文引用以 `【P<页码>】` 内联标注，例如 `【P3】`，页码为 prime 解析产物的真实页码。

```
event: agent
data: {'event': 'RunContent', 'content': '...', ...}
```

**引用约定：** 回答中引用原文处使用 `【P<页码>】`（如 `【P3】`、`【P12】`），前端可据此定位到对应 PDF 页；页码由工具返回，模型不得编造。

**错误码：**

| HTTP 状态码 / code | 含义 | 触发场景 |
|--------------------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 400 / qa_question_empty | 问题为空 | `message` 为空或仅包含空白 |
| 400 / qa_question_too_long | 问题超长 | `message` 超过 2000 字符 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在或不属于当前用户 |
| 404 / qa_prime_not_found | prime 产物缺失 | 该文件尚未完成 prime 解析 |
| 409 / qa_prime_running | prime 解析运行中 | 任务处于 `queued` / `running`，`meta.status` 为当前状态 |
| 422 | 参数校验失败 | 请求体字段缺失或类型不符 |
| 502 / prime_result_invalid | prime 产物不完整 | `manifest.json` / `pages.json` 缺失或损坏 |
| 503 / deepseek_not_configured | 问答能力未开通 | 未配置 `DEEPSEEK_API_KEY` |

**30.2 查询文献问答会话列表**

- **URL**：`/epp/literature/{literature_uuid}/qa/sessions`
- **请求方法**：GET
- **功能介绍**：分页列出某篇文献下的论文问答会话，按创建时间倒序，不包含运行记录。

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | UUID | 是 | 文献 UUID |
| limit | query | int | 否 | 每页数量，1~100，默认 50 |
| page | query | int | 否 | 页码，从 1 开始，默认 1 |

**响应示例：**

```json
{
  "total": 1,
  "page": 1,
  "limit": 50,
  "sessions": [
    {
      "session_id": "3f2c1a9e-...",
      "session_type": "agent",
      "component_id": "文献 UUID",
      "user_id": "用户 UUID",
      "created_at": 1763457600,
      "updated_at": 1763457660
    }
  ]
}
```

**30.3 查询会话运行记录**

- **URL**：`/epp/literature/qa/sessions/{session_uuid}/runs`
- **请求方法**：GET
- **功能介绍**：分页列出某个论文问答会话下的运行记录。

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| session_uuid | path | string | 是 | 会话 ID |
| limit | query | int | 否 | 每页数量，1~100，默认 50 |
| page | query | int | 否 | 页码，从 1 开始，默认 1 |

**响应示例：**

```json
{
  "total": 2,
  "page": 1,
  "limit": 50,
  "runs": [
    {"run_id": "run_1", "session_id": "3f2c1a9e-...", "status": "completed"}
  ]
}
```

**30.4 错误说明（会话与运行查询）**

| HTTP 状态码 | 含义 | 触发场景 |
|-------------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 422 | 参数校验失败 | `limit` / `page` 越界或类型不符 |

> 会话与运行记录写入共享的 Agno 数据库，AgentOS 控制面（`/epp/agno`）可查看。P1 暂不提供：`/continue` 续跑接口、会话自动命名 WS 事件。

---

### 31. 导出 BibTeX 条目

- **URL**：`/epp/literature/{literature_uuid}/bib`
- **请求方法**：GET
- **功能介绍**：按文献表字段导出标准 BibTeX 条目；可选通过 `fill=true` 用 prime 解析产物的首页区域补齐缺失的 DOI / 年份 / arXiv id（只读，不回写数据库）。默认返回 `text/plain` 条目文本，`format=json` 返回结构化结果。

**请求参数：**

| 参数名 | 位置 | 类型 | 必填 | 功能介绍 |
|--------|------|------|------|----------|
| Authorization | header | string | 是 | 登录后签发的 Bearer JWT |
| literature_uuid | path | UUID | 是 | 文献 UUID |
| fill | query | bool | 否 | 是否用 prime 产物首页区域补齐缺失元数据，默认 `false`；产物不存在或不完整时静默降级为纯 DB 字段 |
| format | query | string | 否 | `text`（默认）返回条目文本；`json` 返回结构化结果 |

**返回值说明（`format=text`，默认）：**

响应体为 `text/plain; charset=utf-8`，即 BibTeX 条目文本。生成的字段包括 `author` / `title` / `journal` / `year` / `volume` / `number` / `pages` / `publisher` / `issn` / `isbn` / `doi` / `url` / `abstract` / `keywords` / `note`（空字段省略）；`pages` 的单个 `-` 转为 `--`，`title` 与 `journal` 中的 `& % # _` 做 BibTeX 转义；`url` 或原文含 arXiv 标识时追加 `eprint` / `archivePrefix`。

| 响应头 | 类型 | 说明 |
|--------|------|------|
| Content-Type | string | `text/plain; charset=utf-8` |
| ETag | string | 条目文本的 SHA-256，带双引号 |
| X-Bib-Source | string | 元数据补齐来源：`db` 或 `prime` |
| X-Bib-Missing | string | 仍缺失的关键字段（`author` / `year` / `journal` / `doi`），逗号分隔；无缺失时为空 |

**响应示例：**

```text
@article{lit_abc12345,
  author = {Vaswani, Ashish and Shazeer, Noam},
  title = {Attention Is All You Need},
  journal = {NeurIPS},
  year = {2017},
  pages = {5998--6008},
  doi = {10.5555/3295222.3295349},
  url = {https://arxiv.org/abs/1706.03762},
  eprint = {1706.03762},
  archivePrefix = {arXiv}
}
```

**返回值说明（`format=json`）：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| literature_id | string | 文献 UUID |
| bibkey | string | BibTeX 条目标识 |
| entry_type | string | 条目类型，默认 `article` |
| entry | string | BibTeX 条目文本 |
| source | string | 元数据补齐来源：`db` 或 `prime` |
| missing_fields | string[] | 仍缺失的关键字段：`author` / `year` / `journal` / `doi` |

**响应示例：**

```json
{
  "literature_id": "3f2c1a9e-...",
  "bibkey": "lit_abc12345",
  "entry_type": "article",
  "entry": "@article{lit_abc12345,\n  title = {T}\n}\n",
  "source": "prime",
  "missing_fields": ["author", "journal"]
}
```

**错误码：**

| HTTP 状态码 / code | 含义 | 触发场景 |
|--------------------|------|----------|
| 401 | 未认证 | 缺少请求头或 JWT 无效、过期 |
| 404 / literature_not_found | 文献不存在 | UUID 不存在，或不属于当前用户 |
| 422 | 参数校验失败 | `fill` / `format` 类型不符或 `format` 非 `text` / `json` |
