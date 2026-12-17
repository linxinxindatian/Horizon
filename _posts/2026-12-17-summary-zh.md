---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 41 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [苹果修复 CVE-2026-86990 相机权限绕过漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [四州总检察长起诉多家中美 AI 公司，寻求强制安全监管](#item-tech-news-2) ⭐️ 8.0/10
3. [Oracle 修复潜伏 24 年的 Oracle24Shell 远程代码执行漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [吉林大学两团队独立实现 270K 以上高压超导](#item-tech-news-4) ⭐️ 8.0/10
5. [Google 推出网络安全模型 Gemini Titanium](#item-tech-news-5) ⭐️ 8.0/10
6. [加拿大通过 C-22 法案，Windscribe 宣布退出加拿大](#item-tech-news-6) ⭐️ 7.0/10
7. [Anna&\#x27;s Archive 被指终结，社区关注存档去留](#item-tech-news-7) ⭐️ 7.0/10
8. [fast.ai 文章：AI 或冲击问题发现研究](#item-tech-news-8) ⭐️ 7.0/10
9. [Redis 确认：26 个客户数据库的约 8.4 MB 备份被取走](#item-tech-news-9) ⭐️ 7.0/10
10. [Google 发布 Gemini Live 1 与 Live Duplex 1 语音模型](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [苹果与美光达成 85 亿美元内存协议](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [苹果修复 CVE-2026-86990 相机权限绕过漏洞](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

苹果已修复 CVE-2026-86990，该漏洞允许 iOS 应用在用户点击“不允许”拒绝相机权限后仍访问相机。修复覆盖 iOS、iPadOS、macOS 和 visionOS；评论中引述的文章内容称，修复于 2026 年 10 月 26 日随 iOS/iPadOS 27.2、26.7.2 和 18.7.11，macOS 27.2 和 26.7.2，以及 visionOS 27.2 发布。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 根据 CVE 记录，CVE-2026-86990 被归类为 CoreMedia 的访问限制缺陷：恶意应用可能在未获用户许可的情况下访问摄像头，受影响平台包括 iOS 和 iPadOS。苹果对该问题的修复方式是改进访问限制。

**「影响」** 尚未安装修复版本的用户不能仅依赖系统的相机权限提示阻止应用采集画面，应升级到包含修复的 iOS/iPadOS、macOS 或 visionOS 版本。

**「社区讨论」** 一名自称曾在 Apple FaceTime 团队工作的评论者称，绿色相机指示由使用相机的应用进程所具备的权限控制，具备该级别访问权限的进程可以访问相机，不能仅凭指示判断权限拒绝是否有效；另一名评论者则称相机指示并非硬件强制，并援引 Apple 安全博客称只有 iPhone 18 和 Duo 强制实施相关机制。还有用户报告应用在未获定位权限或未获允许打开外部应用时仍有访问迹象，但这些属于个人经历，尚不能证明与 CVE-2026-86990 有关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permissions`, `#vulnerability disclosure`, `#privacy`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [四州总检察长起诉多家中美 AI 公司，寻求强制安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

据 CNBC 报道，美国罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面、智谱等中美 AI 公司，指控它们在竞相开发更先进模型时未妥善处理已有安全问题。四州请求法院强制实施独立安全监管、认定公司须为模型造成的损害担责，并保护举报人。四州还申请初步禁令，要求在美国公司“证明其系统足够安全”前，禁止其训练或发布前沿模型；这是诉讼请求，法院尚未裁定。总检察长称，AI 公司不应充当自身的安全检查员，竞争压力不能成为危害公共安全的理由。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 按照四州总检察长的说法，前沿 AI 公司目前充当自身的安全检查员；此次诉讼要求法院强制引入独立监管，以改变这一把关模式。州总检察长办公室的公告确认，案件提交至美国罗德岛联邦地区法院，被告包括 Alphabet、Anthropic、Google、OpenAI、Meta、SpaceX 的关联实体，以及阿里巴巴、DeepSeek、月之暗面（Moonshot AI）和 Z.ai。

**「影响」** 若罗德岛联邦地区法院批准初步禁令，Anthropic、OpenAI、Meta、SpaceX 和 Alphabet 这五家美国被告在“证明系统足够安全”之前将不得训练或发布前沿模型，依赖这些模型的应用开发者和企业客户需要为发布节奏停滞或迭代放缓做准备；中国被告阿里巴巴、DeepSeek、月之暗面、智谱则面临美国州级诉讼带来的合规与美国市场部署的不确定性。四州还要求法院认定公司须为模型造成的损害担责并保护举报人，这意味着被告需要准备安全举证材料并检视内部举报人政策。目前这些均属诉讼请求，尚未经法院裁定；此前 2026 年 11 月已有非营利倡导团体依加州不公平竞争法起诉 AI 公司并要求冻结新模型发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent">Attorney General Neronha, bipartisan coalition sue AI ...</a></li>
<li><a href="https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/">Attorney General Raúl Torrez Leads Bipartisan Lawsuit Against ...</a></li>
<li>Advocacy groups sue AI giants to freeze new models, warning of ...</li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#policy`

---

<a id="item-tech-news-3"></a>
### [Oracle 修复潜伏 24 年的 Oracle24Shell 远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了数据库漏洞 CVE-2026-127507（代号 Oracle24Shell），该漏洞在 Oracle XML DB 组件中潜伏约 24 年，CVSS 评分为 9.8。攻击者无需账号即可通过 HTTP 认证头解析中的整数下溢触发越界写，进而远程执行系统命令；除常规 Web 接口外，漏洞也可经由默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本包括 19.3 至 19.32、21.3 至 21.24，以及 23.4.0 至 23.26.3（含 Free 版）；19c 和 23ai 应分别升级至 19.33 和 23.26.4 及以上版本，21c 需安装 12 月补丁。目前暂未发现明确在野利用，但已有技术分析和第三方利用代码流出。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是 Oracle Database 中负责 XML 数据存储与网络访问的组件，其 Web 接口和默认 1521 端口的数据库监听器都可能成为外部访问入口。Oracle 通过季度关键补丁更新（CPU/CSPU）集中修复这类组件漏洞，12 月更新即覆盖 19c、21c 与 23ai 的相关受影响版本。

**「修复影响与处置」** 运行受影响版本的管理员需要尽快安装对应补丁，并收紧默认 1521 端口的网络访问范围，以降低未认证远程代码执行风险。已停止支持的 9.2、10.2 等老旧版本同样存在同源底层缺陷，但官方不再提供常规补丁，因此相关环境需升级至受支持版本或严格限制网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-127507">CVE-2026-127507 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/cve/CVE-2026-127507">CVE-2026-127507 | Tenable®</a></li>
<li><a href="https://hol.org/blog/oracle-xml-db-127507">Oracle XML DB flaw CVE-2026-127507 (Oracle24Shell) needs no login</a></li>

</ul>
</details>

**标签**: `#Oracle Database`, `#CVE-2026-127507`, `#Security Vulnerability`, `#Remote Code Execution`, `#Patch Management`

---

<a id="item-tech-news-4"></a>
### [吉林大学两团队独立实现 270K 以上高压超导](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队分别在高压富氢的镧-钪氢化物中独立观测到 270K 及以上的超导转变，刷新了氢基超导体的转变温度纪录，两篇论文同期发表于《自然》。刘广韬团队依据马琰铭的设计思路和刘寒雨的理论预测，制备出笼型化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上的超导转变；黄晓丽团队则在立方结构 La-Sc-H 体系中确认了 270K 及以上的超导，并通过氢氘同位素替换使转变温度降低约 72K，用以验证氢原子振动的关键作用。报道未给出实验所需压力数值，也未提供常压条件或独立复现结果，因此这仍属于高压实验进展，而非已验证的常压应用材料。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 氢基超导体通常需要在高压条件下才能实现超导。此前公认转变温度最高的材料是高压下的十氢化镧（LaH₁₀），在约 150 GPa 下转变温度约为 250 K，仍低于室温；此次报道的高压 La-Sc-H 富氢化合物把这一指标提高到 270 K 及以上。

**「研究影响」** 两项结果把氢氘同位素替换带来的超导转变温度位移作为判断氢基超导机制的实验依据，可供后续设计筛选更高转变温度的富氢化合物；但相关测量依赖高压环境，材料合成与表征条件尚不完整，走向常压器件应用前仍需明确压力要求并接受外部重复验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Room-temperature_superconductor">Room- temperature superconductor - Wikipedia</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials-science`, `#condensed-matter-physics`, `#research-results`, `#hydrogen-rich-hydrides`

---

<a id="item-tech-news-5"></a>
### [Google 推出网络安全模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google 发布前沿网络安全模型 Gemini Titanium，并表示该模型在网络防御方面具备业界领先性能。模型通过 Fairwind Program 新增的 Fairwind Beacon 层级向经过额外审查的获批合作伙伴开放，目前已在部分内部团队部署，并与 Wiz、Mandiant 及 Google 安全运营团队开展测试。Google 称，五组安全研究人员在早期测试中用该模型于 48 小时内发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理。上述性能与测试结果均为 Google 单方面提供，现有材料未包含独立验证或更详细的技术指标。

telegram · zaihuapd · 12月17日 01:38

**「背景」** Fairwind 计划是 Google 面向网络防御提供 Gemini 模型的受控开放项目；此次新增的 Fairwind Beacon 层级纳入具备前沿网络安全能力的模型，并配套更严格的治理和针对性防护措施。据 Wiz 介绍，Titanium 将通过 Fairwind Beacon 向获批的网络防御合作伙伴提供，并计划在未来几周接入 CodeMender，同时为 Red Agent Penetration Testing 的新 swarm 能力和 Scan for Good 提供支持。

**「影响」** 由于 Gemini Titanium 仅面向通过额外审查的获批合作伙伴，未获准入的机构无法直接使用该模型，只能继续依赖现有安全工具、通用模型或获批合作伙伴的服务。

**「社区讨论」** 有评论者质疑，为何逆向工程似乎被视为比渗透测试更危险，尽管防御方需要快速解析恶意脚本和可执行文件以判断影响；也有人担心此类模型主要面向大型成熟机构，准入审查会把小型初创企业和非企业开发者排除在外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models ... — Google DeepMind</a></li>
<li><a href="https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz">Gemini Titanium : Frontier AI for Penetration Testing | Wiz Blog</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#cybersecurity`, `#zero-day vulnerabilities`, `#AI models`

---

<a id="item-tech-news-6"></a>
### [加拿大通过 C-22 法案，Windscribe 宣布退出加拿大](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

据 Hacker News 上的一则帖子转述，加拿大已通过 C-22 法案（lawful access）。加拿大公民自由协会（CCLA）称，该法案允许政府在没有司法授权的情况下，勒令任何数字服务在其产品中内置监控能力，并可能要求其记录用户的位置、通信对象和应用使用情况，最长保留 6 个月；这些义务还可以秘密下达。帖文还称，所有反对党都反对该法案。作为回应，加拿大 VPN 服务商 Windscribe 宣布不会遵守该法案，并将撤出加拿大。上述内容来自该帖对 CCLA 与 Windscribe 说法的转述，并非对法案原文或监管程序的独立核实。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 该法案的正式名称为《2026 年合法访问法》（Lawful Access Act, 2026）；据加拿大议会记录，它于 2026 年 3 月 12 日在下议院完成一读。法案旨在更新“合法访问”规则，为执法部门调查数字犯罪提供工具，而围绕获取私人数据的门槛及元数据保留要求的争议，正体现了支持者所称的调查缺口与批评者所指的过度授权之间的分歧。

**「对加拿大用户与服务商的影响」** 受该法直接影响的是在加运营的数字服务提供商：Windscribe 已确认将把总部迁出加拿大，但表示其 VPN 服务和「无日志」政策保持不变，现有用户的服务短期内不受影响。该公司 CEO 早在 11 月向加拿大参议院作证时就警告，若法案不作修改通过便会迁出这家总部位于多伦多的公司；选择留下的服务商则需权衡是否接受相关义务，而这正是用户依赖的隐私承诺所面临的直接变数。

**「社区讨论」** Windscribe 的 Yegor 在评论中称，C-22 于今年 3 月提交，随后在众议院和参议院审议时几乎没有引起媒体和公众关注，直到为时已晚；他呼吁公众及早关注政府立法。有评论者以 Salt Typhoon 通过 CALEA 合法监听系统入侵 AT&amp;T 和 Verizon 的报道为例，认为强制设置的访问入口本身就会成为攻击面。另一位评论者指出，《权利与自由宪章》第 8 条保障免受不合理搜查或扣押，法案中最严厉的部分很可能面临宪章诉讼；也有人询问该法案对五眼情报共享有何影响，例如在加拿大境外的 Tailscale 用户数据是否可能受影响。这些均为社区观点与疑问，尚未得到证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>
<li><a href="https://openparliament.ca/bills/45-1/C-22/">Bill C-22 | openparliament.ca</a></li>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://www.iphoneincanada.ca/2026/12/16/windscribe-vpn-leaving-canada-bill-c22/">Windscribe VPN Is Leaving Canada Over Carney’s Spy Bill</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/windscribe-ceo-tells-canadian-senate-151557253.html?fr=sycsrp_catchall">Windscribe CEO tells Canadian Senate he will move the VPN ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#government policy`, `#encryption`, `#tech industry`

---

<a id="item-tech-news-7"></a>
### [Anna&\#x27;s Archive 被指终结，社区关注存档去留](https://annas-archive.gl/) ⭐️ 7.0/10

据 Hacker News 上一则题为《The end of Anna&\#x27;s Archive》的帖子，影子图书馆 Anna&\#x27;s Archive 被指已经终结；该帖获得 2466 分和 595 条评论。所给材料没有关停公告、生效日期、运营方声明或数据去向的细节，因此无法确认网站是否已下线、档案是否仍可访问。对依赖它查找图书、论文等资料的读者和研究者而言，直接影响是原有获取渠道可能中断；评论中的应对思路包括转向 Z-Library、Libgen 等站点以及继续对已有存档做种。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景」** 安娜档案馆（Anna&\#x27;s Archive）由化名“Anna”的人士于 2022 年上线，它本身并不托管文件，而是索引 Z-Library、Sci-Hub 与 Library Genesis 的记录，再把用户指向第三方来源。据外部报道，该站在 2025 年 12 月抓取近 300 TB 的 Spotify 曲库后，遭到 Spotify 与多家唱片公司提起密封诉讼并取得法院命令，随后失去了主 .org 域名。

**「影响」** 对该站用户而言，最直接的影响是失去一个跨 Z-Library、Sci-Hub 和 Library Genesis 的检索入口：Anna&\#x27;s Archive 曾索引这些影子图书馆的记录并链接到第三方来源，如今已停止运营。管理员称服务器和数据已无法访问，并怀疑是执法行动，因此依赖它查找资料的研究者与公众需转向上述来源或其他站点，恢复服务或直接从原站取回资料的前景也不明确。

**「社区讨论」** 评论者一方面认为此类非正式渠道填补了正式系统未覆盖的需求，另一方面也指出存档依赖有限志愿者：有人称自己花约 1.1 万欧元购买二手 Dell 服务器和 18 块 22TB 硬盘，用于下载并做种 Sci-Hub、Z-Library 和 Libgen 的内容，也有人抱怨 Anna&\#x27;s Archive 的种子分类不足使其不愿参与。另有评论者称 Z-Library 和 Libgen 已覆盖其所需的大部分内容，并推荐 WeLib 作为替代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://www.tiktok.com/discover/what-happened-anna-archives-shut-down">What Happened Anna Archives Shut Down | TikTok</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://cyberinsider.com/annas-archive-shuts-down-following-suspected-enforcement-action/">Anna’s Archive shuts down following suspected enforcement ...</a></li>

</ul>
</details>

**标签**: `#digital preservation`, `#copyright`, `#shadow libraries`, `#open access`

---

<a id="item-tech-news-8"></a>
### [fast.ai 文章：AI 或冲击问题发现研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 发表的一篇观点文章认为，当前 AI 模型可能冲击数十年来关于问题发现与问题解决的研究和实践。文章指出，现有模型被设计为接收边界明确的问题并输出解决方案，这可能改变人们定义问题的习惯；该文属于观点分析，并非新模型发布或经过独立验证的研究成果。文章在 Hacker News 引发讨论，焦点包括标题是否误读了文章本意，以及人类是否仍需主导问题识别。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** 这一讨论建立在设计研究与问题解决研究长期区分“发现问题”与“解决问题”的基础上：fast.ai 的文章称，来自生物学、艺术和工业设计的证据表明，多数问题最困难的部分往往不是求解，而是此前确定究竟该解决哪个问题。文章据此质疑当前以明确目标和约束为输入、以输出方案为目标的 AI 使用方式。

**「社区讨论」** 有评论者认为标题方向说反了：文章实际论证的是现有 AI 设计忽视了问题发现研究，而不是 AI 推翻了这些研究。另有评论者表示，模型擅长接收少量方向后解决明确的软件问题，过程类似与同事反复讨论，但若期望 AI 完全独立地找出正确问题，目前仍需人类提供引导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem solving`, `#software engineering`, `#human-AI collaboration`, `#developer productivity`

---

<a id="item-tech-news-9"></a>
### [Redis 确认：26 个客户数据库的约 8.4 MB 备份被取走](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 披露了一起安全事件，确认有约 8.4 MB、来自 26 个客户数据库的备份被取走。现有披露内容未说明入侵路径或具体补救措施。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** 这是早前两名 Redis 工程师 GitHub 账号遭劫持事件的后续。据 The Hacker News 报道，Redis 在 12 月 16 日的更新中确认了该攻击，并将已知影响范围扩大至 26 个客户数据库的备份。

**「影响范围与应对」** 据 The Hacker News 报道，此次外泄的范围限定在通过第三方服务购买的入门级 Redis 数据库：攻击者凭一枚已泄露的访问密钥，从 26 个实例取走了共 8.4 MB 的备份数据，Redis 称已直接联系这些数据库的所有者，并表示外泄不涉及其他服务层级。对使用这类入门实例的团队而言，应留意 Redis 发出的直接通知，并将这些备份中原本包含的数据视为可能已经暴露。

**「社区讨论」** 有评论者认为此次披露的清晰度值得其他厂商借鉴，并点名 HashiCorp（或 IBM）参考这种做法；也有评论者建议为访问密钥增加“可读取数据量”这一权限维度，避免临时令牌下载超出任务所需的全部历史数据。另有评论者质疑为何不自行托管 Redis。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>

</ul>
</details>

**标签**: `#security incident`, `#Redis`, `#data breach`, `#cloud security`, `#access control`

---

<a id="item-tech-news-10"></a>
### [Google 发布 Gemini Live 1 与 Live Duplex 1 语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出 Gemini Live 1 与 Gemini Live Duplex 1 两款实时语音代理模型，并提供 Live Interactions API。根据公告内容，Duplex 1 可在 Google AI Studio 中试用，也可通过 WebRTC 和 WebSocket 接入 Live Interactions API（gemini-live-duplex-1），支持异步工具调用与 Google 搜索接地；Gemini Live 1（gemini-live-1）面向生产环境语音代理升级，可通过 Google AI Studio 和 Gemini API 使用。早期用户反馈并不一致：有人在 AI Studio 试用 Duplex 1 时观察到音频逐渐滞后于屏幕文字，也有人报告麦克风与扬声器外放时模型会与自身对话。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「既有 Live API 与全双工模型」** Gemini Live API 此前已为 Google 提供低延迟的双向语音与视频交互能力，面向实时语音智能体场景。此次 Gemini Live Duplex 1 被定位为运行在 Live Interactions API 上的全双工音视频模型，而 Gemini Live 1（gemini-live-1）则面向生产环境中的语音智能体升级。

**「影响」** 对开发者而言，\`gemini-live-duplex-1\` 通过 Live Interactions API 的 WebRTC/WebSocket 接入用于全双工评估，而 \`gemini-live-1\` 面向生产语音代理，团队可先在 AI Studio 或 API 中验证异步工具调用与搜索接地的实时体验，再选择部署路径。不过已有试用者报告 Duplex 在 AI Studio 中音频逐渐滞后于文字转录，以及 Live 1 在扬声器外放时可能与自身语音循环，接入前应针对延迟和回声反馈进行测试。

**「社区反馈」** 有用户报告，在 AI Studio 用 Duplex 1 进行几分钟对话后，文字转录始终最新，但音频开始落后数句，并怀疑这是 AI Studio 的界面问题；另一名用户称用麦克风和扬声器外放时，Gemini Live 1 会与自己的语音形成回路并难以隔离自身声音。也有用户简短表示 Gemini Live 1 的试用体验“似乎不错”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#voice AI`, `#real-time APIs`, `#Google AI Studio`, `#WebRTC`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [苹果与美光达成 85 亿美元内存协议](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

据 MacRumors 报道，苹果与美光达成 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果未来 5G 调制解调器生产 LPDDR5X 内存，生产预计持续至下个十年。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 苹果正把蜂窝调制解调器转向自研，因此这批内存专为其 5G 调制解调器定制；马纳萨斯工厂将成为美国首家以较成熟的 1-alpha 制程生产 LPDDR5X 的设施。

**「影响」** 对美光而言，这笔订单提前锁定 2028 年后的产能需求，关系弗吉尼亚州逾 3100 个制造与社区岗位；但有分析指出，内存价格下跌仍是美光利润的最大风险，而供货要到 2028 年才开始。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal">Apple to use U.S.-made memory from Micron inside its modems .</a></li>
<li><a href="https://www.techpowerup.com/355873/micron-and-apple-expand-partnership-with-american-made-memory">Micron and Apple Expand Partnership with... | TechPowerUp</a></li>
<li><a href="https://www.fool.com/investing/2026/12/16/why-apples-8-5-billion-deal-matters-for-micron/">Why Apple&#x27;s $8.5 Billion Deal Matters for Micron | The Motley Fool</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#Apple`, `#Micron`, `#US manufacturing`, `#supply agreements`

---