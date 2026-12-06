---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [P-256 被指可能已基本攻破](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 默认生成密钥改为 ECDSA NISTP384](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 与 Anthropic 称发现部分互联网加密弱点](#item-tech-news-3) ⭐️ 8.0/10
4. [马斯克承认特斯拉 HW3 芯片缺陷，涉约 400 万辆车](#item-tech-news-4) ⭐️ 8.0/10
5. [DKIM 与 CVE-2008-0166：二十年弱密钥遗留](#item-tech-news-5) ⭐️ 7.0/10
6. [ESLint 为何未用 Rust 重写引发讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [博客以「苦涩的教训」质疑手工智能体记忆架构](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 发布 Android 18 首个测试版](#item-tech-news-8) ⭐️ 7.0/10
9. [英特尔确认多代酷睿超线程硬件缺陷，暂无修复方案](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [黄仁勋称特朗普最初要求英伟达在华芯片销售 50%分成，最终定为 25%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [P-256 被指可能已基本攻破](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

一篇博客文章主张，广泛部署于 TLS 等场景的 P-256 可能已“基本被攻破”，但现有信息没有给出可复现攻击、实测结果或明确的影响条件。文章引发了对攻击范围、NSA 相关立场以及已截获加密数据风险的讨论。多位评论者把它描述为局部削弱而非已确认的灾难性破解，并强调需要区分博客判断与已证实事实。

hackernews · int08h · 12月5日 17:37 · [社区讨论](https://news.ycombinator.com/item?id=50775795)

**「背景」** P-256 是 NIST 标准化、在 TLS 证书和密钥交换中广泛部署的椭圆曲线；一旦它的安全性被削弱，大量现有连接都会直接受到影响。这里需要把“可能被攻破”与“已被实际利用的破解”区分开：现有材料没有给出具体攻击方法或实测结果，只呈现了该主张以及围绕其影响范围的讨论。

**「影响」** 仍依赖 P-256 的 TLS 部署需要先盘点证书和密钥交换中的算法依赖，并为迁移准备预案；在缺乏可复现攻击细节时，这属于风险控制，不等于已确认必须立即停用 P-256。

**「社区讨论」** 有评论者认为，如果 P-384 仍安全且 RSA 2048 未被同样削弱，这就更像一次针对椭圆曲线的局部“little b”破解，而不是全面崩溃；也有人推测背后可能是尚需工程优化的理论攻击。另一条讨论则担心，今天被截获的 HTTPS 流量未来可能被解密，因此长期秘密不能只靠事后更换算法来保护。

**标签**: `#cryptography`, `#elliptic-curve`, `#security`, `#TLS`, `#P-256`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 默认生成密钥改为 ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 8.0/10

OpenSSH 的一个提交将 ssh-keygen 在未指定 -t 时默认生成的密钥类型改为 ECDSA NISTP384。该改动位于 openssh-portable 仓库，目前只能确认是代码提交，尚不能据此判断会进入哪个 OpenSSH 发行版；已有密钥不会被重新生成或改变类型。对使用默认参数生成新密钥的用户来说，这会直接改变其密钥算法和兼容性配置。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** 这次改动之前，\`ssh-keygen\` 在未指定密钥类型时默认生成 Ed25519 密钥；同一提交还把 ECDSA 的默认长度从 256 位改为 384 位。它只改变默认选择，用户仍可用 \`-t ed25519\` 显式生成 Ed25519 密钥，且该提交尚未进入正式发布版本。

**「影响」** 使用 \`ssh-keygen\` 默认参数生成密钥的用户，得到的将是 ECDSA NISTP384 密钥，而不是原先的默认类型；因此依赖特定密钥类型的脚本、\`known\_hosts\`/\`authorized\_keys\` 配置以及按算法限制登录的服务端策略都需要相应调整，需要其他类型时必须显式指定 \`-t\`。这一默认值与 IETF 正在讨论的 SSH 复合签名方案方向一致：\`draft-ietf-sshm-composite-sigs\` 将 ML-DSA 与 ECDSA（以及 Ed25519）组合，以同时抵御经典与量子对手，说明 P-384 被选作后续混合方案的椭圆曲线基座。实际部署时应先把新公钥追加到目标主机的 \`authorized\_keys\`，逐一验证各版本服务器与客户端能接受 ECDSA P-384 后再移除旧条目，避免默认变更直接切断仍只支持旧算法的环境。

**「社区讨论」** 评论者指出，紧随其后的提交加入了 composite ML-DSA 87 / ECDSA P-384 支持，并把它与 IETF 的复合签名草案联系起来；另一位评论者则质疑为何不选 Curve448，认为其安全余量更大（224 位对 192 位）但支持度不足。还有用户建议在升级或手动编译后先备份密钥，把新公钥追加到各旧服务器的 authorized\_keys，验证全部系统接受后再移除旧条目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>
<li><a href="https://pasqualepillitteri.it/en/news/39665/openssh-ecdsa-p-384-default-key">OpenSSH drops Ed25519 as default key, ECDSA P-384 arrives</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/">draft-ietf-sshm-composite-sigs-01 - Post-Quantum Composite ...</a></li>
<li><a href="https://www.ietf.org/archive/id/draft-miller-sshm-composite-sigs-01.html">Post-Quantum Composite Signatures in SSH - ietf.org</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#ECDSA`, `#post-quantum cryptography`, `#security defaults`

---

<a id="item-tech-news-3"></a>
### [OpenAI 与 Anthropic 称发现部分互联网加密弱点](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) ⭐️ 8.0/10

OpenAI 与 Anthropic 在 12 月 5 日的联合声明中称，两家研究人员在测试未发布模型时各自发现了保护互联网的部分密码学弱点；这些弱点位于底层数学中且一直存在，不影响 NIST 的后量子标准，也不构成对公众的迫在眉睫威胁。两家公司表示支持美国政府加快向后量子密码迁移的呼吁，但公开引述未给出受影响的算法、发现方法或时间表。随附的 Telegram 摘要还称，两家公司把自身系统迁移到后量子密码的时间提前到 2027 年上半年，关键系统更早完成。

rss · Simon Willison · 12月5日 18:13

**「背景：政府加速后量子迁移」** 两家公司提到的“政府呼吁”，指的是在这份联合声明发布前几天由 ONCD、NSA 和 CISA 发布的联合声明；该声明宣布，美国政府正进一步加快向后量子密码就绪状态过渡（tool-2-2）。这一加速建立在特朗普于 2026 年 6 月签署的第 14412 号行政令之上，该行政令《保护国家免受先进密码攻击》原本就要求推进后量子密码迁移（tool-2-1）。

**「迁移时间表被压缩，但无法定向评估」** 对仍依赖 RSA、椭圆曲线等公钥算法的组织来说，直接后果是后量子迁移的时间窗口被压缩：两家实验室表态支持 CISA 加快迁移的呼吁，并称自身系统将更早完成切换。NIST IR 8547 已列出需要从量子脆弱算法过渡到后量子标准的产品与协议范围，可作为盘点依据。但由于 OpenAI 与 Anthropic 不公布发现方法与确切时间表，运维方无法判断哪些协议或密钥长度应优先替换，只能按最坏情况推进清点与升级。

**「社区讨论」** Hacker News 评论中，有读者质疑两家公司不披露细节的做法，认为防御方需要具体信息才能做风险评估；也有人指出，声明一边引用密码学家 Shafi Goldwasser 关于不应放缓公开研究的说法，一边又限制访问并拒绝公布方法，二者存在张力。另有评论转述未经证实的猜测，称新算法可能把 N 位椭圆曲线密钥的安全强度从 N/2 位降到 N/3 位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/">Joint Statement from ONCD, NSA, and CISA on Recent Advances ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#AI research`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-4"></a>
### [马斯克承认特斯拉 HW3 芯片缺陷，涉约 400 万辆车](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 8.0/10

据 Electrek 报道，马斯克在特斯拉年度股东大会上承认，约 400 万辆搭载 HW3 的车辆存在硬件缺陷。他称，芯片网络控制器的第三方设计问题使 HW3 的有效内存带宽仅为 AI4 的约 1/8，低于原计划的约 1/3。特斯拉曾承诺 HW3 车型具备实现完全自动驾驶所需的硬件，但马斯克此前已表示 HW3 无法支持无监督 FSD。对于已购买 FSD 的 HW3 车主，他说换购 HW4 新车时可转移 FSD 并获得购车折扣，但未公布具体细则，报道也未提供特斯拉原始文件。

telegram · zaihuapd · 12月5日 09:48

**「背景」** HW3（也称 AI3）是特斯拉较早车型搭载的 FSD 计算平台，AI4 则是其后继平台；特斯拉曾把 HW3 车型宣传为具备完全自动驾驶所需的硬件。此次争议的核心正是这一早期承诺与 HW3 实际算力、尤其内存带宽上限之间的落差。

**「车主影响」** 对约 400 万辆 HW3 车主而言，实际后果是失去硬件升级路径：特斯拉不以更换 HW3 硬件作为补救，而是让已购 FSD 的车主把该权益转移到搭载 AI4 的新车上，并给予购车折扣。已全额购买 FSD 却无法获得无监督 FSD 的 HW3 车主，需在换购前核对自身车辆是否满足转移条件，而折扣幅度、适用期限等细则目前尚未公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5139/musk-reveals-hw3-bug-that-crippled-performance-whats-next-for-hw3-fsd-owners">Musk Reveals HW 3 Bug That Crippled Performance... - Not a Tesla App</a></li>
<li><a href="https://wccftech.com/tesla-ai3-hardware-bug-third-party-ip-memory-bandwidth/">Tesla CEO Elon Musk Revealed That A “ Hardware Bug” Inside...</a></li>
<li><a href="https://www.ixbt.com/news/2026/12/04/vladelcam-staryx-tesla-sdelali-srazu-dva-podarka-fsd-besplatno-perenesut-na-novuiu-masinu-kotoruiu-prodadut-so-skidkoi.html">Владельцам старых Tesla сделали сразу два подарка: FSD ...</a></li>
<li><a href="https://www.notebookcheck-ru.com/Tesla-otkazyvaetsja-ot-HW3-i-vmesto-ehtogo-predlagaet-besplatnyi-perenos-FSD-na-avtomobili-s-AI4-so-skidkoi.1468764.0.html">Tesla отказывается от HW 3 и вместо этого... - Notebookcheck-ru.com</a></li>
<li><a href="https://www.notateslaapp.com/">Tesla News, Latest Software Updates, Tesla ... - Not a Tesla App</a></li>

</ul>
</details>

**标签**: `#Tesla HW3`, `#autonomous driving`, `#hardware defect`, `#FSD`, `#AI chips`

---

<a id="item-tech-news-5"></a>
### [DKIM 与 CVE-2008-0166：二十年弱密钥遗留](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

一篇技术回顾文章认为，DKIM 的部署恰好落在 Debian OpenSSL 伪随机数漏洞（CVE-2008-0166）的时间窗口内，导致弱 DKIM 密钥长期留在邮件系统中。文章并列了三条时间线：Debian OpenSSL 缺陷在 2006 年引入、2008 年才被发现并修复，而 DKIM 规范 RFC 4871 在 2007 年发布。badkeys 作者 Hanno Böck 在评论中称，他在 2024 年已公开提醒仍有人使用 2008 年漏洞产生的密钥，并确认即使披露后仍有相当数量的受影响主机。

hackernews · robinpie · 12月5日 19:12 · [社区讨论](https://news.ycombinator.com/item?id=50776787)

**「背景」** CVE-2008-0166 源于 Debian 对 OpenSSL 伪随机数生成器的修改：md\_rand.c 中的播种步骤被移除，导致 2006–2008 年间在受影响 Debian/Ubuntu 系统上生成的密钥可预测。2026 年 8 月，badkeys 对近 1000 万个 DKIM 密钥的扫描仍发现 1,302 个由这套有缺陷的 OpenSSL 生成。

**「影响」** 如果邮件域仍在使用受 CVE-2008-0166 影响的 DKIM 密钥，就不能把 DKIM 验证通过当作可靠的身份信号，因为对应私钥可能已被推导；运营者应使用 badkeys 等工具检查历史密钥并替换命中项。

**「社区讨论」** badkeys 作者 Hanno Böck 在评论中表示，他在 2024 年披露后仍确认有大量主机受影响，强调这不是只存在于历史中的问题。另一位评论者报告，旧式免费 DNS 注册商的 TXT 记录 255 字符限制曾迫使其使用 1024 位 DKIM 密钥，直到后来才切到 2048 位；也有评论者主张规范应直接忽略坏密钥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pankeit.com/en/blog/2026-09-15/debian-bug-still-signs-email">A 2008 Debian Bug Still Signs Corporate Email | Panke</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2008-0166/">CVE-2008-0166: Use of Cryptographically Weak Pseudo ... - Rapid7</a></li>
<li><a href="https://vulners.com/cve/CVE-2008-0166">CVE-2008-0166 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**标签**: `#DKIM`, `#CVE-2008-0166`, `#email security`, `#Debian OpenSSL`, `#weak keys`

---

<a id="item-tech-news-6"></a>
### [ESLint 为何未用 Rust 重写引发讨论](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

目前没有材料显示 ESLint 宣布或交付了 Rust 重写；引发关注的是 GitHub 上“为何不用 Rust 重写 ESLint”的讨论及 Hacker News 辩论。讨论集中在性能、维护者负担和 Rust 替代方案，Rust 项目成员 JoshTriplett 呼吁用户不要催促维护者重写项目，除非存在朋友、同事或付费支持关系。其他评论则提到基于 Oxc 的 Oxlint 是面向 JavaScript/TypeScript 的高性能 linter，并争论“够快”能否成为不追求更快性能的理由。

hackernews · ksec · 12月5日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=50773224)

**「背景」** ESLint 是一个长期用 JavaScript 编写的 JavaScript/TypeScript 代码检查工具；Rust 生态中已出现基于 Oxc 编译器栈的替代实现 Oxlint，该项目宣称兼容 ESLint，提供 800 多条规则，并称速度比 ESLint 快 50～100 倍。围绕“为何不重写 ESLint”的讨论，正发生在这类 Rust 工具已能承担部分 lint 工作的背景下。

**「影响」** 对依赖 ESLint 的团队来说，当前可操作的信息不是等待官方 Rust 版，而是若 CI lint 时间成为瓶颈，可自行评估 Oxlint 等 Rust 工具，并验证其规则与插件兼容性；所给讨论没有提供官方迁移或兼容承诺。

**「社区讨论」** 评论区的明显分歧是性能优先级：有评论认为更快的程序客观上更好，“够快”不应被当作拒绝优化的理由；也有评论强调不应骚扰维护者，并指出用 JavaScript 构建服务器和开发工具会在多用户或 CI 场景放大低效。david\_p 还提醒关注 Oxlint/Oxc 这一现有 Rust 方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://oxc.rs/">A collection of high-performance JavaScript tools written in Rust</a></li>

</ul>
</details>

**标签**: `#ESLint`, `#Rust`, `#JavaScript tooling`, `#open source maintenance`, `#performance`

---

<a id="item-tech-news-7"></a>
### [博客以「苦涩的教训」质疑手工智能体记忆架构](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

一篇博客文章借用 Sutton 的「苦涩的教训」框架，主张为 LLM 智能体手工设计的记忆结构——文件层级、索引、夜间整理流程等——是死路，终将输给更简单、更通用的方法。文章面向构建智能体工具的开发者，属于论证性观点而非可复现的实测结果，没有提供基准对比或量化数据。由于原文正文未能获取，其技术细节与证据强度无法核实，读者应把文中的判断当作待验证的主张。该文在 Hacker News 上引发了从业者的实质讨论。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**「背景」** 所谓“苦涩教训”源自 Richard Sutton 对 AI 研究的总结：依靠算力扩展的通用方法，最终会胜过依赖人工领域知识的精巧设计。放到 LLM agent 上，跨会话记忆常通过人工设计的文件层级、索引和定时整理流程来实现，这篇博客正是借用该框架质疑这类手工结构是否值得维护。

**「对开发者的影响」** 这篇文章对正在为编码智能体搭建记忆层的团队提出的实际含义是：先用简单方案建立基线，再决定是否为自定义 schema、索引和定时整合流程付出工程成本。但文中没有给出可复现的评测或具体阈值，团队无法仅凭该文判断自己的场景属于哪一种，仍需自行做对照测量。

**「社区讨论」** 评论者 bonoboTP 类比十年前的深度学习：梯度下降会掩盖架构代码中的 bug，模型仍能跑出略低一点的结果，而如果你不知道可达到的准确率，就察觉不到问题——智能体同样会硬扛并绕开不理想的配置，使次优设置难以被发现。glub 报告自己在 Claude Code 首次启用记忆功能后约一周就放弃手工记忆方案，转而使用三个组件，其中「wiki」只是按日期加 slug 命名的目录、完全不绑定结构且不在智能体热路径上；peterbell\_nyc 则反驳说朴素记忆系统之所以糟糕，是因为人们陈述时很少说明时间性和适用范围，智能体因此错误泛化，并在后续操作时拿旧陈述来「抠字眼」，他认为真正的学习需要声明分类、数据本体和人工审核流程。

**标签**: `#LLM agents`, `#agent memory`, `#AI tooling`, `#software engineering practices`, `#bitter lesson`

---

<a id="item-tech-news-8"></a>
### [Google 发布 Android 18 首个测试版](https://developer.android.com/blog/posts/the-first-beta-of-android-18) ⭐️ 7.0/10

Google 已发布 Android 18 首个测试版，面向应用开发者引入后台服务的按进程内存软上限，将无锁消息队列扩展到所有应用，并在照片选择器中加入相机入口。Google 计划约每两周推送一次测试版更新，目标是在 2027 年 2 月达到平台稳定并敲定 SDK 和 NDK 接口。正式版计划于 2027 年第二季度发布。

telegram · zaihuapd · 12月5日 04:32

**「背景」** Android 的测试版周期通常先暴露行为变更，再在“平台稳定”阶段敲定 SDK 与 NDK 接口；开发者要等接口冻结后才能做最终兼容适配。此次路线图把 Android 18 的平台稳定节点放在 2027 年 2 月，意味着首个测试版中的变更仍可能在后续约每两周一次的更新中调整。

**「影响」** 对应用开发者而言，需要在 Android 18 测试版上验证后台服务的内存预算，因为按进程内存软上限已在该测试版中引入；SDK 和 NDK 接口要到 2027 年 2 月平台稳定阶段才敲定，适配工作需覆盖整个测试周期。

**标签**: `#Android 18`, `#mobile OS`, `#beta release`, `#memory management`, `#developer platform`

---

<a id="item-tech-news-9"></a>
### [英特尔确认多代酷睿超线程硬件缺陷，暂无修复方案](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 7.0/10

英特尔在最新处理器规格更新勘误文档中确认，第 12 代、第 13/14 代酷睿，以及初代酷睿 Ultra 和部分酷睿 Ultra 200U 系列处理器存在超线程相关硬件缺陷，勘误编号为 ADL095、RPL081 和 MTL085。英特尔称，开启超线程后，在特定微架构条件下，同一物理核心上的一个逻辑线程可能延迟另一逻辑线程的指令执行，但尚未披露触发指令和实际性能损耗幅度。该问题目前被标记为“无修复方案”，英特尔仅表示主板固件或许能提供一定缓解。

telegram · zaihuapd · 12月5日 11:23

**「背景：勘误文档与超线程机制」** 勘误文档是芯片厂商在规格更新中记录已确认硅片级设计问题的附件，不同编号用于区分不同产品线的条目。此次 ADL095、RPL081 和 MTL085 分别对应第 12 代、第 13/14 代酷睿和初代酷睿 Ultra 等平台，表明问题跨越多个微架构而非单一型号。英特尔将该勘误标记为“无修复方案”，仅表示主板固件可能提供一定缓解，这意味着受影响平台短期内无法依靠常规软件补丁彻底消除该缺陷。

**「实际影响」** 对于使用受影响处理器的开发者和运维人员，最直接的后果是无法依靠处理器层面的修复方案，而可能只能等待主板厂商的固件更新来获得缓解。由于英特尔尚未披露具体触发条件和实际性能损失，管理员目前也难以判断哪些依赖超线程的现有工作负载会受到影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technobezz.com/news/intel-hyper-threading-bug-core-generations">Intel Hyper-Threading Bug Affects Multiple Core Generations ...</a></li>

</ul>
</details>

**标签**: `#Intel`, `#Hyper-Threading`, `#CPU hardware defect`, `#PC hardware`, `#errata`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [黄仁勋称特朗普最初要求英伟达在华芯片销售 50%分成，最终定为 25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 7.0/10

据 12 月 4 日公布的美国国会闭门听证记录，英伟达 CEO 黄仁勋称，特朗普最初要求从英伟达在华芯片销售中分成 50%，他还价 15%，最终同意特朗普提出的 25%。

telegram · zaihuapd · 12月5日 07:04

**「背景」** 黄仁勋是在美国众议院外交委员会和中国问题特别委员会 12 月 1 日的闭门听证中作证，听证聚焦英伟达向中国销售先进 AI 芯片的国家安全争议，记录于 12 月 4 日晚公开。

**「影响」** 若 25%的分成适用于获批的对华 AI 芯片销售，英伟达相关销售收入的四分之一将归美国政府，直接减少该公司在华 AI 芯片业务的收入留存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.peoplesworld.org/article/nvidia-hearings-china-hawks-circle-huang-as-trump-corruption-questions-mount/">Nvidia hearings : China hawks circle Huang as Trump corruption...</a></li>
<li><a href="https://www.nytimes.com/2026/11/24/business/economy/trump-nvidia-national-security-us-economics.html">Trump’s Nvidia Push Shows Companies’ Importance in Global...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#China chip sales`, `#Trump administration`, `#semiconductor policy`, `#revenue sharing`

---