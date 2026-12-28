# 文献域功能备忘

文献解析、折叠阅读、删除清理的功能说明。

- 字段级接口文档：[api/literature.md](api/literature.md)
- 前端渲染契约：[literature-reader-frontend.md](literature-reader-frontend.md)
- 改码规范：[../AGENTS.md](../AGENTS.md)

## 文献解析档位

文献 PDF 有两档解析，配置在 `.env.production` / `.env.staging` / `.env`（环境变量同样生效）：

```bash
LITERATURE_PARSER=auto              # auto: pdf-inspector 优先、覆盖不足回退 pdfplumber；legacy: 强制 pdfplumber
LITERATURE_PDF_TIER=fast            # fast: pdf-inspector；accurate: MinerU
LITERATURE_MINERU_BACKEND=auto      # auto: 有 token 走云 API，否则本地 sidecar；api/local 可强制
MINERU_API_TOKEN=                   # mineru.net 的 API token；留空则用本地 sidecar
MINERU_API_BASE=https://mineru.net/api/v4
MINERU_API_MODEL_VERSION=vlm         # vlm / pipeline
MINERU_API_POLL_SECONDS=3
LITERATURE_ENGINE_PATH=              # 可空；本地引擎安装目录，默认 LITERATURE_ROOT/_engine
LITERATURE_ENGINE_TIMEOUT=3600       # 云 API 轮询与本地引擎共用的总超时
```

- `fast`：`pdf-inspector` + 自己的块解析；覆盖不足一半时自动退回 pdfplumber。
- `accurate`：MinerU 视觉模型，支持 OCR、公式 LaTeX、表格结构。
  - 配置 `MINERU_API_TOKEN` 后优先走 mineru.net 云 API：本地 PDF 通过批量上传接口
    提交，轮询完成后下载 `content_list.json` 解析。云 API 单文件上限 200MB / 200 页。
  - 没有 token 时回退本地 sidecar（独立 venv，约 3.4GB，不属于主服务依赖）。
  - 两种后端都不可用时，服务会拒绝启动。
  - MinerU 输出按源文件 SHA-256 缓存在
    `LITERATURE_ROOT/<user>/<literature>/fold/engine/<sha256>/`
    （`structured_content.json`、`content_list.json`、`images/`）。同一文件再次解析
    直接回放缓存，不重复调用引擎；该目录同时可作为回归语料离线回放。
  - `document.json` 的 `figure_sources` 记录 MinerU 图片块：
    `page` / `bbox` / `caption` / `image_source`。`image_source` 是相对
    `source.engine_output` 的安全 POSIX 路径；图集阶段优先使用它
    （`provenance.source = "mineru"`）。同一图注或邻近的无图注 panel 会合并为
    一条 figure，按 union bbox 从 PDF 重裁（`provenance.source = "mineru_panels"`）；
    未覆盖的图注或图片缺失时回退 PDF 裁切（`provenance.source = "pdf_crop"`）。
  - 落在图片/图表区域内的文字块（坐标轴、图例、面板标题、图中示例文字）不再
    进入 `units` 与五级折叠；它们按 `page` / `bbox` / `source` 记录在
    `document.figure_texts`，供以后搜索和无障碍使用。图注仍作为 `caption` unit 保留。

```bash
python -m services.literature.parsing.mineru status
python -m services.literature.parsing.mineru install   # 本地 sidecar：首次安装模型
python -m services.literature.parsing.mineru remove
```

解析诊断（不依赖数据库）：

```bash
python -m services.literature.parsing.debug path/to/paper.pdf
```

## Prime 解析产物（BigModel）

文献折叠板块有一套独立的 prime 解析支线，不参与五级折叠，也不改变 MinerU
解析路径。它把智谱 BigModel 文件解析的 `tool_type=prime` 结果原样落盘，并按
文档页提供给前端。

```bash
BIGMODEL_API_KEY=                 # open.bigmodel.cn 的 API Key；未配置时接口返回 503
BIGMODEL_API_BASE=https://open.bigmodel.cn/api/paas/v4
BIGMODEL_PARSER_POLL_SECONDS=3
BIGMODEL_PARSER_TIMEOUT=3600
```

- 流程：创建解析任务 → 轮询 `download_link` → 下载结果 zip → 安全解压 → 建立页索引。
- 缓存：按源 PDF 的 SHA-256 存在
  `LITERATURE_ROOT/<user>/<literature>/prime/<sha256>/`（与 `fold/` 平级，删除
  折叠结果不会误删）；同一文件再次触发直接复用，`force=true` 才重新调用。
  产物随文献删除自动清理。
- 内容：`raw/` 下保留 `*_md_full.md`、逐页 `*_ocr_pageN.json`、`images/`；
  `manifest.json` 记录产物清单，`pages.json` 记录页元数据。
- 接口：启动、状态、分页、全文 Markdown、图片资产共 5 个，字段见
  [api/literature.md](api/literature.md) 第 23–27 节。
- 计费：prime 按页后付费，约 0.12 元/页；单文件上限 100MB。

## BibTeX 导出

