---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 45 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [SGLang v1.0.1 发布：支持 PyTorch 2.15/CUDA 13.4 与多款新模型](#item-tech-news-1) ⭐️ 8.0/10
2. [星舰第 16 次飞行据报完成双重捕获回收](#item-tech-news-2) ⭐️ 8.0/10
3. [Mistral 公布 Discovery 科学计划与小型模型](#item-tech-news-3) ⭐️ 8.0/10
4. [Aurora 发布 Beta 版，为 Apple Silicon M1–M6 提供 Linux 支持](#item-tech-news-4) ⭐️ 8.0/10
5. [Git 2.98 发布，提升大型仓库性能并为 3.0 铺路](#item-tech-news-5) ⭐️ 8.0/10
6. [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](#item-tech-news-6) ⭐️ 8.0/10
7. [OpenWrt 25.12.7 修复 uhttpd 存在 13 年的未登录 root 执行漏洞](#item-tech-news-7) ⭐️ 8.0/10
8. [Blood 编程语言：功能获赞，49MB 自举二进制引担忧](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenRouter 推出 Verified ZDR 认证标识](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 发布 Claude 生成的密码学研究笔记库](#item-tech-news-10) ⭐️ 7.0/10
11. [Meta 推出 Muse Network，让 AI 智能体代为协调日程](#item-tech-news-11) ⭐️ 7.0/10
12. [MiniMax 携手四家国产 EDA，M4 称完成百万门级芯片设计](#item-tech-news-12) ⭐️ 7.0/10
13. [堪萨斯州失业保险系统遭 AI 攻击宣布紧急状态](#item-tech-news-13) ⭐️ 7.0/10
14. [SemiAnalysis：内蒙古数据中心承诺容量达 34GW，电力输送成瓶颈](#item-tech-news-14) ⭐️ 7.0/10

**财经新闻**
1. [美国国会通过《死亡押注法案》，禁止预测市场就死亡与战争行动下注](#item-finance-news-1) ⭐️ 7.0/10
2. [标普下调英伟达长期信用评级至 AA-，展望负面](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 发布：支持 PyTorch 2.15/CUDA 13.4 与多款新模型](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 v1.0.1，该版本包含 485 名贡献者的 2256 个 PR。该版本可在 PyTorch 2.15 与 CUDA 13.4 上运行，新增 Qwen4-35B-A3B、Mistral-Large-4、Nemotron 3.5 系列以及多个扩散与 VLA 模型的推理支持。功能上新增 \`--training-free-loop\` 等推理期优化，\`--quantization nvfp4\_online\` 现在支持稠密模型，\`sglang serve &lt;model&gt;\`（仍为 alpha）可根据硬件推荐 Cookbook 启动命令。本次发布还更改了 Docker Hub 仓库布局：AMD 改用 \`lmsysorg/sglang-rocm\`，每日构建版移至独立仓库；发布说明中列出的吞吐与延迟提升均为项目方自报的基准结果，且所提供的完整发布说明在推测解码章节处被截断。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是用于大模型推理服务的开源框架，支持 LLM、VLM、扩散模型和 VLA 等多类模型，并提供 Cookbook 启动示例。此次 1.0.1 版把依赖基线定为 PyTorch 2.15（CUDA 13.4），同时将 Docker Hub 按平台拆分为独立仓库，因此旧安装命令和镜像标签需要相应调整。

**「升级与部署影响」** 对运维和部署团队而言，升级到 1.0.1 需同步调整安装与镜像拉取流程：该版本要求 PyTorch 2.15 和 CUDA 13.4，安装时必须加入指向 cu134 的 PyTorch 额外索引；Docker Hub 也改为按平台分库，AMD 镜像迁至 \`lmsysorg/sglang-rocm\`，nightly 构建则单独放在 \`lmsysorg/sglang-nightly\` 和 \`lmsysorg/sglang-rocm-nightly\`，依赖旧镜像名的脚本和 CI 配置需要更新。

**标签**: `#SGLang`, `#LLM serving`, `#inference engine`, `#open source`, `#model support`

---

<a id="item-tech-news-2"></a>
### [星舰第 16 次飞行据报完成双重捕获回收](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

SpaceX 的星舰第 16 次飞行（Flight 16）被直播报道为完成助推器与飞船的双重捕获回收，这是可复用超重型运载系统追求的关键回收步骤。对关注入轨成本和发射周转的航天用户而言，这意味着两级主硬件都可能返回地面复用；但当前材料主要是 BBC、CNN 的直播链接和 Hacker News 讨论，未给出可独立核验的任务参数、回收状态或复用时间表，因此“成功”应视为报道和社区讨论中的说法。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景：从首次捕获飞船到双捕获」** 在此前的试飞中，SpaceX 已首次成功让 Starship 飞船返回并被发射塔捕获，实现了按原设计完整返回地球。SpaceX 的任务说明指出，Flight 16 在此基础上尝试让 Starship 飞船与 Super Heavy 助推器同时返回发射场并被捕获；若两者均成功捕获，将是轨道发射系统首次实现完整回收。

**「影响」** 若双重捕获得到确认，最直接的变化是助推器和飞船都可回收，运营方不必为每次任务新建两级主硬件；但要形成可用的发射报价，仍需证明快速翻修和重复发射能力。评论者给出的约 17 美元/公斤只是燃料成本估算，未计入箭体制造、地面操作和翻修，不能直接当作入轨价格。

**「社区讨论」** 有评论把这次回收与莱特兄弟首飞相提并论，认为可复用发射将把入轨成本压到接近燃料费用；另一部分讨论更关注前提条件，指出按约 100 万美元推进剂、约 60,000 公斤近地轨道载荷算出的约 17 美元/公斤仅覆盖燃料，只有达到类似航空公司的可靠性和复用率才可能接近实际成本。也有人回顾称，33 台发动机的助推器设计早期曾因苏联 N1 的多次失败而受到质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Starship_flight_16">Starship flight 16 - Wikipedia</a></li>
<li><a href="https://www.spacex.com/launches/starship-flight-16">Starship Flight 16 - SpaceX</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#reusable rockets`, `#aerospace engineering`, `#HN discussion`

---

<a id="item-tech-news-3"></a>
### [Mistral 公布 Discovery 科学计划与小型模型](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral 公布 Discovery 计划，公告称将把前沿 AI 交到科学家手中，并发布一款在社区评论中被称为 nano 的小型模型。据社区评论引用的公告内容，合作方包括 CNRS、INRIA、多所大学、CERN、ASML 和 Samsung。由于原始公告内容未提供，该模型的具体版本、权重开放程度、可用范围以及合作条款均无法核实。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** 据 CERN 官网 2026 年 10 月的消息，CERN 与 Mistral 签署了意向书，计划建立长期战略合作，共同开发用于科学发现的基础模型。此次 Mistral Discovery 公告将这一合作列为构想中的专门物理模型项目（据称将基于数十亿条模拟数据训练），并纳入了 CNRS、INRIA、多所大学、ASML 和三星等更广泛的合作方。

**「对合作科研机构的影响」** 对 CNRS、INRIA、CERN 等合作机构而言，Mistral Discovery 计划把其最难的研究问题反馈到 Mistral 的模型研究中，并共同开发面向科学与产业的研究工具。但现有信息未说明这些工具或模型的开放程度、许可条款和可获取时间，外部团队在评估采用前仍需等待具体发布细节。

**「社区讨论」** 有评论者称正在测试新的 nano 模型，并把 Mistral 视为美国和中国之外、保持开放或半开放权重的重要第三极；另一名评论者认为 Discovery 的合作模式与 OpenAI 的 Voyager 计划相似，公共信任可能是主要差异。以上均为个人试用和判断，而非独立评测结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI models`, `#open-weight models`, `#scientific research`, `#industry partnerships`

---

<a id="item-tech-news-4"></a>
### [Aurora 发布 Beta 版，为 Apple Silicon M1–M6 提供 Linux 支持](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora 项目发布 Beta 版，宣布为 Apple Silicon（M1 至 M6）提供 Linux 支持，发布信息来自其博客页面。目前还不是稳定版；在 Hacker News 的评论中，有用户称自己已在 M1 Air、M4 Air、M5 Max MacBook Pro 上运行 alpha 版数月，认为在部分机型上已达到可日常使用程度；也有用户在 M6 Mac Mini 上运行后，称体验“并非毫无波折”。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 苹果芯片上的 Linux 支持长期落后于硬件迭代：据 Phoronix 报道，主线 Linux 内核目前对 M1/M2 支持较好，社区项目 Asahi Linux 的支持范围也仅到 M3 及更早机型。Aurora Silicon 提供适配内核与驱动（显示、扬声器、Wi-Fi 等）的安装器，并称其测试版目标覆盖 M1 至 M6，但各代硬件的支持程度并不一致。

**「对用户的影响」** 对想用 Apple 硬件但不使用 macOS 的用户来说，无需移植或自行折腾的 Linux 发行版降低了门槛；评论中有用户表示，自己已经因此考虑购买 MacBook。不过仍需注意平台限制：有用户提到 M3 机型在游戏方面尚不理想，也有人因 Aurora 基于 Omarchy 而选择等待出现基于其他基础的分支版本。

**「社区讨论」** 评论者肯定 Asahi Linux 的先行作用，但有人批评其禁止 LLM 生成代码的做法，认为这会让项目落后，甚至预测它难以长期坚持；对此，这属于个人判断，并非已证实的事实。另有使用 M6 Mac Mini 的用户表示，问题修复速度很快，并称 Discord 上的社区氛围友好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.phoronix.com/news/Aurora-Silicon-Beta">Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#ARM`, `#Open Source`, `#Hardware Support`

---

<a id="item-tech-news-5"></a>
### [Git 2.98 发布，提升大型仓库性能并为 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 项目发布 2.98 版，提升了向大型仓库推送的速度，也改善了通过 alternates 共享对象时的性能；该版本包含 707 个非合并提交，并新增了 \`git history\` 的 squash 子命令。版本号从 2.56.1 跳至 2.98，以提示 Git 3.0 临近。按现有计划，2.99 之后将推出 3.0，新仓库默认改用 SHA-256 和 reftable，从源码构建 Git 将需要 Rust，但具体发布时间尚未确定。

telegram · zaihuapd · 12月22日 05:53

**「背景」** 此次版本号从 2.56.1 直接跳到 2.98，项目将 2.98 和 2.99 定位为通往 3.0 的过渡版本；按现有路线，3.0 会把新仓库的默认哈希算法切换为 SHA-256、默认引用存储格式切换为 reftable，并要求从源码构建时使用 Rust，具体发布时间尚未确定。GitLab 的发行说明称 Git 2.98.0 于 2026 年 12 月 21 日发布。

**「影响」** 对从源码构建和打包 Git 的发行版及构建系统而言，需要提前准备 Rust 工具链；依赖当前默认哈希或引用存储格式的开发者与平台，也应评估 3.0 默认值变化带来的兼容性问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.github.com/open-source/git/highlights-from-git-2-98/">Highlights from Git 2.98 - The GitHub Blog</a></li>
<li><a href="https://about.gitlab.com/blog/whats-new-in-git-2-98-0/">What&#x27;s new in Git 2.98.0? - GitLab</a></li>

</ul>
</details>

**标签**: `#Git`, `#开源`, `#版本控制`, `#性能改进`, `#SHA-256`

---

<a id="item-tech-news-6"></a>
### [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 版本，修复了 CVE-2026-125632：该漏洞影响 3.4.0 以来的所有版本，CVSS 评分为 9.8。攻击者无需身份验证即可利用该漏洞，每次请求最多读取 8 KiB 服务器内存，从而窃取密码哈希，甚至可能接管域控制器。目前公告未提供漏洞根本原因的技术分析。

telegram · zaihuapd · 12月22日 06:31

**「背景」** 据 Samba 公告，CVE-2026-125632 涉及 svcctl RPC 服务；在 4.16.0 之前的版本中，该服务默认运行在处理攻击者自身连接的 smbd 进程内。因此在旧版架构下，同样的内存泄露只会暴露该 smbd 进程的内存。

**「影响与应对」** 已泄露的密码在升级修复后仍然有效，因此怀疑遭到攻击的管理员需要更换相关密码。配置“restrict anonymous = 2”只能阻止匿名攻击，无法作为完整缓解措施，管理员应升级到已修复的版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>

</ul>
</details>

**标签**: `#Samba`, `#CVE-2026-125632`, `#security vulnerability`, `#credential theft`, `#open source`

---

<a id="item-tech-news-7"></a>
### [OpenWrt 25.12.7 修复 uhttpd 存在 13 年的未登录 root 执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 本周发布 25.12.7，修复 uhttpd 中一个 CVSS 评分 9.8 的漏洞：能访问路由器网页界面的人无需登录，就能以 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带 uhttpd-mod-ubus 的版本都受影响。默认防火墙不允许从互联网访问该服务，攻击者必须处于能够访问网页界面的网络中；目前只在一个构建上演示了 root 执行。已停止支持的 24.10 没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 默认启用的 Web 服务器，与 LuCI 网页管理界面一同启用；LuCI 通过 uhttpd 的 ubus JSON-RPC 端点（/ubus）读取路由器状态并执行操作。OpenWrt 25.12.7 的服务版本说明将相关漏洞描述为 /ubus 的 list 方法中的堆损坏（严重级别，CVSS 9.8，尚未分配 CVE），oss-security 的公告则称同一版本还修复了 dnsmasq、odhcpd、busybox、hostapd 和 procd 等默认启用组件的漏洞。

**「影响」** 使用 uhttpd-mod-ubus 的设备应升级到 25.12.7 才能获得修复；仍在运行 24.10 的设备无法得到专门补丁，只能依靠网络隔离来限制对该网页界面的访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#uhttpd`, `#router firmware`, `#remote code execution`

---

<a id="item-tech-news-8"></a>
### [Blood 编程语言：功能获赞，49MB 自举二进制引担忧](https://github.com/anomalyco/blood) ⭐️ 7.0/10

名为 Blood 的编程语言项目在 Hacker News 上引发讨论，现有材料未提供具体版本、发布时间或完整功能清单。评论者肯定其包含多项新语言所需特性，同时指出其自举过程需要信任一个 49MB 的二进制文件。

hackernews · closetheloopdev · 12月22日 20:37 · [社区讨论](https://news.ycombinator.com/item?id=51013015)

**「背景」** Blood 是 anomalyco 在 MIT 许可证下开发的安全系统编程语言；据 ByteSprint 介绍，它把“类型化效果”作为核心设计，函数需声明所依赖的服务（如 Fs、Net、Tasks、Arena）以及可能返回的错误。作为自举（self-hosted）语言，它的编译器由 Blood 自身编写，因此从源码首次构建时通常需要先信任一个预编译的编译器二进制；Hacker News 上有评论者据此指出该引导包约 49MB，并建议补充从 C 等语言构建的引导路径。

**「影响」** 考虑采用 Blood 的开发者目前需要把 49MB 预编译二进制的可信度纳入构建链评估；评论建议增加从 C 等语言出发的引导路径，以便在不信任初始二进制的情况下重建编译器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bytesprint.io/blog/blood-programming-language-explained">Blood Programming Language Explained: Zero... | ByteSprint.io</a></li>
<li><a href="https://fossatlas.com/en/project/anomalyco-blood">blood : Safe systems programming language with zero... | FOSS Atlas</a></li>
<li><a href="https://news.ycombinator.com/item?id=51013015">The Blood programming language | Hacker News</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#language design`, `#compilers`, `#self-hosting`, `#bootstrapping`

---

<a id="item-tech-news-9"></a>
### [OpenRouter 推出 Verified ZDR 认证标识](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 7.0/10

OpenRouter 推出“Verified ZDR”标识，用于标注经其核验为零数据保留的模型 API 提供商。该标识面向关注数据保留政策的企业和开发者，但现有信息未披露具体核验标准、覆盖供应商名单或适用范围。

hackernews · Seattle3503 · 12月22日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=51012951)

**「背景」** OpenRouter 此前已实行 ZDR（零数据保留）政策：对受该政策覆盖的推理内容，除非用户明确选择存储，或因 CSAM 审查、报告及相关法律保全而需要保留，公司会在处理完成后不保留提示词与响应。OpenRouter 在 2026 年 10 月 27 日的 CSAM 筛查公告中重申了这一保留例外，而这正是外界质疑“Verified ZDR”是否仍算严格零保留的由来。据第三方博客报道，Verified ZDR 于 2026 年 12 月 21 日上线，可将 127 个模型仅路由至经过审计的供应商。

**「影响」** 对需要可核验零数据保留的团队，Verified ZDR 将可选端点限定为通过季度独立审计或严格第三方风险管理审查的供应商，而 OpenRouter 现有 ZDR 设置可按全局、模型组、护栏或单次请求强制启用。部署前应确认目标模型在该层级下有可用端点，否则严格的合规路由策略可能缩小可选范围。

**「社区讨论」** 有评论者认为，OpenRouter 的儿童性虐待材料（CSAM）自动筛查可能产生误报，从而与严格零数据保留存在冲突；另有人质疑请求的地理路由不够透明，并建议改用基于可信执行环境的服务。也有用户认为该标识有助于筛选可信的 ZDR 提供商，并希望未来增加“Verified Quants”等认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over ...</a></li>
<li><a href="https://openrouter.ai/blog/announcements/csam-screening/">CSAM Screening Across OpenRouter</a></li>
<li><a href="https://dev.to/paullovelace/openrouter-verified-zdr-is-live-127-models-routed-only-to-audited-providers-4914">OpenRouter Verified ZDR Is Live: 127 Models Routed Only to ...</a></li>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over ...</a></li>
<li><a href="https://openrouter.ai/blog/announcements/verified-zdr/">Introducing Verified ZDR on OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#zero data retention`, `#OpenRouter`, `#LLM API providers`, `#enterprise AI`

---

<a id="item-tech-news-10"></a>
### [Anthropic 发布 Claude 生成的密码学研究笔记库](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 发布了 crypto-notes 仓库，收录 221 篇由 Claude 生成的密码学研究笔记，核心是尝试为密码函数寻找可验证的下界。笔记中的一则定理称，对某个 c&gt;0 和足够大的 n，存在一种公钥加密方案，使用需 n 个门、破解需超过 n\(log n\)^c 个门；评论指出这一结果对实际密码学而言过弱。该仓库本身只是笔记集合，自带索引较为简陋，社区成员另建了全文搜索和摘要索引。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 现代公钥密码学通常建立在未证明的困难性假设上，例如整数分解、格问题或带噪声学习奇偶性（LPN）；所谓可验证下界，是证明任何算法破解某个密码原语都必须消耗超过某个规模的计算量，而非仅假设某问题很难。Anthropic 这次公开的 Claude 生成笔记正是针对这一目标，尝试为密码函数给出可验证的下界。

**「适用边界」** 对密码学研究人员和工程团队来说，这批笔记更适合作为探索性研究线索，而非可直接采用或替换现有方案的构造：讨论中引用的定理仅声称对某个 c&gt;0 和所有足够大的 n，存在使用需 n 个门、破解需超过 n\(log n\)^c 个门的公钥加密方案，评论者认为这一结果对实际密码学而言太弱。若要继续追踪其中涉及的 LPN 路线，应将其与已有的低噪声 LPN 公钥加密研究区分开，后者是独立的基于假设的构造路线。

**「社区讨论」** 有评论者将相关思路与 LPN（含噪声学习奇偶性）联系起来并展开技术讨论，也有人提醒这可能接近“民科”式主张，质疑该定理的实际强度。由于仓库索引较简陋，参与者还用 Gemini 和 6.3 Astra 分别生成了可搜索索引和笔记摘要索引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/anthropic-posts-222-claude-authored-crypto-notes-to-github">Anthropic Posts 222 Claude-Authored Crypto Notes to GitHub</a></li>
<li><a href="https://eprint.iacr.org/2015/013">Low Noise LPN : KDM Secure Public Key Encryption and Sample...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-generated research`, `#Anthropic Claude`, `#complexity theory`, `#lower bounds`

---

<a id="item-tech-news-11"></a>
### [Meta 推出 Muse Network，让 AI 智能体代为协调日程](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

据 12 月 21 日消息，Meta 发布 Muse Network，让用户的 AI 智能体 Muse 与亲友、同事的 Muse 直接对话，代为协调日程、调整行程并跟进事项。按该消息描述，对话通过加密通道点对点直连、不经中央服务器；只有读取权限的智能体无权发送消息，回复须经独立审查，任一方都可随时断开连接。用户可实时查看对话，超出授权的信息默认先征求同意；同时推出可邀请他人协作的共享空间，入口位于 Muse 应用侧边栏，WhatsApp 也将支持。不过这些说法来自一份简短的二手摘要，未给出加密方式、审查流程等技术细节，也没有独立验证，WhatsApp 的上线时间尚未说明。

telegram · zaihuapd · 12月22日 04:58

**「背景」** Meta 于 2026 年 9 月推出个人 AI 智能体 Muse，其定位不仅是回答问题，还能替用户执行任务、管理项目并将长期目标拆解为行动计划。此次 Muse Network 在此基础上把协作范围扩展到用户之间的智能体对接，TechCrunch 也报道称这类沟通可用于协调接送、调整出行等具体安排。

**「使用影响」** Muse Network 的智能体间协调以双方都使用 Muse 为前提；发布时入口仅在 Muse 应用侧边栏，WhatsApp 支持属于后续计划，因此与尚未使用 Muse 的联系人协调仍需人工沟通。此外，超出授权的信息默认先征求同意，用户若希望智能体自动改期或跟进，需要预先设置并授予相应权限，否则流程会在确认环节停下。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/">Have your Muse talk to my Muse , and we&#x27;ll get... | TechCrunch</a></li>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Meta`, `#agent interoperability`, `#privacy`, `#scheduling`

---

<a id="item-tech-news-12"></a>
### [MiniMax 携手四家国产 EDA，M4 称完成百万门级芯片设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 于 12 月 22 日宣布与华大九天、概伦电子、鸿芯微纳和芯和半导体四家国产 EDA 企业达成战略合作，分别围绕芯片设计智能体、模拟芯片设计、数字芯片设计和封装方案展开合作。MiniMax 同时称，其 M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该结果目前仅为 MiniMax 的公告说法，尚未经过流片签核，也未有独立验证。

telegram · zaihuapd · 12月22日 10:15

**「背景」** EDA（电子设计自动化）是芯片从 RTL 描述走向可制造版图所依赖的工具链，覆盖仿真、逻辑综合、布局布线、物理验证等环节，各工具之间需要按标准数据格式交接。大模型智能体进入这一流程，关键是调用多款工具并串联步骤；而“流片签核”通常指交付晶圆厂前的最终签核，FPGA 验证属于设计验证手段，不等同于流片通过。MiniMax 同日还称已有 10 余款国产 EDA 工具接入其训练环境。

**「影响与限制」** 由于该流程只完成到 FPGA 验证，还没有进入流片和签核，设计团队目前不能据此认定它已可用于量产签核，仍需等待流片结果来检验 M4 与国产 EDA 工具链在真实工艺上的可靠性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guandian.cn/article/20261222/646618.html">MiniMax与华大九天等四家国产EDA龙头达成战略合作 推进芯片设计智能化...</a></li>

</ul>
</details>

**标签**: `#AI for EDA`, `#LLM agents`, `#chip design automation`, `#domestic EDA`, `#semiconductor design`

---

<a id="item-tech-news-13"></a>
### [堪萨斯州失业保险系统遭 AI 攻击宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态，并签署行政令，临时放宽失业金补报期限，以应对迫使失业保险系统下线的 AI 网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄；攻击已得到控制，但系统全面恢复的时间尚未确定。行政令还称 30 多个州的失业保险系统受到此类攻击影响，不过现有材料没有提供 AI 具体参与攻击的方式或独立验证。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 灾难紧急状态是州长在关键公共服务受到威胁时可以动用的应急机制，用于调动应急资源并临时调整行政程序，堪萨斯州这次就是借此放宽失业金补报的截止期限。失业保险系统集中保存申领人的社会安全号码与银行账户，以便审核资格和发放补助，系统一旦离线，申请受理与款项发放都会同时中断。有报道称此次入侵发生在 12 月初，州劳工部随后将该系统下线；“30 多个州受同类攻击影响”出自州长办公室的行政令，目前尚无独立核实或具体技术细节。

**「影响与应对」** 据州劳工部，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领失业金者的信息可能已被访问，泄露内容可能包括姓名、出生日期、联系方式、社会安全号码或银行信息的组合，这些人群需要重点排查身份盗用和冒领失业金的迹象。由于系统仍离线且全面恢复时间未定，州长签署的行政令临时放宽了补报期限，受影响者应按放宽后的窗口申报，而不要按原期限判断是否逾期。网络安全专家 Jordan Burris 认为，这类 AI 驱动的欺诈与攻击是持续经营的业务而非一次性事件，这意味着系统恢复后相关州系统与申领人仍可能继续成为目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States, Sends Kansas Into State Of...</a></li>
<li><a href="https://www.zerohedge.com/ai/i-apologize-everyone-kansas-declares-disaster-after-ai-agent-breaches-unemployment-system">&quot;I Apologize To Everyone&quot;: Kansas Declares Disaster After AI Agent...</a></li>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States , Sends Kansas Into State Of...</a></li>
<li><a href="https://foxbaltimore.com/news/nation-world/ai-fueled-attacks-target-state-unemployment-systems-disrupting-benefits">AI -fueled attacks target state unemployment systems, disrupting...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI security`, `#government systems`, `#data breach`, `#critical infrastructure`

---

<a id="item-tech-news-14"></a>
### [SemiAnalysis：内蒙古数据中心承诺容量达 34GW，电力输送成瓶颈](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约 25GW；全区已交付容量和在建容量各约 4GW，预计在运容量将在 2026 年至 2028 年间增至三倍。报告指出，电力输送是扩张的主要瓶颈：当地发电充足，但电力难以送达园区，预计 2027 年供电偏紧。在建专用电力设施按规划可支撑 7.6GW 负载，仍不足以满足全部承诺容量。

telegram · zaihuapd · 12月22日 13:43

**「背景」** 内蒙古数据中心的扩张依赖专用电力配套：当地正在建设与可再生能源电站配套的专用供电设施，满建后设计可支撑 7.6GW 数据中心负载。SemiAnalysis 指出，当地发电能力充足，但电力难以送达园区，这些专用设施仍不足以覆盖全部承诺容量，预计 2027 年供电将偏紧。

**「影响」** 对计划在内蒙古部署算力的企业而言，34GW 承诺容量不能直接视为可按时供电的容量，需另行核实园区接入和专用电力设施的进度；在建专用电力设施按规划仅能支撑 7.6GW 负载，且报告预计 2027 年供电偏紧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia ’s 34 GW Datacenter Market</a></li>

</ul>
</details>

**标签**: `#数据中心`, `#AI基础设施`, `#电力供应`, `#内蒙古`, `#算力扩张`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场就死亡与战争行动下注](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》，禁止受美国商品期货交易委员会（CFTC）监管的预测市场提供与死亡、恐怖主义、暗杀、战争及美军行动相关的押注合约。该法适用于 Kalshi、Polymarket 等公司；CFTC 此前已可叫停违背公共利益的押注，新法将这类合约直接列为禁止。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 参议院此前已于 11 月 19 日以口头表决通过该法案，众议院通过后将其送交总统签署；美国商品期货交易委员会（CFTC）原本只能以“违背公共利益”为由个案叫停此类合约。

**「受影响平台」** 受美国商品期货交易委员会监管的 Kalshi、Polymarket 等预测市场平台将不能再提供死亡、战争类合约，相关产品线被禁止；据行业报道，Polymarket 的海外交易所不在该法案适用范围内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://next100xgems.io/news/death-bets-act-senate-s4035-kalshi-polymarket-what-it-bans">Senate passes DEATH BETS Act : bars war and death contracts</a></li>
<li><a href="https://cointelegraph.com/news/us-congress-passes-bill-to-ban-prediction-market-bets-war-death">US Congress Approves DEATH BETS Act Targeting Prediction ...</a></li>
<li><a href="https://www.bbc.com/news/articles/c6y88941pj2vo">US passes bill to ban prediction market bets on death and war</a></li>
<li><a href="https://marketmath.io/news/death-bets-act-senate-prediction-markets-2026">DEATH BETS Act Passes Senate: What It Bans on Kalshi and ...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#Death Bets Act`, `#Kalshi/Polymarket`, `#US financial regulation`

---

<a id="item-finance-news-2"></a>
### [标普下调英伟达长期信用评级至 AA-，展望负面](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调一档至 AA-，展望为负面，理由包括内部控制重大缺陷、高管监督不足及持续进行的调查。标普称，英伟达业务和财务基本面依然强劲，但潜在的出口管制违规和相关调查带来信用下行风险；若调查显示公司声誉或业务前景严重受损，评级可能再次下调。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 此前在 2026 年 11 月 25 日，标普已将英伟达的 AA 长期发行人信用评级及高级无担保债券评级列入“负面信用观察”名单，为本次下调评级发出预警。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3667832">NVIDIA Corp. &#x27;AA&#x27; Ratings Placed On CreditWatch N | S&amp;P ...</a></li>

</ul>
</details>

**标签**: `#英伟达`, `#标普全球评级`, `#信用评级`, `#公司治理`, `#出口管制`

---