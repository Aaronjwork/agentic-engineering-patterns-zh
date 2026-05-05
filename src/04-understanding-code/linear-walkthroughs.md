<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/ | translated: 2026-05-06 -->

# 线性走读

> [!ai-summary] 核心摘要
>
> **核心观点**：有时你需要一个编程智能体对代码库做结构化走读——可能是别人的代码你需要快速上手，可能是你自己的代码你忘了细节，也可能是你氛围编程了一整个东西需要理解它到底怎么工作。Simon 以他用 SwiftUI 做的 slide 演示应用 Present 为例：他完全是通过提示词将整个应用聊出来的，对代码怎么工作一无所知。于是他启动 Claude Code，指向仓库，用 Showboat 生成了一份 walkthrough 文档。
>
> 关键提示词技巧：用 `showboat note` 添加 Markdown、用 `showboat exec` 执行命令并记录结果——特别强调用 sed/grep/cat 等命令来嵌入代码片段，而非让模型手动复制代码（避免幻觉）。最终产出的 walkthrough 逐文件解释所有六个 `.swift` 文件，Simon 从中学到了 SwiftUI 的很多知识。
>
> **我的解读**：这一章和交互式讲解那章加起来，是 Simon 对「认知债务」问题的回答。氛围编程降低了代码生产的认知成本，但代码存在的认知成本（你必须能理解它才能修改它）仍然不变。线性走读本质上是「让智能体替你读代码然后教给你」的模式——不是消除认知负担，而是把读代码的劳动转移给了智能体。

---

有时让编程智能体给你做代码库的结构化走读是很有用的。

也许是别人的代码你需要快速上手，也许是自己的代码你忘了细节，也可能是你氛围编程了整件事需要理解它实际怎么工作。

前沿模型配合正确的智能体适配器可以构建详细的走读来帮你理解代码如何工作。

## 用 Showboat 和 Present 的例子

我最近用 Claude Code 和 Opus 4.6 在我的 Mac 上[氛围编程了一个 SwiftUI 幻灯片演示应用](https://simonwillison.net/2026/Feb/25/present/)。

当时我在做关于 2025 年 11 月到 2026 年 2 月前沿模型进展的演讲，我喜欢在我的演讲中包含至少一个噱头（一个 [STAR 时刻](https://simonwillison.net/2019/Dec/10/better-presentations/)——观众会永远记住的东西）。这次我决定噱头是在演示结尾揭示：这个幻灯片机制本身就是氛围编程能做到什么的例子。

我把代码发布到 [GitHub](https://github.com/simonw/present)，然后意识到我对它实际怎么工作一无所知——我是通过提示词把整件事[聊出来的](https://gisthost.github.io/?bfbc338977ceb71e298e4d4d5ac7d63c)，完全没有关注它写出的代码。

于是我启动了一个新的 Claude Code for web 实例，指向我的仓库，并提示：

> `Use uvx showboat --help and use Showboat to write a linear walkthrough of this codebase. Include details about what each file does, how each method and struct works and how everything fits together. Use sed or grep or cat or whatever you need to include snippets of code you are talking about.`

[Showboat](https://github.com/simonw/showboat) 是我构建的用来帮助编程智能体编写展示其工作结果文档的工具。你可以在这里看 [showboat --help 输出](https://github.com/simonw/showboat/blob/main/help.txt)，它被设计用来给模型提供使用该工具所需的一切。

`showboat note` 命令向文档添加 Markdown。`showboat exec` 命令接受一个 shell 命令，执行它，然后把命令和输出都添加到文档中。

通过告诉它「用 sed 或 grep 或 cat 或任何你需要的来包含你正在讨论的代码片段」，我确保 Claude Code 不会手动复制代码片段到文档中，因为这会引入幻觉或错误的风险。

这极其奏效。这是 [Claude Code 用 Showboat 创建的文档](https://github.com/simonw/present/blob/main/walkthrough.md)，它详细讲解了所有六个 `.swift` 文件，提供了清晰且可操作的关于代码如何工作的解释。

仅仅通过阅读这份文档，我就学到了很多关于 SwiftUI 应用的结构和 Swift 语言本身的一些扎实细节。

如果你担心 LLM 可能降低你学习新技能的速度，我强烈建议采用像这样的模式。即使是一个约 40 分钟的氛围编程玩具项目也能变成探索新生态并学到一些有趣技巧的机会。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/](https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/) · 翻译日期：2026-05-06
