<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/ | translated: 2026-05-06 -->

# 智能体工程模式

> 原文：[Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/) — Simon Willison

这是一份关于如何从编程智能体（如 Claude Code、OpenAI Codex）中获得最佳结果的模式指南。

[原文作者引言](https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/)

## 目录

### 原则

1. [什么是智能体工程？](./01-principles/what-is-agentic-engineering.md)
2. [代码现在很便宜](./01-principles/code-is-cheap.md)
3. [囤积你会做的事情](./01-principles/hoard-things-you-know-how-to-do.md)
4. [AI 应该帮我们产出更好的代码](./01-principles/better-code.md)
5. [反模式：应该避免的事](./01-principles/anti-patterns.md)

### 与编程智能体协作

1. [编程智能体如何工作](./02-working-with-coding-agents/how-coding-agents-work.md)
2. [使用 Git 配合编程智能体](./02-working-with-coding-agents/using-git-with-coding-agents.md)
3. [子智能体](./02-working-with-coding-agents/subagents.md)

### 测试与质量保证

1. [红/绿 TDD](./03-testing-and-qa/red-green-tdd.md)
2. [先跑测试](./03-testing-and-qa/first-run-the-tests.md)
3. [智能体手动测试](./03-testing-and-qa/agentic-manual-testing.md)

### 理解代码

1. [线性走读](./04-understanding-code/linear-walkthroughs.md)
2. [交互式讲解](./04-understanding-code/interactive-explanations.md)

### 带注解的提示词

1. [用 WebAssembly 和 Gifsicle 做 GIF 优化](./05-annotated-prompts/gif-optimization.md)
2. [给我的博客到邮件工具添加新内容类型](./05-annotated-prompts/adding-a-new-content-type.md)

### 附录

1. [我使用的提示词](./06-appendix/prompts.md)

## 关于本翻译

- 原文作者：[Simon Willison](https://simonwillison.net/)
- 原文采用「活文档」形式持续更新，翻译版本记录翻译日期用于版本追踪
- 每篇文章开头包含 AI 摘要，提取核心观点并附加译者解读（非原文内容，仅供参考）
- 术语翻译遵循[术语表](./glossary.md)
- 使用 [mdBook](https://rust-lang.github.io/mdBook/) 构建，支持全文搜索

## 构建

```bash
# 安装 mdBook
cargo install mdbook

# 本地预览
mdbook serve

# 构建静态 HTML（输出到 docs/ 目录）
mdbook build
```

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/](https://simonwillison.net/guides/agentic-engineering-patterns/) · 翻译日期：2026-05-06
