# 文献阅读器前端契约

面向：前端阅读器开发  
契约版本：`loongtex/literature-reader` v2  
- 黄金样例：`tests/fixtures/literature/reader_sample.json`
- 真实样例：`tests/fixtures/literature/conference_101719.reader.json`（map + S8 + `table_section` S19，含 CJK、公式、`page/bbox`、`rowspan/colspan` 与 `caption_unit_id`）

## 1. 目标与边界

后端负责提供**稳定的 token 身份**和**跨层映射**；前端负责渲染、缩放动画、视口虚拟化和交互。

前端不要用字符串接口做动画。字符串接口（`full/brief/key/takeaway/topic`）继续保留给
Agent、导出和兼容旧前端；词级视图只走下面两个接口。

## 2. 接口

### 2.1 章节地图

```http
GET /epp/literature/{uuid}/fold/reader
Authorization: Bearer <JWT>
```

返回每节的 `reader.take` 和 `reader.topic`，不含正文。用于主题层卡片、导图、章节列表。

```json
{
  "format": "loongtex/literature-reader",
  "version": 2,
  "document_id": "d1",
  "fold_id": "f1",
  "fold_revision": "a1b2c3d4e5f60718",
  "tokenizer_version": "tk-1",
  "literature_id": "…",
  "lang": "zh",
  "title": "…",
  "authors": [],
  "levels": ["topic", "takeaway", "key", "brief", "full"],
  "written": ["topic", "takeaway", "key"],
  "partial": false,
  "sections": [
    {
      "id": "S2",
      "number": "2",
      "title": "Method",
      "depth": 1,
      "kind": "section",
      "status": "done",
      "units_total": 12,
      "units_fallback": 0,
      "reader": { "take": [/* Token[] */], "topic": [/* Token[] */] },
      "units": [],
      "tables": []
    }
  ]
}
```

### 2.2 单节 token

```http
GET /epp/literature/{uuid}/fold/reader/sections/{section_id}?include=figures
```

返回本节完整 token 流。默认按视口预取相邻节，不要一次拉整篇。

```json
{
  "id": "S2",
  "number": "2",
  "title": "Method",
  "depth": 1,
  "kind": "section",
  "page_start": 3,
  "page_end": 5,
  "status": "done",
  "units_total": 12,
  "units_fallback": 0,
  "fold_revision": "a1b2c3d4e5f60718",
  "tokenizer_version": "tk-1",
  "reader": { "take": [], "topic": [] },
  "units": [
    {
      "id": "S2.p1",
      "kind": "paragraph",
      "foldable": true,
      "role": "method",
      "fallback": false,
      "suppressed": false,
      "page": 4,
      "bbox": [0.1, 0.2, 0.9, 0.36],
      "boxes": [[0.1, 0.2, 0.9, 0.36]],
      "page_start": 4,
      "page_end": 4,
      "reader": {
        "toks": [{"t": "We", "s": 1}, {"t": "use", "s": 1}, {"x": "\\alpha", "s": 1}],
        "sents": [[0, 9], [9, 21]],
        "ev": [1],
        "key": [{"t": "The", "m": 10}, {"t": "method", "m": 11}],
        "tn": 9,
        "topic": [{"t": "method", "k": 1}]
      }
    }
  ],
  "tables": [
    {
      "id": "S2.tab1",
      "kind": "table",
      "label": "TABLE I",
      "caption_unit_id": "S2.cap1",
      "page": 4,
      "bbox": [0.08, 0.55, 0.92, 0.78],
      "boxes": [[0.08, 0.55, 0.92, 0.78]],
      "page_start": 4,
      "page_end": 4,
      "rows": 6,
      "cols": 4,
      "full": "dataset accuracy ...",
      "html": "<table><tr><td>dataset</td><td>accuracy</td></tr>...</table>"
    }
  ],
  "flow": [
    {"type": "unit", "id": "S2.p1"},
    {"type": "table", "id": "S2.tab1"},
    {"type": "figure", "id": "F1"},
    {"type": "unit", "id": "S2.p2"}
  ],
  "figures": [],
  "assets": {},
  "figures_status": "ready",
  "figures_expected": 8,
  "figures_missing": 0,
  "figure_set_version": "fs1"
}
```

- `flow` 总是返回，按阅读顺序给出 unit 和 figure；前端据此在正文中插入图片。
- `figures_expected` 是可锚定的图注数，`figures_missing` 是没产出图片的图注数；
  `missing > 0` 时 `figures_status` 为 `partial`，前端可提示“部分图片缺失”。
- `figures/assets` 只在 `include=figures` 时返回；单图详情可继续用
  `GET /fold/figures/{figure_id}`，二进制用 `/assets/{asset_id}/{variant}`。
