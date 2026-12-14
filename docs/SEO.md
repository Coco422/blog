# SEO 与搜索引擎收录

本站的正式地址是 <https://blog.anluoying.com/>，站点地图是 <https://blog.anluoying.com/sitemap.xml>。

这份文档是 SEO/GEO 的唯一说明。Codex 的每周巡检、本地审计脚本、模板覆盖和后续改动都对着这里维护，不要另开第二套清单。

## 共同维护

Codex 在 2026-07-21 落地了收录、canonical、结构化数据和 GEO 入口（`452da2a`），之后用自动化 `seo-geo` 做每周只读巡检。Grok 或人工改 SEO 时：

1. 先读本文、`scripts/seo_audit.py` 和现有 `layouts/partials/seo/` 覆盖。
2. 优先修回归和内容元数据，不平行再写一套 schema / robots / llms 方案。
3. 巡检保持只读；要改代码或请求编入索引，先对照本文的索引策略和“不做的事”。
4. 构建审计必须用干净的 production 输出，避免本机陈旧 `public/` 误报：

```bash
hugo --environment production --cleanDestinationDir --printI18nWarnings --printPathWarnings
python3 scripts/seo_audit.py
```

### 仓库内产物

| 路径 | 作用 |
| --- | --- |
| `hugo.yaml` | `baseURL`、站点描述、作者实体、`sameAs`、首页标题 |
| `layouts/partials/seo/data.html` | title / description / canonical / noindex / 分页 |
| `layouts/partials/templates/schema_json.html` | WebSite、Person、BreadcrumbList、BlogPosting |
| `layouts/partials/templates/opengraph.html` | Open Graph |
| `layouts/partials/related_posts.html` | 相关文章内链 |
| `layouts/_default/rss.xml` | 只输出可索引、非转载文章 |
| `static/llms.txt` | 人工精选的 Agent 阅读目录 |
| `static/_redirects` | 旧 URL 永久重定向 |
| `static/_headers` | 安全头；`/index.json` 的 `X-Robots-Tag: noindex` |
| `scripts/seo_audit.py` | 源数据和 `public/` 回归检查 |
| `content/tags/_index.md`、`content/posts/_index.md` | 标签页和 `/posts/` 列表 noindex 并退出 sitemap |

Codex 每周巡检配置在本机 `$CODEX_HOME/automations/seo-geo/`，记忆文件是 `memory.md`。巡检结论应回写到那份记忆，策略变更才改本文。

## Google Search Console

推荐创建 `anluoying.com` 的 Domain property，并使用 Cloudflare DNS TXT 记录完成验证。DNS 验证不需要在 Hugo 中保留 `google-site-verification` 标签，也不要使用占位值冒充验证码。

验证后执行：

1. 在“站点地图”中提交 `https://blog.anluoying.com/sitemap.xml`。
2. 用“网址检查”检查首页和近期重点文章。
3. 对尚未收录且允许编入索引的重点页面点击“请求编入索引”。
4. 在“网页”报告中持续查看 `已发现 - 尚未编入索引`、`已抓取 - 尚未编入索引`、重复网页和服务器错误。

Search Console 是判断 Google 是否抓取、选择 canonical 和拒绝收录原因的主要官方入口；服务器日志可补充确认爬虫访问，`site:` 查询只能作为粗略参考。

## Bing Webmaster 与 IndexNow

