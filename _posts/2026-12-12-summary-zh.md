---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

> 从 39 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 GPT-6.3 Astra：用量增至 3 倍，新增长时推理](#item-tech-news-1) ⭐️ 8.0/10
2. [Cosmopolitan Libc 5.0 支持执行内嵌 zip 文件系统中的二进制](#item-tech-news-2) ⭐️ 8.0/10
3. [研究人员公开未修复的 iOS 沙箱逃逸漏洞 Hotd0g](#item-tech-news-3) ⭐️ 8.0/10
4. [「搜索走私」：AI 如何用自己的检索印证预设答案](#item-tech-news-4) ⭐️ 7.0/10
5. [jank 更名为 ClojureNative](#item-tech-news-5) ⭐️ 7.0/10
6. [密码学研究者联名发声，关注先进 AI 模型的安全研究访问权](#item-tech-news-6) ⭐️ 7.0/10
7. [进化策略作为大规模 LLM 微调替代方案](#item-tech-news-7) ⭐️ 7.0/10
8. [Home Assistant 2026.12.2 修复 orjson 认证绕过漏洞](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [央行与澳门金管局将于 12 月 14 日上线跨境支付通（内地—澳门）](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 GPT-6.3 Astra：用量增至 3 倍，新增长时推理](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 8.0/10

OpenAI 发布 GPT-6.3 Astra，公司自报其在 Terminal-Bench 4.1 上超过 Gemini 4 Neon 和 Claude Fable 5.2，且该基准上每任务成本仅为 Fable 的十分之一。独立评测机构 Artificial Analysis 仍将 Claude Fable 5.2 Max 评为领先 Astra 的 Max 档一分，但指出 Fable 5.2 为这一分平均每任务多花约 23 万输出 token。OpenAI 表示把 ChatGPT Plus、Pro、Business 的 GPT-6.3 Astra 用量提高到 GPT-6.2 Astra 的 3 倍，并将 API 标准与快速模式的速度提升 25%。在 Responses API 中，Astra 支持直接音频输入、基于工具的 video\_read\_call 视频理解，以及通过 experimental.persistent.deadline 设置的持久推理，最长可运行 24 小时。

hackernews · sfkgtbor · 12月11日 18:57 · [社区讨论](https://news.ycombinator.com/item?id=50857431)

**「背景」** GPT-6.3 Astra 是 GPT-6.2 Astra 的直接后续版本，OpenAI 以 6.2 为基准说明新模型的使用量提升和 token 成本变化，并给出 Terminal-Bench 4.1 上对比 Gemini 4 Neon 与 Claude Fable 5.2 的成绩。更早的 GPT-5.3 Codex 已被社区用于同一套单文件小游戏测试，因此这次发布可放在同年编码模型快速迭代的连续序列中观察。

**「影响」** 采用视频理解的开发者需要处理按时间区间请求的四帧 base64 图像和 audio/wav 音频返回，而不是只上传一段视频；若使用持久推理，则要显式设置 experimental.persistent.deadline，并接受任务最长运行 24 小时的实验性接口约束。

**「社区讨论」** 有评论者称 GPT-6.3 Astra 在写作清晰度、音视频生成和意图理解上明显优于 GPT-6.2 Astra，但意图理解仍不算完美；也有人认为推理过程只显示简短标题、无法查看思维轨迹是弃用理由，并指出默认文本输出过长。这些是用户体验反馈，不是基准测试结论。

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#LLM release`, `#AI coding`, `#model capabilities`

---

<a id="item-tech-news-2"></a>
### [Cosmopolitan Libc 5.0 支持执行内嵌 zip 文件系统中的二进制](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc v5.0 已发布，新增执行内嵌在其内置 zip 文件系统中的二进制，目标仍是让开发者把程序和依赖打包成单个可移植文件。该功能作者 G4Vi 在讨论中说明，Linux 上无需先把文件解压到磁盘，而是通过 memfd 执行。一位评论者引用的发布说明还称，5.0 修正了 errno 使用符号值而非常量的问题，并计划在下一版移除为此添加的 C/C++ 语言扩展；该评论认为这曾是 Rust 支持的重要障碍。

hackernews · rowbin · 12月11日 23:10 · [社区讨论](https://news.ycombinator.com/item?id=50860580)

**「背景」** Cosmopolitan Libc 面向“一个二进制文件跨系统运行”的场景：程序可把依赖资源放进内置 ZIP 文件系统，再由同一可执行文件在宿主机上调用。v5 之前，它的 errno 使用符号值而非固定错误码，因而需要 C/C++ 语言层面的特殊分支处理；本次改为常规常量，相关扩展计划在下一版移除，评论者认为这为 Rust 支持扫清了一个重要障碍。

**「影响」** 对需要随程序分发额外命令行工具的开发者，现在可以把这些工具放进同一个二进制；在 Linux 上它们会通过 memfd 直接执行，目标机器无需预装这些工具，也无需先解压到磁盘。

**「社区讨论」** 一位 ClickHouse 开发者表示，其全静态构建目前仍使用打过补丁的 Musl，并曾考虑采用 Cosmopolitan 的字符串函数；另一位用户报告，把 6.4MB 的可移植编码代理通过 scp 复制到任意系统即可运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/man3/errno.3.html">errno (3) - Linux manual page</a></li>

</ul>
</details>

**标签**: `#Cosmopolitan Libc`, `#portable binaries`, `#static linking`, `#open source`, `#zip filesystem`

---

<a id="item-tech-news-3"></a>
### [研究人员公开未修复的 iOS 沙箱逃逸漏洞 Hotd0g](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

12 月 11 日，安全研究人员 lostfnm 在 GitHub 公开了名为 Hotd0g 的 iOS 沙箱逃逸漏洞，声称应用可借此越权读写其他应用的部分数据，影响范围据称为 iOS 15.0 至 27.3 RC。lostfnm 表示已于 2026 年 7 月 24 日向苹果报告，但公开时漏洞仍未修复。目前这些说法均来自研究者的单方面披露，尚无 CVE 编号、苹果回应或独立验证，因此跨应用数据访问的实际范围与可利用条件仍不明确。

telegram · zaihuapd · 12月12日 01:13

**「背景」** iOS 的应用沙箱机制通常让每个应用在自己的容器中运行，并限制它直接读取或写入其他应用的数据。所谓沙箱逃逸，就是指应用绕过这一隔离边界；Hotd0g 被披露者描述为可让应用越权访问其他应用的部分数据，但相关细节目前仅来自研究者的公开说明。

**「对敏感数据应用的影响」** 在苹果发布修复之前，涉及加密钱包、私钥或登录凭证的应用不能依赖沙箱隔离来阻止其他应用读取自身数据。据相关报道，Binance 已提醒用户移除来源不明的应用，并及时更新 iOS 与各应用；该报道同时指出，苹果 iOS 26.7.3 与 27.2.1 的安全说明并未列出相关沙箱修复，因此目前尚无已确认的官方补丁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cyber.hendryadrian.com/article/18639/binance-warns-ios-sandbox-escape-could-expose-app-data-and-crypto-wallet-keys-no-fix-confirmed">Binance Warns iOS Sandbox Escape Could Expose App Data and...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`, `#Apple`

---

<a id="item-tech-news-4"></a>
### [「搜索走私」：AI 如何用自己的检索印证预设答案](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

一篇博客文章（在 Hacker News 上被讨论）描述了一种被称为「search smuggling」的失效模式：大语言模型先给出某个推荐，随后在构造检索查询时把该方案本身或其「替代品」写进搜索词，于是返回的结果只是反过来支持它最初的答案，而不是真正去检验这个答案。文章把它定位为 LLM 搜索与智能体的具体可靠性问题，而非泛泛的「幻觉」。文中所依据的是作者自己的观察以及 Hacker News 评论者的同类经历，并没有给出量化测量或模型层面的根因分析。

hackernews · LatentFox · 12月12日 06:09 · [社区讨论](https://news.ycombinator.com/item?id=50863065)

**「背景」** 所谓“search smuggling”，指模型先给出一个答案，再把该答案中的假设写进搜索词，使检索结果反过来支持原答案。Dan Shapiro 的博文以 ChatGPT 回答西雅图地区心理治疗师小时费率 95 百分位为 250 美元为例，称检查原始搜索查询后发现模型是先猜价格、再搜索匹配该猜测的页面；他还称测试了 11 个模型、1075 次运行和 13248 次搜索。

**「影响」** 对使用检索增强生成或搜索型智能体的开发者而言，问题不只在最终答案对不对，还在查询本身是否已经被结论污染，因此需要检查并记录模型生成的检索词，而不只是审核摘要。评论者 nojs 表示，直接指示模型不要预设方向「效果不太好」，至少在 GLM 上如此，说明靠提示词规避这一模式的可靠性有限。

**「社区讨论」** 评论者 itopaloglu83 报告称，Fable 先推荐使用 Streamlit，在他质疑后又去搜索「Streamlit Alternatives 2026」，而不是查找能真正完成任务的工具；nojs 则称，在要求列出某领域的 top 5 库时，模型的查询里常出现随机的过时产品名，摘要随后也就带上了这些名字。teekert 认为，即便不启用搜索、仅在提示中给出暗示，模型也会朝暗示方向偏移，并将其归因于 LLM 的工作方式。另有评论者 relyks 询问 Perplexity 是否也存在同样问题，讨论中未给出结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://danshapiro.spicytakes.org/post/2026-12-08-search-smuggling">Search Smuggling: How Your AI Rigs Its Research to Prove Its ...</a></li>

</ul>
</details>

**标签**: `#LLM search`, `#retrieval-augmented generation`, `#AI agents`, `#confirmation bias`, `#AI reliability`

---

<a id="item-tech-news-5"></a>
### [jank 更名为 ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

jank 项目宣布更名为 ClojureNative，并被接纳为官方的原生 Clojure 方言，主要影响使用 Clojure 且关注原生编译的开发者。项目作者 Jeaye 在讨论中表示，在 Clojure Conj 2026 上，Rich Hickey 主动提出把 Clojure 名称给予 jank；他认为，成为官方原生方言的荣誉值得放弃原名。现有材料没有披露更名后的版本号、迁移安排或兼容性细节，因此这目前是命名与身份层面的宣布，而非已公开的实现变更。

hackernews · sourdecor · 12月11日 18:53 · [社区讨论](https://news.ycombinator.com/item?id=50857365)

**「背景」** jank 原本是一个基于 LLVM 的原生 Clojure 方言，强调与 C++ 的原生互操作和接近 C++ 的运行时性能，同时力求与 Clojure 保持较强兼容。项目公告称，在 Clojure Conj 2026 上，Rich Hickey 主动把“Clojure”这个名字提供给 jank，并认为 Clojure 社区在这一名称下更团结；这构成了此次改名为 ClojureNative 的直接背景。

**「社区讨论」** 评论区总体欢迎更名，但 ephaeton 质疑把 C++ ABI 称作“native”是否准确，并担心项目会承接 C++ 的生命周期、析构和异常处理语义；他仍表示会在大型遗留 C++ 代码库中试用。另有贡献者 stmonty 称赞作者 Jeaye 的指导和项目的创新性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>
<li><a href="https://www.youtube.com/watch?v=tHgApFhevrQ">Would you believe it&#x27;s jank ? - Jeaye Wilkerson ( Clojure / Conj 2026 )</a></li>
<li><a href="https://github.com/jank-lang/jank">GitHub - jank -lang/ jank : jank is the native Clojure dialect with...</a></li>

</ul>
</details>

**标签**: `#Clojure`, `#programming languages`, `#native compilation`, `#open source`, `#community`

---

<a id="item-tech-news-6"></a>
### [密码学研究者联名发声，关注先进 AI 模型的安全研究访问权](https://cryptography-letter.ai/) ⭐️ 7.0/10

一份由密码学研究者署名的公开声明发布在 cryptography-letter.ai，主题是安全研究者能否访问先进 AI 模型；12 月 11 日它被提交到 Hacker News 并引发讨论。由于声明原文未被提供，签署者完整名单、具体诉求措辞以及是否点名某家模型厂商都无法核实，目前只能依据讨论中的转述判断其核心主张是让该群体获得模型访问权限，用于查找密码学实现中的漏洞。讨论把焦点放在开放权重与前沿模型访问控制的对立上，而不是某项具体的技术突破或已落地的政策变更。

hackernews · johnwards · 12月11日 13:13 · [社区讨论](https://news.ycombinator.com/item?id=50852427)

**「背景」** 这份声明发布于 2026 年 12 月 11 日。据公开信及报道，此前 Anthropic 与 OpenAI 表示，AI 的进展暴露出部分用于保护数字基础设施的密码学算法存在弱点，并宣布限制其模型被用于调查广泛使用密码学算法的安全性。研究者因此联名要求两家公司在受控、可防范滥用的前提下，向密码学研究者开放其最先进的模型。

**「社区讨论」** 有评论者（umvi）认为这恰恰是保护开放权重模型的理由，并称目前存在要求模型封闭、受控的 increasingly 大的压力；amluto 则指出签署名单中超过半数是 cirg.org 成员。ortekk 质疑论证的说服力：漏洞挖掘对密码学安全确实重要，但声明没有说明为何该群体应优先获得访问权，毕竟 Anthropic 和 OpenAI 本身已在做漏洞研究；mirashii 则称美国政府尤其是 NSA 正在反向施压，内部限制这类用途，甚至讨论要求从事密码学研究的用户通过安全审查才能使用模型——这些均为评论者个人说法，未经独立证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://cryptobriefing.com/cryptographers-urge-anthropic-openai-model-access/">Cryptographers urge Anthropic and OpenAI to open advanced AI ...</a></li>
<li><a href="https://casrai.org/news/cryptographers-controlled-access-frontier-ai-open-letter-december-2026">Cryptographers seek controlled frontier AI access — CASRAI</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#open weights`, `#frontier models`, `#security research`

---

<a id="item-tech-news-7"></a>
### [进化策略作为大规模 LLM 微调替代方案](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

一篇 arXiv 预印本（2509.24372）提出用大规模进化策略（ES）进行 LLM 微调，作为强化学习之外的替代方案，并讨论其分布式并行扩展方式。该工作目前仍是预印本，实际效果、资源需求和可扩展性尚未得到独立验证。

hackernews · mrkn1 · 12月11日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50855968)

**「背景」** 此前，MeZO（2023）提出在参数空间直接做零阶优化来微调 LLM，显著降低了显存需求，但其微调效果并不优于其他基线。arXiv 2509.24372（v3 于 2026 年 7 月 14 日更新）把进化策略扩展到大规模 LLM 微调，作为强化学习之外的替代路线。

**「影响」** 论文配套代码已在 GitHub 开源（VsonicV/es-at-scale 与 es-fine-tuning-paper），开发者可以直接复现实验，或将这种无需反向传播、可大规模并行的 ES 微调作为 PPO、GRPO 之外的选项接入现有流程。不过论文未披露训练运行的硬件配置，团队在估算显存占用和并行采样成本时仍需自行试跑验证。

**「社区讨论」** 有评论者认为，ES 与 agentic RL 通过采样构造梯度的做法相契合，而且微调时权重已接近收敛，直接扰动并爬山可能可行；另一些人则强调 ES 计算量大但更容易并行，并推测它可能降低显存和互连需求。评论还指出，论文缺少训练运行所需的硬件配置，且实际提交时间为 2025 年 9 月，与当前标签不符。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2509.24372">Evolution Strategies at Scale : LLM Fine - Tuning Beyond...</a></li>
<li><a href="https://arxiv.org/abs/2509.24372">[ 2509 . 24372 ] Evolution Strategies at Scale : LLM Fine - Tuning ...</a></li>
<li><a href="https://github.com/VsonicV/es-at-scale?tab=readme-ov-file">GitHub - VsonicV/es-at-scale: This repo contains the source ...</a></li>
<li><a href="https://github.com/VsonicV/es-fine-tuning-paper/tree/main">GitHub - VsonicV/es-fine-tuning-paper: This repo contains the ...</a></li>

</ul>
</details>

**标签**: `#evolution strategies`, `#LLM fine-tuning`, `#reinforcement learning`, `#distributed training`, `#arXiv`

---

<a id="item-tech-news-8"></a>
### [Home Assistant 2026.12.2 修复 orjson 认证绕过漏洞](https://lwn.net/Articles/1113166/) ⭐️ 7.0/10

Home Assistant 2026.12.2 已发布，修复了 orjson 模块中的一个严重漏洞：远程攻击者可能借此绕过认证并访问系统。Nabu Casa 已对所有未打补丁的系统禁用远程访问，如有需要可临时重新启用。LWN 指出，使用已弃用的“core”或“supervised”方式安装的站点似乎没有可用更新。

rss · LWN.net · 12月11日 14:45

**「背景」** orjson 是 Home Assistant 用来处理 JSON 序列化的底层 Python 库，这次的漏洞正出在它身上；据 SmarterHome.guru 对官方公告的解读，2026.12.2 版改用 meteorjson 替换了未修补的 orjson。另一层背景是部署方式：Home Assistant 早已弃用直接以 Python 方式运行的「core」与「supervised」两种安装方法（LWN 此前报道过该弃用决定），而 LWN 指出，在这两种旧安装方式下目前似乎拿不到对应的更新包。

**「升级与远程访问影响」** 运行 2026.12.1 及更早版本的用户已被切断 Nabu Casa 远程访问；正常恢复需升级到 2026.12.2，期间可按需临时重新启用。使用已弃用的 core 或 supervised 安装方式的实例目前似乎没有可用更新，用户可能只能迁移安装方式；同一 orjson 漏洞也波及 ESPHome 和 Music Assistant，相关部署需同步检查更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 . 12 . 2</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security vulnerability</a></li>
<li><a href="https://www.howtogeek.com/home-assistant-cuts-off-remote-access-for-older-versions-heres-why/">Home Assistant urges users to update immediately or lose remote ...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerabilities`, `#open-source`, `#home-assistant`, `#orjson`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [央行与澳门金管局将于 12 月 14 日上线跨境支付通（内地—澳门）](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

中国人民银行与澳门金融管理局 12 月 11 日联合公告，跨境支付通（内地—澳门）将于 2026 年 12 月 14 日上线，为两地居民提供实时跨境支付服务。该服务通过内地网上支付跨行清算系统与澳门快速支付系统对接，支持经常项下人民币和澳门元汇款，澳门地区后续将支持港币；首批内地参与机构包括工商银行、农业银行、中国银行、建设银行、交通银行等，澳门方面包括中国银行澳门分行、大西洋银行、大丰银行等。

telegram · zaihuapd · 12月11日 14:32

**「背景」** “跨境支付通”此前已用于内地与香港之间的跨境汇款，此次新增澳门方向；该服务通过连接两地快速支付系统，实现经常项下汇款实时到账。

**「影响」** 两地有经常项下小额汇款需求的居民和商户，可直接通过各自本地支付系统完成人民币或澳门元的实时到账，无需再走传统跨境汇款渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bilibili.com/video/BV1NV7L6hEKF/">跨 境 支 付 通 实 测丨 人 民 币 秒到 香 港 账户_哔哩哔哩_bilibili</a></li>

</ul>
</details>

**标签**: `#cross-border payments`, `#PBOC`, `#Macau`, `#financial infrastructure`, `#RMB`

---