<!-- source: https://simonwillison.net/guides/agentic-engineering-patterns/gif-optimization/ | translated: 2026-05-06 -->

# 用 WebAssembly 和 Gifsicle 做 GIF 优化

> [!ai-summary] 核心摘要
>
> **核心观点**：这是一个完整的、带注释的提示词案例研究，展示 Simon 如何通过一个提示词让 Claude Code 把一个 C 语言写的 GIF 优化工具 Gifsicle 编译成 WebAssembly，并构建一个完整的浏览器端 GIF 优化工具。他逐段解析了自己的提示词：
>
> - 只给文件名 `gif-optimizer.html` 就够——Claude 扫描仓库后能推断出模式
> - 「Compile gifsicle to WASM」包含大量隐含知识，但 Claude 对 Gifsicle 的熟识和在 WASM 编译上的反复试错能力让它值回票价
> - 拖放 UI 虽然不难，但手动做需要额外时间，用提示词几乎是免费的
> - 无需指定具体压缩设置——Claude 的品味足够好
> - 「Tweak these settings」链接是一个笨拙但意图清晰的追加
> - 最关键的是附带测试能力：用 `rodney --help` 让智能体自动测试产出的 Web 页面
>
> 他还展示了追加提示词：编译脚本放适当子目录、git diff 打补丁而非整个源码、确保 WASM 文件被 commit、页脚标注原作者致谢。
>
> **我的解读**：这是 Simon Willison 式智能体编程的精髓展示——提示词不需要完美无缺，只要意图清晰、附带验证方式即可。特别值得注意的点：(1) 他在 iPhone 上敲的提示词，语法并不优美但 Claude 能理解意图；(2) 他一边看智能体工作一边追加新想法；(3) 善意习惯——记得给开源原作者署名。这三个细节比任何 prompt engineering 技巧都更实用。

---