- Bing Webmaster 的博客资源使用 `https://blog.anluoying.com/`。2026-11-10 通过独立的 `863a01fea8cebbf489df014c0d4e6c19.blog.anluoying.com` CNAME → `verify.bing.com` 验证成功，Cloudflare 设置为仅 DNS、自动 TTL；它不承载网站流量，现有 blog 解析保持不变。回滚时仅移除此验证记录会影响后续所有权复核。
- 初次使用根目录 `static/BingSiteAuth.xml` 时，本地与 Bingbot UA 均取得 200 且文件匹配，但 Bing 两次报告无法访问，因而改用 DNS 验证；不要据此认定 Bing 已实际抓取网站，也不要关闭安全规则或授权导入全部 GSC 资源。
- 2026-11-10 已提交 `https://blog.anluoying.com/sitemap.xml`，Bing 控制台显示 Submitted / Processing；尚未给出抓取日期或发现 URL 数。首页的 Bing Index 检查显示 Indexed successfully，22:18 的 Live URL 测试显示 URL can be indexed by Bing、No SEO/GEO issues found；这只能证明该首页的状态，不能推断全站收录。
- IndexNow 使用根目录 `static/<32 位公钥>.txt` 证明网站所有权。这是协议要求公开的验证材料，不是图床、Cloudflare 或 Bing 的私密 API 凭据；不要把其他服务的密钥放进 `static/`。
- 验证文件允许抓取，但通过 `X-Robots-Tag: noindex` 避免成为搜索结果。`_headers` 中专用规则要放在源站通配规则之前，确保 CDN 保留独立的 noindex。不要在 robots.txt 中禁止访问验证文件。
- 先构建和审计，再预览需要通知的 URL；正式发布并确认线上公钥正确后才执行提交：

```bash
hugo --environment production --cleanDestinationDir --printI18nWarnings --printPathWarnings
python3 scripts/seo_audit.py
python3 scripts/indexnow_submit.py --sitemap public/sitemap.xml
# 首次接入可通知当前 sitemap；后续只通知实际新增或更新的 URL。
python3 scripts/indexnow_submit.py --submit https://blog.anluoying.com/posts/example/
```

最后一行的示例地址必须换成当前 production sitemap 中的真实 canonical URL。脚本默认 dry-run，会拒绝站外、查询参数、锚点及不在 sitemap 中的 URL；`--submit` 先核对线上验证文件，网络或 HTTP 错误不会自动重试。首次全量通知可显式使用 `--submit --sitemap public/sitemap.xml`，后续不要反复提交未变化的全站页面。