- 地图和单节接口都允许未完成/部分降级的状态，不会因为某节没折完返回 409。
- `page` / `bbox` 是 unit 在原 PDF 上的位置，`bbox` 为归一化的
  `[x0, y0, x1, y1]`；跨页 unit 的 `page_start/page_end` 可能不同。当前是
  **段落级**定位，句子级映射后续再加。
- 解析层已经把块文本里的 `<sub>/<sup>` 归一化为 Unicode 下标/上标，token 里
  不会再出现 HTML 标签；`$...$` 公式仍是 `x` atom。
- `units` 只含可折叠正文与 caption；表格表体不进 `units` 的 token 流，改由
  `tables` 返回，`flow` 用 `{"type": "table"}` 标出它的阅读位置。
- 需要字符串接口时，`GET /fold?include=tables` 也会返回 `tables` 和带
  `table` 项的 `flow`；默认 `/fold` 仍是文本契约，不含表格 HTML。

### 2.3 表格块

表格是**原子块**，不参与 token 级缩放。前端渲染规则：

- `units` 里没有 `kind:"table"`；不要对 table 调 `unitPieces()`。
- `tables[].html` 已由后端按白名单清洗，只含 `table/thead/tbody/tfoot/tr/th/td/
  caption/colgroup/col`、`colspan/rowspan/scope` 和少量行内标签。
- 直接按 HTML 渲染，不要拆成二维数组：`rowspan/colspan` 在
  `conference_101719` 这类论文里很常见。
- 单元格里的 `$...$` 用 KaTeX 处理；宽表用 `overflow-x: auto`。
- `caption_unit_id` 指向 `units` 里的 caption；caption 仍按普通 unit 折叠，
  渲染在表格的 `<figcaption>` 内。
- `page/bbox/boxes` 用于“跳到原文”；`rows/cols` 可用于低层级的摘要占位。

层级建议（与 TextFold 一致）：

| 层级 | 表体 | caption |
|---|---|---|
| Full | 显示完整表格 | Full |
| Brief | 显示完整表格 | Brief |
| Key | 隐藏 | Key + label |
| Takeaway | 隐藏 | Takeaway + label |
| Topic | 隐藏 | 只显示 label |

表体是原子块，缩放时整块显示/隐藏即可；不要给每个单元格做 FLIP。

### 2.4 Prime 解析产物（按页读取）

prime 是独立解析支线，不与五级折叠混用。启动后轮询状态，完成时按原 PDF 页读取：

```http
POST /epp/literature/{uuid}/prime
GET  /epp/literature/{uuid}/prime/status?file_id=
GET  /epp/literature/{uuid}/prime/pages?page=1&page_size=10&file_id=
```

- 进入某页时拉该页，并预取前后各一页；离开时用 `AbortController` 取消未完成请求。
- 缓存键用 `${source_sha256}:${page}:${page_size}`；`source_sha256` 变化即整篇失效。
- `items[].elements[].bbox` 与折叠契约一致，是原 PDF 页面上的归一化
  `[x0, y0, x1, y1]`；`items[].page` 从 1 开始。
- `items[].images[].url` 指向 `/prime/assets/{sha256}/{name}`，需要带
  `Authorization` 的 fetch 取 blob，不能直接放进 `<img src>`。
- 尚未成功解析时 `pages` 返回 `404 prime_not_found`；新任务运行期间旧产物仍可读。
- 需要全文时用 `GET /prime/markdown`；不需要为了全文逐页拉取。

## 3. Token 语义

| 字段 | 含义 |
|---|---|
| `t` | 文本；通常是一个词、一个标点，或一个 CJK 字 |
| `s` | 1 表示该 token 后面有空格；渲染时必须尊重 |
| `x` | 公式 token，值是 TeX；渲染成 KaTeX 节点，整体移动，不拆字 |
| `m` | 该 written token 来自 `toks` 的下标；模型自己补的词没有 `m` |
| `k` | 该 topic token 来自 `key[:tn]` 的下标 |

注意：

- `key` 是模型写的 `takeaway + reason`，`tn` 是 takeaway 的 token 数。
- `ev` 是证据句下标，对应 `sents`；`sents` 是 `toks` 的 `[start, end)` 区间。
- 顺序固定：`toks` 是原文；`key` 是写出来的行；`topic` 是 topic 词。
- `suppressed: true`：目录/脚注等附属物，低层级不渲染，Full 层保留原文。
- `foldable: false`：公式/伪代码等原子块，是否在低层级显示由前端按类型决定。
  表格不在 `units` 里，按上面的 `tables` 契约处理。

## 4. 稳定 ID 规则

同一 `document_id + fold_id` 内，token id 必须稳定，动画才能把“同一个词”从旧位置滑到新位置。

