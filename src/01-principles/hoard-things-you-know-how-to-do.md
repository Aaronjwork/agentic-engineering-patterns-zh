<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/hoard-things-you-know-how-to-do/ | translated: 2026-05-06 -->

# 囤积你会做的事情

> [!ai-summary] 核心摘要
>
> **核心观点**：软件工程能力的很大一部分是知道「什么可能、什么不可能」以及「怎么做到」。Simon 的核心建议是：囤积你已验证过「我会做这件事」的答案和可运行代码。他通过博客、TIL 笔记、GitHub 仓库、LLM 辅助构建的 HTML 工具和研究项目来收集这些资产。最强大的提效模式是**把多个已有工作范例组合成新方案**——他用 Tesseract.js + PDF.js 在几分钟内就做出了一个浏览器端 OCR 工具来证明这一点。
>
> 编程智能体的出现让这种囤积变得更有价值：一旦你把某个诀窍文档化并附上可运行代码，你的智能体就可以查阅并复用，本质上你只需要搞懂某个技巧一次，之后智能体就能帮你复用到所有类似场景。
>
> **我的解读**：这篇文章揭示了一个被低估的编程方法论——「组合式编程」。很多开发者认为编程就是从头写新代码，但 Simon 的策略更像是乐高式搭建：积积累足够多的已验证模块，然后交配重组。编程智能体是他的乐高搭建手。这也解释了为什么他做了 1000+ 个 GitHub 仓库：那不是收藏，那是原料库。这对我自己的实践有一个直接影响：应该坚持把每个技术探索都写成可运行的微型项目，而不是探究完就丢掉。

---

我关于高效使用编程智能体的许多建议，都是我在没有它们之前的职业生涯中发现有用的建议的延伸。这里是一个绝佳的例子：**囤积你会做的事情**。

构建软件的一大技能是理解什么可能、什么不可能，以及至少对这些事情的实现方式有一个粗略的概念。

这些问题可能很广泛，也可能相当冷僻。一个网页能否仅用 JavaScript 运行 OCR？一个 iPhone 应用能否在应用没有运行时配对蓝牙设备？我们能否在 Python 中处理一个 100GB 的 JSON 文件而不用把整个文件加载到内存中？

你脑海中这类问题的答案越多，你就越有可能发现用技术解决问题的机会——以其他人可能还没想到过的方式。

对这些问题答案有信心最好的方式，是见过**可运行的代码**来展示它们。知道某事在理论上是可能的，和亲眼见过它被做到不是一回事。作为一名软件专业人士，要培养的一项关键资产就是这类问题的深度答案集合，并附上这些答案的证明。

我以多种方式囤积这类解决方案。我的[博客](https://simonwillison.net)和 [TIL 博客](https://til.simonwillison.net)里塞满了关于我搞清楚如何做到的事情的笔记。我有[超过一千个 GitHub 仓库](https://github.com/simonw)收集我为不同项目写的代码，其中许多是展示某个关键思想的小型概念验证。

最近我使用 LLM 来帮助扩展我收集的「解决有趣问题的代码方案」。

[tools.simonwillison.net](https://tools.simonwillison.net) 是我最大的 LLM 辅助工具和原型集合。我用它来收集我称之为 [HTML 工具](https://simonwillison.net/2025/Dec/10/html-tools/)的东西——嵌入 JavaScript 和 CSS、解决特定问题的单 HTML 页面。

我的 [simonw/research](https://github.com/simonw/research) 仓库有更大、更复杂的例子，我在其中挑战编程智能体去研究一个问题，并带回可工作的代码以及一份详细描述其发现结果的书面报告。

## 从你的囤积中重组

为什么要收集所有这些东西？除了帮助你自己构建和扩展能力外，你沿途生成的资产会成为编程智能体强大的输入。

我最喜欢的提示词模式之一是告诉智能体通过组合两个或更多已有的工作范例来构建新东西。

帮助我明确这个模式有多有效的一个项目，是我添加到工具集合里的第一个东西——一个基于浏览器的 [OCR 工具](https://tools.simonwillison.net/ocr)，[这里有更详细的描述](https://simonwillison.net/2024/Mar/30/ocr-pdfs-images/)。

我想要一个简单、基于浏览器的工具来对 PDF 文件的页面做 OCR——特别是那些完全由扫描图像组成、完全没有文本版本的 PDF。

我之前试验过在浏览器中运行 [Tesseract.js OCR 库](https://tesseract.projectnaptha.com/)，发现它非常强大。这个库提供了成熟的 Tesseract OCR 引擎的 WebAssembly 构建，让你可以通过 JavaScript 调用它从图像中提取文本。

但我不想处理图像，我想处理 PDF。然后我想起我还用过 Mozilla 的 [PDF.js](https://mozilla.github.io/pdf.js/) 库，它除了其他功能之外，可以把 PDF 的各个页面渲染成图像。

我的笔记里有两个库的 JavaScript 片段。

这是我喂给模型（当时是 Claude 3 Opus）的完整提示词，组合了我的两个例子并描述了我想要的解决方案：

> `Build an artifact (HTML+JS) that uses Tesseract.js and PDF.js to let me drag a PDF onto the page and will OCR every page and show me the extracted text.`

这完美地工作了！模型生成了一个恰好做到我需要的事情的概念验证页面。

我最终[和它迭代了几次](https://gist.github.com/simonw/6a9f077bf8db616e44893a24ae1d36eb)来达到我的最终效果，但只花了几分钟就构建出了一个我从那以后一直在受益的真正有用的工具。

## 编程智能体让这更强大

我是在 2024 年 3 月构建那个 OCR 例子的，比 Claude Code 的首个发布早了将近一年。编程智能体让囤积工作范例变得更有价值。

如果你的编程智能体有互联网访问权限，你可以让它做类似这样的事：

> `Fetch https://tools.simonwillison.net/ocr with curl, read that code and use it to build me a new OCR tool that also lets me manually crop the images before running OCR.`

（我指定了 `curl`，因为 Claude Code 默认使用 WebFetch 工具，该工具会摘要页面内容而非返回原始 HTML。）

编程智能体极其擅长搜索，这意味着你可以在自己机器上运行它们并告诉它们去哪找你希望它们做的事的示例：

> `Figure out how I implemented image rotation on upload to my Django blog, then build the same feature for this new project in the new_blog/ directory.`

通常这就够了——智能体会启动一个搜索子智能体来调查，只拉回它完成任务所需的细节。

由于我的研究代码大多公开，我经常让编程智能体把我的仓库克隆到 `/tmp` 并用它们作为输入：

> `Clone my simonw/tools repo to /tmp/tools and run a browser preview of the /tmp/tools/index.html file to look at all of the HTML tools I've built. Then clone my simonw/simonwillisonblog repo to /tmp/blog and figure out how my pagination system works. I want to build a new tool that combines concepts from both.`

这里的核心思想是：编程智能体意味着我们只需要搞清楚某个有用技巧一次。如果那个技巧随后被文档化并附上可运行代码，我们的智能体就能查阅那个例子并用它来解决未来任何形状类似的项目。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/hoard-things-you-know-how-to-do/](https://simonwillison.net/guides/agentic-engineering-patterns/hoard-things-you-know-how-to-do/) · 翻译日期：2026-05-06
