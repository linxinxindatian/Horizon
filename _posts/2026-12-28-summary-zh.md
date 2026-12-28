---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告聚焦 Apple Silicon 硬件逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [特朗普拒签芯片出口管制法案，法案仍将自动生效](#item-tech-news-2) ⭐️ 8.0/10
3. [“JSON Huang”：GPU 上解析 JSON 的算法](#item-tech-news-3) ⭐️ 7.0/10
4. [AV1 解码器 dav1d 1.6.0 发布：改进线程与性能](#item-tech-news-4) ⭐️ 7.0/10
5. [Epoch AI：英伟达 AI 芯片占用全球 6–9%的 EUV 产能](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 称其 AI 已证明 BSD 猜想更强形式，尚待验证](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告聚焦 Apple Silicon 硬件逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布 7.4 进展报告，介绍其面向 Apple Silicon 持续开展的逆向工程与硬件支持工作，重点涉及触控板触觉反馈和音频采样率。该报告属于项目进展更新，现有来源未给出具体支持范围、版本条件或发布时间。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是为 Apple Silicon Mac 提供 Linux 支持的项目，其进度报告会披露触控板、音频等硬件的逆向工程与驱动修复细节。Apple 触控板集成最初为 iPhone 开发的 Taptic Engine 力反馈装置，可在表面实现精确、快速的触觉反馈，而手掌被误识别为手指也曾是该项目长期处理的触控板问题。

**「影响」** 对在 Apple Silicon Mac 上运行 Linux 的用户而言，触控板和音频是日常使用的重要环节；不过评论显示，Touch ID 支持仍是部分用户决定是否安装的关键缺失功能。

**「社区讨论」** 评论者称赞报告的技术深度，尤其认可其对 Taptic Engine 触控板和音频采样率逆向工程的拆解；一名用户表示因 Touch ID 尚未支持而暂缓安装，另一名用户则在 M1 Pro 上以 NixOS 使用 Asahi Linux。还有评论者询问各 ARM Mac Linux 项目的状态，并认为 Asahi 较成熟但硬件支持仍有限，这属于个人看法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://bytesprint.io/blog/asahi-linux-progress-report">Asahi Linux Progress Report: Audio and Trackpad Fixes</a></li>
<li><a href="https://linuxvox.com/news/asahi-linux-palm-rejection-fix/">Asahi Linux Palm Rejection Fix: Update Your MacBook</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [特朗普拒签芯片出口管制法案，法案仍将自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但表示不会行使否决权，因此法案将自动生效；报道正文称生效日期为 2027 年 1 月 1 日，标题则只写了 1 月 1 日。该法案把总处理性能、DRAM 带宽等芯片门槛写入联邦法律，禁止英伟达 Blackwell 级别 AI 芯片对华出口，并要求受管制芯片配备位置验证、对经境外云设施远程访问受控 AI 芯片实施许可管理，同时把受控设备及维护服务延伸至 ASML、东京威力科创等盟友供应商。法案还规定同型号受控芯片对华及澳门累计出货量不得超过美国境内交付量的 50%，将模型蒸馏纳入打击范围，并把单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片出口限制主要依赖商务部的行政规则，行政部门在收紧或放宽上拥有较大裁量权，针对英伟达 Blackwell 等顶级 AI 芯片的限制也属此类。据 AP 报道，这项法案在总统 10 天签署窗口届满后于 2027 年 1 月 1 日自动生效，并把具体性能门槛写入联邦法律。

**「影响」** 英伟达等芯片厂商及 ASML、东京威力科创等设备商将面临更明确的许可要求：对华出货受性能门槛和 50% 交货比例限制，已售设备的维护与技术服务也需许可；法案要求盟友在 150 天内（最多延长 90 天）对齐管制，否则美国商务部须扩大域外管辖，而欧盟委员会和荷兰政府已对相关域外条款表示反对。三星电子和 SK 海力士在华存储芯片工厂获得新规豁免，但仍须每年申请特定设备许可。

<details><summary>参考链接</summary>
<ul>
<li>Trump Will Let AI Chip Export Bill Become Law Without His Signature - Blaze Trends</li>
<li>Trump Won’t Sign Chip Export Bill but Will Let It Become Law</li>

</ul>
</details>

**标签**: `#semiconductors`, `#export-controls`, `#AI-hardware`, `#NVIDIA`, `#geopolitics`

---

<a id="item-tech-news-3"></a>
### [“JSON Huang”：GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

一篇技术博客介绍了在 GPU 上解析 JSON 的算法，并顺带展示作者的项目 \`pleasant\`。作者表示已收到许多与 simdjson 对标的基准测试请求，当前正在本地用 \`graph.profile\(\)\` 指导优化，目标是在原始吞吐量和能效上超过 simdjson；现有材料没有给出已完成的对比结果。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** GPU 长期被认为不适合解析 JSON，因为解析算法的分支密集特性与 GPU 的并行执行模型相冲突。此前已有研究专门为 GPU 重新设计解析算法：cuJSON 在 2025 年 12 月发表于 ACM 数字图书馆的论文中提出了面向 GPU 的高并行 JSON 解析器，并在 GitHub 上公开了源码，因此用 GPU 做 JSON 解析并非全新命题。

**「影响」** 对考虑采用 GPU JSON 解析的工程团队而言，是否值得取决于大文件或批处理规模，以及解析结果能否留在 GPU 上；评论指出小文档的传输开销可能抵消收益，因此基准测试需要把数据传输计入。

**「社区讨论」** 评论者指出 cuJSON 已有 ASPLOS 论文和公开代码，质疑该工作是否重复，并认为小文档难以从 GPU 获益，关键在于测大文件或批处理时计入数据传输；另有开发者称 StringZilla v6 候选版本已提供 NVIDIA、AMD 和 Apple GPU 后端。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance engineering`, `#open source`

---

<a id="item-tech-news-4"></a>
### [AV1 解码器 dav1d 1.6.0 发布：改进线程与性能](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

开源 AV1 解码器 dav1d 发布 1.6.0，版本代号 Concorde，重点改进线程调度与解码性能，面向播放器、转码工具等依赖该库的软件。现有材料未提供完整更新日志、性能数字或兼容性说明，因此无法确认各项改动的具体幅度。社区讨论集中在线程唤醒逻辑：有评论称，1.5.5 中线程取走任务后会唤醒另一个线程，后者常加锁、检查队列、发现无事可做后再睡眠。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区为 AV1 视频编码开发的解码器，项目将其定位为体积小、速度快、可移植且实现正确。AV1 规范本身包含一个参考视频编解码器，而 dav1d 是面向该格式的独立解码实现。

**「实际影响」** 对多核环境下依赖 dav1d 的播放器和转码工具而言，减少“唤醒后无事可做”的线程调度开销，可能改善多线程解码时的 CPU 利用效率；但现有材料未给出吞吐量、延迟或功耗的对比数据。

**「社区讨论」** 有评论者将 1.5.5 的线程唤醒问题类比为 PostgreSQL 19 之前 LISTEN/NOTIFY 中的冗余上下文切换，认为二者属于同类问题与解法。另有评论者询问项目是否计划扩展到 AV2，并希望更多流媒体平台采用 AV1；这些属于社区观点，并非已公布的路线图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AV1">AV 1 - Wikipedia</a></li>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>

</ul>
</details>

**标签**: `#AV1`, `#dav1d`, `#video codecs`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Epoch AI：英伟达 AI 芯片占用全球 6–9%的 EUV 产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的一项数据洞察估计，英伟达的 AI 芯片目前占用全球约 6–9% 的 EUV（极紫外）光刻产能，而 2023 年这一比例约为 1%。该数字来自 Epoch AI 对产能份额的估算，并非由独立测量得到的产出数据；所给材料未提供涉及的芯片型号、制程节点、具体统计时点，也未说明如何界定“AI 芯片”。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「EUV 产能为何成为共享瓶颈」** EUV（极紫外）光刻用于在晶圆上刻画最先进制程的电路层，是当前领先逻辑芯片与高带宽内存（HBM）量产都绕不开的工序，因此全球 EUV 机台的总产能是逻辑与存储厂商共同争用的稀缺资源。Epoch AI 于 2026 年 12 月 22 日发布的这份数据洞察正是以全球 EUV 产能为分母来估算 Nvidia AI 芯片的占用比例；据覆盖该洞察的报道，HBM 是这部分消耗的主要来源，这意味着 AI 加速器的需求会与存储供应链直接竞争同一批设备产能。

**「先进制程排产与供应集中度」** 按 Epoch AI 的估算，HBM 在 2026 年 EUV 总曝光量中的占比将从 2023 年的 2% 升至约 58%（当年总曝光量约 1260 万次，区间为 1080 万至 1470 万次），这说明面向 AI 数据中心的存储与加速器已经占用了全球 EUV 机时的大部分增量。对需要先进节点的其他产品而言，这意味着排产会更紧张、等待时间更长，也更容易受到价格波动影响。由于 ASML 是 EUV 光刻机的唯一供应商，其光学元件又由单一来源供应，这部分新增需求只能依靠一条供应商高度集中的供应链扩产来满足；而 ASML 已积压约 388 亿欧元的订单。

**「社区讨论」** 有评论者认为，EUV 光刻设备只有一家荷兰公司能够制造，并担心这是一个容易被波及的薄弱点；另有评论者称约一半的 EUV 产能用于 HBM（高带宽内存）制造，还认为这一轮以 AI 数据中心为主要买家的超高资本投入模式，与以往依靠通用硬件起步的创新路径已经不同。也有评论者追问剩余绝大部分产能究竟用于哪些产品。上述产能比例与判断均为评论者说法，未在所提供的材料中得到核实。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia EUV Capacity Share: 6-9% in 2026, Up From 1% | explainx.ai Blog</li>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Tech Bytes</li>
<li>EUV Lithography Supply Chain Risk: The Semiconductor Equipment Bottleneck 2026 | CES Intelligence</li>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Tech Bytes</li>
<li>ASML&#x27;s €38.8 Billion Backlog Tests EUV Supply Constraints—Can Production Keep Up With AI-Driven Demand?</li>

</ul>
</details>

**标签**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#supply chain`, `#NVIDIA`

---

<a id="item-tech-news-6"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式，尚待验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 声称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，而该猜想是七大千禧年大奖难题之一。相关结果已发布在 GitHub 上，距其 12 月 19 日提出较弱形式证明仅隔 6 天。这两份证明仍需独立审查和验证；OpenAI 称该模型过程中提出了两个新数学理论，其中一个理论单独构成了 4 篇配套长文，伦敦数学教授 Abhishek Saha 认为这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是七大千禧年大奖难题之一，它描述椭圆曲线有理点群的秩与对应 L 函数在 s=1 处零点阶数之间的关系；较弱形式通常只断言二者相等，更强形式则进一步要求该 L 函数首项系数与沙群、调节子等算术不变量给出精确公式。据 The Decoder 报道，OpenAI 于 12 月 19 日先公布了较弱形式的证明，仅 6 天后又宣称其 AI 已证明更强形式，且两项结果均尚未经过独立审查与验证。

**「使用前提」** 由于 OpenAI 明确表示这两份证明仍需独立审查和验证，数学家在引用这一结果前应先将其视为待验证的声称，而不是已经成立的定理；此前较弱形式的 Lean 证明是由外部团队按指定的 commit 进行核对的，因此对更强形式的复查同样需要锁定具体的仓库提交，并另行安排对模型提出的两个新理论的人工评议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/">OpenAI says its AI has now solved the stronger version of a ...</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/openai_bsd/">OpenAI&#x27;s proof of the strong Birch and Swinnerton-Dyer conjecture</a></li>
<li><a href="https://math.mit.edu/~drew/openai-bsd/">Verification files for Lean proofs of the weak Birch and ...</a></li>
<li><a href="https://www.unite.ai/openai-releases-model-generated-proof-of-bsd-rank-conjecture/">OpenAI Releases Model-Generated Proof of BSD Rank Conjecture</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，至 7.45 万亿元人民币；其中，电子设备制造商利润同比增长 103.1%。国家统计局称，人工智能相关设备的持续需求带动了利润增长；11 月当月工业企业利润同比增长 4.9%，低于前 11 个月累计增速。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 工业企业利润由国家统计局定期发布，是观察工业部门经营状况的官方指标。

**标签**: `#China macro data`, `#industrial profits`, `#electronics manufacturing`, `#AI hardware demand`, `#National Bureau of Statistics`

---