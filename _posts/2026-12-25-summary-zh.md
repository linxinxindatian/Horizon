---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 34 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [上游 anacron 被报告存在后门](#item-tech-news-1) ⭐️ 8.0/10
2. [TLS 漏洞串起 AirDrop 零点击攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh 用自定义 Metal 驱动支持 AMD RDNA3](#item-tech-news-3) ⭐️ 8.0/10
4. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-4) ⭐️ 8.0/10
5. [腾讯混元开源 Hy4.1 flash：强化办公与电脑操作](#item-tech-news-5) ⭐️ 8.0/10
6. [荷兰法院命令 Meta 停止销售智能眼镜](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置港股 IPO 并转向京东寻求纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 被报告存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

上游 anacron 被报告自 2025 年 12 月起存在后门，涉及 2.3-46 至 2.3-53 版本。社区评论指出，Debian 稳定版（trixie 为 2.3-43）不受影响，但 Debian testing/sid、Ubuntu 26.10 和 Kali Linux 曾发布受影响包；评论还称 Ubuntu 26.10 桌面版及 27.04 每日构建默认安装 anacron。评论称该后门从 /tmp 读取载荷，因此至少需要具备写入文件的权限。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是一个面向并非持续开机的机器（如台式机、笔记本）的定时任务调度器，通常以 root 身份运行，因此其中的缺陷会直接影响本机权限边界。据 CVE-2026-159651 与 GitHub 安全公告，该后门存在于 anacron 2.3-46 至 2.3-53 版本中，其中包括 Ubuntu 26.10（Stonking）所携带的 2.3-50ubuntu1，攻击者可通过在 /tmp 下放置匹配特定 SHA-256 哈希的内容触发以 root 执行。

**「影响与处置」** 运行 Debian testing/sid、Ubuntu 26.10 或 Kali rolling 的管理员应核对 anacron 版本是否落在 2.3-46 至 2.3-53 区间，受影响版本可在本地以 root 权限执行文件。据 ForeThreat 在 12 月 24 日通报，Kali rolling 和 Ubuntu 26.10 当时尚无已修补版本；CyberSIXT 同日指出 Debian testing 仍为 2.3-53，而修复版本仅出现在 Debian unstable。

**「社区讨论」** 评论中，mzajc 质疑为何要针对主要用于桌面和笔记本的 anacron 植入需从 /tmp 读取载荷的后门，eikenberry 则质疑为何这类对老旧稳定包没有实际价值的大改动会被合并。shmulc 称已在虚拟机中用无害载荷复现，发现 anacron 会添加邮件头使文件约为 4300 字节，因此按 4096 字节搜索 /tmp 会漏掉，并给出基于 Message-ID 的 grep 检查方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://github.com/advisories/GHSA-c8jf-mr46-qv4x">anacron 2.3-46 through 2.3-53, including 2.3-50ubuntu1 in ...</a></li>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>
<li>Anacron backdoor CVE-2026-159651 shipped in Debian and Ubuntu</li>

</ul>
</details>

**标签**: `#security`, `#supply chain`, `#open source`, `#Linux`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [TLS 漏洞串起 AirDrop 零点击攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

一篇安全研究文章描述了一条完整的零点击 AirDrop 攻击链，将 TLS 漏洞与 iOS PDF 查看器漏洞组合起来，从而无需用户交互即可触发攻击。现有材料没有给出具体的 TLS 实现、受影响的 iOS 版本、修复状态或是否已向 Apple 披露，也未提供独立验证结果。评论者认为，AirDrop 攻击与 PDF 查看器漏洞结合后的风险尤其严重。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 建立连接时会进行 TLS 身份验证，若验证逻辑存在缺陷，文件传输可能被诱导成无需接收方确认的 0 点击攻击入口。Calif 的研究页面把这项工作描述为一条完整的 0 点击 AirDrop 链，并另列出一条利用被盗设备凭据的第二攻击路径 \[tool-1-1\]；startuphub.ai 的报道则称该链针对 iOS 27.3，串入了编号 CVE-2026-114015 的 TLS 问题、一张受损证书和一条真实验证记录 \[tool-1-3\]。

**「影响」** 如果该攻击链在尚未修复的设备上成立，用户可能在未主动接收文件的情况下遭到攻击；但现有证据不足以确认受影响范围或补丁状态，因此管理员和用户需要关注 Apple 后续的修复与披露信息。

**「社区讨论」** 有评论者质疑，为何 iOS 的 PDF 查看器屡屡出现此类漏洞，并认为应将其放入沙箱。另有人询问，研究方是否也已向 Apple 披露所提到的三个关键 iOS 漏洞（包括沙箱逃逸），并指出即使开启 Lockdown Mode，设备虽然会先询问是否接受文件，伪造的身份仍然有效，请求可伪装成来自用户自己的设备或其他受信任设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>

</ul>
</details>

**标签**: `#security research`, `#iOS`, `#AirDrop`, `#exploit chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh 用自定义 Metal 驱动支持 AMD RDNA3](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一套 Arm 架构 Hackintosh 配置，关键是为 AMD RDNA3 GPU 编写自定义 Metal 驱动，为该配置提供苹果官方支持之外的图形驱动能力。该项目属于在缺乏官方驱动支持时进行的低层 GPU 适配；现有材料未披露所用 macOS 版本、具体显卡型号或性能数据。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** System76 Thelio Astra 是一台搭载 Ampere Altra Max 处理器的 Arm 工作站，并可运行 macOS；但在 Arm 平台上，macOS 的图形栈依赖 Apple 的 Metal，独立 AMD 显卡并非原生支持对象。要让这类显卡工作，需要为 Polaris、RDNA2 和 RDNA3 等 AMD 独显实现自定义 Metal 驱动，这也是该 Hackintosh 项目的关键前提。

**「影响」** 评论者 steelbrain 指出，Metal 未向驱动作者提供完整规范，并建议用 metal2vulkan 的一致性套件测试这类自定义驱动；该仓库的 conformance crate 可探测 Metal 库函数哈希，另有一个 PR 为 Mesa 26.2.4 上的 RDNA3 增加了默认关闭的 stand-in 选项。对于想复现或扩展这套 Arm Hackintosh/RDNA3 Metal 驱动的开发者，这提供了现成的验证与测试入口。

**「社区讨论」** 在 Hacker News 讨论中，steelbrain 建议用其 metal2vulkan 一致性测试套件验证该驱动，并指出 Metal 复杂且未向 GPU 驱动作者提供规范；georgeburdell 则反驳称苹果硬件最优、问题在操作系统。另有评论者表示，M1 出现及停用 Intel 支持后 Hackintosh 仍未消失，但实现成本可能更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>
<li>metal2vulkan/docs/API.md at master · steelbrain/metal2vulkan · GitHub</li>
<li>GitHub - steelbrain/metal2vulkan: Translate Metal shaders to Vulkan, also a Metal Device API backed by Vulkan · GitHub</li>
<li>Let RDNA3 GPUs stand in for the 780M on RADV, and share dma-buf imports by darrenintr · Pull Request #1 · darrenintr/metal2vulkan · GitHub</li>

</ul>
</details>

**标签**: `#hackintosh`, `#arm`, `#metal`, `#gpu-drivers`, `#amd-rdna3`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

据 Vectorwire 报道，英伟达 CEO 黄仁勋称公司现在将成为前沿 AI 模型公司，即直接进入前沿模型开发。报道未提供模型名称、发布时间、训练资源或商业安排等细节，现有材料仅能确认这一表态，无法确认具体计划已落地。若该计划推进，英伟达将从主要向模型公司供应芯片的厂商，变成这些客户的潜在模型层竞争者。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 在 AI 产业链中，Nvidia 长期为前沿模型公司提供训练芯片，而 OpenAI、Anthropic 等客户也在评估自研 GPU 或 ASIC，以降低对单一供应商的依赖。据多家媒体报道，黄仁勋是在 2026 年 12 月 22 日前后的采访中作出“成为前沿 AI 模型公司”这一表态的。

**「对客户的影响」** 对英伟达客户而言，最直接的变化是算力获取方式从买断转向租用：据报道，黄仁勋表示公司将在供应链中保留技术所有权，并在存在疑问之处以出租方式交付芯片，这意味着部署方不再拥有所用硬件。若英伟达同时成为前沿模型开发者，OpenAI、Anthropic 这类既是芯片买方又是模型竞争者（还可能自研 GPU 与 ASIC）的公司，将同时面对供应依赖与直接竞争两重关系；但相关表态目前出自采访报道，尚无具体产品、时间表或定价细节。

**「社区讨论」** 评论区的讨论集中在几点：有评论者认为，黄仁勋正借芯片追踪与监管压力推动从卖产品转向“租产品”的硬件订阅模式；也有人担心，英伟达与 OpenAI、Anthropic 等现有客户竞争可能反噬自身，因为后者可能自研 GPU 或 ASIC。另有评论指出，工厂机器人等场景出于延迟、安全和断网连续性更倾向本地推理硬件，而能否招募到训练前沿模型的顶尖人才，可能是英伟达进入该领域的主要障碍。

<details><summary>参考链接</summary>
<ul>
<li>Huang: Nvidia Will Now Be a Frontier AI Model Company — Vector Wire</li>
<li>Jensen Huang: Nvidia will be a frontier AI model company - Sulat AI &amp; Tech News</li>
<li>Jensen Huang says Nvidia will now be a frontier AI model company | Tech Bytes</li>
<li>Nvidia Chip Tracking: Huang Owns, Rents at $0 Upfront</li>
<li>Nvidia&#x27;s chip-ownership shift fits supply-chain control more than congressional positioning — Main Street Independent</li>
<li>Jensen Huang says Nvidia will rent chips and push into frontier AI</li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#AI industry`, `#hardware-as-a-service`, `#competition`

---

<a id="item-tech-news-5"></a>
### [腾讯混元开源 Hy4.1 flash：强化办公与电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 8.0/10

腾讯混元团队于 12 月 24 日发布并开源 Hy4.1 flash，重点面向日常办公、前端开发和电脑操作场景。该模型总参数为 2200 亿，每个 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文；官方称其在 OSWorld 2.1 上的任务成功率达 74.9%，较 Hy4 flash 提升 6.8 个百分点。Hy4.1 flash 的定价与 Hy4 flash 持平；旗舰 Hy4 同步更新，减少过度思考、节省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 是腾讯混元 Hy 系列的迭代版本，其对比基线为此前的 Hy4 flash；同一代产品还包括旗舰 Hy4。该系列以总参数量和每 token 激活参数量分别描述模型容量与单次推理的计算开销，而 OSWorld 2.1 则用于衡量智能体在桌面环境中完成操作任务的成功率。

**「对开发者的影响」** 开发者现在可以从 Hugging Face 获取 Hy4.1 flash 的开放权重，在自有环境中部署电脑操作类智能体；其 100 万 token 上下文适合处理长文档和多步骤前端开发等任务。API 定价与 Hy4 flash 持平，因此调用成本不会因此上升。与 OSWorld 2.1 相关的 74.9% 成功率为腾讯自行报告；该基准包含 108 项长流程电脑操作任务，公开榜单记录的是部分任务的分数。若要以该指标比较方案，需在相同任务集与评测器配置下自行复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/benchmarks/osworld-2-1">OSWorld 2.1 leaderboard: partial scores on all 108 tasks</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#multimodal LLM`, `#computer-use agents`, `#model release`, `#Tencent`

---

<a id="item-tech-news-6"></a>
### [荷兰法院命令 Meta 停止销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院已下令 Meta 停止在荷兰销售其智能眼镜，路透社于 12 月 24 日报道了这一裁决。现有材料没有说明禁令的完整适用范围、期限，以及是否涉及已售出的设备或零售商。评论中引述的判决理由显示，争议集中在可穿戴摄像头如何影响旁观者对拍摄行为的判断。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 这项禁令针对 Meta 带摄像头的智能眼镜：隐私组织 Offlimits 与 The Firewall 通过荷兰简易诉讼（kort geding）寻求禁止销售，法院认定此类设备可在他人在不知情或未同意的情况下拍摄，构成不可接受的隐私威胁。据 Al Jazeera、Cyprus Mail 和 CNN 报道，裁决要求 Meta 立即停止在荷兰销售相关产品。

**「影响」** 如果该命令持续有效，Meta 在荷兰的智能眼镜销售将暂停，荷兰消费者暂时无法通过本地渠道购买；现有材料没有说明禁令期限或后续程序，因此影响会持续多久仍不明确。

**「社区讨论」** 一名评论者援引判决理由称，问题在于旁观者以后必须判断一副“看起来正常”的眼镜是否其实是 Meta 眼镜，并检查是否能看到 LED 灯。另有评论者质疑，商店监控和放在口袋里的手机也在拍摄，为什么只针对智能眼镜；还有评论者称荷兰刑法已禁止秘密拍摄陌生人和录制音频，并指出本案也起诉了 Luxottica、涉及 Ray-Ban 品牌。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://cyprus-mail.com/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-in-the-netherlands">Dutch court orders Meta to halt sales of smart glasses ... | Cyprus Mail</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy`, `#Meta`, `#regulation`, `#Netherlands`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置港股 IPO 并转向京东寻求纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士称，追觅已搁置 2027 年赴港上市计划（前轮估值约 700 亿元），并在地方国资基金审批收紧后收缩业务、转向京东寻求纾困。报道称，其旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元；员工人数在四个月内减少约 1 万人，降至 1.3 万人。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅 2017 年创立于江苏苏州，以扫地机器人等智能清洁电器打开海外市场，业务已覆盖 120 多个国家，海外营收占比接近八成。追觅的扩张高度依赖其关联投资平台“天空工场创投”管理的基金，据证券时报旗下数据平台统计，该平台管理 29 只基金、规模约 252 亿元，且几乎都有地方国资出资。

**「受影响方」** 京东注资后，追觅部分员工仍在等待工资与离职补偿，供应商也在等待货款兑付，表明这轮收缩的成本正传导至员工和上游企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zaokanbao.com/news/china/202612/2487745.html">下午察：京东出手相助， 追 觅 能缓过来吗？_ 联合早报网</a></li>
<li><a href="https://egs.stcn.com/news/detail/2291148.html">追觅系背后“天空工场创投”：29只基金规模超200亿元，几乎都有地方国资...</a></li>
<li>京东宣布向追觅科技注资30亿元纾困，追觅启动复产并收缩业务</li>
<li>京东决定向追觅科技注资，帮助其尽可能走出困境！实探追觅阵痛：员工数量近腰斩，供应商蹲守求兑付_澎湃号·媒体_澎湃新闻-The Paper</li>

</ul>
</details>

**标签**: `#追觅`, `#地方国资基金`, `#IPO搁置`, `#企业纾困`, `#裁员重组`

---