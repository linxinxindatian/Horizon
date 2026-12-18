---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 43 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Mistral 发布 Mistral 5 Nano 与 Flash](#item-tech-news-1) ⭐️ 8.0/10
2. [Keycloak 认证绕过漏洞引发升级与攻击面讨论](#item-tech-news-2) ⭐️ 8.0/10
3. [Go 1.28 候选版本发布，社区讨论 vetfiles 等变化](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 推出 Claude Conjectures，资助检验 AI 科学猜想](#item-tech-news-4) ⭐️ 8.0/10
5. [CVE-2026-128988：PHP 旧式字符集 shell 转义绕过致命令注入](#item-tech-news-5) ⭐️ 8.0/10
6. [Linux kTLS“Dirty Wrap”漏洞公开利用代码，可本地提权至 root](#item-tech-news-6) ⭐️ 8.0/10
7. [Magnolia 推出免费欧洲后量子 CA](#item-tech-news-7) ⭐️ 7.0/10
8. [报告称 1Password 自动填充泄露姓名、邮箱和部分卡号](#item-tech-news-8) ⭐️ 7.0/10
9. [systemd v263 发布，新增伪终端代理与 UKI 启动菜单过滤](#item-tech-news-9) ⭐️ 7.0/10
10. [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无修复](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [旧互联网没有变差，只是你变老了](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [快手因“幽灵外卖”资质审查失职被罚没 4.17 亿元](#item-finance-news-1) ⭐️ 8.0/10
2. [美参议院通过法案拟禁止中国汽车输美至 2042 年，外交部回应](#item-finance-news-2) ⭐️ 7.0/10
3. [全球碳计划预测中国 2026 年碳排放下降 0.9%](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Mistral 发布 Mistral 5 Nano 与 Flash](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

据 Hacker News 12 月 17 日的条目，Mistral 发布了 Mistral 5 Nano 和 Flash。提供的材料只有该条目及其评论，没有官方公告正文，因此参数规模、定价、上下文长度、权重开放状态和基准测试细节都无法从材料中确认。评论者主要讨论这两款模型在网络安全和数据分析任务上的表现、参数效率的提升以及本地部署的可能性，但这些说法来自社区，并非已核实的官方规格。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**「背景」** Mistral 5 Nano 与 Flash 是 Mistral 5 系列最先发布的两款模型。Horizon 早前的摘要曾报道，Mistral 5 Flash 在 Preview 阶段定价为每百万输入 token 0.21 美元、缓存输入 0.025 美元、输出 0.60 美元；另有报道称 Nano 的价格更低，为每百万输入 1.05 美分、缓存输入 1.25 美分。评论区提到，上一代 Mistral Large 4 在某些评测中表现平平，因此讨论普遍把这次发布看作 Mistral 追赶同价位竞争对手的一步。

**「定价与总成本评估」** 对有成本约束的团队而言，Mistral 5 Flash 的性价比取决于输出 token 量：一份外部对比称，它的输出单价约为 GPT-6.2 Sol 的 1/33；但该来源也指出，Mistral 5 Flash 的 40.4 评测分是厂商自报，而 GPT-6.2 Sol 的 57 分是实测，并且 GPT-6.2 Sol 有可核实的官方 API 定价，为每百万输入 token 2 美元、每百万输出 token 10 美元。社区评论也提到，GPT-6.2 Sol 完成同一套基准所需的输出 token 少约 65%，因此两者实际账单的差距会明显小于单价差距；评估时应按自身任务的 token 消耗实测。

**「社区讨论」** 有评论者称，Nano 的网络安全基准得分使其适合在每次提交时运行的本地审计，并可在 DGX Spark 或 Strix Halo 上以 5 位或 6 位量化方式运行；也有人希望这些基准分数能反映真实使用情况，并认为 Mistral 5 虽显著改善了参数效率，仍落后于帕累托前沿。

<details><summary>参考链接</summary>
<ul>
<li>Mistral 5. Nano and Flash</li>
<li>Mistral announces Nano and Flash, the first two Mistral 5 AI family models - SiliconANGLE</li>
<li>Mistral 5.0 Flash vs GPT-6.2 Sol: A 33x Output Gap</li>
<li>Mistral 5 Flash vs GPT-6.2 Sol — Benchmarks Compared</li>

</ul>
</details>

**标签**: `#Mistral AI`, `#LLM release`, `#model efficiency`, `#AI benchmarks`, `#local inference`

---

<a id="item-tech-news-2"></a>
### [Keycloak 认证绕过漏洞引发升级与攻击面讨论](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

Hacker News 上一条帖子指向 CERT-EU 的一份安全公告，涉及一个被描述为认证绕过／账户接管的 Keycloak 漏洞。所给材料没有说明受影响版本、修复版本或官方严重性评级，公告链接是唯一的一手来源。评论者称该缺陷可让攻击者切换为其他用户，且同时涉及通行密钥（passkey）与联邦登录；一位评论者询问它是否也影响非 Red Hat 构建的 Keycloak，并提到约 9.6 的评分，这些说法均未在材料中得到核实。另有评论者提醒，从很旧的版本升级时可能要为大表 EVENT\_ENTITY 建索引，期间数据库被锁定、Keycloak 不可用。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**「背景」** Keycloak 是广泛使用的开源身份与访问管理服务，常被组织用于单点登录和联邦身份认证。CERT-EU 的安全公告将上游 Keycloak 26.8.2 列为受影响产品，但未在发布说明中确定完整受影响版本范围；CVE 记录显示 Red Hat 构建版 Keycloak 26.4 同样受影响，Red Hat 将该漏洞评为“严重”，因为远程攻击者可完全接管任意 realm 的账户。

**「升级与使用影响」** Red Hat 的记录显示，该缺陷出现在 Keycloak 处理身份提供方 broker 登录流程时，且 Red Hat build of Keycloak 26.4 处于受影响状态，评分为 9.6（NVD 尚未评分）；因此使用联合登录（如 Apple、Google 等外部身份源）或 passkey 的组织应把该问题当作可被利用来切换用户、接管账户的风险，并尽快确认自身版本是否在受影响范围内。评论区提到，从较旧版本一次性升级时，EVENT\_ENTITY 表过大可能导致新增索引耗时数小时并锁住数据库，使 Keycloak 不可用；如果要升级，可先清空并不需要的该表并设置合理的过期时间。

**「社区讨论」** 几位评论者一方面认可 Keycloak，另一方面指出近期接连出现的类似问题让其更难向客户交代，并认为庞大的功能集意味着更多的复杂度和攻击面，因此值得权衡是否要采用功能远超自身需求的身份提供方。已在自己组织内铺开通行密钥的用户对联邦登录和通行密钥均受影响感到担忧，而另一位评论者则建议升级前清空不需要的 EVENT\_ENTITY 表并设置合理的过期时间。

<details><summary>参考链接</summary>
<ul>
<li>CERT-EU - Critical Vulnerability in Keycloak</li>
<li>CVE Record: CVE-2026-127227</li>
<li>CVE-2026-127227 - Red Hat Customer Portal</li>
<li>CVE-2026-127227 - Red Hat Customer Portal</li>
<li>CVE Record: CVE-2026-127227</li>

</ul>
</details>

**标签**: `#Keycloak`, `#authentication bypass`, `#security vulnerability`, `#identity management`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Go 1.28 候选版本发布，社区讨论 vetfiles 等变化](https://go.dev/doc/go1.28) ⭐️ 8.0/10

Go 1.28 候选版本（release candidate）已发布，供开发者在正式版推出前测试；该条目本身未提供发布说明正文。社区讨论称这是一个较大的版本，并重点提到 vetfiles 等工具链变化，但具体改动仍需以官方文档为准。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**「背景」** Go 1.28 候选版沿用既定的工具链自举要求：根据 Go 1.28 发行说明，它需要 Go 1.26.0 或更高版本才能完成引导构建，Go 1.30 预计将要求 Go 1.28 以上的某个小版本。格式化方面，此前 gofmt 与 pkgsite 会把文档注释中的普通 ASCII 引号序列转换为 Unicode 智能引号，提案 issue \#76975 要求停止这种转换，涉及 go/doc 和 go/format 两个包，从而关闭 go doc、go fmt 及 pkgsite 的自动智能引号行为。

**「影响」** 开发团队可在正式版发布前用 RC 验证构建、格式化和静态检查流程，尤其关注社区提到的 vetfiles 相关变化，以便在升级前发现工具链差异。

**「社区讨论」** 评论者认为 vetfiles 填补了库在可用性方面的缺口，使 Analysis 框架更便于共享，不必为每个小检查单独维护二进制；也有评论者批评新增的 \`var origin Point = \{\}\` 这类初始化写法接近 C++ 的复杂初始化语法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/doc/go1.28">Go 1.28 Release Notes - The Go Programming Language</a></li>
<li><a href="https://github.com/golang/go/issues/76975">cmd/gofmt: don&#x27;t rewrite into smart quotes · Issue #76975 ...</a></li>

</ul>
</details>

**标签**: `#Go`, `#programming languages`, `#release candidate`, `#developer tooling`

---

<a id="item-tech-news-4"></a>
### [Anthropic 推出 Claude Conjectures，资助检验 AI 科学猜想](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic 推出 Claude Conjectures 项目，主张用 Claude 生成值得实验检验的科学猜想，并邀请学术团队通过实验验证。评论中引用的资助条款称，每项猜想提供 12 万美元现金和 10 万美元 Claude 额度，面向能够开展验证的研究者。当前材料主要是项目宣传口径和社区讨论，尚无独立实验结果能证明这些猜想的新颖性或可验证性。

hackernews · acossta · 12月17日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50938868)

**「背景」** “Claude Conjectures” 是 Anthropic 在 2026 年 12 月公布的生物研究计划。据 Anthropic 官方介绍，该计划在于让科学灵感不再稀缺，由 Claude 生成值得实验验证的猜想。据《财富》报道，Anthropic 的生物团队派出多组 AI 智能体检索公开基因组数据；这些智能体互相交换线索并收敛成清晰假说，再通知人类团队成员介入。《纽约时报》则指出，该计划属于产业界与学界用 AI 加速药物发现及其他生命科学研究的更大努力的一部分。

**「对研究者的实际约束」** 对准备申请的研究者，关键约束在于现金资助能否覆盖湿实验耗材；一位有湿实验室经验的评论者认为，每项 12 万美元现金相对于验证成本可能偏紧，而 10 万美元额度只能用于 Claude。

**「社区讨论」** 评论者既讨论了 Claude 生成可检验猜想的潜力，也指出真正瓶颈在数据中心之外：想法仍需合作实验室或自动化生物实验室来执行。另有评论者从激励角度担心，企业资助学术验证可能把验证过程变成模型能力的展示，并质疑单笔资助不足以支撑湿实验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://fortune.com/2026/12/17/anthropic-claude-ai-agents-biology-discoveries-conjectures-100-million-grants/">Anthropic &#x27;s AI agents make tens of thousands of possible... | Fortune</a></li>
<li><a href="https://www.nytimes.com/2026/12/17/science/anthropic-conjectures-biology-ai.html">Anthropic Releases a Trove of Hypotheses in Biology, Generated by A.I.</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#Anthropic`, `#Claude`, `#scientific hypotheses`, `#research funding`

---

<a id="item-tech-news-5"></a>
### [CVE-2026-128988：PHP 旧式字符集 shell 转义绕过致命令注入](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

PHP 项目披露了编号为 CVE-2026-128988（GHSA-8w5p-3fr7-83xp）的安全问题：在旧式字符集环境下，shell 转义可被绕过并导致命令注入。所提供的材料仅包含公告标题，未给出受影响版本、修复版本、具体利用条件或严重性评级，因此目前无法确定实际风险范围。

hackernews · petecooper · 12月17日 14:22 · [社区讨论](https://news.ycombinator.com/item?id=50936130)

**「背景」** PHP 的 shell 转义依赖当前进程的区域设置判断多字节字符长度：在 GBK、GB18030、Big5、Shift\_JIS 等旧式多字节字符集下，php\_mblen\(\) 会按 LC\_CTYPE 将一组字节视为单个字符并整体复制，随后才检查 shell 语法。该机制影响 escapeshellcmd\(\)、escapeshellarg\(\) 以及 mail\(\) 的第五个参数，使攻击者可在这些参数中夹带 shell 语法。

**「影响」** 对于仍在非 UTF-8 区域设置下运行 PHP 并调用外部 shell 的部署，应优先核查受影响版本并安排升级；现有材料不足以确认仅切换到 UTF-8 是否能够规避该问题。

**「社区讨论」** 评论中，numpad0 指出非 UTF-8 系统区域设置并未消失，尤其是仍需运行旧式 CJK 程序的场景；knuckleheads 注意到该漏洞有 7 名互不相关的报告者，并推测自动化漏洞发现工具可能参与其中，但这只是个人猜测。cpriest 则表示更新 6 台服务器只用了约 5 分钟，认为打补丁并不复杂。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command...</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-128988">CVE - 2026 - 128988 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**标签**: `#PHP`, `#security vulnerability`, `#command injection`, `#character encoding`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Linux kTLS“Dirty Wrap”漏洞公开利用代码，可本地提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 TLS 子系统（kTLS）漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码，该漏洞允许本地普通用户修改页缓存中的只读文件并提权至 root，已在 6 个主要发行版系列的默认配置下验证成功。受影响范围包括 Linux v4.20 至 v7.4-rc6 的未修复版本及部分向后移植内核，涉及 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 和 Ubuntu 24.04；RHEL/CentOS 6、7 不受影响。利用该漏洞需要本机代码执行权限且系统已加载 tls 模块，无法直接远程触发；若宿主机加载了该模块，还存在从默认 Docker 容器逃逸的风险。Ubuntu 26.04 因默认限制加载 tls 模块，通常难以利用。

telegram · zaihuapd · 12月17日 03:32

**「背景」** kTLS 是 Linux 内核中为应用程序处理 TLS 加密的子系统，因此“Dirty Wrap”位于本地内核路径，并非可远程直接触发的网络漏洞。根据 oss-sec 的公开讨论，Juan Agustin Niccolini 于 2026-11-13 发现该问题、开发出利用代码，并找到了 Kyle Zeng 更早提交的公开补丁；修复也被归于 Niccolini。

**「影响与处置」** 已加载 tls 模块的系统仅卸载模块可能不够，Red Hat 建议通过重启确保该模块完全卸载；若选择禁用 tls 模块，依赖内核 TLS 加速或相关套接字选项的应用将无法使用这些功能。容器方面，默认容器无法自行加载 tls 模块，但在宿主机主动加载该模块的配置下，容器内用户可能利用该漏洞，因此需要同时排查宿主机和容器环境。

<details><summary>参考链接</summary>
<ul>
<li>oss-sec: CVE-2026-145930 &quot;Dirty Wrap&quot;: Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-rc6</li>
<li>Dirty Wrap: any user becomes root through kTLS</li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-145930">CVE - 2026 - 145930 - Red Hat Customer Portal</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap: any user becomes root through kTLS</a></li>

</ul>
</details>

**标签**: `#Linux 内核`, `#安全漏洞`, `#本地提权`, `#CVE`, `#容器逃逸`

---

<a id="item-tech-news-7"></a>
### [Magnolia 推出免费欧洲后量子 CA](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia 发布公告，推出一家在欧洲运营、免费提供证书的后量子证书颁发机构（CA）。现有材料未包含公告正文，因此无法确认其是否已开始签发、支持哪些后量子算法、根证书是否被主流信任库收录或具体可用时间。社区讨论的焦点包括 Merkle Tree Certificates（MTC）、基于 ACME 的签发流程，以及这些机制在实际部署中的问题。

hackernews · toomuchtodo · 12月17日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50942178)

**「背景：Merkle Tree Certificates」** 后量子签名体积会显著推高 TLS 握手与证书传输成本，例如 ML-DSA 签名约为 2420 字节，因此业界在探索不同于逐张签发的证书形式。Merkle Tree Certificates（MTC）把一大批证书聚合成一棵 Merkle 树，CA 只对树根签名一次，从而分摊后量子签名的开销；Let&\#x27;s Encrypt 等项目也在研究这一路线。

**「影响」** 若该免费 CA 投入实际签发，站点运营者和开发者将可免费评估后量子 TLS 证书的部署；但目前材料没有说明其根证书是否进入浏览器或操作系统信任库，实际客户端兼容性仍是采用前需要核实的关键条件。

**「社区讨论」** 有评论者提醒，“后量子”通常只表示尚无公开的经典或量子攻击，而非已证明量子计算机不具优势，并举例说 NIST 竞赛中曾有候选方案被攻破。另有评论者询问 MTC 批量签发时 ACME 客户端是否需轮询下一棵树头，并希望该项目向 ccTLD 运营商签发中间证书以分散负载；也有人对团队背景给予高度评价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bex.co/blog/2026/07/28/lets-encrypt-post-quantum-merkle-tree-certificates">Your Post - Quantum TLS Migration Isn&#x27;t a Second Certificate ... | bex.co</a></li>
<li><a href="https://www.certguard.app/blog/post-quantum-certificates-merkle-tree-handshake">Post - Quantum Certificates Break the Handshake. | CertGuard</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#public key infrastructure`, `#TLS certificates`, `#certificate authorities`, `#Merkle tree certificates`

---

<a id="item-tech-news-8"></a>
### [报告称 1Password 自动填充泄露姓名、邮箱和部分卡号](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

Terra Security 的一篇报告称，1Password 的自动填充功能会泄露姓名、邮箱地址和部分银行卡号，该报告被提交到 Hacker News。报告的演示页注明其检查仅在 Chromium 系浏览器（Chrome、Edge、Brave）中运行，评论区因此追问该问题是否同样影响其他浏览器。当前可得材料没有给出受影响的扩展版本或 1Password 的回应，触发条件与影响范围仍未明确。

hackernews · mkmk · 12月17日 17:43 · [社区讨论](https://news.ycombinator.com/item?id=50939439)

**「背景」** 密码管理器的浏览器扩展通常要向页面注入脚本、在页面内呈现自动填充菜单，因此扩展与网页共享同一渲染环境；Terra Security 的 1Leak 报告称，当 1Password 保管库处于解锁状态时，网页无需用户与填充菜单交互，即可从建议项中推断出姓名、邮箱和部分卡号。评论者还提到，Manifest V2 被弃用后，原本由本地应用处理的密码管理逻辑更多被移入扩展，这一架构变化被视为理解此类风险的背景之一（该说法来自评论者观点）。

**「影响与缓解」** 据 Terra Security 的报告，泄露发生在保险库处于解锁状态时：用户在此期间访问的任何网页都能拿到其姓名、邮箱地址以及所存卡号的前四位和后四位。对于受影响的用户，可行的缓解是在敏感浏览场景下缩短保险库自动锁定时间，或改用不把密码管理器注入页面沙箱的原生自动填充方式。

**「社区讨论」** 有评论者主张直接弃用浏览器扩展、改用原生自动填充集成，认为把密码管理器注入不可信的浏览器沙箱本身就是隐患，并称 1Password 转向完全在浏览器扩展中运行是 Manifest V2 被弃用后的被迫之举。也有曾参与密码管理器自动填充开发的评论者认为，这更像浏览器安全模型的失败而非 1Password 独有的问题；另有评论者以 Bitwarden 在保险库解锁状态下的类似风险为例，建议通过自动锁定和清空剪贴板来缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1Password Autofill Leaked Name, Email &amp; Card Digits</a></li>
<li><a href="https://tldr.tech/story/f57d45b8-e9ac-4c21-89b5-d1a140505e74">1Password Autofill Leaked Name, Email &amp; Card Digits | TLDR</a></li>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name, Email &amp; Card Digits</a></li>

</ul>
</details>

**标签**: `#1Password`, `#security vulnerability`, `#autofill`, `#browser extensions`, `#password managers`

---

<a id="item-tech-news-9"></a>
### [systemd v263 发布，新增伪终端代理与 UKI 启动菜单过滤](https://lwn.net/Articles/1114741/) ⭐️ 7.0/10

systemd v263 已发布。此次更新新增伪终端代理（pseudo-TTY broker），允许 systemd-boot 通过 UKI 配置文件限制启动菜单项的显示，并为 systemd-report 增加新的指标提供程序。该版本同时包含大量功能移除和不兼容变更，并宣布依赖 inotify 的设备监视支持将在未来版本中移除。

rss · LWN.net · 12月17日 15:53

**「背景」** systemd 是多数主流 Linux 发行版默认的 init 系统与基础用户态组件集合，一次版本发布往往同时牵涉启动管理器、日志与设备管理等多个子系统。systemd-boot 是 systemd 自带的 UEFI 启动管理器，而统一内核镜像（UKI）把内核、initramfs 与内核命令行打包成单个可由 UEFI 固件直接加载的 PE 文件，因此启动菜单条目的呈现方式与内核镜像的组织方式是相互关联的两个环节。

**「升级影响」** 升级到 v263 的发行版维护者和系统管理员需要逐项核对不兼容变更；依赖 inotify 设备监视的功能应规划迁移，因为相关支持已确定会在未来版本中移除。

**标签**: `#systemd`, `#Linux`, `#open source`, `#release`, `#init systems`

---

<a id="item-tech-news-10"></a>
### [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无修复](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD 于 2026 年 12 月 8 日发布两份安全公告，披露 Radeon 显卡 vBIOS 等固件中的漏洞。其中评分最高的是 CVE-2023-20502，按 CVSS 4.0 计为 8.5 分。AMD 表示 RX 5000 和 RX 6000 系列因硬件限制无法通过更新固件修复，没有修复计划；RX 7000 系列已提供修复固件，RX 9000 系列不受影响。公告说明这些漏洞主要需要本地访问权限才能触发。

telegram · zaihuapd · 12月17日 15:02

**「背景：vBIOS 与漏洞所在环节」** vBIOS 是显卡在系统启动早期运行的固件，先于操作系统和常规驱动程序生效，因此针对它的修补通常需要厂商发布固件更新。据 Guru3D 对 AMD 公告的报道，评分 8.5 的 CVE-2023-20502 涉及视频启动加载器（video boot loader）对安全相关寄存器的访问弱点。

**「对现有用户的影响」** 使用 RX 5000 或 RX 6000 系列显卡的用户无法通过固件更新消除这些漏洞，只能依靠限制本机不受信任用户的访问权限来降低风险，这对多人共用或允许他人本地登录的系统尤为相关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>

</ul>
</details>

**标签**: `#GPU firmware security`, `#AMD Radeon`, `#vulnerability disclosure`, `#CVE`, `#hardware lifecycle`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [旧互联网没有变差，只是你变老了](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月18日 00:00

**「背景」** xkcd 漫画《Internet Friends》引发了一轮对 2005 年前论坛与 IRC 时代互联网的怀念：那时人们似乎能靠闲聊结识朋友，社区新鲜而充满发现。作者肖恩·戈德克回顾自己成长于 2000 年代文本互联网的经历，追问这种怀旧究竟在怀念什么。

**「方案」** 他指出，当年的兴奋、投入小众社区的大量时间，以及对圈内梗的痴迷，更像青少年的特征，而非“旧互联网”独有：phpBB、Reddit、YouTube、Discord、Twitch 等只是不同代际的载体。怀旧的危险在于美化过去：作者提醒，那时的环境糟糕且厌女，“互联网上没有女孩”既是口头禅也是自我实现的预言，把关虽维持了小众，却把被排斥者挡在门外。若真怀念旧互联网，自 2003 年基本未变的 4chan 仍提供匿名社区和严格把关，但代价是接近倒退的文化（会被辱骂），讨论质量也不如别处。作者承认人们转向管理更好的空间有理由，而今天通过 Discord、小型 subreddit、Bluesky 发现小众社区从未如此容易；他自己参与变少，是因为不再那么想紧跟亚文化，而非门槛变高。

**「启示」** 因此他的结论是，人们大多怀念的不是旧互联网，而是作为青少年初次遇见朋友、恋人和新观念的体验；这种体验无法靠搭建某种加密可信的社交平台复刻，只能培养孩童般的好奇与惊叹。

**标签**: `#internet culture`, `#nostalgia`, `#online communities`, `#gatekeeping`, `#media criticism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [快手因“幽灵外卖”资质审查失职被罚没 4.17 亿元](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 8.0/10

市场监管总局认定，快手对 3740 家入网餐饮店铺未依法履行资质审查义务，对其罚没合计 4.17 亿元，并责令暂停新增网络餐饮外卖店铺业务 3 个月；涉案店铺已全部下架。

telegram · zaihuapd · 12月17日 10:30

**「背景」** 所谓“幽灵外卖”，指平台上未经资质核验、可能没有实体门店或证照的餐饮商家接单。市场监管总局称，近期已针对快手未履行入网食品经营者资质审查义务的行为依法开展调查。

**「影响」** 暂停新增网络餐饮外卖店铺业务三个月，将直接限制快手本地生活餐饮板块的新商户拓展；涉案的 3740 家店铺已全部下架，其经营活动也随之终止。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612173958015690.html">涉“ 幽 灵 外 卖 ” 快 手 平台被 罚 没 4 . 17 亿 元 _ 东方财富网</a></li>
<li><a href="https://www.workercn.cn/c/2026-12-17/8964958.shtml">快 手 被 罚 没 4 . 17 亿 元 ！ - 经济 - 中工网</a></li>
<li><a href="https://www.huxiu.com/article/4914448.html">被罚4.17亿元，快手的本地生活进退两难 - 虎嗅网</a></li>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_fbfac4e540aa4fed8bb5c19195f1472f.html">市场监管总局依法组织对 快手平台“幽灵外卖”案作出行政处罚</a></li>

</ul>
</details>

**标签**: `#快手`, `#监管处罚`, `#外卖平台`, `#食品安全`, `#平台合规`

---

<a id="item-finance-news-2"></a>
### [美参议院通过法案拟禁止中国汽车输美至 2042 年，外交部回应](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

美国参议院 12 月 16 日一致通过《2026 年网联汽车安全法案》修正版，拟禁止中国、俄罗斯、伊朗、朝鲜车企的整车在美进口、销售或制造至至少 2042 年，并对网联汽车通信软硬件分阶段设限，修正版将中资持股适用门槛上调为 2029 年前 25%、2030 年起 20%。中国外交部发言人郭嘉昆 12 月 17 日回应称，中方敦促美方停止泛化国家安全概念、停止将经贸问题政治化，并将坚决维护中国企业正当合法权益；该法案已退回众议院重新表决，须经总统签署方能成法。

telegram · zaihuapd · 12月17日 07:50

**「背景」** 这项编号为 H.R.8730 的法案在参议院以一致同意程序通过了修正版；由于文本经过修改，修正版需退回众议院再次表决，通过后才会送交总统签署。

**「潜在影响」** 若该法案最终经众议院通过并由美国总统签署成法，中资整车企业及向美国出口网联汽车通信软硬件的中国供应商将受到进口、销售和制造限制，美国市场的相关车型供应也将随之收紧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261217A0A87A00">美参议院通过《2026年联网汽车安全法案》，禁止关联中国等联网车辆入...</a></li>
<li><a href="https://inews.hket.com/article/4242829/%E3%80%90%E9%9B%BB%E5%8B%95%E8%BB%8A%E3%80%91%E7%BE%8E%E5%8F%83%E8%AD%B0%E9%99%A2%E9%80%9A%E9%81%8E%E3%80%8A2026%E5%B9%B4%E9%80%A3%E7%B6%B2%E6%B1%BD%E8%BB%8A%E5%AE%89%E5%85%A8%E6%B3%95%E6%A1%88%E3%80%8B%E3%80%80%E7%A6%81%E4%B8%AD%E5%9C%8B%E8%BB%8A%E5%9C%A8%E7%BE%8E%E9%8A%B7%E5%94%AE%E8%87%B3%E6%9C%80%E5%B0%912042%E5%B9%B4">【电动车】美参议院通过《2026年连网汽车安全法案》 禁中国车在美销售...</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U . S . until 2042</a></li>
<li><a href="https://radiosea.site/chinese-car-ban-until-2042-senate-passes/">Chinese car ban until 2042 passes Senate unanimously</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#connected vehicles`, `#auto industry`, `#legislation`, `#national security`

---

<a id="item-finance-news-3"></a>
### [全球碳计划预测中国 2026 年碳排放下降 0.9%](https://www.reuters.com/sustainability/cop/chinas-carbon-emissions-set-first-fall-decade-early-peak-looks-likelier-2026-12-17/) ⭐️ 7.0/10

全球碳计划（Global Carbon Project）预测，2026 年中国化石二氧化碳排放量将下降 0.9%至 123 亿吨，或为 2016 年以来首次年度下降。该预测将风电、光伏和电动车的扩张以及石油消费减少视为主要推动力，但煤炭排放仍预计微增，年底煤炭用量激增或经济刺激政策可能改变这一趋势。

telegram · zaihuapd · 12月17日 08:26

**「背景」** 中国是全球最大的温室气体排放国，其化石二氧化碳排放量上一次出现年度下降是在 2016 年，此后持续攀升或基本持平（Climate Scorecard）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.climatescorecard.org/2026/03/china-2026-emissions-forecast/">China: 2026 Emissions Forecast - Climate Scorecard</a></li>

</ul>
</details>

**标签**: `#China carbon emissions`, `#Climate policy`, `#Energy transition`, `#Emissions forecast`, `#Coal`

---