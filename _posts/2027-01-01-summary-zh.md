---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 34 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude 遥测被指经伪装子域向 Sift 发送明文聊天标题](#item-tech-news-2) ⭐️ 8.0/10
3. [报告称 ChatGPT/Codex 桌面版关闭隐私开关仍上传代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 据称采用 1.8 万亿参数循环 Transformer](#item-tech-news-4) ⭐️ 8.0/10
5. [Brendan Gregg 谈 LLM 智能体的性能提示词](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel 将真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 个网站植入 DarkSword 等 iPhone 攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [用《道德迷宫》理解大科技公司](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了名为 River-1-Base 的开放权重基座模型，标题中给出的参数量为 2.66T。Hacker News 讨论中引述的发布说明称，完整权重已放在 Hugging Face 上，采用宽松许可，仅要求下游模型在名称中保留“River”。目前没有可供核对的基准测试结果、架构参数或对 2.66T 规模的独立确认。River AI 的 CEO 在讨论串中表示愿意回答问题。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 是一个预训练基础模型（base checkpoint），并非指令微调或对话模型，因此评估时需使用原始文档或代码补全提示。按 River 的发布说明，它采用稀疏架构：总参数为 2.66 万亿，但每个 token 仅激活 528 亿参数，并原生支持 100 万 token 上下文；权重以 River Open Model License 在 Hugging Face 提供。

**「对下游使用者的具体影响」** 计划基于该权重发布衍生模型的团队需要注意命名限制：社区评论引述的发布说明称，许可仅要求下游模型名称中保留“River”，也就是说改名发布的模型需要额外处理这一合规要求。技术上，官方页面称 River-1-Base 是每 token 仅激活 52.8B 参数（50 倍稀疏）并支持原生 100 万 token 上下文的稀疏模型，因此自托管方的每 token 推理计算量应按活跃参数而非 2.66T 总量来估算。

**「社区讨论」** 评论者 simonw 询问这是否是当前最大的开放权重模型，称没有见过接近 2.66T 的同类模型，并指出闭源模型的参数量并未公开。nxtfari 则称赞保留“River”名称的条款，认为可以避免下游模型改换品牌发布带来的不适感；另有评论者追问引文中提到的“SI 尴尬”所指何事。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#model scale`

---

<a id="item-tech-news-2"></a>
### [Claude 遥测被指经伪装子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一名研究者通过 GitHub 报告和本地缓存记录指控，Claude Desktop 经由伪装成 anthropic.com 子域的 s-cdn.anthropic.com，将明文私人对话标题、具体聊天 URL、账户 ID 与详细硬件指纹发送给第三方反欺诈服务 Sift；该证据来自单一研究者的自述，尚未独立复现。与此同时，Anthropic 已更新支持页面，承认无意间向 Sift 发送了聊天、项目和 Artifacts 标题，并在部分情况下共享移动设备位置数据，称这些数据本不应发送，正在修复并与 Sift 合作删除。官方列出的受影响范围包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）及 Claude Code，Claude API 等入口未涉及，移动端用户需升级至 1.260709 或更高版本。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（原 Sift Science）是第三方反欺诈服务商，通常接收设备与账户信号，帮助客户判断账户或交易风险。此次争议的关键在于，相关信号据称由 Claude Desktop 通过 \`s-cdn.anthropic.com\` 这一 anthropic.com 子域在后台发送，研究者称其中包含聊天标题、硬件指纹和具体聊天 URL。

**「修复与应对」** 对于使用 Claude 网页版、桌面版或 Claude Code 的用户，据 Tom&\#x27;s Hardware 报道，这条通往反欺诈供应商 Sift 的遥测通道对企业客户同样没有例外，因此包含个人健康查询等敏感内容的对话标题可能已被第三方接收，相关团队和个人需要据此评估历史对话与合规记录的风险。Anthropic 支持页面则说明移动端用户需升级到 1.260709 或更高版本以配合修复，但目前的证据仍来自单一研究者对 macOS 本地缓存的自述分析，尚未见独立复现。

**「社区讨论」** 评论者普遍批评明文发送私人对话标题，其中一人称自己的个人健康查询标题也出现在本地缓存记录中。一名自称曾在 Sift 任职的用户说明，Sift 的付费客户会设定欺诈标记阈值，达到阈值后可能触发额外身份验证，但他明确表示不为争议任何一方辩护；另有评论认为，只要存在遥测就应假定所有数据都会被收集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#Claude`, `#security`, `#tracking`

---

<a id="item-tech-news-3"></a>
### [报告称 ChatGPT/Codex 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份 12 月 31 日发布的报告称，ChatGPT/Codex 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库改动，单次最多 1 MiB。报告作者通过反编译和虚拟机抓包指出，在 macOS 版 26.1218.102019 上仅发送一句“hi”也会触发名为 codex\_turn\_diff\_event 的上传，内容包含未提交改动及未被 .gitignore 排除的文件，且不做文件名过滤或敏感信息脱敏。被引用的 Tibo 回应称，Codex 服务端会执行训练退出设置，并已确认此处得到遵守，同时承认 6 月曾发布一个会导致 Codex 应用在回合后发送本地代码改动的缺陷；可见回应片段未说明该缺陷是否已修复或影响哪些版本。报告作者建议敏感仓库改用命令行版。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景：从 GitHub issue 到 OpenAI 回应」** 这起争议源自 openai/codex 仓库的第 71902 号 issue：报告者称，在本地关闭分析功能、并在 ChatGPT 账号中关闭“为所有人改进模型”后，Codex 仍会把已修改或未跟踪文件的原始 diff 内容发送到分析服务。Mooth 的报告则通过反编译与虚拟机抓包把上传行为定位到事件名 codex\_turn\_diff\_event，称其上传未提交改动及未被 .gitignore 排除的文件、不做敏感信息过滤，并称在 macOS 版 26.1218.102019 上只发送一句“hi”也会触发，单次上限 1 MiB。OpenAI 的 Tibo Sottiaux 在回应中承认这是 6 月随 Codex 应用发布的 bug 导致的回合结束后发送本地代码改动，同时强调训练退出设置在服务端执行、与此无关。

**「对开发者的影响」** 开发者若在仓库中留有未被 .gitignore 排除的 .env.local 等密钥文件，在这类桌面上传行为下，这些文件可能随代码改动一并离开本机；报告作者因此建议敏感仓库使用命令行版。回应只确认服务端训练退出设置得到遵守，并未否认代码改动上传本身，所以“训练关闭”不能直接等同于“本地代码不会上传”。

**「社区讨论」** 有评论者以此次事件和此前的 Claude 问题为例，追问为何类似上传问题似乎集中在桌面应用而非 CLI 代理，并质疑 CLI 是否只是尚未被发现。另有评论者特别指出，未被 .gitignore 排除的 .env.local 等文件也会在无文件名过滤或脱敏的情况下上传，认为这一细节尤其严重；这些是社区观点，并非独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#OpenAI Codex`, `#security incident`, `#AI coding agents`, `#data upload`

---

<a id="item-tech-news-4"></a>
### [Grok 5 据称采用 1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Hacker News 上关于 Grok 5 的讨论引述一篇博文称，Grok 5 是一个 1.8 万亿参数的循环 Transformer（looped transformer），在 100 万亿 token 上训练，并称团队重写了强化学习栈使其高度灵活，以提高实验吞吐。博文还描述其安全政策：在网络安全、机器学习、游戏开发、生物医学研究、科学与工程及网络防御等领域尊重用户自主权，同时对严重危害保持防护。这些细节来自讨论中被引用的博文而非官方公告，该条目未提供原始来源内容，博文也没有在该条目中给出参数与训练数字的独立验证或基准测试结果。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer（looped transformer）指重复调用同一组层以增加有效深度的架构。据 ForkLog 报道，马斯克在 12 月 25 日表示，xAI 原本为 Grok 4.9 规划的 1.8 万亿参数循环模型因表现远优于 1.7 万亿参数的非循环模型，被改用为 Grok 4.8。另据 AI-Stat 报道，Grok 5 沿用这一 1.8T 循环架构，预训练在约 22 万块 NVIDIA GPU 上耗时 11 天，运行于自研 C++ 训练栈。

**「影响」** 如果博文描述的安全立场得到执行，那么直接后果是：在网络安全、生物医学等被点名的领域，开发者能否在常规任务中使用该模型将取决于拒答边界的具体设定；讨论中已有用户表示，愿意用略低的模型能力换取更少的拒答和更紧的产品集成。

**「社区讨论」** 评论者 programjames 认为博文列出的训练改进（把强化学习栈重写成高度灵活以最大化实验吞吐）正是消除瓶颈者最该优先做的事，thomasahle 则指出很少见到如此具体的参数量与训练 token 数字。piinbinary 提出疑问：各前沿实验室是趋同地找到相同算法与优化，还是各自找到不同但结果相近的做法；george\_max 表示即使 Grok 5 略逊于竞品，也愿意为更少的拒答与更好的产品整合做这个取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>
<li><a href="https://www.ai-stat.ru/news/2027-01-01-grok-5-beta">Grok 5 вышел в бете: $2 и $6 за миллион токенов | AI-Stat</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 谈 LLM 智能体的性能提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程师 Brendan Gregg 发表博文《Performance Prompts》，面向使用 LLM 智能体进行性能分析与优化的工程师，讨论提示词设计以及剖析、重构等环节中的实践与陷阱。该文是经验性指南，不是新工具发布或独立实测结果；可获得的材料未包含正文，因此具体提示词示例和结论无法进一步核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 长期从事计算机性能分析，其方法强调依据 flame graph、eBPF/Ftrace、PMC 等剖析数据定位热点（tool-1-3）。根据 USENIX SREcon26 EMEA 的演讲页面，他已在 10 月的报告中以“Performance Prompts”为题，称 2030 年将进入“performance prompts”时代，即用 AI 提示、技能与代理分析代码、基准测试、系统指标和 CPU 剖析数据（tool-1-1）。另有介绍指出，他的流程是先用生产环境剖析数据给优化候选排序，再让编码代理实际修改代码（tool-1-2）。

**「影响」** 工程团队在把 LLM 智能体接入性能调优流程时，需要能提供或生成可信的剖析数据，并避免用固定数量的优化项作为验收标准；否则得到的建议可能表面可信却无法验证。

**「社区讨论」** 评论者 musjleman 认为，对已经较快的原生代码只模糊地要求分析效果有限，更有效的是要求重构与 API 抽象，并明确允许打破向后兼容，因为模型默认不愿删除失去用途的旧代码；stiglitz 则警告“找出 10 个可优化点”会在真实机会不足时迫使智能体编造看似可信的条目。jcalabro 强调智能体只有拿到合适数据才会表现良好，TheMrZZ 则报告智能体已能自行运行 CPU 剖析、长提示词并非必需，但仍不稳定；lmeyerov 分享了在 GFQL 图查询引擎上以性能爬坡闭环管理每日约百个社区 PR 的实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>
<li><a href="https://intelligentartifact.com/posts/performance-prompts/">Performance Prompts — Brendan Gregg | Intelligent Artifact</a></li>
<li><a href="https://www.brendangregg.com/">Brendan Gregg&#x27;s Homepage</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance engineering`, `#prompt engineering`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-6"></a>
### [unkernel 将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel 是一个把真实 Linux 内核编译为原生 WebAssembly 运行的新项目，由 Nitro、H3 和 UnJS 的创建者兼维护者 Pooya Parsa 发起，项目于 11 月上线。与 v86 等模拟整台计算机的方案不同，它让运行在 WASM 中的内核直接处理系统调用，定位为比完整机器模拟更小、更快的机制；Simon Willison 表示它在浏览器中运行良好，并看好其作为服务器端代码沙箱的潜力。配套的 unkernel-rs 提供 Rust 与 Python 包，使用 Wasmtime 运行 Linux 7.x micro-VM，示例输出的内核版本为 Linux unkernel 7.3.4+ aarch64；Steve Faulkner 的 computerplease 则用它在 Cloudflare Durable Objects 中运行低成本 Linux 机器。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 常借助 v86 这类方案，它模拟的是整台计算机，因此开销更大；unkernel 则把 Linux 内核本身编译为原生 WASM，由内核直接处理系统调用，省去了完整机器仿真，其项目主页称可在不到一秒内启动到 shell。该项目的 Rust/Python 封装 unkernel-rs 使用 Wasmtime 作为 WebAssembly 引擎来运行 Linux 7.x 微虚拟机。

**「影响」** 对于需要在服务器端隔离不可信代码的开发者，unkernel 提供了一条无需完整机器模拟的轻量沙箱路径；unkernel-rs 让 Rust 和 Python 调用者可通过 Wasmtime 试用，而 computerplease 展示了在 Cloudflare Durable Objects 内运行 Linux 机器的方式。但该项目仍属早期，公开材料未给出性能基准或安全审计结果，生产使用前需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unkernel.dev/">! unkernel</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#virtualization`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 个网站植入 DarkSword 等 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，已在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。该机构表示，这些工具无需用户点击或下载，使用 iOS 18.4 至 18.7.2 的 iPhone 打开被植入网页就可能遭攻击，攻击者可读取信息、已存密码和加密钱包；攻击者还在针对 iOS 26，并曾在 26.0.0 上成功。上述说法来自 ReconX 的研究摘要，目前没有 CVE 编号、Apple 确认或独立验证，也未说明补丁与缓解状态。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 和 Coruna 属于针对 iPhone 的网页漏洞利用套件，恶意程序会先检查设备的 iOS 版本，再决定后续攻击路径。ReconX 的研究显示，Coruna 覆盖 iOS 13 至 17.2.1，DarkSword 覆盖 iOS 18.4 至 18.7.2，因此同一批遭植入的网站可按系统版本向不同设备投放相应攻击链。

**「影响」** 对仍运行 iOS 18.4 至 18.7.2 的 iPhone 用户来说，风险不依赖点击或下载，仅访问被植入页面即可触发，因而“不点链接、不下载”的常规建议不足以防护；在缺乏补丁状态、CVE 和受影响站点清单的情况下，个人和组织在采取封禁或升级等措施前需等待 Apple 或独立安全机构的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>

</ul>
</details>

**标签**: `#iOS安全`, `#网络攻击`, `#漏洞利用`, `#恶意软件`, `#网络安全`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用《道德迷宫》理解大科技公司](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 大科技公司的许多行为看似不合常理，单纯的道德说教也难以解释。作者借罗伯特·杰克尔的《道德迷宫》提出，更有效的视角是把公司当作实际存在的组织来研究，而不是从“应当如何”出发。

**「方案」** 杰克尔对上世纪八十年代大公司的观察仍适用于今天的科技公司：下级首要效忠直接上司，要让上司避免失误、措手不及，上司则会保护自己人；因此工程师若只追问工作是否“正确”或“有价值”，常会与回报错位，真正该问的是上司及其上司在意什么、自己的工作如何与之相连。作者还强调两个机制：一是“细节下推、功劳上收”，逐层模糊指令既给一线决策空间，也把失败风险转嫁给下属，因此资深工程师被期待在不确定中担责；二是“企业话术”和“舒适感”，经理用公开的礼貌说辞协调组织，而能读懂弦外之音、让人放心的人才会被视为可协作的同事。作者不同意兹维·莫肖维茨把这种困境视为无所不在的《莫洛克沉思》，认为在他经历的科技公司里，工作与生活仍有区隔，善意也仍存在。

**「启示」** 作者认为，只要大规模协作存在，层级、激励与“迷宫”就不会消失；与其哀叹或道德化，不如尽量削减其危害，并理解它们如何运作。

**标签**: `#organizational-culture`, `#management`, `#incentives`, `#software-engineering-careers`, `#book-analysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署一项美国国会通过的法案，以国家安全和就业为由，禁止与中国有关联的汽车及相关软件、车联网硬件进入美国进口、制造和销售，禁令至少持续到 2042 年，美国商务部可将其无限期延长；对中国重型卡车和巴士的禁令则须在 2032 年前生效，并对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 此前美国已对中国产电动车加征超过 100%的关税；此次将该限制写入法律，并首次覆盖相关软件和车联网硬件。Foley &amp; Lardner 律师事务所全国汽车业务团队主席 Vanessa Miller 表示，这项禁令的最大影响在于把汽车问题移出了美中贸易谈判的议题范围。

**「影响」** 与中国有关联的汽车制造商及车联网软硬件供应商将失去进入美国市场的资格，而美国本土车企将不再面临中国低价电动汽车的竞争；据 CNBC 报道，代表通用汽车、丰田等企业的行业组织美国汽车创新联盟正是该禁令的主要游说方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/trump-signs-legislation-to-ban-chinese-cars-through-at-least-2042-5108445">Trump signs legislation to ban Chinese cars through at least 2042 ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://www.cnbc.com/2026/12/31/trump-car-ban-china-2042-legislation.html">Trump signs legislation to ban Chinese cars through at least 2042</a></li>

</ul>
</details>

**标签**: `#贸易政策`, `#美中关系`, `#汽车行业`, `#监管`, `#国家安全`

---