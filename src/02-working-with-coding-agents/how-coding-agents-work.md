<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/how-coding-agents-work/ | translated: 2026-05-06 -->

# 编程智能体如何工作

> [!ai-summary] 核心摘要
>
> **核心观点**：就像任何工具一样，理解编程智能体底层工作原理能帮你做出更好决策。Simon 从最基础讲起：LLM 是完成文本句子的机器学习模型，输入是 token（整数序列），输出是补全。编程智能体 = **LLM + 系统提示词 + 工具 + 循环**。系统提示词是给模型的行为指令（OpenAI Codex 的提示词长达数百行）；工具是智能体架构暴露给 LLM 的函数（最核心的是能执行代码的 Bash/Python 工具）；循环则是「用户提示→模型请求工具→执行工具→回传结果→模型继续」的迭代。
>
> 关键细节：LLM 是无状态的，每次提示都需要回放完整对话历史。token 缓存可以降低这部分成本。2025 年的推理能力（thinking）革新让模型可以在回复前花更多 token 进行问题推理，对调试尤其有效。
>
> **我的解读**：这是整本指南中最「教科书」的一章，但信息密度极高。理解 LLM 无状态这个事实特别关键——它解释了为什么上下文管理如此重要，也解释了子智能体的价值（新智能体 = 新上下文）。Simon 最后一句建议非常务实：「尝试自己从头构建一个简单的智能体」，理解核心循环只需要几十行代码。做一遍这个练习比读十篇文章都管用。

---

就像任何工具一样，理解[编程智能体](./what-is-agentic-engineering.md)在底层如何工作，能帮你做出更好的使用决策。

编程智能体是一个软件，它充当 LLM 的**适配器**，通过隐式提示词和实现为可调用工具的方式为 LLM 扩展额外能力。

## 大语言模型

任何编程智能体的核心都是大语言模型，即 LLM。它们有诸如 GPT-5.4 或 Claude Opus 4.6 或 Gemini 3.1 Pro 或 Qwen3.5-35B-A3B 这样的名字。

LLM 是一个能补全文本句子的机器学习模型。给它词组「the cat sat on the」，它（几乎肯定）会建议「mat」作为句子中的下一个词。

随着这些模型变得更大、训练数据越来越多，它们可以补全更复杂的句子——比如「a python function to download a file from a URL is def download_file(url):」。

LLM 实际上并不直接处理词——它们处理的是 token。一段文本被转换为一串整数 token，所以「the cat sat on the」会变成 `[3086, 9059, 10139, 402, 290, 220]`。这值得理解，因为 LLM 提供商基于处理的 token 数量收费，并且在一次能同时考虑多少 token 上有限制。