```js
const sourceId = (unitId, i) => `${unitId}:${i}`;

function keyTokenId(unitId, token, j) {
  return token.m !== undefined ? `${unitId}:${token.m}` : `${unitId}:w${j}`;
}

function topicTokenId(unitId, token, j, key) {
  return token.k !== undefined
    ? keyTokenId(unitId, key[token.k], token.k)
    : `${unitId}:t${j}`;
}

const sectionTakeId = (sectionId, i) => `${sectionId}:take:${i}`;

function sectionTopicId(sectionId, token, j, take) {
  return token.k !== undefined
    ? sectionTakeId(sectionId, token.k)
    : `${sectionId}:topic:${j}`;
}
```

- Full/Brief 的原文 token 用 `sourceId`。
- Key/Takeaway 的 written token 用 `keyTokenId`：有 `m` 的会滑回原文，没有的淡入淡出。
- Topic token 用 `topicTokenId`：有 `k` 的从 takeaway 对应词滑过来。
- 如果同一层同时渲染 topic 词和 takeaway 词，给 topic 的 DOM id 加 `~k` 后缀避免冲突；
  只渲染其中一层时不需要。
- 重新折叠可能保留 `fold_id`，但 `fold_revision` 会变化；前端应以
  `document_id + fold_revision + tokenizer_version` 为缓存键，发现变化时整页失效。

## 5. 五级渲染规则

级别映射固定为：

```js
const LEVEL = { topic: 0, takeaway: 1, key: 2, brief: 3, full: 4 };
```

### 5.1 单节内的 unit

```js
function unitPieces(unit, level) {
  const r = unit.reader;

  if (level === 4) {                       // Full：原文
    return r.toks.map((token, i) => ({
      id: sourceId(unit.id, i), token, i,
      lead: r.ev.some(s => i >= r.sents[s][0] && i < r.sents[s][1]),
    }));
  }

  if (r.suppressed) return [];             // 目录/脚注：低层级隐藏

  if (level === 3) {                       // Brief：证据句原文
    const lead = new Set(
      r.key.filter(t => t.m !== undefined).map(t => t.m)
    );
    const out = [];
    let prev = null;
    for (const s of r.ev) {
      const [a, b] = r.sents[s];
      if (prev !== null && a !== prev) out.push({ gap: true, id: `${unit.id}:gap:${s}` });
      for (let i = a; i < b; i++) {
        out.push({ id: sourceId(unit.id, i), token: r.toks[i], i, lead: lead.has(i) });
      }
      prev = b;
    }
    return out;
  }

  if (level === 2) {                       // Key：模型写的 takeaway + reason
    return r.key.map((token, j) => ({
      id: keyTokenId(unit.id, token, j), token, j, lead: true,
    }));
  }

  if (level === 1) {                       // Takeaway：Key 的前 tn 个 token
    return r.key.slice(0, r.tn).map((token, j) => ({
      id: keyTokenId(unit.id, token, j), token, j, lead: true,
    }));
  }

  return r.topic.map((token, j) => ({      // Topic：topic 词
    id: topicTokenId(unit.id, token, j, r.key), token, j, lead: true,
  }));
}
```

### 5.2 节头

- Topic：用 `section.reader.topic`；为空时退回 `section.reader.take`。
- Takeaway：用 `section.reader.take`。
- Key/Brief/Full：显示标题 + `section.reader.take`，再渲染 units。
- 节头 token 也用 `sectionTakeId` / `sectionTopicId`，这样才能和上下层动画。

### 5.3 渲染 token

```js
function renderToken(token) {
  if (token.x !== undefined) {
    return katex.renderToString(token.x, { throwOnError: false }); // 或自建节点
  }
  return escapeHtml(token.t);
}

function renderPieces(pieces) {
  return pieces.map(p => {
    if (p.gap) return '<span class="brief-gap">…</span>';
    const cls = p.lead ? 'tok lead' : 'tok';
    return `<span class="${cls}" data-token-id="${p.id}">${renderToken(p.token)}</span>`
      + (p.token.s ? ' ' : '');
  }).join('');
}
```

- 不要用 CSS `letter-spacing`、`text-transform` 或 `::before` 改变 token 内容。
- `s` 后面加普通空格；不要给 CJK token 额外加空格。
- 公式节点必须有稳定 id，整块参与动画。

## 6. 动画实现

后端只给映射，动画在前端做。推荐 FLIP：

1. 级别切换前，记录当前可见 token 的 `getBoundingClientRect()`，按 `data-token-id` 建 Map。
2. 切换级别，重新渲染 DOM。
3. 对新 DOM 中同一 id 的 token，计算旧 rect 到新 rect 的位移和缩放，用
   `element.animate([{ transform: from }, { transform: to }], { duration: 200, fill: 'both' })`
   滑过去。