我喜欢在我的在线写作中加入动画 GIF 演示，通常用 [LICEcap](https://www.cockos.com/licecap/) 录制。在[交互式讲解](./interactive-explanations.md)一章中有一个例子。

这些 GIF 可能相当大。我试过几个优化 GIF 文件大小的工具，我最喜欢的是 Eddie Kohler 的 [Gifsicle](https://github.com/kohler/gifsicle)。它通过识别帧中未改变的区域并只存储差异来压缩 GIF，还可以选择减少 GIF 调色板或应用有损压缩来进一步减小文件大小。

Gifsicle 是用 C 写的，默认接口是命令行工具。我想要一个 Web 界面，这样我可以在浏览器中访问它并视觉预览和比较不同设置。

我从 iPhone 上（用 Claude iPhone 应用）向我的 [simonw/tools](https://github.com/simonw/tools) 仓库对 Claude Code for web 提示如下：

> `gif-optimizer.html`
>
> `Compile gifsicle to WASM, then build a web page that lets you open or drag-drop an animated GIF onto it and it then shows you that GIF compressed using gifsicle with a number of different settings, each preview with the size and a download button`
>
> `Also include controls for the gifsicle options for manual use - each preview has a "tweak these settings" link which sets those manual settings to the ones used for that preview so the user can customize them further`
>
> `Run "uvx rodney --help" and use that tool to test your work - use this GIF for testing https://static.simonwillison.net/static/2026/animated-word-cloud-demo.gif`

这里是[它构建的结果](https://tools.simonwillison.net/gif-optimizer)，外加一个我用该工具优化的动画 GIF 演示：

![动画。我放上去一个 GIF，工具用不同设置生成了一系列优化版本。我最终选择其中一个的「Tweak settings」，到底部调整滑块并下载](https://static.simonwillison.net/static/2026/demo2-32-colors-lossy.gif)

让我们逐段解读这个提示词。

### `gif-optimizer.html`

第一行仅仅是告诉它我要创建的文件名。只有文件名就足够了——我知道当 Claude 在仓库上运行 "ls" 时，它会理解每个文件都是不同的工具。

我的 [simonw/tools](https://github.com/simonw/tools) 仓库目前没有 `CLAUDE.md` 或 `AGENTS.md` 文件。我发现智能体仅仅通过扫描现有文件树并查看已有文件中的相关代码就能足够多地理解仓库的要旨。

### `Compile gifsicle to WASM, then build a web page...`

我在这里对 Claude 现有知识做了很多假设，全部得到了回报。

Gifsicle 接近 30 年历史了，是一个被广泛使用的软件——我有信心只提名字 Claude 就能找到代码。

「`Compile gifsicle to WASM`」承载了大量工作量。

WASM 是 [WebAssembly](https://webassembly.org/) 的缩写，这项技术让浏览器可以在沙箱中安全地运行编译后的代码。

将像 Gifsicle 这样的项目编译为 WASM 不是一件简单的事，涉及通常使用 [Emscripten](https://emscripten.org/) 项目的复杂工具链。让一切正常工作通常需要大量试错。

编程智能体在试错上天资卓越！它们通常能蛮力闯出解决方案，而我在第五个不可理解的编译错误时可能就已经放弃了。

我之前见过 Claude Code 多次搞定 WASM 构建，所以相当确信这会成功。

### `then build a web page that lets you open or drag-drop an animated GIF onto it...`

描述了我在许多其他工具中用过的模式。

HTML 文件上传对选择文件来说是没问题的，但更好的 UI——尤其在桌面上——是允许用户将文件拖放到页面上的醒目放置区。

设置这需要一些 JavaScript 来处理事件和一些 CSS 做放置区。这不复杂，但手动做需要足够多额外工作以至于我平时可能不会加。用提示词它几乎就是免费的。

这是最终 UI——受到 Claude 浏览了我已有的 [image-resize-quality](https://tools.simonwillison.net/image-resize-quality) 工具的影响。

我没要求 GIF URL 输入，也不太喜欢它，因为它只能对来自具有开放 CORS 头的 GIF URL 工作。我将来某次更新可能会删掉它。

### `then shows you that GIF compressed using gifsicle with a number of different settings...`

描述应用的关键功能。

我没费心定义我想要的设置集合——以我的经验 Claude 在挑选这些方面有足够好的品味，我们可以随时在它的第一猜测不行时修改。

显示大小很重要，因为这整件事都是关于优化文件大小。

我从过去经验中知道要一个「download button」能得到一个按钮，其 HTML 和 JavaScript 机制设置正确，点击它就会触发文件保存对话框，这比需要右击保存的体验好多了。

### `Also include controls for the gifsicle options for manual use...`

这是一个相当笨拙的提示词——我终究是在手机上打的——但它足够好地表达了我的意图，让 Claude 构建出了我想要的。

每个图片都有一个「Tweak these settings」按钮，点击时更新这组手动设置和滑块。

### `Run "uvx rodney --help" and use that tool to test your work...`

如果你确保编程智能体在工作期间有能力测试自己的代码，它们的效果会好得多。

测试 Web 界面的方式有很多——[Playwright](https://playwright.dev/)、[Selenium](https://www.selenium.dev/) 和 [agent-browser](https://agent-browser.dev/) 是三种稳妥的选择。

[Rodney](https://github.com/simonw/rodney) 是我自己构建的浏览器自动化工具，安装快，其 `--help` 输出被设计用来教会智能体使用该工具所需的一切。

这运行得很好——在[会话记录](https://claude.ai/code/session_01C8JpE3yQpwHfBCFni4ZUc4)中你可以看到 Claude 使用 Rodney 并修复它发现的小 bug，例如：

> `The CSS display: none is winning over the inline style reset. I need to set display: 'block' explicitly.`

## 追加提示词

当我使用 Claude Code 时，我通常会关注它在做什么以便在它还在运行中就可以重定向它。我也经常在工作时想到新想法，然后注入队列。

> `Include the build script and diff against original gifsicle code in the commit in an appropriate subdirectory`

我是在注意到它花了很多精力弄清楚如何让 Gifsicle 跟 WebAssembly 一起工作时追加的这个——包括给原始源代码打补丁。这里是它加到仓库的[补丁](https://github.com/simonw/tools/blob/main/lib/gifsicle/gifsicle-wasm.patch)和[构建脚本](https://github.com/simonw/tools/blob/main/lib/gifsicle/build.sh)。

我知道仓库里面已经有支持文件放哪里的模式，但我不记得是什么模式。说「in an appropriate subdirectory」足以让 Claude 把它放对——它找到并使用了已有的 [lib/ 目录](https://github.com/simonw/tools/tree/main/lib)。

> `You should include the wasm bundle`

这可能不必要，但我想绝对确保编译好的 WASM 文件（结果是 [233KB](https://github.com/simonw/tools/blob/main/lib/gifsicle/gifsicle.wasm)）被提交到仓库。我通过 GitHub Pages 在 [tools.simonwillison.net](https://tools.simonwillison.net) 对外提供 `simonw/tools`，我希望它不需要本地构建就能工作。

> `Make sure the HTML page credits gifsicle and links to the repo`

这仅仅是礼貌！我经常围绕别人的开源项目构建 WebAssembly 包装，我喜欢确保他们在最终页面上获得署名。Claude 在工具页脚加上了：

> Built with [gifsicle](https://github.com/kohler/gifsicle) by Eddie Kohler, compiled to WebAssembly. gifsicle is released under the GNU General Public License, version 2.

---

> 原文：[https://simonwillison.net/guides/agentic-engineering-patterns/gif-optimization/](https://simonwillison.net/guides/agentic-engineering-patterns/gif-optimization/) · 翻译日期：2026-05-06
