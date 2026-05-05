<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/adding-a-new-content-type/ | translated: 2026-05-06 -->

# 给我的博客到邮件工具添加新内容类型

> [!ai-summary] 核心摘要
>
> **核心观点**：第二个带注释的提示词案例——Simon 用一段简短提示让 Claude Code 为他的 blog-to-newsletter 工具添加一种叫「beats」的新内容类型。提示词不到 150 词，但做到了：
>
> - 让 Claude 克隆他的博客代码仓库到 `/tmp` 作为参考（无需手写 API 说明）
> - 引用已有实现（Atom feed）来让 Claude 理解过滤逻辑
> - 附带验证机制：启动本地服务器、用 Rodney 浏览器自动化测试、和博客首页对比
>
> Claude 产出的结果完美无误：新增 SQL UNION 查询过滤草稿 beat、做了 beat_type 到显示名称的映射。Simon 用这个案例说明：让智能体拿另一个代码库当参考，是用最少补充信息传达复杂概念的强大捷径。
>
> **我的解读**：两个带注释提示词案例放在一起对比很有趣。GIF 优化的提示词又臭又长（他在 iPhone 上打的），这个则精炼到极致。前者的复杂是因为任务复杂（编译 C 到 WASM），后者的简洁是因为任务概念清晰且有现成参考实现。这两个案例展示了一条核心原理：提示词的复杂度应该匹配任务的模糊度，而非任务的规模。

---

这是一个示例：一个看起来简短的提示词，在一次执行中做了相当多的工作。

先来点背景。我大约每周发一次[免费 Substack 邮件](https://simonw.substack.com/)，内容是从我的博客复制粘贴的。我实际上是拿 Substack 作为一个轻量级方式让人们通过邮件订阅我的博客。

我用我的 [blog-to-newsletter](https://tools.simonwillison.net/blog-to-newsletter) 工具生成邮件，这是一个 HTML + JavaScript 应用，从[这个 Datasette 实例](https://datasette.simonwillison.net/)获取我最新的内容并格式化为富文本 HTML，我可以复制到剪贴板然后粘贴进 Substack 编辑器。这里有[它是如何工作的详细解释](https://simonwillison.net/2023/Apr/4/substack-observable/)。

我最近给我的博客[添加了一种新内容类型](https://simonwillison.net/2026/Feb/20/beats/)，用于捕获我在其他地方发布的内容，我称之为「beats」。这些包括我开源项目的发布、我构建的新工具、我参观过的博物馆（来自 [niche-museums.com](https://www.niche-museums.com/)）以及其他外部内容。

我想在生成的邮件中也包含这些。以下是我对托管 `blog-to-newsletter` 工具的 [simonw/tools](https://github.com/simonw/tools) 仓库运行的提示词，使用的是 [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)：

> `Clone simonw/simonwillisonblog from github to /tmp for reference`
>
> `Update blog-to-newsletter.html to include beats that have descriptions - similar to how the Atom everything feed on the blog works`
>
> `Run it with python -m http.server and use uvx rodney --help to test it - compare what shows up in the newsletter with what's on the homepage of https://simonwillison.net`

这让 Claude 做出了[我需要的精确方案](https://github.com/simonw/tools/pull/268)。让我们拆解这个提示词。

### `Clone simonw/simonwillisonblog from github to /tmp for reference`

我大量使用这个模式。编程智能体可以从 GitHub 克隆代码，解释一个问题的最佳方式往往是让它们查看相关代码。通过告诉它们克隆到 `/tmp`，我确保它们后续不会意外把那段参考代码包含到自己 commit 里。

[simonw/simonwillisonblog](https://github.com/simonw/simonwillisonblog) 仓库包含我用 Django 驱动的 [simonwillison.net](https://simonwillison.net/) 博客的源代码。这包括我新的「beats」功能的逻辑和数据库 schema。

### `Update blog-to-newsletter.html to include beats that have descriptions...`

引用 `blog-to-newsletter.html` 是告诉 Claude 它应该修改 `simonw/tools` 仓库中 200+ 个 HTML 应用中的哪一个。

Beats 是从多个来源自动导入的。它们通常不是很值得注意——我某个小开源项目的一个小版本号修复 bug，例如。

我的博客包括一个方式，我可以为任意 beat 添加额外描述，这提供额外评论但也标记该 beat 比我没以某种方式注释过的那些更有意思。

我已经用这个区分来决定哪些 beat 最终进入我网站的 [Atom feed](https://simonwillison.net/about/#atom)。告诉 Claude 模仿那个省得我额外描述逻辑细节。

### `Run it with python -m http.server...`

如果你让编程智能体有某种可以测试自己工作的验证机制，它们总是表现更好。

在这个案例中我想要 Claude Code 积极验证它对我的工具做出的修改是否正确获取并显示了最新数据。

我提醒它用 `python -m http.server` 做静态服务器，因为过去我遇到过获取数据的应用从磁盘文件加载时损坏的问题（相对于从 localhost 服务器加载）。在这个具体案例中这可能并非必要，但我的提示词肌肉记忆已经把 `python -m http.server` 内化进去了！

我在[智能体手动测试一章](./agentic-manual-testing.md)中描述了 `uvx rodney --help` 技巧。Rodney 是浏览器自动化软件，可以用 `uvx` 安装，其 `--help` 输出被设计来教会智能体使用该工具所需的一切。

我推测告诉 Claude 将邮件效果和博客主页内容对比，足以让它自信地验证新修改是否正确工作，因为我最近发布了符合新要求的内容。

你可以在[这里看完整会话](https://claude.ai/code/session_01BibYBuvJi2qNUyCYGaY3Ss)，如果那不行我有一份展示所有独立工具调用的[替代记录](https://gisthost.github.io/?e906e938100ab42f4d6a932505219324/page-001.html#msg-2026-04-18T00-13-57-081Z)。

[最终 PR](https://github.com/simonw/tools/pull/268) 做了恰好正确的修改。它给拉取博客内容的 SQL 查询增加了一个 UNION 子句，过滤掉了草稿 beat 和那些 `note` 栏为空的 beat：

```sql
... union all
select
  id,
  'beat' as type,
  title,
  created,
  slug,
  'No HTML' as html,
  json_object(
    'created', date(created),
    'beat_type', beat_type,
    'title', title,
    'url', url,
    'commentary', commentary,
    'note', note
  ) as json,
  url as external_url
from blog_beat
where coalesce(note, '') != '' and is_draft = 0
union all ...
```

同时，它还推算出了 beat 类型到正式名称的映射——推测是从探索参考代码库时读取的 [Django ORM 定义](https://github.com/simonw/simonwillisonblog/blob/2e9d7ebe64da799b3927e61b4f85d98f7e9bc9aa/blog/models.py#L545-L551)中推导出来的：

```javascript
const beatTypeDisplay = {
  release: 'Release',
  til: 'TIL',
  til_update: 'TIL updated',
  research: 'Research',
  tool: 'Tool',
  museum: 'Museum'
};
```

让智能体拿另一个代码库当参考，是用最少附加信息传达复杂概念的强大快捷方式。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/adding-a-new-content-type/](https://simonwillison.net/guides/agentic-engineering-patterns/adding-a-new-content-type/) · 翻译日期：2026-05-06
