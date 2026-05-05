<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/interactive-explanations/ | translated: 2026-05-06 -->

# 交互式讲解

> [!ai-summary] 核心摘要
>
> **核心观点**：当我们不懂智能体写的代码如何工作时，我们承担了**认知债务**。对于简单代码（如数据库查询+JSON 输出）这不重要，但如果应用核心变成了黑箱，我们将无法自信地推理它，规划和实现新功能会更难，最终像累积的技术债务一样拖慢进度。
>
> Simon 最喜欢的偿还认知债务的方式是构建**交互式讲解**。他以词云算法为例：他让 Claude Code 做了异步研究项目，产出了一个 Rust CLI 词云工具和报告，但报告说「使用阿基米德螺旋布局」对他毫无帮助。于是他先要了[线性走读](./linear-walkthroughs.md)，理解了代码结构但直觉上仍不懂算法。接着他要求一个**动画讲解**——Claude Opus 4.6 制作了一个逐步展示每个词如何通过螺旋碰撞检测找到位置的动画。看完后他豁然开朗。
>
> **我的解读**：这是整本指南最具教学法洞察的一章。静态文本解释不了的东西（算法运行过程），动画可以。而好的编程智能体能把代码翻译成动画。这揭示了一个更深层的模式：智能体不仅帮你写代码，它还能当你的私人老师——用你最容易理解的方式解释它写了什么。对自学新领域的人来说这是革命性的。

---

当我们不清楚智能体写的代码是如何工作的，我们就承担了**认知债务**。

对很多事情来说这没关系：如果代码从数据库拉取数据并以 JSON 输出，实现细节很可能足够简单以至于我们不需要关心。我们可以试用新功能并做出一个非常合理的关于它如何工作的猜测，然后快速扫一遍代码确认。

但很多时候细节确实重要。如果应用核心变成了我们不真正理解的黑箱，我们将无法自信地推理它，这使得规划新功能更难，并最终以与累积的技术债务相同的方式拖慢进度。

我们如何偿还认知债务？通过提升我们对代码如何工作的理解。

我最喜欢的方式之一是构建**交互式讲解**。

## 理解词云

在 [An AI agent coding skeptic tries AI agent coding, in excessive detail](https://minimaxir.com/2026/02/ai-agent-coding/) 中，Max Woolf 提到用提示词 `Create a Rust app that can create "word cloud" data visualizations given a long input text` 来测试 LLM 的 Rust 能力。

这激发了我想象力：我一直想知道词云是如何工作的，于是我启动了一个[异步研究项目](https://simonwillison.net/2025/Nov/6/async-code-research/)来探索这个想法——[初始提示词在这里](https://github.com/simonw/research/pull/91#issue-4002426963)，[代码和报告在这里](https://github.com/simonw/research/tree/main/rust-wordcloud)。

这极其奏效：Claude Code for web 为我构建了一个能产生如下图像的 Rust CLI 工具：

![一个词云，很多词，不同颜色和大小，较大的词在中间](https://raw.githubusercontent.com/simonw/research/refs/heads/main/rust-wordcloud/wordcloud.png)

但它究竟是怎么工作的？

Claude 的报告说它使用「**阿基米德螺旋布局**并每个词使用随机角偏移来获得自然外观的布局」。这对我的理解没有任何帮助！

我请求了一份代码库的[线性走读](./linear-walkthroughs.md)，这帮我更详细地理解了 Rust 代码——这里是[那份走读](https://github.com/simonw/research/blob/main/rust-wordcloud/walkthrough.md)（和[提示词](https://github.com/simonw/research/commit/2cb8c62477173ef6a4c2e274be9f712734df6126)）。这帮我理解了 Rust 代码的结构，但我仍然对「阿基米德螺旋布局」部分没有直观理解。

于是我要求一个**动画讲解**。我通过粘贴那个 `walkthrough.md` 文档链接到 Claude Code 会话中，并附上：

> `Build an interactive animated explanation of how the word cloud algorithm places words. Start with a blank canvas and show each word being added one at a time, with a highlight showing the attempted positions and how collision detection works.`

你可以[在这里玩结果](https://tools.simonwillison.net/animated-word-cloud)。这里是一个动画 GIF 演示：

![词一个接一个出现在词云上，小方框显示算法尝试在哪里放置它们——如果那些方框与已有词重叠，它再试一次](https://static.simonwillison.net/static/2026/animated-word-cloud-demo.gif)

这是用的 Claude Opus 4.6，事实证明它在构建讲解性动画方面有相当好的品味。

如果你仔细看那个动画，你可以看到对于每个词，它尝试通过显示一个方框把它放在页面的某个位置，如果该方框与已有词交叉就检测到。如果是这样，它继续尝试找一个好位置，从中心向外螺旋移动。

我发现这个动画确实帮助我理解了算法为什么这样工作。

长期以来我一直是动画和交互界面帮助解释不同概念的粉丝。一个优秀的编程智能体可以按需制作这些来解释代码——它自己的代码或其他人的代码。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/interactive-explanations/](https://simonwillison.net/guides/agentic-engineering-patterns/interactive-explanations/) · 翻译日期：2026-05-06
