<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/subagents/ | translated: 2026-05-06 -->

# 子智能体

> [!ai-summary] 核心摘要
>
> **核心观点**：LLM 受上下文窗口限制——通常上限约 100 万 token，但基准测试普遍报告 20 万 token 以下结果更好。**子智能体**是应对这个限制的简单而有效的方案：主智能体分派一个自身的全新副本来完成特定目标，该副本启动一个全新的上下文窗口。这节省了主智能体宝贵的顶级上下文 token。
>
> Claude Code 的 Explore 子智能体是最简单的例子——每次开始新任务时会先分派子智能体探索代码库。更高级的模式包括：**并行子智能体**（同时处理独立文件编辑，用更快更便宜的模型加速）、**专家子智能体**（代码审查、测试运行、调试——各自有定制系统提示词）。但他警告不要过度拆分成几十个专家智能体——主智能体自己也有能力做这些事，子智能体的核心价值在于保留宝贵的根上下文。
>
> **我的解读**：子智能体模式本质上是「上下文预算管理」——它把「把所有东西塞进一个上下文」的粗暴做法替换为「按需分派专项任务消费者」。并行子智能体用便宜模型（如 Haiku）跑的提示词是一个很实际的省钱技巧。Simon 对不要过度拆分的提醒很重要：每增加一个专家子智能体都是边际收益递减的。

---

LLM 受其**上下文限制**的约束——即它们在任一时刻能在工作内存中容纳多少 token。这个值在过去两年中即使 LLM 本身在能力上有了显著提升，也并未增长太多——它们通常上限约 1,000,000 token，而基准测试频繁报告在 200,000 token 以下的结果质量更好。

精心管理上下文使其适配这些限制，对于从模型中获取出色结果至关重要。

**子智能体**为处理更大任务提供了一种简单而有效的方法，无需消耗过多编程智能体宝贵的顶级上下文 token。

当编程智能体使用子智能体时，它实际上分派了自己的一个全新副本去达成指定目标，该副本拥有一个从全新提示词开始的全新上下文窗口。

## Claude Code 的 Explore 子智能体

Claude Code 广泛使用子智能体作为其标准工作方式的一部分。让我们以此为例来说明。

任何时候你在已有仓库上开始新任务，Claude Code 首先需要探索该仓库，以了解其大致形状并找到完成任务所需的相关信息。

它通过构建一个提示词并分派一个子智能体来执行该探索并返回对发现的描述。

我启动了一个 Claude Code 会话，附上[我指南中一页的截图](https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/changes/)和这个提示：

> Make the chapter diffs also show which characters have changed in this diff view with a darker color of red or green for the individually changed segments of text within the line

Claude Code 首先运行了一个「Explore」子智能体，起始提示如下：

> Find the code that implements the diff view for "chapters" in this Django blog...

子智能体的工作原理与任何其他工具调用类似：父智能体像分派任何其他工具一样分派它们，并等待响应。有趣的是观察模型如何以这种方式给自己写提示——它们在提示策略上通常品味不错。

Explore 子智能体工作几秒钟后返回响应，包含所有父智能体开始编辑代码所需的细节。

## 并行子智能体

Explore 子智能体是子智能体如何工作的最简单例子，父智能体在子智能体运行时暂停。这种子智能体的主要优势是它可以用全新的上下文工作，避免消耗父智能体可用 token 预算。

子智能体还可以通过让父智能体**同时**运行多个子智能体来提供显著的性能提升，可能还要使用更快更便宜的模型（如 Claude Haiku）来加速那些任务。

支持子智能体的编程智能体可以根据你的指令使用它们。试试这样的提示词：

> `Use subagents to find and update all of the templates that are affected by this change.`

对于涉及编辑多个文件的任务——且这些文件互不依赖——这能提供显著的加速。

## 专家子智能体

某些编程智能体允许子智能体以进一步定制化运行，通常以定制系统提示词或定制工具或两者兼有的形式，这让这些子智能体可以承担不同的角色。

这些角色可以涵盖多种有用的专长：

- **代码审查**智能体可以审查代码并发现 bug、功能缺陷或设计弱点
- **测试执行**智能体可以运行测试。如果你的测试套件很大且输出冗长这尤其值得，因为子智能体可以向主编程智能体隐藏完整测试输出，只报告任何失败的详情
- **调试**智能体可以专门调试问题，花费其 token 配额来推理代码库并运行代码片段，帮助隔离复现步骤并确定 bug 的根本原因

虽然被诱惑把任务拆分到几十个不同的专家子智能体上，但重要的是记住子智能体的主要价值在于**保留宝贵的根上下文**和**管理 token 密集型操作**。你的根编程智能体完全有能力调试或审查自己产出的代码，只要它有足够的 token 可用。

## 官方文档

多个流行的编程智能体支持子智能体，每家有各自的文档说明如何使用：

- [OpenAI Codex 子智能体](https://developers.openai.com/codex/subagents/)
- [Claude 子智能体](https://code.claude.com/docs/en/sub-agents)
- [Gemini CLI 子智能体](https://geminicli.com/docs/core/subagents/)
- [Mistral Vibe 子智能体](https://docs.mistral.ai/mistral-vibe/agents-skills#agent-selection)
- [OpenCode agents](https://opencode.ai/docs/agents/)
- [VS Code 中的子智能体](https://code.visualstudio.com/docs/copilot/agents/subagents)
- [Cursor 子智能体](https://cursor.com/docs/subagents)

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/subagents/](https://simonwillison.net/guides/agentic-engineering-patterns/subagents/) · 翻译日期：2026-05-06
