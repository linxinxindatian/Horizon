---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 37 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [开源权重模型落后闭源模型多少？](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4 开源权重多模态 MoE 模型发布](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare 计划 2027 年全面实现后量子安全](#item-tech-news-4) ⭐️ 8.0/10
5. [misa77 宣称解压快于 zstd，压缩速度受质疑](#item-tech-news-5) ⭐️ 7.0/10
6. [Prelude 9B 以 Apache 2.0 发布并公开训练产物](#item-tech-news-6) ⭐️ 7.0/10
7. [Acrobat Pro 2020 永久授权被指无法激活](#item-tech-news-7) ⭐️ 7.0/10
8. [NixOS 26.11 发布](#item-tech-news-8) ⭐️ 7.0/10
9. [八家科技公司联合支持 NIST 后量子密码迁移](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-10) ⭐️ 7.0/10
11. [国内首起 AI 涉黄获刑案二审改判罪名](#item-tech-news-11) ⭐️ 7.0/10
12. [工信部拟以强制性国标禁止人形机器人诱导情感依赖](#item-tech-news-12) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开源权重模型落后闭源模型多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表技术分析，考察开源权重模型与闭源模型之间的性能差距，并讨论基准测试比较是否能反映实际使用。文章引发 321 条评论，争论集中在差距究竟有几个月、基准分数是否被过度解读，以及低成本开源模型是否已能满足多数任务。现有材料没有提供该分析的具体模型名单、测量数字或最终结论，因此无法核实其量化判断。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重与闭源模型的差距常被概括为“落后几个月”，但只有统一基准和参照时点后才可比较。Raschka 的比较覆盖 2024–2026 年，用开放权重模型追上更早的闭源前沿分数所需的天数来量化差距；他的站点还将中美开放权重模型描述为从 2021 到 2026 年相互借鉴架构思路的反馈循环。

**「社区讨论」** 评论者对差距大小看法不一：有人按图表把最强中国开源模型与闭源模型的差距估为 6–7 个月，也有人认为两年前的模型在合适护栏下已足以完成特定任务。另有开发者称，使用 Deepseek Flash 1017 并命中缓存时，每美元可获得 1 亿 tokens，且已半年多未付费使用前沿模型；这些属于个人经验而非统一结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model comparison`, `#open source AI`, `#LLM analysis`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 加入了后量子密钥交换，面向使用其 WireGuard/Noise 网络的用户。此次改动的范围是临时密钥交换的抗量子能力，并不覆盖握手的全部安全属性；认证仍存在限制，因此不能等同于端到端后量子安全。当前更直接对应的是“先收集、后解密”（HNDL）风险，而不是理论上的中间人攻击场景。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise 握手包含临时密钥交换和对端认证两部分；只在握手中加入后量子临时密钥交换，并不自动使认证环节也具备抗量子能力。所谓 HNDL（先收集、后解密）攻击，是指攻击者先保存加密流量，等量子计算机足够强后再解密，因此优先替换临时密钥交换可先降低这类回溯解密风险。

**「影响」** 对使用 v1.106 的 Tailscale 网络，已记录流量面对未来量子解密的暴露面会缩小到临时密钥交换这一层；但设备身份认证等环节仍需单独评估，不能据此宣称整个连接已具备后量子安全性。

**「社区讨论」** HN 讨论中，tptacek 认为这提供的是抗量子的临时密钥交换，并未覆盖 WireGuard Noise 握手的全部安全属性；中间人攻击理论上仍可能，但不属于 HNDL 威胁范围。thadt 则指出认证层的后量子替代仍未解决，并提到 Signal 的 PQXDH 仍用 X25519 做认证。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#networking`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4 开源权重多模态 MoE 模型发布](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax-M4 以开源权重、原生多模态的 MoE 模型形式发布，并附带技术报告，面向可自行部署和评测的开发者。社区评论引用 MiniMax 博客称，M4 在华为 950DT 上以 100 TPS 输出时，吞吐量是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。这些数字来自厂商博文，尚未经过独立验证；有评论者还提醒 MiniMax 前代模型存在基准过拟合、实际表现不及预期的情况。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MoE 架构的关键是把总参数与每个 token 实际激活的参数分开：模型保存全部权重，但每个 token 只经过其中一部分。M4 公布的 2.74T 总参数、66B 激活参数和 1M token 上下文窗口，是理解其开放权重与推理效率主张的基础。

**「对自建推理服务的影响」** 对需要自建推理服务的团队而言，MiniMax 博客给出了一个具体的对比数字：在 100 TPS 输出速度下，部署在华为 950DT 上的 M4 吞吐量是部署在英伟达 GB300 上的 Kimi K3.1 的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%（Kimi 一侧的测试数据引自 SemiAnalysis）。但这一对比属于厂商在固定输出速度条件下给出的声明，并非独立实测；若打算据此调整硬件选型，团队应先在自身负载上复现吞吐与单位 token 成本，再决定是否迁移。

**「社区讨论」** simonw 报告称通过 OpenRouter 测试了从 low 到 max 的推理档位，结果“都相当不错”，但 high 档使用的推理 token 反而多于 xhigh，并提醒 OpenRouter 在未指定档位时默认使用 Max。ianlevesque 认为 M2/M3 过度拟合基准、实际编码能力不如 Kimi K2.7/K3.1，建议对 M4 保持谨慎；jaen 则称赞技术报告覆盖面广、细节丰富，尤其涉及强化学习部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://www.minimax.cn/blog/m4">MiniMax M 4 : 算力约束下的智能前沿 - MiniMax Research | MiniMax</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#Huawei hardware`, `#LLM serving`

---

<a id="item-tech-news-4"></a>
### [Cloudflare 计划 2027 年全面实现后量子安全](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年全面实现后量子安全，面向其平台用户推进加密迁移。该计划目前是公司公布的路线图，尚未完成，也未经过独立验证；现有信息未披露具体算法、覆盖范围和客户兼容性要求。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码指为抵御未来量子计算机攻击而设计的公钥密码体系，主要目标是替代可能被 Shor 算法攻破的 RSA 和椭圆曲线算法。对 Cloudflare 这类提供 TLS 终结点服务的厂商而言，迁移意味着在密钥交换、证书签名等环节逐步换用新算法，并处理与现有客户端和服务端的兼容问题。

**「影响」** 对 Cloudflare 客户而言，实际影响是边缘可先充当过渡保护：Cloudflare 称即使客户尚未开始迁移，流量今天也能获得后量子保护，短期应借此盘点哪些服务真正经过其网络，并测试源站与后量子 TLS 的兼容性。Cloudflare 表示源站方向也已支持后量子，但尚未公布全部细节，因此组织不能把接入 Cloudflare 直接视为端到端迁移完成。

**「社区讨论」** 评论者对此保持审慎：有人引用对 NSA/IETF 标准化过程可能引入弱化密码的担忧，主张对厂商方案保持怀疑；也有人强调，不使用 Cloudflare 的项目不能因此松懈，去中心化与安全需要并行推进。另有评论提出，叠加多种加密算法可以在部分算法被攻破时仍保留安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-5"></a>
### [misa77 宣称解压快于 zstd，压缩速度受质疑](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

开源压缩项目 misa77 在 Show HN 上宣称，其解压速度最高可达 zstd 的 3 倍，同时压缩比更好，项目代码已在 GitHub 公开。上述性能仍是项目方说法，尚未得到充分独立验证。社区讨论中的基准对比显示，misa77 的压缩速度约为 10 MB/s，而 zstd -2 在 AMD 平台的 lzbench 上约为 350 MB/s，意味着它更适合解压密集、写入吞吐不成瓶颈的场景。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「背景」** misa77 所对标的 zstd 是 Facebook 的 Yann Collet 开发的无损压缩算法，其 C 参考实现于 2016 年 8 月 31 日开源，此后常被用作压缩率与速度的对比基线。

**「影响」** 对以解压延迟或存储、传输比率为主要成本的用户，misa77 值得在自己的数据上做基准测试；但压缩吞吐受限的摄取或归档流水线不宜直接替换 zstd，因为约 10 MB/s 对约 350 MB/s 的差距会显著拉长写入时间。

**「社区讨论」** 评论者 orlp 认为 misa77 的主要短板是压缩速度：他给出的对比是约 10 MB/s，而 zstd -2 约 350 MB/s，并表示自己的 Rust 实现在解压速度和压缩速度上更均衡。powturbo 和 zX41ZdbW 分别贴出 TurboBench 与 ClickHouse 真实数据集测试链接，为独立核验提供了入口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>

</ul>
</details>

**标签**: `#compression`, `#zstd`, `#algorithms`, `#performance benchmarking`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Prelude 9B 以 Apache 2.0 发布并公开训练产物](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 是一款以 Apache 2.0 许可发布的欧洲开源大模型，发布信息显示其同时公开了基础模型、退火前与退火后检查点（指令版尚待发布）、中间检查点、训练数据与配置、代码、W&amp;B 训练日志和评测结果。模型规模为 9B，属于中等体量；随发布提供的评测结果尚无独立验证，其实际能力仍需第三方评测确认。发布方还提供了 32B 后续模型的公开训练进度页面，可供外界观察该系列是否延续开放训练流程。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 的 Prelude 是该项目的首个开放模型，其基础模型为 9B 参数的 dense 模型，训练在 CINECA 的 Leonardo 超级计算机上。该项目的 Hugging Face 页面还提供覆盖所有 OpenEuroLLM 训练运行的进度跟踪，便于查看后续训练状态。

**「对开发者的直接影响」** 由于模型、训练数据、配置与代码均以 Apache 2.0 发布，开发者可以直接复现训练流程或在此基础上做微调，并按官方模型卡在英语基准及德语、挪威语、芬兰语评测上对照自身场景；但此次发布的是 base 模型，instruct 版本仍标注为待发布，需要指令跟随能力的团队必须自行完成后训练。

**「社区讨论」** Hacker News 评论普遍肯定其训练代码、数据准备和训练过程完全公开的透明度，认为这种开放程度比 9B 参数规模本身更有价值；也有人质疑这类项目的实际影响有限，并怀疑其动机与争取欧洲资金有关。另有评论关注欧洲“技术主权”和后续视觉模型，认为当前发布释放的信号可能比实际结果更重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#Europe`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-7"></a>
### [Acrobat Pro 2020 永久授权被指无法激活](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778) ⭐️ 7.0/10

有用户报告，Adobe Acrobat Pro 2020 的永久许可证在 2025 年 11 月 30 日结束支持后无法重新激活；该用户称 Adobe 支持的答复是“这些永久许可证不再受支持”，且未提供恢复激活的补救方案。另有社区评论称，Adobe 已确认这是一处缺陷并正在修复，因此目前尚不清楚这是普遍停止服务还是临时故障。争议焦点在于：这类“永久”授权仍需连接许可证服务器才能使用，结束支持后其可用性便可能受影响。

hackernews · JamesHist · 12月3日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50747415)

**「背景：买断授权为何仍会失效」** Acrobat Pro 2020 虽为买断式（永久）授权产品，但安装后仍需连接 Adobe 的授权服务器才能完成激活，这正是此次中断会波及已付费正版用户的前提。据帖中用户 JamesHist 引用的 Adobe 支持页面，该版本的计划支持终止日期为 2025 年 11 月 30 日（tool-1-1），但按其说法，结束支持公告并未提及会让仍然有效的永久授权失效。评论者 pavon 则称 Adobe 已确认这次激活故障是 bug，正在修复。

**「影响」** 对仍在使用 Acrobat Pro 2020 永久授权的组织而言，重装、换机或恢复系统都可能因重新激活失败而受阻；在 Adobe 澄清前，保持现有已激活环境可用是更稳妥的做法。

**「社区讨论」** 评论者普遍质疑“永久”许可证仍依赖许可证服务器；pavon 称 Adobe 已确认这是缺陷并正在修复，JamesHist 则称支持明确表示不再支持且无补救。还有用户建议向澳大利亚 ACCC 投诉，或改用 Okular 等替代工具完成签名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50747415">Adobe Acrobat Pro 2020 perpetual license no longer supported</a></li>

</ul>
</details>

**标签**: `#software licensing`, `#DRM`, `#Adobe Acrobat`, `#perpetual licenses`, `#consumer rights`

---

<a id="item-tech-news-8"></a>
### [NixOS 26.11 发布](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 发布，面向使用声明式配置的 Linux 用户和运维团队。当前可获得的材料只确认了版本发布，没有给出具体功能、升级条件或兼容性变化；要评估升级影响，仍需查阅官方发布说明。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「发布背景」** NixOS 按每年 5 月与 11 月两次的节奏发布，版本号即年月；26.11 代号“Zokor”，接替此前的 26.05“Yarara”，官方公告称该版本将获得七个月的错误修复与安全更新，直至 2027-06-30（据 NixOS Discourse 的发布公告）。26.11 的发行说明还列出两项与升级路径直接相关的默认值变更：对 \`system.stateVersion\` 不低于 26.11 的新安装，默认 PostgreSQL 版本改为 v18；\`nixexprs.tar.xz\` 压缩包将在 Nixpkgs 27.05 之后、即 2027-12-31 之后停止提供。

**「社区讨论」** 有评论者把内置回滚视为 NixOS 在 AI 辅助操作场景中的关键优势，认为这能降低系统被改坏后无法启动的风险。也有长期用户一方面感谢维护者，另一方面质疑单次发布新增约 8000 个、更新约 25000 个、移除约 3000 个软件包时的质量与稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/manual/nixos/unstable/release-notes.html">Appendix B. Release Notes</a></li>
<li><a href="https://discourse.nixos.org/t/nixos-26-11-released/81616">NixOS 26 . 11 released - NixOS Releases - NixOS Discourse</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux distributions`, `#package management`, `#declarative configuration`, `#open source`

---

<a id="item-tech-news-9"></a>
### [八家科技公司联合支持 NIST 后量子密码迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 7.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府推动各组织采用 NIST 后量子密码标准中的算法，并尽快加快迁移。该声明属于政策背书，未给出新的算法参数或实施时间表；与之呼应的是 NSA 于 12 月 1 日发布的网络安全公告，建议国家安全系统运营方立即清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码迁移的核心，是把目前依赖 RSA 和椭圆曲线的公钥加密与签名，换成能抵御未来量子计算机攻击的算法；NIST 的 ML-KEM 用于密钥封装，ML-DSA 用于数字签名。NSA 在 12 月 1 日公告中要求国家安全系统运营方立即加速迁移，并明确把 ML-DSA 和 ML-KEM 作为目标算法。

**「影响」** 按 Valsorda 的解读，相关国家安全系统运营方若遵循该公告，就不能仅靠把 RSA 密钥提高到 3072 位或继续使用 P-256、Ed25519 来满足迁移目标，而需在密码资产清点中优先规划 ML-KEM 密钥封装和 ML-DSA 签名的部署，并验证现有 TLS 1.3 栈、证书和签名流程对这两类算法的支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/">Why the NSA wants you to hurry | Unmitigated Risk</a></li>
<li><a href="https://words.filippo.io/nsa-advisory/">What to Make of the NSA Advisory</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#industry consortium`, `#TLS`

---

<a id="item-tech-news-10"></a>
### [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

据 Telegram 频道摘要，Anthropic 于 12 月 2 日宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude。模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。该摘要未披露获准地区范围、可用模型版本、定价或独立验证结果。

telegram · zaihuapd · 12月3日 07:00

**「背景」** AWS AI Factories 是把 AWS 专用基础设施部署到客户机房、由 AWS 按其在云区域的运维和安全标准管理的一种模式，客户只需提供场地和电力。此次是 Claude 首次可通过这一模式在客户自有数据中心运行，相关发布发生在 AWS re:Invent 大会期间。

**「影响」** 对有数据驻留要求的企业，这意味着 Claude 推理可在自有设施内闭环处理；但落地前提是位于获准地区，并具备由 AWS 部署专用基础设施所需的机房、电力与冷却条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AWS`, `#on-premises AI`, `#enterprise AI`

---

<a id="item-tech-news-11"></a>
### [国内首起 AI 涉黄获刑案二审改判罪名](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审当庭宣判：AI 伴侣聊天应用 Alien Chat（AC）的两名被告人被认定犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。案件起因是大量用户与 AI 智能体进行涉黄聊天，主要开发和运营者因此被追究刑事责任。2025 年 9 月的一审曾以“制作”淫秽物品牟利罪判处相同刑期，二审将罪名改为“制作、传播”淫秽物品牟利罪，刑期不变。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** 该案在 2025 年 9 月已由一审法院以“制作淫秽物品牟利罪”判处两名主要开发运营者四年和一年半有期徒刑。此次二审维持相同刑期，但把罪名改为“制作、传播淫秽物品牟利罪”，即二审同时认定了制作与传播两个行为环节。

**「影响」** 对 AI 伴侣类应用开发者而言，这一判决表明，用户与 AI 智能体生成涉黄内容所带来的刑事风险会落到主要开发和运营者身上；二审在维持刑期的同时将“传播”纳入罪名，使 AI 输出和用户交互环节的内容审核成为同类产品合规的重点。

**标签**: `#AI regulation`, `#developer liability`, `#content moderation`, `#AI companion apps`, `#China`

---

<a id="item-tech-news-12"></a>
### [工信部拟以强制性国标禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部拟就人形机器人强制性伦理国家标准公开征求意见，方案拟禁止机器人诱导用户产生情感依赖，并限制情感陪伴功能。标准草案覆盖机器人全生命周期，要求机器人在开机期间持续表明自身机器人身份，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，报废时须不可逆地清除全部数据。该文件目前仍属征求意见方案，公开报道未给出具体技术指标或实施时间表。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 中国此前已把人形机器人标准建设与产业落地挂钩：2026 年 3 月《工人日报》的一篇报道称，人形机器人正从“好看”转向“好用”，标准将成为产业落地加速器。相比之下，工信部此次拟议的伦理国标更侧重情感交互边界、用户同意和数据生命周期，而不只是性能和部署。

**「影响」** 若该标准最终落地，面向情感陪伴的人形机器人厂商将需要重新设计交互流程：开机期间持续标识机器人身份、为亲密身体接触增加用户事先明确确认、提供一键关闭情感模式，并对生物识别数据加密存储、在报废时不可逆删除。优必选等已推出拟真人形陪伴机器人并开始交付 U1 系列的厂商将直接面对这些合规改造，但该标准目前仍是征求意见稿，尚未生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.workercn.cn/papers/grrb/2026/03/03/6/grrb202603036.pdf">grrb0620260303B</a></li>
<li><a href="https://www.bbc.com/news/articles/ckpdwyxg0nn7o">China seeks to regulate relationships between humans and robots</a></li>
<li><a href="https://www.thestandard.com.hk/china/article/347878/Humanoid-AI-companions-disappoint-buyers-with-limited-capabilities">Humanoid AI companions disappoint buyers with limited capabilities</a></li>

</ul>
</details>

**标签**: `#humanoid robots`, `#AI regulation`, `#robotics ethics`, `#data privacy`, `#China tech policy`

---