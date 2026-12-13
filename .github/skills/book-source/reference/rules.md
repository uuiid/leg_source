# Legado 书源规则参考

## 1. 书源 JSON 字段

| 字段 | 说明 |
|---|---|
| `bookSourceName` | 源名称，显示在源列表 |
| `bookSourceGroup` | 分组，一般 `网络小说` |
| `bookSourceType` | `0` = 文本 |
| `bookSourceUrl` | 源域名，`https://www.example.com`（规则里的相对路径以它为基准） |
| `bookUrlPattern` | 详情页 URL 正则，用于"添加网址"识别 |
| `enabledExplore` / `exploreUrl` / `ruleExplore` | **一律关闭/留空**（本技能约定不写发现） |
| `enabledCookieJar` | 需要分享/会话时开；有 120s 搜索间隔或防刷时建议关 |
| `concurrentRate` | 并发/间隔：`1000`（间隔 1000ms）或 `1/1000`（1000ms 内 1 次）。站点慢就调大 |
| `header` | **字符串**，内容是一段 JSON：`"{\"User-Agent\":\"...\",\"Referer\":\"https://site/\"}"` |
| `jsLib` | 自定义 JS 函数库，规则里可直接调用（如 `Ajax(url)`） |
| `loginCheckJs` | 请求返回后执行，用于人机验证兜底；`result` 是响应对象 |
| `respondTime` | 超时，默认 `180000` |
| `searchUrl` | 搜索入口；不写搜索时留 `""` |

## 2. 规则语法

```
选择器@取值                例：.book h1 a@text
选择器@取值##正则##替换     例：p@text##作者：
选择器@取值||备用规则       例：h1 a@text||h3 a@text   （前者空则用后者）
选择器1@取值&&选择器2@取值  逐项拼接
@js:表达式                 结果交给 JS
{{变量}}                   在规则里插值（如 {{chapter.title}}）
```

### 常用取值

| 取值 | 结果 |
|---|---|
| `@text` | `element.text()`，多节点时用换行连接 |
| `@textNodes` | 只取直接文本节点，按行输出（正文最常用） |
| `@ownText` | 只取自身文本，不含子元素 |
| `@html` | `outerHtml`，**阅读会自动移除 script/style** |
| `@attr` | 取属性，如 `a@href`、`img@src`、`meta@content` |

### 索引

**不要用** `.0` / `.-1` 这类链式索引（在部分环境解析不稳），改用：

- `li:first-child`、`li:last-child`、`li:nth-child(3)`
- 属性过滤 `a[href$=.html]`、`[href^=/txt/]`、`[class^="page"]`
- `:contains(文字)` 锚定文本，如 `a:contains(下一页)`、`span:contains(字数)`
- 相邻兄弟 `h2.flex-title + ul.chapter-list li`（同名 id 重名时的救命写法）

### 元数据（最稳的详情来源）

```json
"name":  "meta[property$=book_name]@content",
"author":"meta[property$=author]@content",
"kind":  "meta[property~=category|status]@content",
"coverUrl":"meta[property$=image]@content",
"intro": "meta[property$=description]@content",
"lastChapter":"meta[property$=latest_chapter_name]@content"
```

`$=` 后缀匹配、`~=` 正则匹配，可一次抓多个 `og:novel:*`。

## 3. 正文清洗套路

### 逐行文本（`<br>` 分行的老站）

```json
"content": "#content p@text"
"content": ".txtnav@textNodes##(?m)^[\\p{Zs}\\t]+"      // 去行首全角缩进
"content": ".txtnav@html"                                // 含 <br>，交给排版器转行
```

`@html` 的好处：阅读的 `HtmlFormatter` 会把 `<br>`/`<p>` 转成换行、去掉 `&emsp;`、去 script/style（广告脚本自动没了）。

### 去重复标题 / 尾部标记（写进 `content` 的 `##`，不要用字段级 replaceRegex）

```json
"content": "#readerContent p:not(.reader-updated)@text##^第\\d+章\\s*\\n[^\\n]{0,25}\\n|\\(本章完\\)"
```

### 去"记住本站域名"类插入语

```json
"replaceRegex": "##.*[記记]住首[發发][網网]站域名.*"
```
（多页合并后的整段清洗用字段级 `replaceRegex`；单页内清洗用 `content` 的 `##`）

## 4. 分页套路

### 正文分页

```json
"nextContentUrl": ".prenext a:contains(下一页)@href"
"nextContentUrl": "#nextChapter[href$=.html]@href"   // 下一章不带 .html → 自动终止
```

只要 `nextContentUrl` 可能返回"下一章"，就必须用属性/文本过滤把它排除，否则会一直串到全书末尾。

### 目录分页

```json
"nextTocUrl": "div.pagination a.page-link:contains(下一页)@href"
"nextTocUrl": "#indexselect option:gt(0)@value"     // 下拉框式
```

末页没有「下一页」时规则自然返回空 → 结束。

### 目录走接口（详情页目录被截断时）

```json
"tocUrl": "@js:\"/ajax_novels/chapterlist/\" + baseUrl.match(/[0-9]+/)[0] + \".html\""
```

`baseUrl` 指当前详情页地址。截断的判断标准：页面标注 `共 N 章`，实际 li 数量远小于 N。

## 5. 搜索

### 常规 GET

