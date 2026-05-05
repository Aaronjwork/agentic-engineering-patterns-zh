<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/prompts/ | translated: 2026-05-06 -->

# 我使用的提示词

> [!ai-summary] 核心摘要
>
> **核心观点**：Simon 实际使用的四个提示词模板，附带详细注解：
>
> 1. **Artifacts 提示词**：让 Claude 构建单文件 HTML+JS 应用，特别强调不用 React（避免构建步骤），要求有"a single HTML file with no external dependencies"
> 2. **校对提示词**：Simon 坚持表达观点和使用 "I" 人称的内容必须自己写，但用 LLM 审校文本。提示词要求识别拼写错误、语法问题、不通顺句子，但**不重写内容也不改变语气**
> 3. **替代文本提示词**：为无障碍目的给图片生成 alt 文本，特别适合和 Claude Opus 配合使用
> 4. **播客摘要提示词**：将播客转录文本粘贴进去，提取精彩引用和亮点
>
> **我的解读**：Simon 对提示词使用的边界感很强——LLM 帮他审校但不替他写有观点的文字、帮他描述图片但需要他亲自编辑。这和他对 vibe coding 的定义一致：工具是增强物，不是替代物。校对提示词中的"不要改变我的语气"那条特别重要——它是一个很好的提示词设计原则：说清楚模型不能做什么和说清楚要做什么同样重要。

---

> [!ai-summary]
> **原文提示**：以下为 Simon Willison 实际使用的英文提示词。每段提示词后附中文翻译，帮助中文读者理解 Simon 是如何给 LLM 下指令的。

指南的这一部分将持续更新我实际使用的提示词，在相关章节中以链接引用。

## Artifacts

我频繁使用 Claude 的 Artifacts 功能来做原型和构建小型 HTML 工具。Artifacts 是 Claude 常规聊天中用 HTML 和 JavaScript 构建应用并直接显示在聊天界面中的功能。OpenAI 和 Gemini 提供类似功能，各自称为 Canvas。

模型喜欢用 React 来做这些。我不喜欢 React 需要额外构建步骤，这让我无法从 Artifact 复制粘贴代码到别处做静态托管，所以我在 Claude 中用以下定制说明的项目来创建 Artifacts：

> <!-- 英文原文（Simon 实际使用的提示词） -->
>
> Build everything as a single HTML file with no external dependencies.
>
> No React. No JSX.
>
> No frameworks at all.
>
> Everything in a single file, including CSS in a `<style>` tag and JavaScript in a `<script>` tag.
>
> The file should work when opened in a browser directly from the filesystem.

> <!-- 中文翻译 -->
> 所有内容构建为单一 HTML 文件，无外部依赖。
>
> 不使用 React。不使用 JSX。
>
> 完全不使用任何框架。
>
> 所有内容在一个文件中，包括在 `<style>` 标签内的 CSS 和在 `<script>` 标签内的 JavaScript。
>
> 文件应能直接在文件系统中用浏览器打开时正常工作。

## 校对

我不让 LLM 为我的博客写文本。我的底线是：任何表达观点或使用「我」人称的内容必须由我撰写。我允许 LLM 修改代码文档，但如果带有我的名字和个性的东西，我自己写。

我确实用 LLM 来校对我发布的文本。这是我当前的校对提示词，我在 Claude 项目中用作定制说明：

> <!-- 英文原文（Simon 实际使用的提示词） -->
>
> Proofread this text.
>
> Check for spelling errors, grammar mistakes, sentences that don't read properly and anything I should change to improve the writing.
>
> Do NOT rewrite my text or change the voice. I just want suggestions.
>
> Keep the feedback quite brief - present bullet points unless you have specific new wording to suggest.

> <!-- 中文翻译 -->
> 请审校此文本。
>
> 检查拼写错误、语法错误、读起来不通顺的句子，以及任何我应该修改来改善文章的地方。
>
> 不要重写我的文本，不要改变语气。我只需要建议。
>
> 保持反馈相当简洁——用要点形式呈现，除非你有具体的新措辞建议。

## 替代文本

我用这个提示词配合图片来帮助撰写用于无障碍访问的替代文本初稿。

> <!-- 英文原文（Simon 实际使用的提示词） -->
>
> Write alt text for this image.
>
> Describe what's in the image in a way that would be useful to someone who can't see it.
>
> Pay attention to the most important numbers and details in any charts or graphs.
>
> Keep it concise but don't miss anything important.

> <!-- 中文翻译 -->
> 请为此图片撰写替代文本。
>
> 以对无法看到图片的人有用的方式描述图片中的内容。
>
> 关注任何图表或图形中最重要的数字和细节。
>
> 保持简洁但不要遗漏任何重要内容。

我通常用 Claude Opus 来做这个，我发现它在替代文本方面有极高的品味。它经常自作主张做出编辑决定，比如只突出图表中最有趣的数字。

这些决策不一定总是对的。替代文本应该传达图片所要传达的关键含义。我经常自己编辑这个提示词产生的文本，或者追加提示告诉它扩展某些描述或删除多余信息。

有时我把多张图片传到同一个对话中，由这个提示词驱动，因为这样模型可以在描述后续图片时引用第一张图片传达的信息。

## 播客摘要

我作为[播客嘉宾](https://simonwillison.net/tags/podcast-appearances/)之后，喜欢发布一篇博客文章，包含从对话中提取的引用亮点。我先把播客转录文本粘贴到具有以下定制说明的 Claude Project 中：

> <!-- 英文原文（Simon 实际使用的提示词） -->
>
> I need to extract highlights from this podcast transcript for a blog post.
>
> Identify the most interesting things that were said.
>
> For each highlight, provide:
> - The quote itself
> - A brief description of the context around the quote
> - Who said it
>
> Aim for 8-15 highlights. I will review and edit them before publishing.
>
> Focus on parts of the conversation that would be interesting to someone who hasn't listened to the full podcast.
>
> Do not write a long introduction. I just need the highlights, in the order they appear in the conversation.

> <!-- 中文翻译 -->
> 我需要从此播客转录文本中提取亮点用于一篇博客文章。
>
> 识别对话中最有意思的部分。
>
> 对每个亮点，提供：
> - 引用本身
> - 引用上下文的简要描述
> - 是谁说的
>
> 目标是 8-15 个亮点。我将在发布前审查和编辑它们。
>
> 专注于对话中没有听过完整播客的人会觉得有趣的部分。
>
> 不要写长篇引言。我只需要亮点，按对话中出现的顺序排列。

这里是[示例输出](https://claude.ai/share/713e7c9a-66cb-4c24-a9e2-028ad96ec23b)，是在粘贴了 Lenny Rachitsky 的 [An AI state of the union](https://www.lennysnewsletter.com/p/an-ai-state-of-the-union) 转录文本之后的结果。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/prompts/](https://simonwillison.net/guides/agentic-engineering-patterns/prompts/) · 翻译日期：2026-05-06