4. 旧层级有、新层级没有的 token：克隆一个 ghost，在原位淡出后移除。
5. 新层级有、旧层级没有的 token：淡入，不要从 0 大小弹出。
6. Topic 词通过 `k` 映射到 takeaway token 的 id；written 词通过 `m` 映射到原文 token 的 id。
7. 尊重 `prefers-reduced-motion`：关闭位移，只做淡入淡出。

关键点：

- 动画期间只改 `transform` 和 `opacity`，不要触发布局。
- 测量和动画分开：先完成 DOM 更新，再在下一帧测量。
- 用户滚动时不要启动新的层级动画；滚动结束后再做。
- 只对“热区”（视口上下各一屏）渲染 token；更远的 unit 用纯文本占位，避免一次生成上万个节点。

## 7. 预取、缓存与性能

- 打开阅读器：先拉地图，只渲染 Topic 层卡片/导图。
- 进入某一节：拉该节；同时预取前后各一节。
- 缓存键：`${document_id}:${fold_revision}:${tokenizer_version}:${section_id}`。
  `fold_revision` 任一节重折、换模型或换 prompt 都会变化；`tokenizer_version` 在
  token 规则变化时变化。两者任一变化都让该节缓存失效。
- 收到 WebSocket `loongtex/literatureFoldSection` 时，使该节缓存失效；如果它在视口内，
  重新拉取并保留当前滚动位置。
- 收到 `loongtex/literatureFoldEnd` 时，如果 `sections_partial` 或 `sections_failed` 大于 0，
  刷新地图并显示“重试未完成节”。
- 请求用 `AbortController`；离开节时取消未完成请求。
- 单节 payload 可能 100–300KB；确保 nginx gzip 开启。不要默认拉整篇。
- 地图 payload 很小，可以常驻内存。

## 8. 状态与错误

| 状态 | 前端表现 |
|---|---|
| `status: done` | 正常渲染 |
| `status: partial` | 该节显示“部分兜底”标记；仍有内容 |
| `status: local_fallback` | 该节显示“本地兜底”；提示可重试 |
| `status: pending` | 骨架屏；地图上显示未完成 |
| `status: skipped` | 不参与折叠（参考文献等），可隐藏 |
| `fallback: true` | 该 unit 的层级来自本地兜底，低层级加一个轻量标记 |
| `soft_fallback: true` | 短标签/图注/列表项，模型按 prompt 留白；不是失败，节状态仍可为 done |
| `suppressed: true` | 低层级隐藏，Full 显示 |
| `figures_status: pending/partial` | 图片位置先留占位；不要阻塞正文 |

- `404 fold_not_found`：显示“尚未折叠”，提供开始按钮。
- `404 section_not_found`：回退到地图。
- `partial: true`：正常可读，只显示进度和未完成标记。
- 重试：
  - `POST /epp/literature/{uuid}/fold` 开始折叠；
  - `POST .../fold` body `{"retry_failed": true}` 重查并只重跑未完成节；
  - 返回 `reused: true` 表示没有需要重跑的节。

## 9. WebSocket

```http
WS /epp/literature/{uuid}/fold/ws?token=<JWT>
```

连接后第一条是状态快照：

```json
{"jsonrpc":"1.0","method":"loongtex/literatureFoldStatus","params":{...}}
```

后续 method：

- `loongtex/literatureFoldStart`
- `loongtex/literatureFoldProgress`
- `loongtex/literatureFoldSection`
- `loongtex/literatureFoldWarning`
- `loongtex/literatureFoldEnd`
- `loongtex/literatureFoldError`
- `loongtex/literatureFoldCanceled`

建议：断线后指数退避重连；重连成功以快照为准，不要自己拼进度。

## 10. 验收清单

- [ ] 地图只用 `reader.take/topic` 渲染，不拉正文。
- [ ] 五级都只从 token 渲染，不读字符串字段做动画。
- [ ] 同一 `document_id + fold_id` 下，token id 跨层级稳定。
- [ ] 英文和中文样例都能走完 Full → Brief → Key → Takeaway → Topic。
- [ ] `x` 公式整块移动，不被拆成字符。
- [ ] 只预取相邻节；滚动时不整篇加载。
- [ ] 部分完成/本地兜底的文献仍可阅读，并显示重试入口。
- [ ] 图片按 `flow` 插入，不阻塞正文。
- [ ] 动画只改 transform/opacity，滚动流畅。
- [ ] 以 `reader_sample.json` 做一次 DOM id 快照测试。

## 11. 联调顺序

1. 用 `reader_sample.json` 渲染地图和单节，先不做动画。
2. 实现 `unitPieces` 和稳定 id；用快照测试冻结五层输出。
3. 接真实接口，拉地图 + 单节，跑通中英文样例。
4. 加 FLIP 动画和 ghost 淡出。
5. 接 WebSocket、partial 状态、重试和图片 flow。
6. 最后做视口虚拟化和性能。