2026-11-10 首次通知 sitemap 的 136 个 URL 返回 HTTP 202；稍后单独通知首页返回 HTTP 200，公钥验证已通过。IndexNow 的 200 代表收到通知，202 代表收到且仍待验证公钥，都不保证抓取或收录。协议与接收端见 [IndexNow 官方文档](https://www.indexnow.org/documentation)及 [官方 FAQ](https://www.indexnow.org/faq)。不额外创建定时全量提交任务。

## Brave Search 与固定观察样本

Brave 使用自己的搜索索引，可通过[官方 URL 提交表单](https://search.brave.com/submit-url)请求抓取或重新抓取；[官方社区的收录答复](https://community.brave.app/t/how-can-i-get-my-website-indexed-in-brave-search/651308)也指向此入口。提交前确认 URL 已上线、返回 200、使用自身 canonical、允许索引且位于 production sitemap。后续仅按需提交新增或实质更新的文章，不把提交编入每周巡检，不反复全量通知。

2026-12-06 已逐一提交以下 6 个 URL，每个均在表单中显示 `Submitted` 和 `Success — Thank you for your submission.`，线上核验也均满足上述条件。这里只记录通知成功，真实抓取、搜索可见性和 AI 引用仍待分别观察。提交记录保存在本地 `sources/seo/2026-12-06/brave-submissions.json`。

| ID | 固定页面 / canonical URL | 固定自然问题（用于搜索与 AI 引用抽样） |
| --- | --- | --- |
| home | [首页](https://blog.anluoying.com/) | 安落滢 Blog（品牌查询，仅用于搜索可见性） |
| deepseek-deploy | [八卡 RTX 3090 部署 DeepSeek-V4-Flash](https://blog.anluoying.com/posts/deepseek-v4-flash-8x-rtx-3090/) | 八张 RTX 3090 部署 DeepSeek-V4-Flash，32K、64K 和 128K 上下文的显存与速度表现如何？ |
| deepseek-compare | [DeepSeek-V4-Flash 硬件对比](https://blog.anluoying.com/posts/deepseek-v4-flash-rtx-3090-vs-rtx-pro-6000/) | 部署 DeepSeek-V4-Flash，八卡 RTX 3090 和双卡 RTX PRO 6000 在 Prefill、Decode 和并发上有什么差异？ |
| qwen-deploy | [Qwen3.8-27B 部署实测](https://blog.anluoying.com/posts/qwen3.8-27b-vllm-sglang-dsh/) | Qwen3.8-27B 本地部署用 vLLM 还是 SGLang，单卡 Q4 和长上下文有哪些限制？ |
| browser-automation | [浏览器自动化实测](https://blog.anluoying.com/posts/camoufoxpatchrightnodriver-%E6%9C%AC%E5%9C%B0%E5%AE%9E%E6%B5%8B/) | Camoufox、Patchright、Nodriver 用于网页采集时，反爬表现和适用边界有什么区别？ |
| agent-memory | [从零开发 Agent（0）](https://blog.anluoying.com/posts/%E6%89%8B%E6%8A%8A%E6%89%8B%E6%95%99%E4%BD%A0%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%8F%91%E4%B8%80%E4%B8%AA-agent0/) | 用 Responses API 开发多轮对话 Agent，如何管理服务端状态并保留完整 output Items？ |

固定样本独立于 `llms.txt` 后续精选调整，变更时在本文说明日期和原因，避免周间更换样本造成虚假涨跌。可额外抽查过去 14 天内新增或实质更新的最多 2 篇可索引原创文章，单列为动态样本，不计入固定样本环比。

- Brave 官方说明爬虫不使用可区分的独立 UA，且不会抓取 Googlebot 不可抓取的页面；不要编造 `Bravebot` 检查或据 UA 统计 Brave 抓取量。参见[爬虫说明](https://search.brave.com/help/brave-search-crawler)。
- 截至 2026-12-06，[IndexNow 接收端列表](https://www.indexnow.org/faq)未列 Brave；现有 Bing / IndexNow 通知不能作为 Brave 已收录的证据。WDP 也不作为必需步骤，不为此更改用户浏览器隐私设置。

## Cloudflare Pages 环境

Hugo 的 Production 与 Preview 必须使用不同环境值：

| Scope | Variable | Value |
| --- | --- | --- |
| Production | `HUGO_ENVIRONMENT` | `production` |
| Preview | `HUGO_ENVIRONMENT` | `preview` |

`HUGO_VERSION=0.148.2` 仍需同时配置在 Production 和 Preview。

生产构建允许索引；非生产构建会输出 `noindex, follow`。Dooki 以 `blog-dc5.pages.dev` 为回源 Host，因此不能把这个源站直接 301 到正式域名，否则会造成回源循环。

源站索引隔离由两端配合完成：

- `static/_headers` 为 `blog-dc5.pages.dev` 及其部署子域名返回 `X-Robots-Tag: noindex, follow`。
- Dooki 仅在 `blog.anluoying.com` 的响应报头中，对 `X-Robots-Tag` 启用内容替换：`noindex, follow` → `index, follow`，报头默认值留空。不删除整个报头，也不把所有值一律改成 `index`。
- `/index.json` 仍有独立的 `noindex`。Cloudflare 合并同名头后，CDN 替换源站指令仍须保留这个 `noindex`；标签、搜索等 HTML 页也继续由 meta robots 控制。
- 两端必须一起维护。更换 CDN 前先配好同样的精确替换，再切流；回滚时先移除源站隔离规则并部署，再移除 CDN 替换，避免正式域名继承源站 `noindex`。
- 每次发布验证源站首页/文章为 `noindex`、正式首页/文章无 `noindex`、正式 `/index.json` 仍为 `noindex`。规则写法遵循 [Cloudflare Pages headers 文档](https://developers.cloudflare.com/pages/configuration/headers/)。

## 当前索引策略

- 首页、文章页、分类页、About 和友链页允许索引。
- `/tags/` 及标签详情页保留站内导航，但使用 `noindex, follow` 并退出 sitemap。
- `/posts/` 与首页内容重复，因此使用 `noindex, follow` 并退出 sitemap。
- 搜索页、归档页和隐藏文章使用 `noindex, follow` 并退出 sitemap。
- 分页页使用自身 canonical、独立页码标题，以及 `rel=prev/next`。

## GEO 与 Agent 可读入口

- `/llms.txt` 是一份人工维护的精选阅读目录，列出 About、核心原创文章、RSS 与 sitemap。
- `llms.txt` 目前是社区提案，不是 Google 或主流 AI 搜索公开确认的排名因素；只把它当作低成本、可回滚的实验。
- 不生成 `llms-full.txt`、按页 Markdown 镜像或重复全站正文的知识包，避免内容过期和维护两套事实源。
- 不提供 `openapi.json`。这是静态博客，没有可发现的 HTTP API，空规范只会给 Agent 错误入口。
- AI 引用优化优先放在正文：开头直接回答、注明实测环境与日期、给出可核验来源、明确结论适用边界。
- Google Search 已不再展示 FAQ rich result，不为 SEO/GEO 默认生成 `FAQPage` schema。正文只在真实问题能帮助读者时保留可见 FAQ；若其他消费者需要结构化数据，先核对其最新官方要求。
- 新发布的高价值原创实测文，评估后可替换 `static/llms.txt` 里的核心条目，不要把目录扩成全站列表。

### 搜索爬虫与用户触发抓取

| 用途 | 检查对象 | 证据与限制 |
| --- | --- | --- |
| 搜索发现 / 索引 | Googlebot、bingbot、OAI-SearchBot、Claude-SearchBot、PerplexityBot | 检查 robots 规则、HTTP 状态、重定向目标、meta robots、X-Robots-Tag、canonical、正文及 CDN 验证页 |
| 用户触发读取 | ChatGPT-User、Claude-User、Perplexity-User | 单列可访问性；不把一次用户读取视为搜索收录或自然引用 |
| 模型训练 | GPTBot、ClaudeBot | 与搜索用途分开；不以训练爬虫的 200 代替搜索检查，也不为 GEO 扩大训练授权 |

生产 robots 当前通配允许抓取，不需要堆叠重复的 Allow 规则。规则含义与身份验证以 [OpenAI](https://developers.openai.com/api/docs/bots)、[Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)、[Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)官方说明为准；用户触发读取对 robots 的处理可能与索引爬虫不同。

模拟 UA 请求只证明本次探测可访问。若有已授权的 CDN / 源站访问日志或安全分析，按供应商官方 IP 段或验证方式确认真实身份，记录近 7 天成功访问、最近访问时间、403 / 429 / challenge 及代表路径；没有日志就标为不可用。robots 允许不代表 CDN 已放行真实爬虫；HTML 返回 200 也要确认是文章正文而非验证页。巡检不修改 WAF、Bot Fight 或其他安全设置。

## 和常见 SEO/GEO 清单的对照

对照 2026-08-19 这类公开清单（sitemap、robots、站长工具、标题描述、canonical、301、JSON-LD、速度、内链、llms.txt、openapi、Markdown 镜像、Brave、无障碍、外链）时，以本站已落地策略为准，不要按清单逐条补齐。

已经落地：

- sitemap、robots、canonical、分页 `rel=prev/next`、HTTP→HTTPS 301
- 生产环境 title / description / Open Graph / Twitter Card
- JSON-LD：WebSite、Person、BreadcrumbList、BlogPosting
- 标签页、`/posts/` 列表、搜索、归档 noindex 并退出 sitemap
- 转载文使用 `canonicalURL` 并退出 sitemap 与 RSS
- 相关文章、分类页、旧 URL `_redirects`
- `/llms.txt`、作者 `sameAs`、图片 alt 兜底检查
- `scripts/seo_audit.py` 覆盖元数据、H1、JSON-LD、sitemap、RSS、内链、页内锚点和 llms 链接

有意不做：

- `openapi.json`
- `llms-full.txt` 或 `about.md` 这类页面 Markdown 镜像
- 批量 FAQ schema
- 为 GEO 改写标题但不补充真实内容

仍属站外或人工操作，不靠仓库自动完成：

- Google Search Console、Bing Webmaster 的所有权验证和索引请求；Brave 的按需 URL 提交（已提交样本见上文）
- Cloudflare Bot Fight / 预览域名是否误伤爬虫或形成第二套可索引域名
- 无障碍（键盘、对比度、表单、ARIA）专项扫描
- 高质量外链、Reddit / YouTube 等内容分发
- Core Web Vitals 的真实用户数据（需 Search Console 或 CrUX）

## 发布内容检查

- `description` 以 50–90 个字符为编辑目标，直接说明问题、方法和结论，不放 Markdown、URL、代码或图片语法。脚本按 Unicode 字符计数并提示超限；这不是搜索引擎的硬性长度门槛，见 [Google 摘要说明](https://developers.google.com/search/docs/appearance/snippet)。
- 文章 `<title>` 不再附加站名；必要时用 `seoTitle` 提供简短搜索标题，正文 H1 保留 `title`，不改文章 URL。不用固定字符数判定标题质量，见 [Google 标题说明](https://developers.google.com/search/docs/appearance/title-link)。
- 模板已经输出文章标题 H1，正文从 H2（`##`）开始。
- 图片使用描述内容的 alt；`image.png`、`图片`和空 alt 只会得到兜底文本。
- 分享图依次使用 `cover.image`、文章 `images` / featured 资源、正文第一张 PNG/JPEG/WebP，最后才回退站点默认图；GIF 不自动作为分享图。Open Graph、Twitter Card 和 JSON-LD 共用同一来源。
- 新图上传前限制到合适的显示宽度，照片/插画优先 WebP，文字截图优先无损压缩；动图保留必要演示，优先更小的动画 WebP 或视频。不要为换格式牺牲文本可读性。
- 新增图床图片后运行 `python3 scripts/image_metadata.py`，再构建。`data/remote_images.json` 缓存原始宽高，图片模板按文中显示尺寸补齐比例；构建不联网取图。用法见 `scripts/README.md`。
- `lastmod` 必须是真实更新时间，不能晚于当前时间。
- 不为补齐字段而批量重写历史 `lastmod`，不因正文不足 500 字就扩写、合并或 noindex。判断文章是否完整回答问题；Google [没有偏好的固定字数](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)。
- 高度转载或重复内容应补充原创分析，或设置 `canonicalURL` 并从 sitemap 移除。
- 已发布文章不要随意修改 URL；确需改名时必须保留永久重定向。

## 本地验证

```bash
hugo --environment production --cleanDestinationDir --printI18nWarnings --printPathWarnings
python3 scripts/seo_audit.py
```

不要在未 `--cleanDestinationDir` 的旧 `public/` 上审计。2026-08-15 巡检里，本机残留分页文件曾把末页 canonical 误报成 `localhost`。

部署后再检查：

```bash
curl -I https://blog.anluoying.com/
curl https://blog.anluoying.com/robots.txt
curl https://blog.anluoying.com/sitemap.xml
curl https://blog.anluoying.com/llms.txt
```

## 每周巡检

Codex 自动化 `seo-geo` 每周六运行，只读。报告应包含：

- 干净 production 构建后的 `scripts/seo_audit.py` 结果
- 线上首页/最新文的 robots、canonical、JSON-LD、HTTP 状态
- 若能登录：Search Console 的索引数量、未编入原因、sitemap 状态、近 7 天展示/点击/排名
- Bing Webmaster（若已登录）：选择 `https://blog.anluoying.com/` 资源，记录验证状态、索引数量及较上次变化、抓取/索引错误、sitemap 处理状态/上次读取时间/发现 URL 数，以及后台可提供的近 7 天对前 7 天的点击、展示、CTR、平均排名和主要查询/页面变化。注明报告更新时间与统计范围，缺失指标标为不可用；只读抽查首页和近期新增/更新文章的已有索引报告，不触发提交、请求编入索引、重新验证或新扫描。
- Bing 公开检查：核对本文章节记录的独立验证 CNAME 解析；以 bingbot UA 检查首页、近期代表文章、robots.txt 和 sitemap.xml 的 HTTP 状态及索引指令。UA 请求成功只证明该请求可访问，不能证明真实 Bingbot 已抓取或已收录。
- IndexNow：从 `static/<32 位公钥>.txt` 定位公开验证文件，核对线上 200、正文与本地一致、robots 允许访问及 `X-Robots-Tag: noindex`；若后台已有报告，只读记录近期通知与错误。巡检不运行 `indexnow_submit.py --submit`，不定时全量提交；通知接收成功不能当作已抓取或已收录。
- GEO：`llms.txt` 链接是否仍指向可索引原创页，近期文章是否答案前置、有环境/日期/边界

以下三项各用独立标题报告，不能只给一个 GEO 总分：

### 搜索爬虫检查

- 按上文区分搜索、用户触发读取与训练用途。以 5 种搜索 UA 检查首页、固定样本中的一篇轮换文章、最多 2 篇动态样本以及 robots.txt / sitemap.xml；用户触发读取的 3 种 UA 抽查同一篇文章。记录 robots 对目标路径的许可及响应中的状态、索引指令、canonical 和正文是否完整。逐篇轮换从 `memory.md` 记录位置继续。
- 真实访问日志单独报告，不能以模拟 UA 推断真实访问，也不能从没有可用日志推断零访问。Brave 遵循其官方爬虫说明，不设虚构的独立 UA。

### 搜索可见性

- 优先在 Brave Search 实际结果页或明确使用 Brave 的已授权接口查询；使用中文、固定地区（首次使用默认地区并记录）、相同安全搜索设置。每周执行首页品牌查询、5 篇固定文章的线上完整标题查询，以及表中的 5 个固定自然问题；标题从实际 HTML 读取，不自行改写。动态样本另做完整标题查询。`site:blog.anluoying.com` 可作为补充诊断，不能当作完整收录数。
- 每次仅检查前 10 条自然网页结果，记录查询原文、时间（Asia/Shanghai）、引擎、语言/地区/安全搜索、实际结果 URL、可见位置、是否命中目标 canonical，以及本站其他页面是否出现。区分“命中目标”“本站其他页”“前 10 条未观察到”“不可用”；未命中不等于未收录。
- 仅从真实 Brave 结果建立 Brave 基线，不用其他搜索工具或 Google / Bing 结果冒充。验证码、限流、登录或接口权限阻塞时明确标为不可用，不自动绕过、不申请付费接口、不修改隐私设置。

### AI 引用跟踪

- 在可用的 ChatGPT 搜索、Claude 网页搜索和 Perplexity 中，分别执行表中 5 个固定自然问题，每个平台每题一次，使用全新且无上下文的会话与联网搜索模式。提问不附本站域名、文章 URL 或要求优先引用本站；打开指定 URL 的读取测试不能计为自然引用。
- 记录平台、可见模型/模式（未显示则注明）、联网状态、时间、问题 ID、答案关键结论、实际引用的本站 URL、引用与原文是否一致及必要的短摘录/截图。区分“明确来源链接”“只提到站名”“未引用”“不可用”；其他网站的转载不能计为本站引用。无法确认联网或看不到来源时，不计入可比较样本。
- 每个平台单列完成数 / 计划 5 题和明确引用本站的题数 / 有效完成题数；某题多次引用只计一道命中，同时列出目标文章与实际被引文章。不可用项不按零计算；仅在题目、平台、模式、设置与分母一致时比较环比，平台切换或模型变化应注明。单次抽样波动不能直接归因于 SEO 改动。

每次运行把逐项记录保存到本地 `sources/seo/<Asia-Shanghai-日期>/geo-observations.json`（同日重跑以时间后缀区分），包含 `checked_at`、固定样本版本 `2026-12-06`、上述查询/爬虫/引用字段、证据路径或实际来源 URL、不可用原因及可比较的上次记录路径；截图与审计输出也放该目录。`memory.md` 仅保留摘要、轮换位置与证据路径，不把原始结果复制成另一份策略文档。这些工作材料不发布为站点路径。

每周巡检仍不提交 Brave URL、IndexNow 通知或请求编入索引，也不自动改文案、安全设置或注册服务。分别报告“通知回执、模拟可访问、已验证真实抓取、搜索可见、AI 明确引用”，不将其合并为“已收录”。本次仅建立提交记录，搜索与引用基线由首次实际完成的对应检查建立。

Google 与 Bing 后台登录态分别记录；不可用时明确说明并继续公开检查，不用历史快照或其他搜索引擎的数据冒充当前后台数据。巡检结论回写自动化的 `memory.md`，便于后续比较变化。

把“旧 URL 被 301”记为正常。P0 只留给线上不可抓取、错误 noindex、错误 canonical 或审计回归。

历史 GSC 快照（2026-08-15）：约 129 已编入、110 未编入，其中 noindex / 历史 URL / 外部 canonical 占多数；近 7 天展示仍是个位数。这不是当前索引数据，未编入项不要直接改 robots。

### 2026-11-10 定向优化

- 干净 production 构建和 SEO 审计通过；补齐《QQ接入大肥鱼》的 4 个描述性 alt、41 篇摘要，优化 5 个含糊标题及 4 个长标题的搜索展示，文章 URL 保持不变。
- 补充 SLM、DeepSeek、软考和 Nginx 共 8 篇文章的上下文内链；Agent（0）/（1）已有相互引用，不重复堆链接。
- `llms.txt` 保持 5 个核心条目，更新为两篇 DeepSeek 实测、Qwen3.8、浏览器自动化对比和 Agent 教程入口。
- 为现有 343 张正文图补齐宽高；DeepSeek 硬件对比文章的 4 张图从约 8.54 MB 缩至 1.55 MB，动画保留全部 75 帧和时长。原图、转换记录和上传校验保存在不公开的 `sources/seo/2026-11-10/`。
- 晚间复现并处理了 Dooki 的压缩缓存差异：首页和文章的 1 分钟缓存键增加 `Accept-Encoding` 维度，避免 identity、Brotli、gzip 共用同一份回源表示，并追加 `Vary: Accept-Encoding`。文章 identity 约 86.2 KB，Brotli 约 25.7 KB，gzip 约 25.1 KB；连续命中仍保持各自编码。最小压缩长度仍为 1 KiB，最大 32 MiB，算法保持默认；门槛和重新压缩选项的试验未改善现象，均已恢复。具体缓存契约和回滚见 `docs/DEPLOYMENT.md`。
- 晚间已登录 GSC 核对最新报告；具体口径和数据见下方基线。Bing 使用独立的博客资源与 DNS 验证，IndexNow 使用公开所有权验证文件接入，不能从仓库缺少验证文件推断历史账号状态。
- 保留现有字体加载方案。文楷 preload 与字体就绪后展示逻辑有关，性能调整应结合真实首屏数据一起验证，不能单独移除 preload。

生产发布核验（2026-11-10，提交 `286e5e5`）：正式首页和 DeepSeek 对比文为 200 且可索引，源站同路径返回 `X-Robots-Tag: noindex, follow`；正式 `/index.json` 仍是 `noindex`，标签与搜索页的 meta noindex 保留；sitemap 136 条，精选目录与新分享图已生效，Googlebot / GPTBot / ClaudeBot 均取得 200。晚间继续完成压缩缓存处理和 GSC 基线核验，并接入 Bing / IndexNow；其状态见相应章节。

### 2026-11-10 晚间 GSC 基线

- 资源为 `sc-domain:anluoying.com`。域名级索引报告更新于 11 月 6 日：165 已编入、234 未编入；未编入原因为 noindex 188、404 2、重定向 1、已抓取未收录 35、已发现未收录 8。该范围包含主域及子域、历史和非 sitemap URL，不能直接当作博客文章总数。
- 按博客 `https://blog.anluoying.com/sitemap.xml` 筛选后：136 个 URL 中，119 已编入、9 已抓取未收录、8 已发现未收录；没有 noindex / 404 / 重定向排除项。sitemap 状态成功，上次读取 11 月 7 日。
- 近 7 天按网页 URL 包含 `https://blog.anluoying.com/` 筛选：11 月 2–8 日，29 次点击、834 次曝光、CTR 3.5%、平均排名 7.0，搜索类型为网页（文本）。页面过滤后的聚合口径与未过滤的域名总计不同；本次优化发生在 11 月 10 日，这些是优化前的基线。
- 9 个已抓取未收录样本包含 OpenClaw 飞书集成、VS Code Server 离线下载、SLM-2、Harbor 鉴权等，不应简单归因于正文不足 500 字。8 个已发现未收录样本包括 10 月发布的 Go 基础、Linux 用户管理、screen、Nginx 两篇及 QQ 接入大肥鱼；先观察抓取，再按具体网页判断内容问题。
- 域名概览中的移动端和桌面 Core Web Vitals 均无数据，暂不能给出真实用户 LCP/CLS/INP 的改善结论。截图、样本 URL 和结构化基线保存在 `sources/seo/2026-11-10/`，不作为公共站点路径。