```json
"searchUrl": "/search/{{key}}/{{page}}.html"
```

### POST

```json
"searchUrl": "/search/,{\"method\":\"POST\",\"body\":\"type=articlename&searchkey={{key}}\"}"
```

### 唯一命中被 302 到详情页

杰奇CMS 及其衍生模板常见：精确命中时直接跳到详情页，没有结果列表。此时让 `bookList` 同时覆盖两种页面：

```json
"bookList": ".item",                       // 详情页与结果列表都用 .item
"bookList": ".newbox > ul > li, .bookbox"  // 结果列表 或 详情容器
```

字段用 `||` 兜底：`"name": "h3 a@text||h1 a@text"`、`"bookUrl": "h3 a@href||h1 a@href"`。

### 结果里混入封面链接带锚点

```json
"bookUrl": "a@href##\\#.*"    // 去掉 #dir / #comments
```

## 6. Cloudflare

站点返回 `403` + `Just a moment...` 时，靠 `jsLib` + `loginCheckJs` 拉起内置浏览器验证：

```json
"jsLib": "var Regex = /Just a moment|onloadTurnstileCallback/;\nfunction Ajax(url) {\n    const { java } = this;\n    let result = java.ajax(url);\n    let retryCount = 0;\n    const maxRetries = 3;\n    while (Regex.test(result) && retryCount < maxRetries) {\n        retryCount++;                       // 必须自增，否则死循环\n        result = java.startBrowserAwait(url, '验证').body();\n    }\n    return result;\n}",
"loginCheckJs": "if (Regex.test(result.body())) { cookie.removeCookie(result.url()); result = java.startBrowserAwait(result.url(), '验证', false); }\nresult;"
```

配合 `header` 带上浏览器 UA 和 `Referer: https://站点/`。

**APP 里"反复弹验证"的三个常见原因**（按概率排序）：

1. **源域名写成了 `http://`** —— Cloudflare 的 `cf_clearance` 带 `Secure` 属性，http 请求不会带上，于是每次都被质询，无限循环。**站点支持 https 就必须用 https**。
2. **UA 不一致** —— `cf_clearance` 与 UA 绑定。Legado 的内置浏览器会用源 `header` 里的 `User-Agent`（`settings.userAgentString = headerMap[UA_NAME]`），所以只要 `header` 里写了 UA，浏览器和 OkHttp 就一致；**不要**在 header 里留空 UA 却指望浏览器 UA 与 default 一致。
3. **refetch 把质询页又拿了回来** —— `startBrowserAwait(url, title)` 默认 `refetchAfterSuccess=true`，会在验证后用 OkHttp 重新请求；若仍失败就把质询页返回给 JS。调试期可改成 `java.startBrowserAwait(url, '验证', false)`，直接拿浏览器最终页面（`document.documentElement.outerHTML`），只依赖验证过程中写入 CookieJar 的 cookie。

验证是否只是"详情页走得通、章节走不通"：`loginCheckJs` 只作用于详情/搜索请求，目录与正文靠 CookieJar。若章节仍被质询，说明质询绑定了 TLS 指纹，此源在 APP 内基本不可用，应如实告知用户，不要在规则里硬凑。

**验证完不自动返回** 属于 APP 端问题（`WebViewRouteScreen.onPageFinished` 只在"先看到 `window._cf_chl_opt`、后看到非质询页"时才自动关闭）。若质询页在 `onPageFinished` 之前就跳走了，状态机永远不成立 → 只能手动点「确定」。判定改成"页面不是验证页就返回"即可解决，见该文件的 `VERIFICATION_PAGE_DETECT_JS`。

## 7. 站点类型速查

| 类型 | 特征 | 关键点 |
|---|---|---|
| **杰奇CMS（新版）** | `/modules/article/search.php`、`#list`、`.txtnav`、`.prenext` | 搜索只支持完整书名；正文按 `_2.html` 分页；目录 >1000 章会分页 |
| **杰奇CMS（老版）** | `#content`、`#nr1`、`.chapter` | 正文常有 `(本章完)`、站点名插入语 |
| **台湾小说网 twkan** | `/book/ID.html`、`/ajax_novels/chapterlist/ID.html`、`#txtcontent0`、`.txtnav` | 详情页目录被截断，必须走 ajax；Cloudflare |
| **带 og:novel 元数据的站** | `<meta property="og:novel:*">` | 详情全部走 meta，最省事 |
| **纯前端渲染站** | 首屏 HTML 无内容，数据来自接口 | 先抓接口；抓不到接口且必须跑 JS → 不写（或仅写详情用 `java.startBrowserAwait`） |

## 8. 调试日志对照

| 日志行 | 含义 |
|---|---|
| `┌获取书名 / └值` | 详情字段解析结果；`└` 后为空说明规则错 |
| `≡检测到重定向(302)` | 搜索被跳到详情页，检查 `bookList` 是否兼容 `.bookbox` |
| `┌获取目录列表 / └列表大小:N` | 目录条数，和站点标注对比 |
| `┌获取目录下一页列表` | 分页链接，末页应为空 |
| `┌获取正文下一页链接` | 正文分页，末页应为空（或指向下一章但被规则排除） |
| `ContentEmptyException: 内容为空` | `content` 规则命中 0 条，或替换正则把内容吃光了 |
