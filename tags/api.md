# 标签 API

项目、笔记、文献共用一套标签库。标签平铺、按用户隔离，颜色只使用 Finder 七色：

`red / orange / yellow / green / blue / purple / gray`，`null` 表示无色。

## 设计约定

- 标签属于用户：同一用户下标签名唯一；公共标签（`owner_id IS NULL`）只读。
- 颜色属于标签本身，挂到任何板块都显示同一颜色。
- 标签平铺，没有父子层级。
- 项目 / 笔记软删除时保留挂载，恢复后标签仍在；文献硬删除时清理挂载。
- `with_counts` 统计的是挂载关系数量；软删除目标仍保留挂载，因此计数可能暂时包含它们。
- 项目列表在本服务 `GET /epp/article/manage/my`，响应已内置标签并支持 `tag_uuid` 筛选；`POST /epp/tags/batch` 仍可用于其他列表页或批量刷新。

## 标签库

### 列表

`GET /epp/tags?with_counts=true`

```json
{
  "items": [
    {
      "uuid": "0f8f...",
      "name": "重要",
      "slug": null,
      "color": "red",
      "create_time": "2026-12-01T14:00:00",
      "modified_time": "2026-12-01T14:00:00",
      "counts": {"article": 3, "blog": 8, "literature": 2, "total": 13}
    }
  ],
  "total": 1
}
```

### 新建

`POST /epp/tags`

```json
{"name": "重要", "color": "red", "slug": null}
```

- `color` 省略或传 `null` 表示无色；
- `slug` 仅为旧前端兼容，可省略；
- 同用户下重名返回 `409 / TAG_NAME_EXISTS`。

### 修改

`PATCH /epp/tags/{tag_uuid}`

```json
{"name": "很重要", "color": "orange", "slug": null}
```

只更新传入字段；显式传 `null` 可清空 `color` / `slug`。

### 删除

`DELETE /epp/tags/{tag_uuid}`

返回 `204`；数据库级联删除该标签在所有板块的挂载。

## 目标挂载

`{target_type}` 取 `article / blog / literature`，`{target_id}` 是对应表的主键。

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/epp/tags/{target_type}/{target_id}` | 读取目标标签 |
| `PUT` | `/epp/tags/{target_type}/{target_id}` | 整体替换 `{tag_uuids: []}` |
| `POST` | `/epp/tags/{target_type}/{target_id}/{tag_uuid}` | 挂一个标签，幂等，返回 204 |
| `DELETE` | `/epp/tags/{target_type}/{target_id}/{tag_uuid}` | 摘一个标签，幂等，返回 204 |
| `POST` | `/epp/tags/batch` | 批量读取多个目标的标签 |

读取响应：

```json
{
  "target_type": "blog",
  "target_id": "b81e...",
  "tags": [
    {"uuid": "0f8f...", "name": "重要", "slug": null, "color": "red"}
  ]
}
```

批量读取：

```json
POST /epp/tags/batch
{"target_type": "article", "target_ids": ["id1", "id2"]}
```

```json
{
  "target_type": "article",
  "items": {
    "id1": [{"uuid": "0f8f...", "name": "重要", "slug": null, "color": "red"}],
    "id2": []
  }
}
```

- `target_ids` 最多 200 个；
- 请求里的每个 ID 都会出现在 `items` 中，没有标签返回空数组；
- 只返回当前用户自己的标签和公共标签。

## 按标签反查

`GET /epp/tags/{tag_uuid}/targets?target_type=blog&page=1&page_size=100`

```json
{
  "tag_uuid": "0f8f...",
  "target_type": "blog",
  "items": [{"target_id": "b81e...", "create_time": "2026-12-01T14:00:00"}],
  "total": 1,
  "page": 1,
  "page_size": 100
}
```

只支持自己的标签；公共标签不提供反查，避免泄露他人的目标。

## 错误码

统一返回 `{"detail": {"code", "message", "meta"}}`：

| HTTP | code | 场景 |
|---|---|---|
| 404 | `TAG_NOT_FOUND` | 标签不存在 |
| 404 | `TAG_TARGET_NOT_FOUND` | 项目 / 笔记 / 文献不存在或已删除 |
| 403 | `TAG_FORBIDDEN` | 操作他人标签 |
| 403 | `TAG_PUBLIC_READONLY` | 修改 / 删除 / 挂载公共标签 |
| 403 | `TAG_TARGET_FORBIDDEN` | 目标不属于当前用户 |
| 409 | `TAG_NAME_EXISTS` | 同一用户下标签重名 |
| 400 | `TAG_INVALID_TARGET_TYPE` | target_type 非法 |
| 400 | `TAG_INVALID_NAME` | 标签名为空 |

## 与旧笔记标签接口的兼容

旧 `/epp/blog/tags/*`、`/epp/blog/manage/my-tags/*`、`/epp/blog/manage/{uuid}/tags` 已切到新表：

- `id` 映射到新表 `slug`，未设置时返回 uuid 前 8 位；
- `parent_id` 因平铺固定为 `null`；
- 旧接口里的任意 CSS 颜色会归一到 Finder 七色（AFFiNE `var(--affine-v2-chip-label-*)` 也能识别）；
- 旧接口的重复挂载从 409 改为幂等成功。
