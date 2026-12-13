---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 23 条内容中筛选出 11 条重要资讯。

---

1. [OpenAI 发布 Lean 证明，声称解决 abc 猜想与扩展黎曼假设](#item-1) ⭐️ 10.0/10
2. [Casey Handmer 利用 GPU 图像匹配在阿尔茨海默病论文中发现重复使用图片](#item-2) ⭐️ 8.0/10
3. [MediaTek Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 并恢复 SAE 密钥](#item-3) ⭐️ 8.0/10
4. [Home Assistant 紧急发布 2026.12.2 安全更新，修复 orjson 漏洞](#item-4) ⭐️ 8.0/10
5. [OpenAI 发布 GPT-6.3 Astra，使用额度提升至三倍](#item-5) ⭐️ 8.0/10
6. [Trail of Bits 披露 orjson 存在未修复的严重漏洞](#item-6) ⭐️ 8.0/10
7. [Microsoft Edge 简化 PWA 安装，再引 Apple 安装 API 争议](#item-7) ⭐️ 7.0/10
8. [TableTop-Beamer 为实体桌游叠加投影映射效果](#item-8) ⭐️ 7.0/10
9. [Zinc：直接在 FPGA 上执行 OCaml 字节码的 CPU](#item-9) ⭐️ 7.0/10
10. [Datasette 通过新 AT Protocol 认证插件支持“用 Bluesky 登录”](#item-10) ⭐️ 6.0/10
11. [datasette-graphql 3.2a0 新增 Datasette Agent 集成，可用 AI 辅助编写 GraphQL 查询](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 Lean 证明，声称解决 abc 猜想与扩展黎曼假设](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 的数学仓库发布了一篇标注日期为 2026 年 12 月 11 日的预印本，声称给出了 abc 猜想、Vojta 猜想、Schanuel 猜想和扩展黎曼假设的 Lean 形式化证明。该仓库将这些结果呈现为可机器检验的形式化证明，而不仅仅是非形式化论证。 如果这些证明成立，它们将解决数论中若干长期未决的问题，并成为 AI 辅助形式化数学的一项重要展示。这些主张尤其重要，因为 abc 猜想可推出许多其他丢番图结果，而扩展黎曼假设则推广了经典黎曼假设。 评论者称，完整的 Lean 开发约 10 万行代码——其中 abc 猜想约 2.7 万行、超越性部分约 7 万行——不包括 mathlib。据报道，abc 猜想的形式化已成功编译，但截至 2026 年 12 月，这些结果尚未得到数学界的验证或同行评审；评论者还指出，扩展黎曼假设的证明似乎独立于 Levent Alpöge 早先的 GRH 证明。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: Lean 是一个开源证明助手和函数式编程语言，其证明由一个小型内核检验，因此成功编译可强有力地说明形式化证明相对于其陈述假设是正确的。abc 猜想由 Oesterlé 和 Masser 于 1985 年提出，涉及满足 a+b=c 的互素整数三元组，断言它们不同素因子之积通常不能远小于 c；该猜想可推出许多著名数论结果。扩展黎曼假设将经典黎曼假设从经典 zeta 函数推广到数域的 Dedekind zeta 函数，其证明将对素数分布和算术产生广泛影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant)</a></li>

</ul>
</details>

**社区讨论**: 讨论中既有惊叹也有技术审视：评论者称这是“活着的时代”，并强调三周内出现了两个不同的黎曼假设证明。也有人批评 Levent Alpöge 预先宣布解决结果却未发布成果，认为这招致了竞争实验室的抢先竞赛。技术性评论则聚焦于约 10 万行的 Lean 开发，以及所声称的数论与张量欧几里得几何之间的联系。

**标签**: `#mathematics`, `#formal-verification`, `#Lean`, `#abc-conjecture`, `#Riemann-Hypothesis`, `#AI-for-math`

---

<a id="item-2"></a>
## [Casey Handmer 利用 GPU 图像匹配在阿尔茨海默病论文中发现重复使用图片](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 发表了一篇调查文章，介绍他如何用 GPU 将某位研究者论文中的每一个图像区域与该作者其他论文中的图像区域逐一比对，在不同出版物之间寻找相同的像素，同时允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。文章称在阿尔茨海默病研究论文中发现了重复使用的图片，并在 Hacker News 上引发了关于科研诚信的大规模讨论（474 分、219 条评论）。 图片重复是伪造或篡改图表最常见的特征之一，因此在作者层面实现自动化检测，有可能把过去缓慢的人工取证变成期刊、资助机构和学术打假者可常规执行的筛查步骤。由于阿尔茨海默病研究涉及巨大的临床与资金利益，复用图片的证据会直接加剧公众对哪些研究结果可信的争论。 该方法是一种穷举式的区域对区域比对，显式容忍常见的图像篡改手法，这使它能够抵御图表被伪装的常规手段，但计算量也大到必须借助 GPU 加速。评论者指出了进一步推广的实际障碍，例如被撤稿的论文往往丢失了图片文件，而许多 NIH 作者手稿从一开始就没有附带图像。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 科学图像取证主要寻找重复出现的图块、拼接的条带或重复的背景纹理，这些迹象表明某张图表是用复用素材拼凑而成，而非由所描述的实验产生。相关技术包括感知哈希（perceptual hashing），它为视觉上相似的图像生成相近的指纹，以及 imageTwin、Argos 等专门工具，用于标记单篇论文内部和跨论文的异常。阿尔茨海默病领域尤其敏感，因为长期存在“淀粉样蛋白级联假说”，即认为淀粉样蛋白 β 肽的积累是驱动疾病的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Amyloid_beta">Amyloid beta - Wikipedia</a></li>
<li><a href="https://neurotorium.org/slidedeck/neurobiology-and-aetiology/slide/16-ad-neurobiology-aetiology/">Amyloid cascade hypothesis - Neurotorium</a></li>

</ul>
</details>

**社区讨论**: 一位自称 h-index 为 35 的阿尔茨海默病研究者反驳了 Hacker News 上常见的说法——即少数造假论文把整个领域带上了徒劳的“淀粉样蛋白之路”，他认为淀粉样蛋白的作用是医学中被重复验证最多的发现之一。其他评论者则期待 AI 有朝一日能系统性地审查全部文献，但也承认这会伤害一些人的职业生涯；有人质疑如今是否可以不受作者限制地进行全库图像两两比对；还有读者遗憾地表示，AI 代笔的文风让这篇文章读起来很吃力。

**标签**: `#research-integrity`, `#alzheimers`, `#image-forensics`, `#scientific-fraud`, `#machine-learning`

---

<a id="item-3"></a>
## [MediaTek Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 并恢复 SAE 密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

oss-security 邮件列表上的一份安全披露详细介绍了 MediaTek 专有 mt_wifi 接入点驱动中的多个漏洞，包括 WPA2/WPA3 认证绕过、WPA3 SAE 密钥恢复以及预认证拒绝服务。报告称该驱动随 GL.iNet、ASUS、Xiaomi、TP-Link、Cudy 等厂商路由器的原厂固件一起发布。 MediaTek 的 Wi-Fi 芯片和参考设计被大量消费级路由器采用，因此这些漏洞可能影响许多依赖 WPA2 或 WPA3 保护的家庭和小型企业网络。认证绕过或 SAE 密钥恢复可能让攻击者加入受保护的网络或恢复 Wi-Fi 凭据，而预认证拒绝服务则可在没有有效凭据的情况下使接入点离线。 受影响的 mt_wifi 组件是闭源厂商驱动，而非上游 Linux 内核的一部分，因此修复取决于路由器厂商为各型号发布更新固件。该披露还说明，即使同一硬件在 OpenWrt 支持的设备中很流行，专有 AP 协议栈中的 Wi-Fi 安全漏洞仍可能避开开源审计。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 和 WPA3 是 Wi-Fi 安全标准；WPA3 使用 SAE（Simultaneous Authentication of Equals，对等实体同时认证），这是一种基于密码的握手协议，旨在抵御离线字典攻击。接入点驱动是路由器中由厂商提供的软件，负责实现 Wi-Fi 认证、密钥交换和数据路径。MediaTek 的 mt_wifi 是一款专有 AP 驱动，出现在许多路由器品牌的原厂固件中，因此即使用户没有运行开源 Wi-Fi 协议栈，相关漏洞也可能影响其设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_ wifi AP driver ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Simultaneous_Authentication_of_Equals">Simultaneous Authentication of Equals - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者称此次披露“很残酷”，并强调 MediaTek 在路由器（包括 OpenWrt 支持的硬件）中的普遍存在。一些人将其与多年前即使在 WPS 关闭时仍可奏效的 WPS 绕过相提并论，也有人提到 Broadcom Wi-Fi 协议栈中类似且未分配 CVE 的未认证漏洞；还有人分享了自己遇到路由器服务暴露和默认防火墙规则问题的经历。

**标签**: `#security`, `#wireless`, `#wpa3`, `#mediatek`, `#vulnerability-disclosure`

---

<a id="item-4"></a>
## [Home Assistant 紧急发布 2026.12.2 安全更新，修复 orjson 漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

2026 年 12 月 11 日，Home Assistant 发布了计划外的 2026.12.2 安全版本，用于修复来自 Python JSON 库 orjson 的严重漏洞——Trail of Bits 在前一天（12 月 10 日）刚刚披露该漏洞尚未被修补。安全公告同时把用户引向 Trail of Bits 的分析文章以及 LWN 的相关报道作为漏洞信息来源。 orjson 的使用范围远远超出 Home Assistant，因此其中未修补的严重漏洞会波及大量 Python 服务和 Web 后端，而不仅仅是智能家居部署。对庞大的 Home Assistant 用户群而言，这意味着必须尽快升级，以封堵可能导致任意代码执行的暴露面。 根据 Trail of Bits 的说法，orjson 的这些漏洞在序列化不受信任的数据时可能导致任意代码执行，还可能引发 JSON 缓存投毒；该机构同时公布了漏洞利用细节以及受影响项目的迁移方案。Home Assistant 的修复是在 2026.12 版本线之上的一个修订版本，因此该分支上的用户需要专门升级到 2026.12.2。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: Home Assistant 是一个免费的开源家庭自动化平台，充当智能家居的中央控制器，把成千上万的设备和云服务整合进一个中枢。orjson 是一个快速且行为正确的 Python JSON 库，用 Rust 编写，可原生序列化 dataclass、datetime、numpy 和 UUID 对象，正因如此它被大量 Python 应用和服务所采用。Trail of Bits 是一家知名的安全研究机构，它对未修补漏洞的披露会促使下游项目自行发布缓解措施——Home Assistant 此次正是这么做的。

**社区讨论**: 评论者总体对升级流程评价正面，有人称 Home Assistant 是“我见过的最容易升级的软件”，因为只需一键即可完成备份与升级，并附带发布说明链接。也有人表示自己本来就只通过 WireGuard 暴露实例，因此基本未受影响；还有评论者借机提出疑问：在 AI 辅助工具让拼装自建模块变得更容易的今天，这样一个“穿风衣的一百万件事”式的庞杂平台是否还有存在的必要。

**标签**: `#security`, `#vulnerabilities`, `#home-assistant`, `#orjson`, `#open-source`

---

<a id="item-5"></a>
## [OpenAI 发布 GPT-6.3 Astra，使用额度提升至三倍](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI 发布了 GPT-6.3 Astra，这很可能是其 2026 年的最后一款旗舰模型；官方称其在 Terminal-Bench 4.1 上同时超过 Gemini 4 Neon 和 Claude Fable 5.2，而每个任务的成本仅为 Fable 5.2 的约十分之一。与此同时，OpenAI 将 ChatGPT Plus、Pro 和 Business 订阅用户的使用额度相对 GPT-6.2 Astra 提升至三倍，并把 API 标准模式和快速模式的响应速度提升了 25%。 前沿水平的基准成绩叠加显著更低的单任务成本，改变了智能体类工作负载的经济账——在这类场景中，输出 token 的消耗才是真实账单的主要来源。三倍额度提升和 25% 的提速也让更多个人开发者和小团队能够用上顶级模型，从而加剧了 Anthropic 和谷歌在前沿模型竞赛中的压力。 Artificial Analysis 仍将 Claude Fable 5.2 Max 排在 GPT-6.3 Astra Max 前面约一分，但指出 Fable 5.2 为取得这一分领先，每个任务要多消耗约 23 万个输出 token，而 Astra 相比 GPT-6.2 提升两分仅多花约 4000 个输出 token。Astra 还支持音频输入、基于工具的视频理解模式（客户端需按请求返回 base64 帧图像和 WAV 音频数据），以及实验性的持久推理模式——可传入如“24h”的截止时间，让模型围绕长期目标持续工作。

rss · Simon Willison · 12月11日 22:30

**背景**: Terminal-Bench 4.1 是一项衡量 AI 智能体能否操作真实终端、完成软件工程、系统管理与数据处理任务的基准，因此常被视为智能体编程能力的实用参照。Artificial Analysis 是一家独立评测机构，按智能水平、速度和价格对模型进行排名，由于它自行测试而非依赖厂商自报数据，其结论被广泛引用。由于智能体任务会产生大量连续的工具调用，输出 token 的消耗——也就是完成单个任务的成本——对买家而言往往比名义上的每 token 单价更重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models ... | Artificial Analysis</a></li>
<li><a href="https://aicostboard.com/blog/posts/how-to-compare-llm-prices-2026">How to Compare LLM Prices in 2026: Practical Guide | AI Cost Board</a></li>

</ul>
</details>

**标签**: `#openai`, `#llm`, `#benchmarks`, `#model-release`, `#ai-industry`

---

<a id="item-6"></a>
## [Trail of Bits 披露 orjson 存在未修复的严重漏洞](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

2026 年 12 月 10 日，Trail of Bits 与 OpenAI 在维护者三个多月未回应、且始终没有发布修复版本的情况下，公开了针对广泛使用的 Python JSON 库 orjson 的五个 CVE。研究人员同时公布了可利用的漏洞利用代码，证明可实现任意代码执行和 JSON 缓存投毒，并建议用户移除 orjson 或迁移到他们新推出的直接替代分支 meteorjson。 orjson 是 PyPI 上排名第 155 位的热门包，月下载量约 2.27 亿至 2.38 亿次，约有 1.7 万个软件包依赖它，其中包括 vLLM、AutoGPT、Streamlit 和 DSPy，因此这些缺陷会沿着供应链静默传播。由于 orjson 的典型用途恰恰是解析不可信来源的 JSON，任何这样做的应用或下游库都可能面临远程代码执行风险，而官方目前没有提供修复版本。 此次披露涵盖两类缺陷：可导致代码执行的内存安全问题，以及能让攻击者篡改应用从解析结果中读到的内容的 JSON 缓存投毒漏洞；Trail of Bits 和 OpenAI 在测试中均成功实现了代码执行。官方推荐的替代品 meteorjson 是一个直接替换分支，保持 orjson 3.13.0 的 API 稳定性承诺，但维护窗口仅承诺到 2027 年 5 月 31 日；研究人员还建议改用 pydantic_core 或 Python 内置的 json 模块。

rss · Simon Willison · 12月11日 08:30

**背景**: orjson 是一个高性能的 Python JSON 解析与序列化库，其核心用 Rust 编写，因此比标准库的 json 模块快得多，也成为需要处理 dataclasses、日期时间和 numpy 类型的性能敏感项目的默认选择。在现代 Python 项目中，这类库通常是被间接引入的，团队甚至可能不知道自己依赖了它。这类供应链风险之所以重要，是因为依赖树深处一个未修复的依赖就可能危及上层所有应用的安全；而当包的维护者拒绝或无力发布补丁时，用户只剩下移除或迁移两条路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://github.com/trailofbits/meteorjson">GitHub - trailofbits/ meteorjson : Efficient JSON parsing library · GitHub</a></li>
<li><a href="https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html">Python Library With 238 Million Monthly Downloads Has Unpatched...</a></li>

</ul>
</details>

**标签**: `#security`, `#python`, `#json`, `#open-source`, `#supply-chain`

---

<a id="item-7"></a>
## [Microsoft Edge 简化 PWA 安装，再引 Apple 安装 API 争议](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

Microsoft Edge 开发者博客发布了题为“Installing PWA just became way easier”的文章，介绍了一种更简化的渐进式 Web 应用（PWA）安装体验，并附带了演示链接。该公告的重点是降低用户从浏览器安装 Web 应用的阻力。 PWA 安装是原生应用商店的重要替代方式，因此简化安装可以降低 Web 应用的使用门槛，并增强 Web 应用生态。但由于 Apple 在 iOS 上控制 WebKit 且一直抵制安装相关 API，这项改进主要惠及 Chromium 用户，也凸显了浏览器引擎碎片化问题。 一位 Hacker News 评论者指出，文中链接的演示站点 yap.town 实际上并未实现 Microsoft 所讨论的功能，其 HTML 中包含一条注释，提到 `<install>` 元素 Origin Trial 已于 2026-10-05 到期。现有的 `beforeinstallprompt` 安装提示支持仅限于 Chromium 系浏览器，而 iOS 上所有浏览器都必须使用 WebKit，因此 Edge 无法在该平台提供相同的安装流程。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**背景**: 渐进式 Web 应用（PWA）是一种可以安装到设备上、并像原生应用一样启动的 Web 应用，通常拥有独立图标和独立窗口。浏览器通常会提供安装提示，而 `beforeinstallprompt` 事件允许网站自定义提示出现的时间和方式。在 iOS 上，Apple 要求所有浏览器使用其 WebKit 引擎，而 WebKit 并未实现相同的安装 API，批评者将此与应用商店收入动机联系起来。Microsoft Edge 基于 Chromium，因此能更直接地采用 Chromium 的 Web 平台特性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Progressive_web_app">Progressive web app - Wikipedia</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable">Making PWAs installable - Progressive web apps | MDN</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps">Progressive web apps | MDN</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者表现出兴趣但也持怀疑态度：有人主张 Apple 永远不会实现该安装 API，并因应用商店收入而关闭了 WebKit 标准立场议题；另有人指出文中链接的演示并未真正实现该功能。还有人讨论了 PWA 在 GrapheneOS 上的隐私优势，以及 Web 应用如何避免原生应用要求的侵入性权限。

**标签**: `#PWA`, `#web-platform`, `#Microsoft Edge`, `#Apple/WebKit`, `#browser standards`

---

<a id="item-8"></a>
## [TableTop-Beamer 为实体桌游叠加投影映射效果](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

开发者 McFredward 开源了 TableTop-Beamer，这是一套由投影仪与摄像头组成的 DIY 装置，可在实体桌游桌面上叠加富有氛围感的投影映射效果。系统通过摄像头实时识别棋盘与棋子，再把光影与动画特效投射到桌面之上。 它在微型投影仪价格低廉、亮度足够的当下，重新拾起了“摄像头参与识别、投影反馈到桌面”这一旧设想，并在 Hacker News 上获得 326 分、62 条评论。讨论显示，这类方案真正的价值或许不在于炫目的特效，而在于降低复杂桌游的学习门槛、引导新手玩家。 该项目属于硬件与人机交互（HCI）原型，而非成品：它依赖固定安装的投影仪与摄像头、两者的标定，以及识别实体棋盘状态的计算机视觉算法。评论指出，同样的架构与 DynamicLand/Realtalk、Tilt Five 一脉相承，而投影仪变得更亮、更便宜，正是它如今可行的关键。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**背景**: 投影映射（projection mapping）是一种把投影画面精准对齐到实体表面、让光影仿佛属于该物体的技术。DynamicLand 是 Bret Victor 受 Alan Kay 思想启发所做的房间级系统，用投影仪和摄像头让普通纸张与物品变得可交互，并坚持“所有运行中的代码都必须物理打印、可见”这一原则。Tilt Five 走的是另一条路：玩家佩戴 AR 眼镜，光线投射到回反射材质的桌面板上；它在技术上能跑通，却始终未能打开大众市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dynamicland.org/">Dynamicland front shelf | Incubating a humane dynamic medium.</a></li>
<li><a href="https://news.ycombinator.com/item?id=15962730">Dynamicland | Hacker News</a></li>
<li><a href="https://static1.squarespace.com/static/64b8c45c454cd567e2d390d1/t/65f90fa646dd925dca542d87/1710821287909/FEATURE-TILT+FIVE.pdf">Tilt Five Hands-On: Impressive Consumer</a></li>

</ul>
</details>

**社区讨论**: 评论者把它的技术脉络直接追溯到 DynamicLand/Realtalk 与 Tilt Five，认为这种方式作为编程环境效果平平，但作为游戏环境颇有潜力。最激烈的争论集中在文化层面：有人认为高制作水准的视觉会侵蚀“想象力剧场”，并让游戏主持人背负数小时的素材准备负担，甚至催生了收费的职业主持人；另一些人则认为，只要能帮新手跨过规则学习这道坎，这类辅助手段就值得。

**标签**: `#projection-mapping`, `#board-games`, `#HCI`, `#computer-vision`, `#DIY-hardware`

---

<a id="item-9"></a>
## [Zinc：直接在 FPGA 上执行 OCaml 字节码的 CPU](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

一个名为 Zinc 的项目在 Nexys A7 开发板上实现了一颗 FPGA CPU，可以直接执行 OCaml 字节码，而不是在 Microblaze 之类的软核上以软件方式解释字节码。主机负责加载工作：它读取字节码可执行文件，用主机自身的 Marshal 反序列化初始全局数据，再重新按 32 位块布局写入硬件。 它具体地证明了 OCaml 字节码指令集足够简单规整，可以直接用硬件实现，这为把语言运行时当作系统最底层（而不是其下的 C 工具链和操作系统）提供了可能。对语言与系统研究者而言，这是迈向硬件级自举和更小可信计算基的一小步，但很实在。 由于字节码与字长无关，该设计把所需内存减少了一半，可以轻松装进板上的 32 位块 RAM。代价是主机仍要承担部分工作：程序运行前必须先由主机对全局数据进行 Marshal 序列化并重新布局。

hackernews · UncleOxidant · 12月12日 21:13 · [社区讨论](https://news.ycombinator.com/item?id=50869674)

**背景**: OCaml 的字节码编译器 ocamlc 生成的是一种可移植的可执行文件，运行在名为 ZINC 的抽象机上——这是一个用 C 编写的、基于栈和累加器的字节码解释器，项目之名正来源于此。FPGA 是逻辑可由软件配置的可重构芯片，因此可以自行设计一颗处理器，而不只是运行现成的处理器。硬件级自举指的是从机器本身开始逐层构建工具链，使系统的信任根落在硬件和一个极小的语言运行时上，而非一个庞大的既有 C 编译器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://www.janestreet.com/tech-talks/ocaml-all-the-way-down/">OCaml All The Way Down :: Jane Street</a></li>
<li><a href="https://en.wikipedia.org/wiki/Bootstrapping">Bootstrapping - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者把这件工作放进了一条更长的技术脉络中：有人提到自己曾尝试用极简的 Haskell 或 OCaml/ZINC 作为 GCC 的自举语言，以替代基于 Scheme 的自举方案，并希望这一过程能从硬件层开始，成为真正的信任根。其他人则回忆起更早的类似实践——大约十年前在 FPGA 上实现的 Prolog Warren 抽象机、早期对 .NET IL 硬件机器的设想，以及对 JavaStation 的怀旧。

**标签**: `#FPGA`, `#OCaml`, `#bytecode`, `#compilers`, `#systems-research`

---

<a id="item-10"></a>
## [Datasette 通过新 AT Protocol 认证插件支持“用 Bluesky 登录”](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison 发布了新插件 datasette-auth-atproto，可为 Datasette 实例添加“用 Bluesky 登录”能力，也支持任意其他 AT Protocol 身份。他在 Advent 第 12 天的视频中介绍了该插件，并顺带讲解了 Datasette 的认证与权限模型。 由于安装后即可直接使用、无需在第三方服务上注册 OAuth 应用，该插件大幅降低了为 Datasette 实例加登录保护的门槛。它也展示了去中心化 AT Protocol 身份在社交网络之外的实际用途：用户可以用自己已拥有的身份登录，而不必在他人服务上另开新账号。 与 datasette-auth-github 不同，该 AT Protocol 插件无需事先在外部服务上配置 OAuth 提供方。登录后的访问控制沿用 Datasette 既有的权限体系：在 datasette.yaml 中用 "allow" 块描述哪些 actor 可以执行哪些操作，并可细化为两级层级，例如针对某张表的 insert-row 权限。

rss · Simon Willison · 12月12日 23:54

**背景**: Datasette 是 Simon Willison 开发的开源工具，可将 SQLite 数据库以交互式网站和 API 的形式浏览与发布；一旦实例中包含私有数据，就需要一层认证机制。AT Protocol（atproto）是 Bluesky 背后的开放去中心化发布协议，每个用户拥有一个 handle 以及锚定在个人数据服务器（PDS）上的自认证身份。此前为 Datasette 添加登录通常要安装 datasette-auth-github 之类的插件，并先向该服务商注册 OAuth 应用。Datasette 的权限模型把认证（你是谁，以 actor 表示）与授权（该 actor 可对数据库、表或行执行哪些操作）分开处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://atproto.blue/en/latest/atproto_client/auth.html">Auth - The AT Protocol SDK</a></li>
<li><a href="https://www.npmjs.com/package/@atproto/oauth-client">atproto /oauth-client - npm</a></li>
<li><a href="https://github.com/vineyardbovines/better-auth-atproto">GitHub - vineyardbovines/better- auth - atproto : atproto oauth plugin ...</a></li>

</ul>
</details>

**标签**: `#datasette`, `#authentication`, `#at-protocol`, `#bluesky`, `#oauth`

---

<a id="item-11"></a>
## [datasette-graphql 3.2a0 新增 Datasette Agent 集成，可用 AI 辅助编写 GraphQL 查询](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) ⭐️ 6.0/10

Simon Willison 发布了 datasette-graphql 3.2a0，这是该插件的 alpha 版本，新增了与 Datasette Agent 的可选集成：当两者同时安装时，AI 助手会获得帮助编写和测试 GraphQL 查询的工具，并可直接针对 SQLite 中的数据执行。他在“降临节日历第 11 天”的视频中演示了这一工作流，其中一个案例展示了模型如何绕开一份被误做反规范化的鹈鹕（pelican）数据集。 这展示了一种把强类型查询语言与 AI 助手结合起来的实用模式：助手不再只是生成 SQL，而是可以起草 GraphQL 查询并针对实时 schema 进行验证，从而减少不熟悉 GraphQL 语法的用户的试错成本。其意义主要面向 Datasette 社区，以及正在探索基于 SQLite 的 AI 辅助查询构建的开发者。 该集成是可选项：必须把 datasette-graphql 与 Datasette Agent 一起安装，才会暴露这些新工具；而且 3.2a0 属于 alpha 版本，并非稳定版。该功能通过插件 GitHub 仓库中的第 110 号拉取请求（#110）合入。

rss · Simon Willison · 12月11日 23:52

**背景**: Datasette 是 Simon Willison 开发的开源工具，用于把 SQLite 数据库以 Web API 和可交互网站的形式进行浏览与发布。datasette-graphql 插件会自动在这些 SQLite 表之上暴露一个 GraphQL 端点，使客户端可以只请求所需的字段，而不必调用 REST 风格的表格端点。Datasette Agent 于 2026 年 5 月发布，是一个可扩展的 AI 助手插件，能够针对 Datasette 实例编写并执行 SQL；本次发布把它的工具集扩展到了 GraphQL。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/plugins/datasette-graphql">datasette - graphql - a plugin for Datasette</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>

</ul>
</details>

**标签**: `#datasette`, `#graphql`, `#sqlite`, `#ai-assisted-development`, `#developer-tools`

---