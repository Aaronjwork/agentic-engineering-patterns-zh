<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/ | translated: 2026-05-06 -->

# 智能体手动测试

> [!ai-summary] 核心摘要
>
> **核心观点**：编程智能体的定义性特征是它可以**执行**它写的代码。但自动化测试通过并不等于代码真正按预期工作——服务器可能崩溃、UI 元素可能不显示、某些细节测试没覆盖到。所以 Simon 强调：**永远要手动测试**——并且让智能体也参与手动测试。
>
> 手法取决于代码类型：Python 库用 `python -c`、Web API 用 `curl` 探索端点、Web UI 用 Playwright 浏览器自动化。他推荐了几个工具：Vercel 的 [agent-browser](https://github.com/vercel-labs/agent-browser)（Playwright 的 CLI 包装）、他自己的 [Rodney](https://github.com/simonw/rodney)（Chrome DevTools Protocol）。一个巧妙的技巧是让智能体用 [Showboat](https://github.com/simonw/showboat) 记录测试过程——通过 `note`、`exec`、`image` 命令创建一份可审计的测试文档，其中 `exec` 记录实际命令和输出，防止智能体编造结果。
>
> **我的解读**：这一章体现了 Simon 对「可验证性」的执念——不仅代码要能跑，你还得有证据证明它跑对了。Showboat 的设计特别聪明：它不是让智能体写测试报告（那会包含幻觉风险），而是通过记录实际 shell 命令输出来创建不可篡改的审计 trail。这也是最实操的一章——每一段都有可直接复制使用的提示词。

---

编程智能体的定义性特征是它可以**执行它写的代码**。这是让编程智能体比那些仅仅吐出代码却没有任何验证方式的 LLM 实用得多的原因。

**永远不要假设 LLM 生成的代码能工作，直到那段代码被执行过。**

编程智能体有能力确认它们产出的代码按预期工作，或者进一步迭代直到它达成目标。

让智能体[写单元测试](./red-green-tdd.md)，尤其是使用测试先行 TDD，是确保它们已经验证了自己写的代码的强大方式。

但那不是唯一值得做的途径。

仅仅因为代码通过了测试并不意味它按预期工作。任何用过自动化测试的人都见过这样的场景——所有测试都通过但代码本身以某种明显的方式失败——它可能崩溃服务器启动、未能显示关键 UI 元素，或遗漏了测试未能覆盖的某些细节。

自动化测试无法替代**手动测试**。我喜欢在合入一个发布版本之前用自己的眼睛看到功能在运行。

我发现让智能体也手动测试代码同样有价值，频繁揭示自动化测试没有发现的问题。

## 智能体手动测试的机制

一个智能体应该如何「手动」测试一段代码取决于那段代码是什么。

对于 Python 库，一个有用的模式是 `python -c "... code ..."`。你可以把一段 Python 代码字符串（或多行字符串）直接传给 Python 解释器，包括导入其他模块的代码。

编程智能体都熟悉这个技巧，有时会不经提示就使用。但提醒它们用 `python -c` 测试通常也很有效：

> `Before you finish, test the new feature works using python -c`

其他语言可能有类似机制。如果没有，智能体写一个演示文件然后编译运行也很快。我有时鼓励它们用 `/tmp` 来避免文件后续被意外 commit 到仓库。

我的许多项目涉及构建带 JSON API 的 Web 应用。对这些我告诉智能体用 `curl` 来测试：

> `Start the server in the background, then run some curl requests against it to explore the API you have built.`

告诉智能体「探索」通常会导致它尝试新 API 的多种不同方面，这能快速覆盖大量场景。

如果智能体通过手动测试发现有什么不工作的，我喜欢告诉它用红/绿 TDD 修复。这确保新场景最终被永久自动化测试覆盖。

## 用浏览器自动化处理 Web UI

如果项目涉及交互式 Web UI，有一套手动测试流程就变得更有价值。

历史上从代码测试这些很难，但过去十年在自动化真实浏览器的系统方面取得了显著进步。对一个应用运行真实的 Chrome 或 Firefox 或 Safari 浏览器可以揭示出在真实场景中的各种有趣问题。

编程智能体极其擅长使用这些工具。

今天最强大的是 **[Playwright](https://playwright.dev/)**，一个由 Microsoft 开发的开源库。Playwright 提供支持多种流行编程语言的完整功能 API，可以自动化任何流行的浏览器引擎。

简单地告诉你的智能体「用 Playwright 测试它」可能就够了。

编程智能体和专门的 CLI 配合得特别好。Vercel 的 [agent-browser](https://github.com/vercel-labs/agent-browser) 是一个全面的 Playwright CLI 包装，专门为编程智能体使用而设计。

我自己的项目 [Rodney](https://github.com/simonw/rodney) 服务于类似目的，但使用 Chrome DevTools Protocol 直接控制 Chrome 实例。

这是我用来测试东西的示例提示词：

> `Use uvx rodney --help to learn how to use Rodney, then use it to manually test my web application. Don't just test the happy path - try weird inputs and edge cases. Look at the screenshots you take to check for visual problems.`

这个提示词中有三个技巧：

- 「use `uvx rodney --help`」让智能体通过 [uvx](https://docs.astral.sh/uv/guides/tools/) 包管理工具运行 `rodney --help`，首次调用会自动安装 Rodney
- `rodney --help` 命令专门设计用来给智能体提供理解和用该工具所需的一切。这里是[帮助文本](https://github.com/simonw/rodney/blob/main/help.txt)
- 「look at screenshots」暗示智能体应该使用 `rodney screenshot` 命令，并提醒它可以用自己的视觉能力来分析生成的图像文件以评估页面的视觉外观

Rodney 和类似工具提供广泛的能力，从在加载的网站上运行 JavaScript 到滚动、点击、输入，甚至读取页面的无障碍树。

与其他形式的手动测试一样，通过浏览器自动化发现并修复的问题随后也可以添加到永久自动化测试中。许多开发者过去避免太多浏览器自动化测试，因为它们的公认不稳定性——页面 HTML 最小的调整就可能导致令人沮丧的测试断裂潮。让编程智能体长期维护这些测试大大减少了在 Web 界面设计变更时保持它们更新的摩擦。

## 让它们用 Showboat 做笔记

让智能体手动测试代码可以捕获额外问题，但也可以用来创建有助于文档化代码并展示其被如何测试的工件。

我对让智能体**展示它们的工作**这一挑战很着迷。能够看到演示或文档化的实验，是确认智能体全面解决了所给挑战的非常有用的方式。

我构建了 [Showboat](https://github.com/simonw/showboat) 来辅助构建捕获智能体手动测试流程的文档。

这是我频繁使用的提示词：

> `Use uvx showboat --help, then use Showboat to document the work you do in this session`

和上面 Rodney 一样，`showboat --help` 命令教智能体 Showboat 是什么以及如何使用。这里是[完整帮助文本](https://github.com/simonw/showboat/blob/main/help.txt)。

Showboat 的三个关键命令是 `note`、`exec` 和 `image`。

`note` 向 Showboat 文档追加一条 Markdown 笔记。`exec` 记录一条命令，然后运行该命令并记录其输出。`image` 向文档添加图像——对用 Rodney 截取的 Web 应用屏幕截图很有用。

`exec` 命令是三者中最重要的，因为它捕获命令及结果输出。这向你展示了智能体做了什么以及结果是什么，并被设计用来阻止智能体作弊——把它希望发生了什么写进文档。

我发现 Showboat 模式在文档化我的智能体会话中取得的工作上极其奏效。我期待看到类似的模式在更广泛的工具中被采用。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/](https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/) · 翻译日期：2026-05-06
