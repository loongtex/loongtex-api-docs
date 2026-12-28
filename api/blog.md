# 笔记 API：访问历史

记录登录用户打开笔记的足迹：自己的笔记与被分享的公开笔记都会落一行。
同一 `(user_id, blog_uuid)` 只保留一行，重复访问刷新时间并累计次数。

## 设计约定

- **只记登录用户**：匿名访问分享页不记录，无法归属到账号。
- 自己的笔记 `source=self`，别人分享的公开笔记 `source=share`。
- 只存标题快照；表情、作者、公开状态查询时从笔记表 join。
- `available` 表示笔记当前是否还能打开（存在、未软删，且公开或是本人）。
- 公开笔记返回 `share_url`，可直接从历史里找回分享链接。
- `blog_uuid` 不建外键，删除笔记不会级联删除历史。
- 历史写入失败不影响笔记本身，只记录日志。

表结构只有 5 列，复合主键 `(user_id, blog_uuid)`：

```sql
CREATE TABLE blog_visit_history (
  user_id         UUID NOT NULL,
  blog_uuid       UUID NOT NULL,
  source          VARCHAR(16) NOT NULL,   -- self / share
  title           VARCHAR(256),
  last_visited_at TIMESTAMP NOT NULL,
  PRIMARY KEY (user_id, blog_uuid)
);
CREATE INDEX ix_blog_visit_user_time ON blog_visit_history (user_id, last_visited_at);
```

## 记录时机

| 入口 | 说明 |
|---|---|
| `GET /epp/blog/manage/{blog_uuid}` | 详情读取成功后记录 |
| `WS /epp/blog/manage/update/` | `getByte` 内容下发成功后记录（自己的笔记） |
| `WS /epp/blog/manage/share/` | `getByte` 成功后记录；需在 query 带 `?token=`，缺失或无效按匿名处理 |

## 列表

`GET /epp/blog/history?page=1&page_size=20&source=all`

- `source`: `all` / `self` / `share`，默认 `all`
- 按 `last_visited_at` 倒序

```json
{
  "total": 2,
  "page": 1,
  "page_size": 20,
  "items": [
    {
      "blog_uuid": "0f8f...",
      "title": "今天的复盘",
      "emoji": "📝",
      "author_name": "张三",
      "source": "share",
      "is_owner": false,
      "available": true,
      "is_public": true,
      "share_url": "https://app.loongtex.com/blog/share/0f8f...",
      "last_visited_at": "2026-12-03T09:30:00"
    }
  ]
}
```

## 删除

- `DELETE /epp/blog/history/{blog_uuid}`：删除某篇笔记的足迹，返回 `{"deleted": 0|1}`。
- `DELETE /epp/blog/history`：清空全部历史，返回 `{"deleted": n}`。

## 建表

`blog_visit_history` 由本服务显式创建，首次部署需执行：

```bash
venv/bin/python -m core.blog_schema
```

只对目标表执行 `create_all`，不会触碰 Django 历史表；重复执行幂等。
