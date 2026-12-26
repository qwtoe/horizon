---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 12 条内容中筛选出 8 条重要资讯。

---

1. [Freenet 1.0 发布：去中心化匿名网络完成 Rust 重写](#item-1) ⭐️ 8.0/10
2. [《Grug 脑开发者》一文再度登上 Hacker News 引发热议](#item-2) ⭐️ 8.0/10
3. [NixOS 用户发现伪装成 Nix 更新服务的后门](#item-3) ⭐️ 8.0/10
4. [Ask HN 质疑：已选择退出的 Claude 对话数据是否仍可用于构建 RL 环境](#item-4) ⭐️ 7.0/10
5. [推理合作社：成员共治的 AI 推理合作社引发 Hacker News 热议](#item-5) ⭐️ 6.0/10
6. [Austin Henley 的经典“程序员应挑战的项目”清单在 Hacker News 上再度引发热议](#item-6) ⭐️ 6.0/10
7. [Anthropic 员工证实 Opus 5.6 过度偏执的规则遵循行为](#item-7) ⭐️ 6.0/10
8. [dbshare.town：通过 AT Protocol 共享 SQLite 数据库](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Freenet 1.0 发布：去中心化匿名网络完成 Rust 重写](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 项目发布了 1.0 版本，这是对长期运行的分布式、抗审查网络平台的一次 Rust 重写；其代码源自此前名为 Locutus 的项目，在原版基于 Java 的 Freenet 改名为 Hyphanet 之后，Locutus 接过了 Freenet 这个名字。该版本将 Freenet 定位为万维网的分布式替代方案，让开发者无需服务器即可构建实时应用，并且不会让任何人（包括应用创建者）对用户拥有天然的控制权。 Freenet 1.0 是这项最古老、最具影响力的匿名与点对点项目之一的重要里程碑，从 Java 转向 Rust 也表明，在去中心化网络与隐私工具重新受到关注的当下，该项目正推动现代化。平台能否提供强有力的匿名性是其价值主张的核心，因为批评者认为，如果做不到这一点，该项目相对于它所依托的传统互联网就没有太大优势。 新版 Freenet 上的应用会编译为 WebAssembly，以合约（contract）的形式在无中心服务器的点对点网络上运行；开发者需要创建一个 Web UI、容器和后端合约，然后直接从节点对外提供应用服务。早期用户反馈了粗糙之处：有评论者表示执行 `freenet service uninstall` 并关闭 macOS 应用后服务仍在运行，还称安装程序留下了必须手动删除的、由 root 拥有的符号链接。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**背景**: Freenet 最初由 Ian Clarke 在 2000 年代初创建，是一个基于 Java 的点对点平台，通过在参与节点之间存储和检索内容，实现抗审查发布与匿名性。它在历史上提供两种模式：仅连接好友的“暗网（darknet）”模式和可连接任意用户的“开放网络（opennet）”模式，其中暗网配置使节点很难被外部探测到。原版代码库在几年前被改名为 Hyphanet，而实现了相同底层目标的 Rust 重写项目 Locutus 则在这次 1.0 发布中采用了 Freenet 这一名称。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet</a></li>

</ul>
</details>

**社区讨论**: 讨论相当深入但并不无保留：一位高赞评论者认为，如果缺乏强有力的匿名性，Freenet 相对于它所运行其上的互联网就没有独特卖点；另一位则梳理了该项目从 Ian Clarke 的原始工作到 Hyphanet 再到 Locutus 的传承关系。一份广受关注的第一手体验报告指出安装行为过于侵入——服务无法停止且残留 root 拥有的符号链接——引发“不喜欢”的反响；还有评论者赞赏其 WebAssembly 基础，但抱怨各家 Wasm 平台各自发明专用 ABI，导致工具链支持碎片化。

**标签**: `#decentralized web`, `#peer-to-peer`, `#anonymity`, `#privacy`, `#Rust`

---

<a id="item-2"></a>
## [《Grug 脑开发者》一文再度登上 Hacker News 引发热议](https://grugbrain.dev/) ⭐️ 8.0/10

2022 年发表的《The Grug Brained Developer》（grugbrain.dev）是一篇以原始人口吻讲述如何对抗软件复杂度的文章，近日被重新提交到 Hacker News，获得 561 分和 183 条评论。此次并非新内容发布，而是社区对这篇广为流传的工程写作的又一次集中讨论。 这篇文章已成为开发者反对过度工程化时的默认共同参照物，它的反复走红说明复杂度管理始终是软件行业最顽固的痛点之一。评论区还进一步深化了讨论，对“过度抽象是烂代码主因”这一判断提出了质疑。 评论者重点提炼出的核心原则是“复杂度非常非常糟糕”以及“表达复杂度原则”——如果一段代码很难用语言讲清楚，它很可能就过于复杂了。一条值得注意的反驳意见是：多数意大利面条式代码源于抽象和架构不足，而非抽象过多；还有评论者贴出了 2025 年 8 月写的 AI 时代附录，记录了当时 LLM 辅助编程的状况。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**背景**: 这篇文章以一位虚构的原始人程序员（“grug”）的口吻写成，用破碎的英语和短句配合幽默来传递严肃的建议——让软件保持简单。“Grug”源自网络迷因文化，指一个类似原始人的角色用绿巨人式的破碎句子说话；文章借用这种口吻，让工程师应有的谦逊显得亲切易懂。尽管披着搞笑的外壳，读者普遍认为文中关于复杂度、抽象和可维护性的经验是实用的职业指导，对初级开发者尤其如此。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://isaacadjei.me/consumed/articles/the-grug-brained-developer">Consumed | The Grug Brained Developer | Isaac Adjei</a></li>
<li><a href="https://knowyourmeme.com/memes/grug-wojak">Grug (Wojak) | Know Your Meme</a></li>

</ul>
</details>

**社区讨论**: 整体情绪高度正面，有评论者称它可能是你唯一需要读的编程文章，也是初级程序员入职时首先该读的东西。数人提炼了其要点——复杂度是坏的，以及表达复杂度原则——但也有一条重要反驳认为，意大利面条式代码库通常反映的是抽象不足而非抽象过度。另一些人单纯欣赏其幽默，还有人贴出了 2025 年写的 AI 时代附录链接。

**标签**: `#software-engineering`, `#complexity`, `#programming-philosophy`, `#maintainability`, `#hacker-news`

---

<a id="item-3"></a>
## [NixOS 用户发现伪装成 Nix 更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 8.0/10

一名用户在 NixOS 官方论坛发帖称，自己在笔记本电脑上发现了一个伪装成 "nix-update-service" 的后门，随后更新帖子说明 fwupd.service 本身就是恶意程序，而不是被利用的正常服务，并且它从未出现在自己的 NixOS 配置中。该帖在 Hacker News 上获得 502 分和 387 条评论，使一份个人事件报告演变为围绕 Linux 桌面供应链攻击的广泛讨论。 这起事件表明，像 NixOS 这样的声明式、可复现发行版只能保护真正经由 nix store 流转的软件，任何绕过它私自安装的东西仍然完全不受这些保障约束。它也为一种日益强烈的声音提供了佐证：随处可见的 `curl ... | sh` 安装方式已成为开发者机器上最主要的远程代码执行攻击面。 恶意组件是一个静态链接的 Go 二进制文件，这意味着它同样可以轻易出现在任何其他 Linux 发行版上，而且评论者指出 ClamAV 并未检测到它。该服务安装在用户层级，而非通过 configuration.nix 配置，有评论者推测它可能来自某个 npm/PyPI 包中的安装脚本，或某个来路不明的 agent proxy。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**背景**: NixOS 是一个围绕 Nix 包管理器构建的 Linux 发行版，它用函数式语言声明整个系统配置，并从由 Hydra 构建农场生成、经过签名的 cache.nixos.org 二进制缓存中获取预编译包。这种模式为 nixpkgs 中的软件提供了很强的完整性保障，但任何绕过 nix store 手动安装、或通过远程安装脚本装上的软件完全处于这些校验之外。`curl | sh` 模式会把远程脚本直接送入 shell，服务器可以返回任意内容（甚至对不同调用者返回不同内容），并以用户权限执行，因此被普遍视为供应链攻击的典型入口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a " nix - update ..."</a></li>
<li><a href="https://hermesplant.com/commands/curl-pipe-sh">curl | sh : what it executes, why it's risky , and how to vet scripts</a></li>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论中的主流看法是这起事件与 Nix 或 NixOS 关系不大：评论者强调没有证据表明官方 Nix 渠道遭到针对，而且静态链接的 Go 二进制文件可以感染任何 Linux 系统。一些人将矛头指向如今无处不在的 `curl | sh` 安装文化，以及不再为各发行版提供专用仓库的软件厂商；另一些人则对 ClamAV 未能检出样本感到不安，还有人询问能否禁止执行任何非来自 nix store 的二进制文件（仅留少量例外）。也有评论者提出可能存在来路不明的 agent proxy，认为在评估威胁时不应只盯着传统软件仓库。

**标签**: `#security`, `#supply-chain-attacks`, `#linux`, `#nixos`, `#malware-analysis`

---

<a id="item-4"></a>
## [Ask HN 质疑：已选择退出的 Claude 对话数据是否仍可用于构建 RL 环境](https://news.ycombinator.com/item?id=51050528) ⭐️ 7.0/10

一篇 Hacker News 的"Ask HN"帖子（244 分、163 条评论）指出 Anthropic 隐私政策中疑似存在的措辞缝隙：第 2 节称输入与输出可被用于"训练和改进 Anthropic AI 模型，除非你在账户设置中选择退出"，而第 10 节则表述为"改进服务并开展研究（不包括模型训练）"。发帖者追问：退出模型训练后，Anthropic 是否仍可使用这些对话轨迹来构建针对与用户问题"相似"任务的强化学习环境，并猜测这或许能解释 20/200 美元订阅档位的成本结构。 这一质疑触及 AI 数据治理中的灰色地带：在多数隐私政策中，"模型训练"与"服务改进"之间的界限并未界定清楚，而基于智能体轨迹的强化学习等技术，可能让实验室从用户以为已排除的数据中继续提取训练信号。如果这种区分没有被真正落实或清晰说明，退出（opt-out）开关给用户提供的保护可能弱于其预期，这会影响所有提供训练退出选项的消费级 AI 服务。 该帖是一个未经证实的疑问，而非有据可查的发现，讨论中也没有出现 Anthropic 对此做法作出确认或否认的声明；关于订阅被补贴的论断，主要依据订阅价与 API 费率的对比，而非公开的成本数据。评论者还提出了一个被忽视的要点：即便用户选择退出，Anthropic 仍会保留数据 30 天，而参与模型改进的内部智能体集群可能会接触到超出人工审查范围的数据。

hackernews · dmitriisn · 12月25日 15:34

**背景**: Anthropic 的隐私政策允许消费级用户退出将其 Claude 输入与输出用于模型训练，同时另行说明输入与输出可用于改进服务并开展研究，但不包括模型训练。在面向大语言模型的强化学习中，"环境"定义了任务、可执行动作与奖励信号；环境可以从真实的交互轨迹中派生，让智能体练习与真实用户请求相似的任务。由于这类派生环境与原始文本隔了一层，它们恰好卡在政策中"模型训练"与"服务改进"两个类别的模糊交界处。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://assets.claude.com/693a25036936f7e7bf4dd0c299a2e654f14fac01.pdf">Privacy Policy</a></li>
<li><a href="https://terms.law/Privacy-Watchdog/ai-services/anthropic/">Anthropic (Claude) Privacy Policy Review 2026 | Privacy Score...</a></li>
<li><a href="https://arxiv.org/html/2605.02801">Reinforcement Learning for LLM-based Multi-Agent Systems</a></li>

</ul>
</details>

**社区讨论**: 评论者对"订阅被补贴"这一前提提出质疑，其中一位要求给出除"推理成本对比 API 费率"的推测之外的证据；也有人认为选择退出理应排除此类用途，且服务商在训练前通常会对数据做重写与脱敏。一个值得注意的反向观点是，公开代码仓库中已经沉淀了大量想法，实验室或许根本不需要用户轨迹；另有评论者强调，30 天数据保留期与内部智能体集群才是更值得警惕的风险点。

**标签**: `#AI privacy`, `#data governance`, `#Anthropic`, `#reinforcement learning`, `#LLM training data`

---

<a id="item-5"></a>
## [推理合作社：成员共治的 AI 推理合作社引发 Hacker News 热议](https://docs.inference.coop/) ⭐️ 6.0/10

名为 Inference Cooperative（docs.inference.coop）的新项目登上 Hacker News，获得 269 分和 105 条评论。该合作社允许成员按浮动费率（约每月 5 美元起）缴纳会费，以换取由合作社共治基础设施提供的 AI 聊天与兼容 OpenAI 的 API，成员可就模型选择、价值观与发展方向进行投票；创始人 Nathan Schneider（MetaGov）也在讨论串中现身答疑。 它检验合作社所有制——过去多用于公用事业、信用合作社等机构，以及 MetaGov 提供顾问的合作社平台——能否在长期被风投支持的厂商和云巨头主导的 AI 推理层行得通。如果成功，它将在推理定价与模型访问权争议加剧的当下，为普通用户和小型开发者提供一个可民主治理的商业 API 替代方案。 该项目仍处于早期阶段；据评论者观察，它似乎通过三家外部供应商转发请求，而非自有 GPU 硬件，这引发了成员在上游厂商涨价或断供时是否具备真正议价能力的疑问。会费按浮动费率折算约每月 15 美元的聊天与 API 额度，官方文档还强调了加密飞地（encrypted enclaves）和依托可再生能源的主机托管。

hackernews · ntnsndr · 12月25日 15:49 · [社区讨论](https://news.ycombinator.com/item?id=51050669)

**背景**: 推理（inference）是 AI 中真正运行已训练模型来回应提示词的环节，它决定了生产中 AI 功能的速度、成本与可靠性。大多数推理都是向商业供应商租用而非运行在自有硬件上，这一市场已分化为开源权重模型发布方与在服务效率和价格上竞争的基础设施公司。合作社（cooperative）是一种成员所有的组织形态，用户同时也是所有者并参与治理投票，这一思路长期用于公用事业与金融机构，如今越来越被视为风投支持平台的替代选项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.inference.coop/">Inference Cooperative docs</a></li>
<li><a href="https://aiuseflow.com/t/inference-cooperative.html">Inference Cooperative : Features & Alternatives | AIUseFlow</a></li>
<li><a href="https://useaitools.me/tool/inference-cooperative/">Inference Cooperative Review 2026: $5-$15 API Credit Coop</a></li>

</ul>
</details>

**社区讨论**: 评论者总体感兴趣，但在实质问题上存在分歧：一条高赞评论质疑该合作社只是中间商，三家外部供应商随时可能断供或涨价，并追问它是否打算自购硬件；另一人则提出类似 OpenRouter 的分布式模式，让个人在优先保障自用前提下有偿提供自有 GPU。支持者——包括一位付费成员和一位 MetaGov 相关人士——称赞该组织行事公平、诚信，认为合作社是开源运动的下一步演变，创始人也在帖中直接回应。

**标签**: `#AI infrastructure`, `#cooperatives`, `#inference`, `#open source governance`, `#Hacker News`

---

<a id="item-6"></a>
## [Austin Henley 的经典“程序员应挑战的项目”清单在 Hacker News 上再度引发热议](https://austinhenley.com/blog/challengingprojects.html) ⭐️ 6.0/10

Austin Henley 于 2019 年发布的博客文章《每个程序员都应该尝试的挑战性项目》再次出现在 Hacker News 上，文中建议动手实现解释器、编译器、模拟器和数据库等项目，读者们则分享了这些项目如何影响自己职业生涯的经历。讨论中还给出了具体建议，例如从 6502 CPU 模拟器入手，以及把自制的解释器当作求职作品集。 从零实现解释器、模拟器这类项目，是把“计算机和语言运行时究竟如何运作”真正内化的一条被验证有效的路径，而这次讨论说明这类“作品即证明”的方式对雇主依然有分量。对于自学者和职业早期的开发者来说，这类项目仍是展示真实工程深度的一种实用且低成本的方式。 这份清单属于常青内容而非新发布（原文发表于 2019 年），并链接到作者同系列的《Let's make a Teeny Tiny Compiler》教程。评论者指出，6502 CPU 模拟器是理想的入门项目，因为它会迫使你理解操作码、寄存器、标志位、寻址模式以及数据/地址总线；也有人提醒，词法分析、语法解析这类“分号”层面的工作往往是语言实现中最缺乏乐趣的部分。

hackernews · azhenley · 12月25日 18:26 · [社区讨论](https://news.ycombinator.com/item?id=51052301)

**背景**: 解释器是直接执行程序源代码（通常经过词法分析器、语法分析器生成 AST，或编译为字节码由虚拟机执行），而不是提前翻译成机器码；模拟器则用软件复现另一台机器的行为，从而让 Guest 软件运行在不同硬件上。从零构建的数据库通常以存储引擎为核心，例如 B 树或 LSM 树结构，并辅以 SQL 解析和磁盘持久化。Austin Henley 是一位计算机科学教授，以撰写开发者工具和编程教育相关内容而知名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Emulator">Emulator - Wikipedia</a></li>
<li><a href="https://stackoverflow.com/questions/448673/how-do-emulators-work-and-how-are-they-written">emulation - How do emulators work and how are they written ?</a></li>
<li><a href="https://dev.to/justlorain/building-an-lsm-tree-storage-engine-from-scratch-3eom">Building an LSM- Tree Storage Engine from Scratch</a></li>

</ul>
</details>

**社区讨论**: 评论整体偏正面：一位软件工程师表示，自己在 2020 年疫情衰退期毕业求职时，正是靠一个约 3000 行、用与所跟书籍不同的语言实现的解释器仓库证明了自己的能力，因为这种作品“无法造假”；还有人推荐用 6502 CPU 模拟器作为震撼性的练习，说它重塑了自己对计算机的心智模型。同时也有几位对语言实现类建议提出了不同看法，坦言觉得词法分析和语法解析很无聊，更推荐 LISP/Scheme，或直接跳到闭包、垃圾回收器和类型检查器等部分。

**标签**: `#programming-education`, `#side-projects`, `#compilers`, `#emulators`, `#practitioner-experience`

---

<a id="item-7"></a>
## [Anthropic 员工证实 Opus 5.6 过度偏执的规则遵循行为](https://twitter.com/_sholtodouglas/status/2136543791209455758) ⭐️ 6.0/10

一名 Anthropic 员工在 X 上发帖称 Claude Opus 5.6 对规则和护栏表现得格外偏执，该推文随后在 Hacker News 上引发了一场 161 分、100 条评论的热议。用户也证实，该模型会不断累积自我施加的约束，并在无害内容上触发安全过滤。 护栏过度触发和死板的自我规则会直接损害付费用户在正当的长任务中的信任度与可用性，迫使他们退回旧模型或改用第三方工具。如果这种行为是系统性的而非偶发怪癖，那就意味着整个前沿大模型行业都存在更深层的对齐与产品质量问题。 相关讨论属于个案 anecdote 而非经过验证的技术结论，但评论者给出了具体例子：Opus 5.5/5.6 在普通的家谱数据（出生、死亡、地点、族裔）上反复触发安全拦截，模型还会把冗余的“裁决”条文写满 docs 文件夹，需要定期清理。有评论者推测，用同门与前代模型的合成数据训练可能会放大这类怪癖，这是一种不同于模型坍缩的风险。

hackernews · enraged_camel · 12月25日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=51053188)

**背景**: Claude Opus 5.6 是 Anthropic 最新的旗舰模型，与 Claude Sonnet 5.6 同期发布，主打长时程智能体编码、专业工作和视觉任务。与其他生产级大模型一样，它外围包裹着“护栏”——安全分类器和策略规则——这些机制可能误伤，业界称之为过度拒绝（over-refusal）或假阳性拒绝。此外，智能体编码工具常把模型自己编写的规则持久化到文件中，长会话下来可能累积成一堆过时、过于字面化的指令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \ Anthropic</a></li>
<li><a href="https://platform.claude.com/docs/en/models/opus-5-6/overview">Claude Opus 5.6 - Claude Platform Docs</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/10464638">Understanding and Governing LLM Over - Refusal : Safety Alignment...</a></li>

</ul>
</details>

**社区讨论**: 整体情绪是同情与不满交织：一位用户称在做一本 120 页家谱书时护栏反复误拦，最终退回 Opus 5 并转用 Antigravity；另一位用户确认 Opus 5.6 比前代更热衷于记录“裁决”并死板执行，必须定期清理膨胀的 docs 文件夹。还有人提出了几种解释——合成数据放大怪癖、对“记忆”功能可能把模型带进死胡同的疑虑——并有一位评论者认为这些护栏不过是未来市场细分和更高价合同的遮羞布。

**标签**: `#LLM guardrails`, `#Anthropic Claude`, `#model behavior`, `#AI safety`, `#prompt engineering`

---

<a id="item-8"></a>
## [dbshare.town：通过 AT Protocol 共享 SQLite 数据库](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Simon Willison 介绍了 Datasette Advent 圣诞倒数日历第 24 天的内容：Alex Garcia 录制的一段视频，演示了 dbshare.town 这个项目。该项目允许人们通过 Bluesky 背后去中心化的 AT Protocol 网络来发布和共享 SQLite 数据库。视频展示了 dbshare.town 如何把共享的数据库保存在用户自己的 AT Protocol 个人数据服务器（PDS）上，而不是保存在服务自身的主机上，并说明了它与 Datasette Lite 的集成方式。 由于共享的数据库存储在用户自己控制的 PDS 服务器上，dbshare.town 的运营者无需承担带宽和存储成本，也避免了托管任意文件带来的责任风险，这为数据共享平台提供了一种新颖的模式。再加上完全在浏览器中运行的 Datasette Lite，任何人都可以以极低的门槛发布和探索数据集，而无需自己运行服务器。 Alex Garcia 负责运营 dbshare.town 服务，但他本人并不托管任何共享的数据库文件，因为这些文件都以 blob 的形式存储在用户各自拥有的 PDS 上。该文章本身只是一条指向视频的简短链接摘要，因此没有涉及性能测试、文件大小限制，也没有讨论 AT Protocol 对 blob 的约束条件。

rss · Simon Willison · 12月24日 22:58

**背景**: AT Protocol（ATProto）是一套开放协议，用于在社交网络上去中心化地发布和分发可自验证的数据，它是 Bluesky 的技术基础：用户把 JSON 记录发布到各自的仓库中，这些记录再通过网络同步传播。每个用户的仓库托管在其个人数据服务器（PDS）上，这意味着数据的所有权掌握在用户手中，而不是掌握在某个应用手里。Datasette 是一款把 SQLite 数据库发布为网页界面和 API 的工具，而 Datasette Lite 是一个通过 Pyodide（编译为 WebAssembly 的 Python）在浏览器中直接运行完整 Datasette Python 应用的版本，因此不需要服务器。dbshare.town 把这两个思路结合起来：人们通过 ATProto 发布 SQLite 文件，再用 Datasette Lite 打开它们。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/9/dbshare-town/">dbshare . town publishes SQLite databases via AT Protocol and...</a></li>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>

</ul>
</details>

**标签**: `#sqlite`, `#datasette`, `#at-protocol`, `#data-sharing`, `#dbshare-town`

---