`GET /epp/literature/{uuid}/bib` 把文献表字段导出为标准 BibTeX 条目，默认
`text/plain`，响应头带 `ETag`、`X-Bib-Source`（`db` / `prime`）与
`X-Bib-Missing`（仍缺失的 `author` / `year` / `journal` / `doi`）；`format=json`
返回结构化结果，供前端与后续 Agent 工具使用。

- 字段映射：`author` / `title` / `journal` / `year` / `volume` / `number` /
  `pages` / `publisher` / `issn` / `isbn` / `doi` / `url` / `abstract` /
  `keywords` / `note`，空字段省略；`pages` 的 `-` 转 `--`，`title` / `journal`
  中的 `& % # _` 做 BibTeX 转义；`url` 或原文含 arXiv 标识时追加 `eprint` /
  `archivePrefix`。
- `fill=true`（默认关闭）时读取该文献当前 prime 产物全文 Markdown 的首页区域，
  用正则只补齐缺失的 DOI、出版年份与 arXiv id；表字段非空优先，作者与期刊不做
  自由文本抽取。抽取结果只在导出时使用，不回写数据库；prime 产物不存在或不完整
  时直接降级为纯 DB 字段，不报错不等待。
- 文章助手复用同一套生成逻辑提供 `LiteratureToolkit`（`services/tools/literature_tools.py`）：
  `search_literature` 只检索当前用户本人的标题 / 作者 / 关键词 / 期刊；
  `get_citation` 按 bibkey 返回条目与缺失字段（可带 prime 补齐）；
  `add_reference` 按 bibkey 把条目写入主 tex 声明的 `.bib` 文件（缺失声明或文件
  时回退 `files/refs.bib` 并提示用编辑工具补 `\bibliography{refs}`，不改正文）。
  同名条目内容一致为 no-op，内容不一致返回新旧两条供用户选择，绝不静默覆盖；
  写入只发生在 `files/` 内，并经 `loongtex/editFile` WS 事件推送 diff。

## 首页前置信息

`document.json` 新增 `front_matter`：标题之后、Abstract 或第一个正文标题之前被
跳过的作者、单位、邮箱、期刊名、版权等块/行，每项包含 `page`、`bbox`、`text`、
`kind`、`reason`、`source`。作者优先取数据库元数据，再合并引擎信息与首页识别
结果，并按名称去重。

正文开始后，首页仍会排除版权、DOI、邮箱、通讯作者、基金和脚注类高置信装置
文本；拿不准的短行保留为正文，不静默丢弃。该行为变化已把解析器版本升到
`lfp-15`，旧 sidecar 会在下次折叠时重新解析。

## 文献折叠阅读接口

折叠结果保留两套视图，互不替代：

- **字符串视图**（Agent、导出、兼容旧前端）：
  `GET /epp/literature/{uuid}/fold?level=key&section=S2`，
  字段仍是 `full / brief / key / takeaway / topic`。
- **词级视图**（前端缩放动画）：
  - `GET /epp/literature/{uuid}/fold/reader`：章节地图，每节只有 `reader.take`
    和 `reader.topic`；
  - `GET /epp/literature/{uuid}/fold/reader/sections/{section_id}?include=figures`：
    单节 token 流，按视口预取相邻节，不要整篇拉取。

单节响应里，表格表体不在 `units`：它是 `tables[]` 原子块（带清洗后的
`html`、`caption_unit_id`、`rows/cols`），`flow` 用 `{"type": "table"}`
标出阅读位置；caption 仍是普通 unit，按五级正常折叠。

单节 `units[].reader` 的字段明细见 [api/literature.md](api/literature.md) 第 20 节
「读取单节 token 视图」；token 语义、稳定 ID 与前端消费方式见
[literature-reader-frontend.md](literature-reader-frontend.md) 第 3、4 节。

折叠任务新增 `retry_failed`：即使上次已 `finished` 也重新检查一遍，已完成的节仍复用，
只重跑缺失/兜底/部分降级的节。

前端渲染、稳定 token id、五级动画和预取策略见
[literature-reader-frontend.md](literature-reader-frontend.md)。

质量评测（需要配置模型；结果写到临时目录）：

```bash
python -m services.literature.fold.eval tests/fixtures/literature/*.pdf
```

## 文献删除清理

`DELETE /epp/literature/{uuid}` 会先取消正在运行的折叠任务，再删除数据库记录、
`<user_id>/<literature_uuid>/`（含 `fold/` 与其中的图片资产）、批注 `.dat`、PDF
和 Redis 折叠状态。数据库删除失败时不触碰磁盘。

图片资产按文献隔离在 `<user_id>/<literature_uuid>/fold/assets/<sha[:2]>/<sha>/`，
`asset_id` 仍是原始字节的 SHA-256；旧版共享目录 `<user_id>/_assets/` 只在读取时
懒回填，遗留数据由 maintenance 脚本统一清理。

历史删除遗留的孤儿数据用维护脚本清理（默认 dry-run）：

```bash
python -m services.literature.maintenance sweep
python -m services.literature.maintenance sweep --apply --min-age-hours 24
```
