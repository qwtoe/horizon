---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 13 条内容中筛选出 9 条重要资讯。

---

1. [腾讯 HyMath 用开源 Hy4 配合 Lean 解决 140 道公开数学问题中的 65 道](#item-1) ⭐️ 8.0/10
2. [OpenAI 与 Anthropic：未发布模型发现互联网加密算法存在弱点](#item-2) ⭐️ 8.0/10
3. [交互式 ECDLP 挑战站点引发 Hacker News 对攻击成本的讨论](#item-3) ⭐️ 7.0/10
4. [LLM 生成界面的“坏味道”清单引发 AI 设计同质化大讨论](#item-4) ⭐️ 7.0/10
5. [Datasette Apps 允许用户基于数据构建沙箱化的 HTML+JS 应用](#item-5) ⭐️ 7.0/10
6. [Lessig：不要只羞辱普通 AI 使用者，却纵容他人代笔](#item-6) ⭐️ 7.0/10
7. [博主破解苏黎世律所橱窗上的密码谜题](#item-7) ⭐️ 6.0/10
8. [Mt. Gox 崩盘 12 年后，债权人仍未完全拿到赔付](#item-8) ⭐️ 6.0/10
9. [Simon Willison 演示 Datasette Agent：面向 SQLite 数据分析的 AI 助手](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [腾讯 HyMath 用开源 Hy4 配合 Lean 解决 140 道公开数学问题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯 Hy 团队发布 HyMath 研究成果，显示其开源模型 Hy4（混合专家架构，总参数约 800B、每 token 激活约 50B）可以充当数学家的研究助手：在 140 道公开基准数学问题中总共解决 65 道，其中 52 道由 Hy4 单独完成，另外 13 道在 Hy4 与多智能体定理证明系统 HyProver 配合后完成，所有证明均由 Lean 证明助手校验。 这是最清晰的例证之一：只要套上形式化验证的闭环，开放权重的模型（而不只是闭源前沿 API）也能对真正的数学研究有所贡献，这对无法把未发表猜想送往专有服务的大学和实验室尤为重要。它也激化了“智能究竟来自模型还是来自 Lean 的机械反馈”这一争论，而这一问题的答案将影响未来 AI 数学系统的设计与功劳归属。 这一数字没有乍看那么惊人：Hy4 在 Artificial Analysis 智能指数上仅得 35 分，而作为对比的若干模型规模约为它的三倍；解题过程依赖 Lean 的编译报错作为试错信号，因此能否解出部分取决于机构愿意燃烧多少 token 和机时。52 比 13 的拆分也说明，多智能体证明器带来的增益是真实但增量的，而非质变。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**背景**: Lean 是一个开源证明助手兼函数式编程语言，建立在依赖类型论（带归纳类型的构造演算）之上，并配有大规模形式化数学库 Mathlib。由于 Lean 证明是机器校验的——要么编译通过、要么不通过——大模型可以形成循环：起草证明、编译、读取诊断信息、再修复，从而把开放式的数学推理转化为一个自带自动评分器的搜索问题。Hy4 是腾讯 Hy 团队的开源权重混合专家旗舰模型，以 Tencent Hy License 1.0 发布；HyProver 则是腾讯的智能体框架，把起草、修复、验证拆分给多个协作智能体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean ( proof assistant) - Wikipedia</a></li>
<li><a href="https://lean-prover.org/">Lean-Prover — An Agent That Writes Lean 4 Proofs</a></li>
<li><a href="https://openlm.ai/hy4/">Hy4 - openlm.ai</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论帖（739 分、279 条评论）对该成果的叙事普遍持怀疑态度：最高赞评论认为这些系统并非靠纯粹的推理与思考解题，而是靠 Lean 引导的反复试错，真正的明星是 Lean 而不是模型。也有人真心赞叹：一个在 Artificial Analysis 智能指数上仅得 35 分、规模约为对手三分之一的模型仍能发现有趣结果，并推测如今本地部署的 Qwen 级别模型配上合适的框架也能做出类似工作；此外还有评论澄清了 52+13 的拆分，并追问这 140 道基准题的实际难度与知名度。

**标签**: `#LLM`, `#mathematics`, `#Lean theorem proving`, `#open-source models`, `#AI research`

---

<a id="item-2"></a>
## [OpenAI 与 Anthropic：未发布模型发现互联网加密算法存在弱点](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) ⭐️ 8.0/10

OpenAI 与 Anthropic 在一份联合声明中披露，两家机构的研究人员在测试尚未发布的模型时，各自独立发现了保护互联网的部分加密算法存在弱点。两家公司强调，这些弱点源自底层数学本身、一直存在，不影响 NIST 的后量子标准，也不构成对公众的即时威胁。 这是一个值得注意的信号：前沿 AI 系统正逐渐具备原创性的数学与密码分析发现能力，可能加速针对广泛部署的加密算法的漏洞研究。两家领先实验室联合呼吁加快向后量子密码迁移，可能为标准化机构和各国政府的时间表增添重要推动力。 声明并未说明具体是哪些算法或密码原语被削弱，也没有交代模型是如何被使用的，并明确表示这些发现与 Anthropic 近期关于格密码的论文无关。声明还指出，NIST 的后量子标准建立在不同的数学原理之上，不共享这些弱点，这也是两家实验室支持政府加快迁移呼吁的原因。

rss · Simon Willison · 12月5日 18:13

**背景**: 当今互联网安全的大部分内容——TLS、数字签名、密钥交换——都依赖于少数几个困难数学问题，例如整数分解和离散对数。NIST 开展了为期多年的后量子密码标准化进程，选出了被认为能够抵御未来量子计算机攻击的算法（包括 ML-KEM、ML-DSA 等基于格的方案），其 IR 8547 报告则描述了机构应如何向这些算法迁移。由于迁移耗时数年，且涉及硬件、软件和协议的端到端改造，安全机构一直敦促尽早启动；而 AI 能够发现现有数学弱点的演示，进一步强化了这一论点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice-based_cryptography">Lattice-based cryptography - Wikipedia</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI safety`, `#post-quantum`, `#security`, `#AI research`

---

<a id="item-3"></a>
## [交互式 ECDLP 挑战站点引发 Hacker News 对攻击成本的讨论](https://ecdlp.live/) ⭐️ 7.0/10

Hacker News 上正在讨论 ecdlp.live 这一交互式椭圆曲线离散对数挑战站点，重点在于攻击成本如何随不同曲线而变化。 这场讨论把 ECDLP 的理论困难性与现实安全裕度联系起来，对于仍依赖约 80 至 100 位安全强度的系统以及决定何时迁移到更强曲线都具有意义。 评论者估计，在约 80 位安全强度的 P-256 上演示攻击仍需八位数成本，借助 AI 辅助也要七位数，而玩具或模型曲线可以用 Python 破解；该站点本身被呈现为教育性挑战，而非对生产级密码学的实际破解。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**背景**: 椭圆曲线离散对数问题（ECDLP）是椭圆曲线密码学所依赖的困难数学问题：将曲线上的点乘以一个秘密标量很快，但从结果中恢复该标量对于精心选择的曲线被认为不可行。安全强度通常以位表示，Pollard rho 等通用攻击的复杂度大致随群阶的平方根增长，因此 80 位安全强度意味着目前已知最佳通用攻击约需 2^80 次运算。BN254 是一种广泛用于零知识证明系统的配对友好曲线，其安全裕度一直存在争议，因为它瞄准的是约 100 位安全强度，而非标准曲线常见的 128 位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://crypto.stackexchange.com/questions/106641/best-known-attacks-on-discrete-logarithm-in-generic-groups">elliptic curves - Best Known Attacks on Discrete Logarithm in Generic...</a></li>
<li><a href="https://enricflorit.com/assets/ECDLP/ECDLP_notes.pdf">The Elliptic Curve Discrete Logarithm Problem</a></li>

</ul>
</details>

**社区讨论**: tptacek 推测 Nick Sullivan 认为一个能用排行榜展示对玩具曲线发起新攻击的站点很有价值，并估计在 80 位安全强度下破解 P-256 需要八位数成本，借助 AI 也要七位数。其他评论者开玩笑说想手算完成攻击，批评站点把 2^126 的字距显示得很糟，还讨论了 BN254 的生产使用以及能否为获利而破解一把旧的 80 位 PGP 密钥。

**标签**: `#elliptic-curve-cryptography`, `#ECDLP`, `#cryptography`, `#security`, `#Hacker News`

---

<a id="item-4"></a>
## [LLM 生成界面的“坏味道”清单引发 AI 设计同质化大讨论](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

由作者 birep（Hacker News 用户名 taylorfinley）随手写就的一份 GitHub gist 登上了 Hacker News 首页，其中列举了 LLM 编程智能体生成的 UI/UX 常见反模式（即“坏味道”），获得 654 分和 274 条评论。清单条目包括“文案与标题中的上下文泄漏”，即界面不断向终端用户解释自己的后端或工具链（例如“Built with Hugo. Written from Neovim.”）。 这场讨论集中反映了一种日渐普遍的担忧：AI 编程智能体会趋同于某种通用的、统计意义上的“平均”界面风格，从而抹平整个网络在视觉与交互上的多样性。由于这类智能体正越来越多地承担前端开发工作，这份清单为开发者提供了具体的语汇，帮助他们在产品上线前发现并纠正平庸、过度装饰的输出。 作者强调这份 gist 本不打算公开发布——它只是一份快捷清单，用来在被智能体生成“垃圾”界面后直接丢给智能体看，而那句全大写的、关于电影学院教授会怎么说的吐槽也是随手写的。这些条目属于经验法则而非有研究支撑的结论，评论者还指出其中至少有一个类比（借自电影的运镜例子）并非在所有情况下都成立。

hackernews · supermatt · 12月6日 13:36 · [社区讨论](https://news.ycombinator.com/item?id=50783703)

**背景**: “坏味道”一词源自软件工程中由来已久的“代码坏味道”概念，指的是那些并非明确缺陷、却暗示着更深层设计问题的表层模式。基于 Claude Code、Cursor 或类似工具构建的 LLM 编程智能体，是从海量训练语料中学到的模式来生成界面的，因此往往倾向于复现最常见的布局与样式惯例。“同质化”描述的正是这种向最可能、最缺乏辨识度的输出漂移的现象，研究者和设计师已在 AI 生成的内容、界面乃至研究方案中记录到这一效应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb">LLM UI Smells . GitHub Gist: instantly share code, notes, and snippets.</a></li>
<li><a href="https://www.black-box.design/risks/homogenization">Homogenization — AI Risk — Design with AI</a></li>
<li><a href="https://medium.com/@nikhilkumarsingh123456/the-hidden-cost-of-ignoring-code-smells-in-frontend-8c1714995ffa">The Hidden Cost of Ignoring Code Smells in Frontend | Medium</a></li>

</ul>
</details>

**社区讨论**: 作者本人现身表示，这份 gist 登上首页让他“十分难堪”，并澄清自己从未打算把它当作公开文章。评论者大体认同这一诊断：有人认为 AI 更多是在放大而非单独造成这股趋势，并指出苹果自身长期以来的设计趋同；还有人给出了一个令人印象深刻的比喻——让智能体生成“好看且专业”的东西，得到的不过是聚类中心的那个嵌入向量，而设计师的职责是通过迭代把它推向簇的边缘。也有反对声音质疑其中的电影类比，指出镜头摇移而不跟随运动物体其实有诸多合理用途。

**标签**: `#LLM`, `#UI/UX Design`, `#AI-generated code`, `#design anti-patterns`, `#software craft`

---

<a id="item-5"></a>
## [Datasette Apps 允许用户基于数据构建沙箱化的 HTML+JS 应用](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison 演示了 Datasette Apps，这是一个新插件，可让 HTML+JavaScript 应用直接托管在 Datasette 内部，并通过沙箱机制对已挂载的数据库进行受控查询访问。在 Datasette Advent 第六天的视频中，他利用该插件针对 iNaturalist 的鹈鹕目击数据构建了一个自定义仪表盘应用。 Datasette 长期以来主要是一个面向读取的数据发布与探索工具，而这一插件将它转变为小型数据应用的轻量级托管平台，无需再搭建独立的前端技术栈。这有望让数据记者、档案管理员和研究人员更容易在发布数据集的同时交付交互式仪表盘。 该插件注册了用于创建、查看、编辑和删除应用的专门权限，以及应用访问权限管理和 CSP 设置，并且已存储应用的所有者始终可以查看、编辑、删除和管理自己的应用。对沙箱和 CSP 控制的强调，反映出在数据库查询旁边运行用户提供的 JavaScript 所面临的安全挑战。

rss · Simon Willison · 12月6日 21:40

**背景**: Datasette 是 Simon Willison 开发的开源工具，可把任意形态和规模的数据发布为交互式网站及配套 API，面向数据记者、博物馆策展人、档案管理员和地方政府等用户。它的功能通过插件生态进行扩展，可添加可视化、认证方案和输出格式等。Datasette Apps 构建在这一插件体系之上，让 Datasette 实例可以托管小型独立应用，这些应用的数据库访问由沙箱代理控制，而非直接放行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-apps">GitHub - datasette/datasette-apps: Apps that live inside ...</a></li>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/INaturalist">iNaturalist - Wikipedia</a></li>

</ul>
</details>

**标签**: `#datasette`, `#data-apps`, `#sandboxing`, `#javascript`, `#plugins`

---

<a id="item-6"></a>
## [Lessig：不要只羞辱普通 AI 使用者，却纵容他人代笔](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) ⭐️ 7.0/10

Lawrence Lessig 发表了一篇题为《Against AI-shaming》的简短论述，Simon Willison 于 2026 年 12 月 5 日引用；他主张，如果社会因普通人使用 AI 写作而羞辱他们，却不以同样标准看待把写作和演讲准备交给下属的权贵，那就是虚伪的。 这一论点把围绕 AI 辅助写作日益增长的污名化重新界定为阶级和双重标准问题，可能促使职场、学校和出版界的讨论不再一味谴责，而是转向对署名与代笔规范的一致标准。 Lessig 的观点是一个简短的规范性一致性论证，而非实证研究：他指出重要人物经常依赖他人完成写作和演讲准备，但只有相对弱势的 AI 使用者会公开遭到羞辱。

rss · Simon Willison · 12月5日 06:14

**背景**: Lawrence Lessig 是美国著名法律学者和活动家，以版权、技术政策以及 Creative Commons 等工作闻名。"AI 羞辱"（AI-shaming）近来成为一个术语，指对使用 AI 生成写作或执行任务的人进行批评或污名化，尤其是在学术界。与此同时，为政客、高管和其他公众人物代笔和撰写演讲稿是长期存在且被广泛接受的做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lawrence_Lessig">Lawrence Lessig - Wikipedia</a></li>
<li><a href="https://link.springer.com/article/10.1007/s10439-024-03582-1">AI Shaming: The Silent Stigma among Academic Writers and ...</a></li>
<li><a href="https://www.theatlantic.com/national/archive/2010/02/ghostwriters-speechwriters-and-the-state-of-our-union/35747/">Ghostwriters , Speechwriters , and the State of Our Union - The Atlantic</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#AI and writing`, `#culture`, `#authorship`, `#Lawrence Lessig`

---

<a id="item-7"></a>
## [博主破解苏黎世律所橱窗上的密码谜题](https://www.dogatekin.com/blog/zurich-cryptogram/) ⭐️ 6.0/10

一位作者在 dogatekin.com 上发文，讲述自己如何破解苏黎世一家律师事务所橱窗里展示的密码谜题，并逐步记录了整个破译过程。该文章登上 Hacker News 首页，获得约 392 分和 68 条评论。 这是一个罕见的真实案例——有人把替换密码作为谜题摆在公共场合，而由此引发的讨论说明，这种经典的手工破译技能如今也成了衡量大语言模型能否瞬间解题的参照。讨论还延伸到机器制造的完美与 AI 生成文本如何改变人们对匠心与趣味的评价。 这篇文章属于小众的增量式分享，而非技术突破，评论者还指出作者在解题过程中使用了 Claude。由于密文是一段较短的自然语言信息，字母频率、单字母词与双字母词、撇号以及重复字母模式等通用技巧已足以支撑手工破解。

hackernews · thetrustworthy · 12月6日 16:20 · [社区讨论](https://news.ycombinator.com/item?id=50785014)

**背景**: 替换密码按照固定映射把明文中的每个字母换成另一个字母，因此信息结构得以保留，但字符变得无法直接阅读；密码谜题（cryptogram）就是它的谜题化形式，通常加密一句名言或笑话。解题者一般从英文字母频率（E、T、A、O、I、N、S）、单字母词（A 和 I）以及 THE、AND 等常见短词入手，再依据字母模式补全其余部分。以现代密码学标准衡量，这类密码非常脆弱，但作为谜题依然流行，因为人类可以靠耐心和推理将其攻破。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wikihow.com/Solve-a-Cryptogram">How to Solve a Cryptogram: A Beginner's Guide - wikiHow How to Solve Cryptograms: Frequency, Patterns and Examples How to Solve a Cryptogram | Step-by-Step Guide How to Solve Cryptogram Puzzles - The Puzzle Doctor How to Solve a Cryptogram — Step by Step for Beginners How to Solve a Cryptogram — Tips, Tricks & Strategy ...</a></li>
<li><a href="https://www.geeksforgeeks.org/python/substitution-cipher/">Substitution Cipher - GeeksforGeeks</a></li>
<li><a href="https://caesarcipher.org/learn/substitution-cipher-comparison">Substitution Ciphers Explained : Caesar, Atbash, and Affine Cipher ...</a></li>

</ul>
</details>

**社区讨论**: 评论者推荐了爱伦·坡的《金甲虫》，称其是替换密码逐步入门的经典之作，还有人分享了一款游戏，玩家可在其中通过“密码本”手动为字母赋值来解密文本。不过主流情绪是怅然：多位读者感叹 ChatGPT 如今可以一次性解出这类谜题，其中一人表示自己已经无法分辨一篇写得不错的技​​术文章是花数周打磨，还是“用 Claude 五分钟生成”的。

**标签**: `#cryptography`, `#puzzles`, `#substitution-cipher`, `#hackernews`, `#llm`

---

<a id="item-8"></a>
## [Mt. Gox 崩盘 12 年后，债权人仍未完全拿到赔付](https://blog.everstrike.io/mt-gox-repayment-timeline/) ⭐️ 6.0/10

Everstrike 发布的一篇新博文梳理了 Mt. Gox 的赔付时间线，解释了为什么这家位于东京的交易所在 2014 年 2 月崩盘 12 年多之后，债权人仍未拿到全额赔偿。文章还配合讨论区中债权人的亲身经历，其中一位用户以 8 美元买入比特币，最终在 11 年后从受托人处拿到了约 10 万美元。 Mt. Gox 曾是全球最大的比特币交易所，到 2014 年初处理了全球 70% 以上的比特币交易，因此这场尚未了结的破产案至今仍是加密货币债权人在破产程序中如何被对待的标志性案例。这一漫长而迟缓的赔付过程，也为规模更大、时间更近的 FTX 破产案提供了警示性参照——债权人正密切关注自己能在多快、多完整地获得清偿。 受托人于 2024 年 7 月开始以比特币（BTC）和比特币现金（BCH）向债权人偿付，此时距该交易所停止提现并报告约 85 万枚比特币失踪已过去约十年。讨论中一条重要更正指出，债权人并非完全被锁死：多年前就可以把债权出售给纽约私募股权公司 Fortress Investment Group，价格约为面值的 10%，而这一金额最终与破产财产实际赔付的数额相当接近。

hackernews · martin_hansen · 12月6日 14:28 · [社区讨论](https://news.ycombinator.com/item?id=50784058)

**背景**: Mt. Gox 于 2010 年上线，到 2014 年初已承担全球大部分比特币交易，随后在 2014 年 2 月突然停止运营，并曝出数十万枚比特币丢失或被盗。该案从日本破产程序转入民事再生（minji saisei）程序——这是日本的一种破产重整制度，目的是重整债务人事务并向债权人分配资产，而非直接将公司清算。由于破产财产持有大量比特币，而这些比特币在多年诉讼期间大幅升值，最终赔付金额远超债权人最初的预期——但前提是债权人坚持走完了整个流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mt._Gox">Mt. Gox - Wikipedia</a></li>
<li><a href="https://blockchainreporter.net/mt-gox-history/">Mt. Gox History: Hack, Collapse, Repayment Timeline 2026</a></li>
<li><a href="https://www.investopedia.com/terms/m/mt-gox.asp">Mt. Gox Explained: History, 2014 Collapse, and Current Status</a></li>

</ul>
</details>

**社区讨论**: 评论者交流了各自的亲身经历：一位用户说自己以 8 美元买入比特币、在 11 美元时卖出一半，后来拿到 10 万美元赔付；另一位则表示，索赔网站把一张明明很清晰的驾照照片判定为无法辨认，于是他干脆放弃了整个流程。还有一条关键更正是针对文章所称“法律债权无法交易”的说法，指出 Fortress Investment Group 多年前就以约 10% 的价值收购了债权；另有人对比特币价格大涨后赔付仍未完成表示惊讶。

**标签**: `#Mt. Gox`, `#Bitcoin`, `#cryptocurrency`, `#bankruptcy`, `#creditor repayment`

---

<a id="item-9"></a>
## [Simon Willison 演示 Datasette Agent：面向 SQLite 数据分析的 AI 助手](https://simonwillison.net/2026/Dec/5/datasette-agent/) ⭐️ 6.0/10

作为 Datasette Advent 日历的第 5 天内容，Simon Willison 发布了一段 Datasette Agent 的视频演示，这个 AI 助手可以在由 SQLite 支撑的 Datasette 实例中探索、查询数据并生成图表。演示重点展示了它与 Datasette Charts 的集成，包括让智能体为图表添加注释，以解释可视化数据中出现的断档。 它展示了一种“智能体 + 可视化”的工作流：自然语言既能生成图表，也能解释图表中的异常，从而降低了非 SQL 用户探查数据集的门槛。对 Datasette/SQLite 生态而言，这意味着 AI 辅助正被直接嵌入现有的数据探索工具，而不是存在于独立的聊天产品中。 该演示录制于 agent.datasette.io 预览实例，要求使用 GitHub 登录，但目的仅是防止滥用。Datasette Agent 基于 LLM 构建，支持数百种具备工具调用能力的模型，从 OpenAI、Anthropic 和 Google Gemini 到可本地运行的开源权重模型；而 Datasette Charts 能为任意表、视图或 SQL 查询推荐图表。

rss · Simon Willison · 12月5日 23:57

**背景**: Datasette 是 Simon Willison 开发的开源 Python 工具，用于探索和发布数据，通常把 SQLite 数据库以可浏览、可查询的网页形式提供，并附带 JSON API。Datasette Charts 是一个插件，会在表、视图和 SQL 查询结果页面顶部添加“推荐图表”面板；Datasette Agent 则是配套插件，在其上叠加一个由 LLM 驱动的智能体，让用户用自然语言提问而无需手写 SQL。Datasette Advent 日历是贯穿十二月的每日演示与文章系列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/blog/2026/datasette-agent/">Datasette Agent, an extensible AI assistant for Datasette</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://charts.datasette.io/">Datasette Charts: charts for any Datasette table, view or SQL ...</a></li>

</ul>
</details>

**标签**: `#datasette`, `#sqlite`, `#ai-assistant`, `#data-analysis`, `#llm-tools`

---