你可以在 [platform.openai.com/tokenizer](https://platform.openai.com/tokenizer) 上用 OpenAI 的 tokenizer 实验来理解这个过程。

输入给 LLM 的文本叫做**提示词**。LLM 返回的文本叫做**补全**，有时也叫做**回复**。

如今许多模型是**多模态的**，这意味着它们可以接受文本以外的输入。**视觉 LLM** 可以接受图像作为输入的一部分，也就是说你可以喂给它们草图、照片或截图。一个常见误解是这些图像需要经过单独 OCR 或图像分析的处理流程，但实际上这些输入被转换为更多的 token 整数，以和文本相同的方式处理。

## 聊天模板提示词

最早的 LLM 作为补全引擎工作——用户需要提供一个提示词，模型随后补全它。这与上面展示的两个例子类似。

这对于用户并不特别友好，所以模型大多转向使用**聊天模板提示词**，它能将用户的表达模拟为对话。

这其实只是一种特定格式的补全提示词，看起来类似这样：

```
user: write a python function to download a file from a URL
assistant:
```

这个提示词的自然补全是由 assistant（由 LLM 代表）用一些 Python 代码回答用户的问题。

LLM 是无状态的：每次执行提示词时，它们都从同一块白板开始。

为了维持对话的模拟，与模型通信的软件需要维护自己的状态，并在每次用户输入新的聊天提示词时重放整个现有对话：

```
user: write a python function to download a file from a URL
assistant: def download_url(url):
    return urllib.request.urlopen(url).read()
user: use the requests library instead
assistant:
```

由于提供商对输入和输出 token 都收费，这意味着随着对话变长，每次提示词都变得更贵，因为输入 token 的数量每次都在增长。

## Token 缓存

大多数模型提供商通过对**缓存的输入 token** 提供更便宜的费率来部分抵消这一点——在短时间内被处理过的共同 token 前缀可以用更低的费率计费，因为底层基础设施可以缓存并重用许多昂贵的计算。

编程智能体在设计时就考虑到了这种优化——它们会避免修改更早的对话内容，以确保缓存被尽可能高效地利用。

## 调用工具

LLM **智能体**的定义性特征是智能体能调用**工具**。但工具是什么？

工具是智能体适配器向 LLM 暴露的一个函数。

在提示词层面，它看起来像这样：

```
system: If you need to access the weather, end your turn with <tool>get_weather(city_name)</tool>
user: what's the weather in San Francisco?
assistant:
```

这里 assistant 可能会回复如下文本：

```
<tool>get_weather("San Francisco")</tool>
```

模型适配器软件随后从回复中提取出那个函数调用请求——很可能用正则表达式——并执行该工具。

然后它将结果返回给模型，构建出如下提示词：

```
system: If you need to access the weather, end your turn with <tool>get_weather(city_name)</tool>
user: what's the weather in San Francisco?
assistant: <tool>get_weather("San Francisco")</tool>
user: <tool-result>61°, Partly cloudy</tool-result>
assistant:
```

LLM 现在可以利用那个工具结果来帮助生成对用户问题的回答。

大多数编程智能体定义了十几个或更多的工具供智能体调用。其中最强大的是那些能执行代码的工具——例如用于执行终端命令的 `Bash()` 工具，或用于运行 Python 代码的 `Python()` 工具。

## 系统提示词

在前面的例子中，我包含了一条标记为「system」的初始消息，它告诉 LLM 可用的工具以及如何调用它。

编程智能体通常以这样的系统提示词开始每次对话，这些提示词对用户不可见，但提供了告诉模型应该如何行为的指令。

这些系统提示词可能长达数百行。这是 OpenAI Codex 截至 2026 年 3 月的[系统提示词](https://github.com/openai/codex/blob/rust-v0.114.0/codex-rs/core/templates/model_instructions/gpt-5.2-codex_instructions_template.md)，这是理解使这些编程智能体工作所需的指令类型的一个有用的清晰范例。

## 推理

2025 年的一大新进展是**推理**被引入到前沿模型家族中。

推理（在 UI 中有时候展示为**思考**）是模型在呈现回复给用户之前，花费额外时间生成文本来讨论问题及其潜在解决方案。

这可能看起来类似于一个人出声思考，并具有类似的效果。至关重要的是，它让模型能花更多时间（和更多 token）来解决问题，以期获得更好的结果。

推理对于调试代码中的问题尤其有用，因为它让模型有机会在更复杂的代码路径中导航，混合使用工具调用，并利用推理阶段来跟踪函数调用追溯问题的潜在源头。

许多编程智能体包含调整推理努力程度的选项，鼓励模型在更难的问题上花更多时间。

## LLM + 系统提示词 + 工具循环

信不信由你，这就是构建一个编程智能体所需的大部分内容！

如果你想更深刻地理解这些东西如何工作，一个有用的练习是尝试从头自己构建一个智能体。一个简单的工具循环可以用几十行代码在现有 LLM API 之上实现。

做出一个**好的**工具循环远比那更复杂，但基础机制却出人意料地简单明了。

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/how-coding-agents-work/](https://simonwillison.net/guides/agentic-engineering-patterns/how-coding-agents-work/) · 翻译日期：2026-05-06
