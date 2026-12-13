---
name: book-source
description: 编写、修复、调试「阅读」(Legado / 阅读3.0) 书源 JSON。当用户给出小说站点的详情页或章节页 URL 要求「写个书源」，或要求修已有书源的搜索/详情/目录/正文规则、处理分页、去广告、过 Cloudflare 时使用。
---

# 编写 Legado 书源

## 硬性约定（每次都必须遵守）

1. **不写「发现」**：`enabledExplore: false`、`exploreUrl: ""`、`ruleExplore: {}`。
2. **搜索「能写就写，不能就算了」**：
   - 能写 = 站点有可用搜索入口，且**实测**能解析出「书名 + 详情页 URL」。
   - 不能写 = 需登录 / 人机验证无法绕过 / 结果由 JS 渲染抓不到 / 无搜索入口。此时 `searchUrl: ""`、`ruleSearch: {}`。
   - 不允许留半成品（写了 searchUrl 但 bookList 命中 0 条）。
3. **产出位置**：工作区根目录 `<域名主名>.json`（如 `huangjinwu.json`、`twkan2.json`）。同站点已有源时新建带后缀的文件，不要覆盖用户原有源。
4. **交付前必须实测**：详情 → 目录 → 正文（+ 搜索，若写了）。回复里给出实测到的真实值（书名、章数、正文首句），不要说"应该可以"。
5. `bookSourceComment` 用中文写清：站点类型、目录/搜索结果为何这样取、有哪些坑。这是给下一个人看的。

## 工作流程

### 1. 摸清站点结构

优先 curl 拿原始 HTML（比浏览器快，能看到真实标签）：

```powershell
$ua="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36"
curl.exe -s -L --max-time 60 -A $ua "<详情页URL>" -o "$env:TEMP\p.html" -w "%{http_code} %{size_download} %{url_effective}`n"
```

- 返回 `403` 且 body 含 `Just a moment...` → Cloudflare，见 [reference/rules.md](reference/rules.md#6-cloudflare)。
- 正常 → 用 `Select-String` / `grep` 找容器 class、目录入口、分页、是否有 `og:novel:*` 元数据。

**必须确认的四件事**：

1. 详情信息从哪取 —— 优先 `meta[property$=book_name]` 这类 `og:novel:*` 元数据，最稳。
2. 目录在详情页内，还是独立页/接口（`/index.html`、`/ajax_novels/chapterlist/ID.html`）→ **数一下 li 条数**，明显少于站点标注总章数就说明被截断或要翻页。
3. 正文容器 id/class，以及**每章是否分页**（`_2.html`、`/2.html`、`下一页`）。
4. 正文里的脏东西：广告 script、重复标题行、`(本章完)`、`记住本站域名`、行首 `&emsp;`。

### 2. 写 JSON

以 [templates/base.json](templates/base.json) 为骨架，规则语法见 [reference/rules.md](reference/rules.md)。只填「基础 + 详情 + 目录 + 正文」。

### 3. 校验 JSON

```powershell
$j = Get-Content "<path>.json" -Raw -Encoding UTF8
try { $null = $j | ConvertFrom-Json; "OK" } catch { "ERR: $_" }
```

### 4. 导入源管理页并调试

源管理页通常是 `http://<内网IP>:1122/vue/index.html#/bookSource`（以用户附件/上下文给的为准）。

1. 「编辑源」textarea 粘贴完整 JSON → 点「⋘编辑源」，各字段回填。
2. 切「调试源」tab，输入框填**详情页 URL**（测详情/目录/正文）或**关键字**（测搜索），回车。
3. 读 `#debug-text`：核对 书名/作者/分类/字数/最新章节/简介/封面/目录链接 → `列表大小` → `目录总数` → `正文页解析完成` 与正文首句。

Playwright 参考（页面已共享时）：

```js
const ta = page.locator('textarea[placeholder*="序列化的JSON数据"]');
await ta.fill(jsonText);
await page.getByRole('button', { name: /编辑源/ }).click();

await page.getByRole('tab', { name: '调试源' }).click();
await page.locator('#debug-key').fill(urlOrKeyword);
await page.locator('#debug-key').press('Enter');
await page.waitForTimeout(9000);
const log = await page.locator('#debug-text').inputValue();
```

注意：调试区是**活表单**，改完要保存；为验证末章临时改规则（如 `li:last-child`）后必须改回去再保存。

### 5. 保存 + 回复

点「✓保存源」，确认提示 `源《X》已成功保存到「阅读3.0APP」`。回复结构：站点分析表（搜索/详情/目录/正文各自实际情况与处理）→ 实测结果 → 已知限制。

## 高频坑（动手前先看）

| 现象 | 原因 | 解法 |
|---|---|---|
| 索引 `.0` / `.-1` 取不到 | 链式索引在部分环境解析不稳 | 改用伪类 `:first-child` / `:last-child` / `:nth-child(n)` |
| 字段级 `replaceRegex` 在调试里不生效 | 正文 `replaceRegex` 是「多页合并后整体替换」，与 `content` 里的 `##` 不同 | 统一写进 `content`：`#con@textNodes##正则` |
| `@textNodes` 保留全角缩进 | 它只 trim ASCII ≤ 空格，`&emsp;`(U+2003)、`\u3000` 会保留 | 正则 `##(?m)^[\p{Zs}\t]+` |
| 页面有两个同名 id（如两个 `#chapterList`） | 站点 bug | 用相邻兄弟选择器锚定：`h2.flex-title + ul.chapter-list li` |
| 正文拼到下一章/目录 | 「下一页」与「下一章」共用 class | 属性过滤：`a[href$=.html]`（下一页带 `_2.html`/`/2.html`，下一章不带） |
| 搜索唯一命中解析 0 条 | 站点 302 直接渲染详情页 | `bookList` 同时匹配列表与详情容器：`.newbox > ul > li, .bookbox`，字段 `a@text\|\|b@text` 兜底 |
| 目录条数不对 | 详情页目录被截断 / 需翻页 | 走 ajax 目录接口，或 `nextTocUrl` 取「下一页」 |
| 站点只支持精确书名搜索 | 杰奇CMS 通病 | 在 `bookSourceComment` 写明"搜索需完整书名"，不要伪造模糊搜索 |
| 网页版「编辑源」导入后规则被改坏 | 网页编辑器会把 `~=` 转成 `~~`（`meta[property~=a\|b]` 失效） | 规则里**避免 `~=`**：改用 `meta[property$=category]@content` 或 `p:contains(类别)@text##类别：`；导入后回读 JSON 核对 |

## 参考

- [reference/rules.md](reference/rules.md)：规则语法、正文清洗、分页套路、Cloudflare、站点类型速查
- [templates/base.json](templates/base.json)：可直接改的骨架
- 工作区已有范例：`deqixs.json`（杰奇CMS + 正文多页）、`huangjinwu.json`（目录分页 + 正文多页 + 元数据）、`twkan2.json`（ajax 目录 + Cloudflare + 搜索 302）
