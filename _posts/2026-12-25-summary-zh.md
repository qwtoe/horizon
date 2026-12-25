---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 16 条内容中筛选出 11 条重要资讯。

---

1. [上游 anacron 被植入后门（2.3-46 至 2.3-53 版本）](#item-1) ⭐️ 8.0/10
2. [Arm 版黑苹果借助自研 Metal 驱动成功驱动 AMD RDNA3 显卡](#item-2) ⭐️ 8.0/10
3. [荷兰法院裁定 Meta 必须停止在荷兰销售智能眼镜](#item-3) ⭐️ 8.0/10
4. [Shellvetica：把可运行的类 Unix Shell 藏进字体文件里](#item-4) ⭐️ 8.0/10
5. [为头文件辩护：机器校验的 API 与实现分离](#item-5) ⭐️ 7.0/10
6. [Datasette Edit 将 Datasette Lite 升级为浏览器内 SQLite 编辑器](#item-6) ⭐️ 7.0/10
7. [Boris Cherny：Claude 现已编写 Anthropic 合并代码的近 100%](#item-7) ⭐️ 7.0/10
8. [开源 AI 支持者组建游说力量，备战华盛顿开放权重模型监管之争](#item-8) ⭐️ 6.0/10
9. [Say Sans：用字体展示英语单词的发音](#item-9) ⭐️ 6.0/10
10. [Ars Technica 的 IBM 大型机深度解析被重新转载，引发 Hacker News 热议](#item-10) ⭐️ 6.0/10
11. [dbshare.town 通过 AT Protocol 共享 SQLite 数据库](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [上游 anacron 被植入后门（2.3-46 至 2.3-53 版本）](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

根据 oss-security 披露，上游 anacron 软件包自 2025 年 12 月起被植入了后门，影响版本为 2.3-46 至 2.3-53。该恶意代码已进入 Debian testing/sid、Kali Linux 和 Ubuntu 26.10，但没有进入任何 Debian 稳定版。 这是一起典型的针对小型、广受信任系统工具的上游供应链攻击：会自动引入新上游版本的发行版可能在发行版侧审核中毫无察觉地把恶意代码送到最终用户手里。凡是在使用 Debian 滚动分支或开发分支，以及 Kali、Ubuntu 26.10 等下游发行版的用户都受到影响，包括 live 镜像和每日构建镜像。 Debian 稳定版（trixie）只有 2.3-43，因此不受影响；该后门似乎仅限于本地提权而非远程入侵。检测并不简单：有评论者发现，在 /tmp 中按 4096 字节查找文件会失败，因为 anacron 会附加邮件头，使载荷变为约 4300 字节，因此更可行的做法是对 /tmp/anacron-* 执行 grep，匹配特定字符串 'Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0='，前提是该文件尚未被删除。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: anacron 是一个按天、周、月周期执行任务的调度器，与 cron 不同，它不假设机器一直开机，因此常被桌面和笔记本系统默认安装。在 Debian 的开发模式中，软件包先上传到不稳定分支（sid），再迁移到 testing，最后才进入稳定版，因此恶意的上游源码包可以在 testing 和 sid 中扩散，而稳定版则保持未受影响。此类供应链攻击瞄准的是安全性较弱的上游分发渠道，而不是发行版自身的基础设施，并且当它以看似普通的版本更新形式出现时很难被发现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.man7.org/linux/man-pages/man8/anacron.8.html">anacron (8) - Linux manual page - man7.org</a></li>
<li><a href="https://en.wikipedia.org/wiki/Supply_chain_attack">Supply chain attack - Wikipedia</a></li>
<li><a href="https://www.linuxteck.com/debian-stable-vs-testing-vs-sid/">Debian Stable vs Testing vs Sid Explained: 3 Branches (2026)</a></li>

</ul>
</details>

**社区讨论**: 评论者很快缩小了影响范围：受影响版本比 Debian 稳定版中的版本更新，而 Ubuntu 26.10 和 Kali 确实发布了该版本。有人对一个老旧稳定软件包竟被合并如此大的改动（看起来像是被“走过场”式批准）表示担忧；也有人质疑，攻击者费尽心机进行社会工程却只做到本地提权，并怀疑 Ubuntu 才是真正的目标。

**标签**: `#security`, `#supply-chain`, `#linux`, `#backdoor`, `#package-management`

---

<a id="item-2"></a>
## [Arm 版黑苹果借助自研 Metal 驱动成功驱动 AMD RDNA3 显卡](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 发布了一篇技术深入文章，记录了他在一台基于 System76 Thelio Astra 的 Arm 工作站（配备 126 个 Arm 核心与 128 条 PCIe 通道）上搭建的黑苹果系统，成功用自研 Metal 驱动让 AMD RDNA3（Radeon RX 7000 系列）显卡工作。由于 macOS 本身并不支持第三方 RDNA3 硬件，让非苹果的 Arm 机器跑起带有完整 GPU 加速的 macOS 是一项罕见的工程壮举。 这表明尽管苹果转向自研芯片并终止了对 Intel Mac 的支持，黑苹果社区凭借足够的驱动开发工作仍能突破限制。同时它也凸显了 Metal 与苹果硬件之间紧密的耦合关系，以及独立的驱动一致性测试可能是其他尝试类似 GPU 移植的人面临的主要门槛。 Metal 是封闭的 API，并未向 GPU 驱动作者提供公开规范，因此自研驱动只能通过实测来验证——评论者 steelbrain 提供了 metal2vulkan 一致性测试套件作为测试基准。Geerling 也指出，在这类 Arm 机器上运行 Linux 更容易、效率可能也更高，macOS 的优势主要体现在界面打磨上，而非原始性能。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**背景**: Metal 是苹果的低开销图形与计算 API，与其自研芯片和着色语言紧密集成；与 Vulkan、OpenGL 不同，它并非开放标准，因此第三方 GPU 驱动只能靠逆向工程来推断其行为。AMD 的 RDNA 3 微架构于 2022 年 12 月首次发布，用于 Radeon RX 7000 和 Radeon Pro W7000 系列，是 AMD 首个采用多芯片模块（MCM）设计的 GPU 产品线。“黑苹果”传统上指通过 OpenCore 等引导程序在非苹果 x86 PC 上运行 macOS，但苹果转向 Arm 并最终放弃 Intel 支持后，爱好者被迫转向更具实验性的 Arm 方案，这类方案往往需要一台真 Mac 协助引导，且仍缺少蓝牙、音频、睡眠等功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD... - Jeff Geerling</a></li>
<li><a href="https://onarm.net/guides/arm-hackintosh-snapintosh">Can an Arm PC Run macOS ? Snapintosh on... | OnARM.Net</a></li>
<li><a href="https://en.wikipedia.org/wiki/RDNA_3">RDNA 3 - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍称赞这项工作令人印象深刻且技术新颖，steelbrain 建议用他的 metal2vulkan 一致性套件来测试该驱动，因为 Metal 并未向驱动作者提供规范。也有人对实际收益持怀疑态度：georgeburdell 认为苹果硬件是业界最佳、拖后腿的是操作系统本身；orthogonal_cube 则表示原以为 Arm 芯片和 Intel 支持终止已经终结了黑苹果文化，如今重拾这条路看起来成本高得多。

**标签**: `#hackintosh`, `#metal`, `#amd-rdna3`, `#arm`, `#gpu-drivers`

---

<a id="item-3"></a>
## [荷兰法院裁定 Meta 必须停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

2026 年 12 月 24 日，荷兰法院在简易诉讼（kort geding）中裁定，Meta 必须立即停止在荷兰销售其智能眼镜。法院采纳了维权组织 Offlimits 的主张：佩戴者的眼镜外观与普通眼镜无法区分，旁观者不得不自行猜测自己是否正在被拍摄，并要去辨认录制指示灯。 这是全球首批仅以旁观者隐私为由、勒令一款主流 AI 摄像可穿戴设备停售的法院命令之一，所确立的先例可能影响其他欧洲监管机构与法院对待带摄像头眼镜的方式。它直接冲击 Meta 在欧盟的智能眼镜业务，并可能迫使其改变设计（例如让录制提示更醒目），或在其他市场引发类似的许可与销售挑战。 该命令通过 kort geding（荷兰的简易临时救济程序，用于紧急情况下获得临时措施）作出，因此属于快速的临时裁定而非实体终审判决，后续仍可继续诉讼。Meta 的眼镜配有 Capture LED 指示灯，一旦灯被遮挡或篡改，摄像头会自动禁用；但法院的核心关切恰恰在于：辨认这盏灯正是被转嫁给旁观者的负担。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: Meta 的 Ray-Ban 系列等智能眼镜把摄像头和麦克风嵌入外观普通的镜框中，使佩戴者可以免手持拍照录像，而旁人往往难以察觉。此次荷兰案件由维权组织 Offlimits 提起，该组织认为把摄像头藏在日常物品中会助长不当行为。荷兰刑法本已将通过隐蔽摄像头在公共场所偷拍陌生人的行为入罪（《刑法》第 139a–b 条与第 441b 条），而 kort geding 则是荷兰常用的民事诉讼程序，用于在拖延会造成损害时迅速取得禁令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>
<li><a href="https://apnews.com/article/netherlands-meta-glasses-ban-18dbbeb3bfd5f4401945d70ae9c43b5f">Dutch court bans sales of Meta glasses | AP News</a></li>
<li><a href="https://cybernews.com/news/meta-glasses-privacy-lawsuit/">Meta smart glasses privacy lawsuit in Netherlands | Cybernews</a></li>
<li><a href="https://www.meta.com/ai-glasses/privacy/">Privacy Settings for Meta AI Glasses</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认可判决说理，并引用法官关于“把识别负担转嫁给旁观者”的表述；但也有人质疑其逻辑，指出商店监控和手机摄像头随处可见，为何它们得以豁免。反复出现的一种反驳观点是：荷兰法律本已将通过隐蔽手段偷拍陌生人定为犯罪，因此该裁定可能确立了一种难以执行、又过于宽泛的隐私期待，而非精准针对实际滥用行为。

**标签**: `#privacy`, `#wearables`, `#smart-glasses`, `#regulation`, `#surveillance`

---

<a id="item-4"></a>
## [Shellvetica：把可运行的类 Unix Shell 藏进字体文件里](https://eieio.games/shellvetica/) ⭐️ 8.0/10

开发者 eieio（Nolen）发布了 Shellvetica 项目，把一套可交互的类 Unix shell 完全实现在一个 TrueType 字体文件里，因此在浏览器演示中你输入的文本真的能像命令行一样工作。它支持 ls、echo、cat、cd、cut、grep、ed 等命令，完全依靠字体整形（shaping）规则运行，既不用 WebAssembly 也不用 HarfBuzz。 这个项目有力地证明了 OpenType 排版特性本质上就是一门小型编程语言，说明计算可以在文本渲染层完成，而不必依赖 JavaScript 或 WASM。它的实际影响更多是启发性的而非基础性的，但它拓宽了创意编程者和字体设计师对“字体能做什么”的想象。 由于状态就是文本本身，修改靠前的某一行（例如把 `echo foo` 改成 `echo foooo`）会让下方输出立即更新——这是一个伪装成 shell 的函数式响应式数据模型。需要注意的坑：普通换行符无法生效，命令必须写成用分号或反斜杠续行分隔的单行形式，否则浏览器中的文件写入会失败。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**背景**: OpenType 字体可以携带排版表（如 GSUB/GPOS），用来做上下文相关的字形替换和连字，这意味着整形引擎实际上会在你输入的字符上求值一组条件规则。只要规则定义得足够多，字体就能把输入字符串映射成想要的输出字形序列——相当于在渲染时完成字符串处理。同一路数的项目还有 llama.ttf，它更进一步，把 WebAssembly 甚至一个大语言模型塞进了字体里。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-shellvetica-font-os/">Shellvetica: Stuffing a Unix-Like OS Inside a Font File</a></li>
<li><a href="https://bytesprint.io/blog/shellvetica-font-unix-shell">Shellvetica Font: How to Run a Unix Shell in Your Editor</a></li>

</ul>
</details>

**社区讨论**: 评论者反响热烈，有人称其为“疯狂的项目”，并点出用字体规则实现状态追踪与响应式更新这一新奇手法——正如一位用户所说：“这是一个假装成 shell 的函数式响应式数据模型。” 也有几位用户踩到了换行符的坑，之后才发现单行写法可以正常工作，还有人提到 llama.ttf 是该思路下基于 WebAssembly 的近亲项目。

**标签**: `#fonts`, `#opentype`, `#shell`, `#creative-coding`, `#web-technologies`

---

<a id="item-5"></a>
## [为头文件辩护：机器校验的 API 与实现分离](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html) ⭐️ 7.0/10

Josh Haberman 在其 Reverberate 博客上发表文章，主张头文件应当被视为一种受纪律约束、由机器校验的机制，用来清晰划分模块的公共 API 与内部实现。两年后他在 Hacker News 讨论中补充说，自己已经开发出工具，为每个 Rust crate 生成对应的 `foo.hdr.rs` 文件，把当初的设想变成了现实。 这篇文章把一个常被视为 C/C++ 遗留包袱的产物重新诠释为值得借鉴的语言设计模式，而 Rust 上的实验进一步说明这一思路可以移植到没有头文件/实现分离的现代语言中。对于需要维护大型多 crate 代码库、难以约束 API 稳定性与清晰边界的开发者而言，这一讨论很有价值。 作者的核心抱怨在于：C++ 强制把私有成员变量和函数写进类定义，从而进入公共头文件，泄漏了实现细节，也导致大量重新编译。评论者则指出，文中所说的好处本质上来自接口与实现的分离（如 Java interface 或 Rust trait），而非头文件本身，并提到 Ada 的 spec 文件与 C++20 modules 作为类似先例。

hackernews · faresahmed · 12月24日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=51041097)

**背景**: 在 C 与 C++ 中，头文件通常存放声明——函数原型、类型定义，以及用来防止重复包含的 include guard——源文件通过包含它，让编译器在看到定义之前就能校验调用。由于 #include 本质上是预处理器进行的文本插入，头文件实际上充当了模块之间机器可读的契约。Rust 则改用模块系统与 `pub`、`pub(crate)` 等可见性规则来控制哪些内容构成公共 API，并不存在单独的声明文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Include_guard">include guard - Wikipedia</a></li>
<li><a href="https://doc.rust-lang.org/reference/visibility-and-privacy.html">Visibility and privacy - The Rust Reference</a></li>
<li><a href="https://zetcode.com/clang/headers/">C header files - declarations, include guards and linking</a></li>

</ul>
</details>

**社区讨论**: 讨论意见不一但颇具实质：有评论者认为 Java interface 和 Rust trait 已经实现了作者想要的效果，头文件并不像他描述的那样；piratejon 则指出 Ada 的 spec 文件是被忽视的先例。Haberman 本人确认两年后的 `.hdr.rs` 生成实验效果符合预期，也有人反驳说 C++ 中私有成员泄漏的问题仍是文章轻描淡写带过的未解顽疾。

**标签**: `#header files`, `#language design`, `#C++`, `#Rust`, `#API design`, `#software engineering`

---

<a id="item-6"></a>
## [Datasette Edit 将 Datasette Lite 升级为浏览器内 SQLite 编辑器](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Simon Willison 在 Datasette Advent 系列第 23 天发布了 Datasette Edit（edit.datasette.io），这是一个用于创建、修改和清洗 SQLite 数据库文件的新工具。它继承了 Datasette Lite 基于 WebAssembly 与 Pyodide 的基础架构，但新增了完全在浏览器内运行的编辑能力，并可选择通过 Datasette Agent 后端接入用户自己的 OpenRouter 账号来获得 AI 驱动的探索与清洗功能。 由于所有文件操作都在浏览器本地完成，用户无需将可能包含敏感信息的数据库文件上传到服务器，从而降低了快速数据整理任务的门槛。这也体现出 Datasette 生态正从只读探索扩展到完整的本地优先编辑，而 AI 智能体只是可选的一层能力，而非必需条件。 Datasette Edit 通过编译为 WebAssembly 的 Python 在浏览器中运行 SQLite 和 Datasette，因此没有服务器端组件，首次加载最慢，之后大部分资源会来自浏览器缓存。AI 功能属于可选启用，请求经由智能体后端转发，并使用用户已有的 OpenRouter 凭据计费，而不是由 Datasette 官方托管服务提供。

rss · Simon Willison · 12月23日 23:55

**背景**: Datasette Lite 是一个已有项目，它把 Pyodide（CPython 编译到 WebAssembly 的移植版本）与 SQLite、Datasette 打包在一起，让人们完全在网页内查询和探索数据库，无需任何服务器。Pyodide 可以从 PyPI 安装纯 Python 包，并且已经移植了许多带 C、C++ 和 Rust 扩展的包，这正是浏览器端 Python 数据处理工具得以实现的基础。OpenRouter 是一个模型路由平台与 API，通过单个 API 密钥即可访问来自众多提供商的模型，Datasette Edit 借助它让用户使用自己的 AI 凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://pyodide.org/">Pyodide — Version 314.0.8</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenRouter">OpenRouter - Wikipedia</a></li>

</ul>
</details>

**标签**: `#datasette`, `#sqlite`, `#webassembly`, `#local-first`, `#ai-agents`

---

<a id="item-7"></a>
## [Boris Cherny：Claude 现已编写 Anthropic 合并代码的近 100%](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Claude Code 创造者 Boris Cherny 在 2026 年 12 月 21 日的博客文章中披露，2025 年 2 月 Claude Code 发布时 Claude 仅编写了 Anthropic 合并代码中的低个位数百分比，十五个月后这一比例超过 80%，而如今已接近 100%；他还表示自己已经一年多没有手写过一行代码。他同时称，Claude Code 团队已放弃长期路线图规划，因为最初的六个月规划耗时 4–6 个月才完成，之后依次缩短到 2–3 个月、一个月，因此团队现在转而专注于改进迭代流程。 这些数据出自 Anthropic 自家旗舰编程智能体的团队，因此是生产级代码库中由 AI 编写代码比例最有力的内部证据之一，也与谷歌 Sundar Pichai 所称约 75% 新代码由 AI 生成等其他说法相互印证。路线图周期从六个月坍缩到完全放弃，说明智能体式编程正在压缩整个行业的产品规划周期，而不仅仅是写代码这一环节。 该说法摘自 Cherny 文章《我们正在进入软件奇点》（We are entering the software singularity）的简短引文，他在文中将这一概念定义为“软件构建速度快于规划速度”的临界点；但文中并未披露统计口径、代码行数或审查流程等细节。2026 年公布的多项统计显示，业界 AI 编写代码的占比从约四分之一的提交到 75% 的新代码不等，取决于具体统计的是什么。

rss · Simon Willison · 12月23日 10:29

**背景**: Claude Code 是 Anthropic 推出的智能体式编程工具，可在终端和 IDE 中运行，能够读懂代码库、编辑文件并执行命令，而不仅仅是在输入时进行自动补全。Cherny 在文章中将“软件奇点”定义为生成速度快于规划速度的时刻，这一说法呼应了科技领袖们关于 AI 是否已到达拐点的广泛争论。各家公布的 AI 写代码比例差异很大，因为统计对象不同——有的按提交计算，有的按新增代码行，有的按合并变更计算——而且现代代码库与遗留代码库之间的结果也相差悬殊。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://code.claude.com/">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://www.businessinsider.com/software-singularity-boris-cherny-anthropic-2026-12">We're Entering the ' Software Singularity ,' Claude... - Business I...</a></li>
<li><a href="https://axis-intelligence.com/ai-generated-code-statistics/">AI-Generated Code Statistics 2026: Share, Security & Data</a></li>

</ul>
</details>

**标签**: `#ai-coding`, `#claude-code`, `#anthropic`, `#developer-productivity`, `#software-engineering`

---

<a id="item-8"></a>
## [开源 AI 支持者组建游说力量，备战华盛顿开放权重模型监管之争](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) ⭐️ 6.0/10

据 Semafor 报道，开源 AI 的支持者正在组织协调一致的游说行动，为即将在华盛顿展开的关于如何监管开放权重模型的辩论做准备。在政策制定者权衡可能涉及模型发布方式的规则之际，这些倡导者正在建立有组织的政治存在。 美国对开放权重模型发布的任何规则形态，都可能决定开发者与研究人员能否自由下载、微调并在本地部署模型，从而直接影响初创公司、学术实验室以及美国以外的模型开发者。它同时决定了谁能与闭源前沿实验室竞争，以及美国在全球开放模型竞赛中如何定位自己。 辩论的部分焦点在于“开放权重”与“开源”的区分：开源促进会（OSI）的《开源 AI 定义 1.0》赋予使用、研究、修改、分享四项自由，同时还要求提供训练数据信息和训练代码，因此一个采用 Apache-2.0 权重的模型仍可能不满足该定义。这轮倡导行动正值业界围绕 AI 的游说创下新高：2026 年第三季度的数据显示，AI 相关游说支出已超过 12 亿美元，OpenAI、Anthropic、Google 和 Meta 都是最大的支出方之一。

hackernews · jorispeeters · 12月23日 19:17 · [社区讨论](https://news.ycombinator.com/item?id=51027595)

**背景**: 开放权重模型指的是训练好的参数可以被下载并在用户自有硬件上运行的模型，这种形态通常与只能通过 API 访问的闭源模型相对；开源促进会的要求更进一步，规定只有提供训练数据信息与训练代码的模型才能被视为开源 AI。对这类模型发布的监管如今已成为一个现实的政治议题，AI 公司也在花大钱影响它——OpenAI 于 2026 年 5 月在华盛顿开设了首家名为 Worskhop 的游说办公室，英国《金融时报》也报道了同期创纪录的游说金额。代表开源阵营的倡导组织如今正试图在这场辩论中建立起对等的影响力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openlobby.us/investigations/ai-lobbying-q3-2026">AI Lobbying Q3 2026: The $1.2 Billion Battle to Write the ...</a></li>
<li><a href="https://optinest.de/ai-infrastructure/models/open-weights/open-weight-and-open-source-llms-models-and">Open -weight and open - source LLMs: models and licences</a></li>
<li><a href="https://www.ft.com/content/d8a5f95e-3b6d-463a-a848-c9ef8e2394db?syn-25a6b1a6=1">AI companies spend record sums on Washington lobbying</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论获得约 885 分、323 条评论，整体明显倾向支持开放权重：有评论者把这场争斗比作当年的“加密战争”（Crypto Wars），认为“用法律禁止数学”行不通；还有人设想，如果所有训练都必须公开，任何人都可以审查输入、测试和智能体运行记录，出现意外风险的可能性反而比那些无人知晓、却可能泄露的隐藏内部模型更低。也有人对叙事本身提出质疑，追问为什么不能集体出资打造完全开放的 AI，以及华盛顿是否意识到美国其实并不是开放权重模型的领先者——一位评论者认为仅这一事实就足以推翻大部分监管论证。

**标签**: `#open-source AI`, `#AI policy`, `#regulation`, `#open-weight models`, `#lobbying`

---

<a id="item-9"></a>
## [Say Sans：用字体展示英语单词的发音](https://adam.am/saysans/) ⭐️ 6.0/10

一个名为 Say Sans 的 Show HN 项目推出了一款定制字体及配套网站，直接在英文单词上叠加发音提示，例如在“through”的“ou”旁标注实际读音。该帖获得 149 个赞和 86 条评论，讨论主要集中在方案准确性以及是否有必要改用 IPA 等标准体系。 这一工具展示了传统发音重拼法与 IPA 音标转写之外的一种实用选择：发音提示直接嵌入字形之中，而不再附加在单词旁边。如果映射足够准确，这类内联发音提示对英语作为第二语言的学习者会很有帮助，也适合需要在不增加括号或额外行的情况下提供“一眼可读”读音信息的排版场景。 这些提示采用的是“oo”“ow”“ah”“aw”等临时重拼写法，而非一套明确定义的音位集合。评论者指出了若干问题：如“blunt”中的“u”没有任何标注，“ah”与“uh”的区别不够清楚，以及宣传视频中“cough”似乎有误——它把“ou”标为“saw”中的“aw”，而该词实际读作类似“kof”的短“o”音。

hackernews · adammiribyan · 12月23日 20:34 · [社区讨论](https://news.ycombinator.com/item?id=51028540)

**背景**: 英语并没有音位化正字法，同一字母组合可以对应多种读音——仅“ough”在不同的词里就能分别像“through”“though”“cough”“thought”“bough”那样发音。发音重拼法系统通过用熟悉的字母拼出读音来解决这一问题（例如把某个词写成“kof”），而国际音标（IPA）则为每个音素指定一个固定符号，虽然含义明确但需要先学习整套符号。Say Sans 实际上是把重拼法作为一层上下文相关的排版信息，依赖类似 OpenType 的字形替换机制，让标注随周围字母的变化而调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Pronunciation_respelling_for_English">Pronunciation respelling for English - Wikipedia</a></li>
<li><a href="https://ipatranslator.com/blog/pronunciation-respelling-vs-ipa">Respelling vs IPA: The Easier Option If Symbols Confuse You</a></li>
<li><a href="https://learn.microsoft.com/en-us/typography/opentype/spec/gsub">GSUB — Glyph Substitution Table (OpenType 1.9.1) - Typography Contextual Alternates in OpenType Fonts - creativepro.com OpenType at Work | Contextual Alternates - Type Network Contextual features - FontForge Mastering Complex OpenType Features: Ligatures & Contextual ... GSUB — Glyph Substitution Table (OpenType 1.4) - Typography</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认可这个创意，但对准确性持怀疑态度：有人质疑为何不直接使用 IPA，而要先告诉他们“ou”读作“oo”、再解释“oo”读作 [u]；也有人把它比作日语的振假名（furigana），认为它有助于英语学习者在入门之后进阶；还有人指出具体歧义和至少一处明显误读，并有一位开发者询问项目是否会开源、底层使用的语音数据来源是什么。

**标签**: `#typography`, `#phonetics`, `#language-learning`, `#Show HN`, `#web-tools`

---

<a id="item-10"></a>
## [Ars Technica 的 IBM 大型机深度解析被重新转载，引发 Hacker News 热议](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 6.0/10

一篇 2023 年发表于 Ars Technica、题为《IBM 大型机：它如何运行以及为何能存活》的深度解析文章被重新转载，在 Hacker News 上获得 110 分和 41 条评论，并有读者附上了 2023 年 7 月原帖（192 条评论）的链接。此次并无新产品、新版本或新公告，价值主要来自文章本身和由此展开的新一轮讨论。 这轮讨论是现代工程师如何看待高可用、虚拟化和遗留代码经济学的一个有益缩影：不少读者认为当今的云和 Kubernetes 技术栈不过是在重新发明 IBM 几十年前就已交付的理念，而真正的瓶颈是 COBOL 迁移，而非大型机硬件本身。对整个生态而言，它既凸显了大型机技能的持久需求，也暴露了把个人挡在这个人才池之外的高昂门槛。 评论者指出，运行 AIX 的高端 IBM Power 服务器已继承了部分大型机式的弹性，例如在丢失时钟、服务处理器甚至整个 CPU 核心的情况下仍能继续运行；并且早年拆机中见到的大型机液冷设计放到今天依然不落伍。还有人指出，大型机认证课程在定价和结构上都面向企业而非个人，学完也不保证能找到工作；另有评论猜测，大语言模型可能终于让转换庞杂的 COBOL 代码库在经济上变得可行。

hackernews · abixb · 12月24日 03:58 · [社区讨论](https://news.ycombinator.com/item?id=51032936)

**背景**: IBM 大型机（运行 z/OS 的 z/Architecture 系列）之所以长盛不衰，是因为它专为近乎不间断的运行而设计：名为 PR/SM 的固件把整机划分为多个逻辑分区（LPAR），而 Parallel Sysplex 可将最多 32 套 z/OS 系统组成集群、对外表现为一个逻辑平台，其中的耦合设施（coupling facility）保存共享的锁、缓存和列表结构，并可通过多实例双工实现冗余。大型机上的负载主要由运行了数十年的 COBOL 程序和批处理构成，IBM 自己的资料也强调，COBOL 现代化需要重新考量代码所依托的平台与技术栈，而不只是做源码翻译。这类系统的认证与培训目前仍以企业客户为主要对象，这也在很大程度上决定了个体能否真正进入该领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Logical_partition">Logical partition - Wikipedia</a></li>
<li><a href="https://www.ibm.com/docs/en/zos-basic-skills?topic=design-mainframe-hardware-system-control-partitioning">Mainframe hardware: System control and partitioning - IBM</a></li>
<li><a href="https://www.mainframepath.com/glossary/data-sharing/">Data sharing in a Parallel Sysplex : coupling ... | Mainframe Path</a></li>
<li><a href="https://www.ibm.com/think/topics/cobol-modernization">What Is COBOL Modernization ? | IBM</a></li>

</ul>
</details>

**社区讨论**: 整体情绪是对相关工程技术表示赞赏，但对其生态持怀疑态度。主要观点包括：高端 Power/AIX 服务器与大型机冗余能力之间存在相似之处；有人直言"Kubernetes 在很大程度上就是在机架式服务器上重新发明大型机计算"；有人认为认证昂贵且面向企业、对个人不开放，对此感到失望；还有一条反向论点认为，大语言模型热潮可能通过解锁大规模 COBOL 转换，成为"IBM 大型机的最后一颗棺材钉"。

**标签**: `#IBM mainframe`, `#systems architecture`, `#COBOL`, `#high availability`, `#legacy systems`

---

<a id="item-11"></a>
## [dbshare.town 通过 AT Protocol 共享 SQLite 数据库](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Alex Garcia 的项目 dbshare.town 在 Simon Willison 的 Datasette Advent 系列第 24 天的视频中亮相，它让人们可以用支撑 Bluesky 的 AT Protocol 发布 SQLite 数据库。视频演示了该服务的工作方式、它与 Datasette Lite 的集成，以及采用 AT Protocol 后，尽管 Garcia 运营着 dbshare.town，他也无需自己托管任何共享的数据库文件。 它勾勒出一种模式：用去中心化身份和个人数据存储取代中心化的文件托管，使小型服务运营者无需承担带宽和存储成本就能提供数据发布服务。由于 Datasette Lite 可以直接在浏览器中打开这些数据库，共享的 SQLite 文件可以立即被查询，这降低了发布和探索数据集的门槛。 数据库存放在用户自己的 AT Protocol 账户（PDS）中，沿用其已有的 handle，其他人可以发现并在浏览器中打开已发布的数据库。Datasette Lite 通过 WebAssembly 和 Pyodide 在浏览器中运行 Datasette 这个 Python 应用，从而实现浏览器内的查询，因此执行 SQL 不需要任何服务器。

rss · Simon Willison · 12月24日 22:58

**背景**: AT Protocol（atproto）是 Bluesky 背后的联邦式协议；用户账户托管在个人数据服务器（PDS）上，PDS 可以存储任意类型的文件而不仅仅是帖子，中继（Relay）负责重新广播写入事件，应用则负责聚合数据。Datasette 是 Simon Willison 开发的开源数据探索与发布工具，而 Datasette Lite 是它的一个变体，借助 WebAssembly 和 Pyodide 把整个服务端应用搬进浏览器运行。dbshare.town 把两者结合起来，将 SQLite 文件存放在用户自己的 PDS 上，并让浏览器端工具直接读取它们。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dbshare.town/">dbshare.town: Publish SQLite databases to your PDS</a></li>
<li><a href="https://atproto.com/guides/understanding-atproto">Understanding Atproto - AT Protocol</a></li>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>

</ul>
</details>

**标签**: `#sqlite`, `#datasette`, `#atproto`, `#bluesky`, `#data-sharing`

---