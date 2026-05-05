# 术语表

翻译时使用的术语对照表，确保全文术语统一。

| 原文 | 译法 | 说明 |
|---|---|---|
| agentic engineering | 智能体工程 | 使用编程智能体辅助软件开发的方法论 |
| coding agent | 编程智能体 | 能编写和执行代码的 AI 智能体 |
| agent | 智能体 | 在循环中运行工具以达成目标的软件 |
| vibe coding | 氛围编程 | Andrej Karpathy 提出的术语，指不经审查就让 LLM 生成代码 |
| subagent | 子智能体 | 主智能体分派出去的独立副本 |
| context limit / context window | 上下文限制 / 上下文窗口 | LLM 能同时处理的最大 token 量 |
| system prompt | 系统提示词 | 给 LLM 设定的基础指令 |
| token | token | 文本的最小处理单位，保留原文不翻译 |
| LLM (Large Language Model) | 大语言模型（LLM） | 首次出现写全称+缩写，后续可用 LLM |
| TDD (Test Driven Development) | 测试驱动开发（TDD） | 先写测试再写代码的开发方法 |
| red/green TDD | 红/绿 TDD | TDD 的具体执行流程：红阶段（测试失败）→绿阶段（测试通过） |
| prompt | 提示词 | 给 LLM 下达的指令 |
| tool | 工具 | 智能体可调用的功能（文件读写、命令执行等） |
| hallucination | 幻觉 | LLM 生成看似合理但实际错误的内容 |
| artifact | Artifact | Claude 的内置功能，保留产品名首字母大写 |
| YAGNI | YAGNI 原则 | "你不会需要它"——不过度设计的原则 |
| refactor | 重构 | 不改变外部行为的前提下改善代码内部结构 |
| prompt engineering | 提示词工程 | 设计提示词以获取最佳 LLM 输出的技巧 |

## 用语约定

- "I" 翻译为"我"（保留 Simon 的第一人称）
- "you" 翻译为"你"（保持直接对话感）
- 英文专业术语（如 CLI、API、UI、HTML、CSS、JavaScript、Python 等）保留原文不翻译
- 产品名（Claude Code、OpenAI Codex、Gemini CLI 等）保留原文
- URL 全部保留
- 代码块完全不改动
