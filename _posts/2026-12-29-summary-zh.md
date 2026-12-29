---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 37 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 注册表据报遭入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：密集安全修复并启动后量子迁移](#item-tech-news-2) ⭐️ 8.0/10
3. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 因资金不足停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [40C3 演讲：Starlink 用户终端安全研究](#item-tech-news-5) ⭐️ 7.0/10
6. [检测 Claude Desktop 隐藏设备检查的工具](#item-tech-news-6) ⭐️ 7.0/10
7. [中国机构报告针对 Windows AI 开发环境的挖矿窃密木马](#item-tech-news-7) ⭐️ 7.0/10
8. [中国首部人工智能法草案提请人大初审](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 特定 nginx 配置下可免登录创建管理员](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 482B MoE 扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨平台 RL 训练提速与一致性](#item-tech-blog-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 注册表据报遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据报告，Ansible 官方 Galaxy 注册表发生安全入侵；报告敦促自 12 月 7 日以来从 Galaxy 直接或经由镜像、缓存下载过 collection 的组织核查其完整性。受影响的是依赖这些 collection 的软件与 DevOps 团队，核查范围应覆盖镜像和缓存来源，而不只是直接下载。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方仓库，开发者和运维团队通过它发布、下载 collections 与 roles，并常在 CI/CD 或生产自动化中直接拉取，或经由镜像与缓存分发。据 Lava 研究团队称，2026 年 12 月 26 日其发现攻击者利用零日漏洞侵入了 Galaxy 的生产基础设施，相关指引要求核实自 12 月 7 日起下载的 collections 的完整性，包括通过镜像或缓存获取的副本。

**「受影响团队需立即核验下载产物」** 自 2026 年 12 月 7 日以来从 Ansible Galaxy 直接下载，或经由 CI/CD 流水线、内部制品库、第三方镜像或缓存获取集合的团队，需要立即盘点和校验这些产物。Lava 建议保留相关构建日志、下载归档和缓存，以便核验完整性；另有社区帖文称 Galaxy 已宕机超过 24 小时且没有恢复时间表，依赖该注册表的自动化安装可能继续受阻。

**「社区讨论」** 有评论者认为包管理器仓库当前风险最高，并讨论将自托管服务的暴露面缩减到 VPN 的必要性；也有人把用于核查已安装 collection 和 role 的版本、路径、来源及日期的说明交叉发布到 Ansible 论坛。这些属于社区经验与观点，并非对本次事件范围的独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#Ansible Galaxy`, `#open source security`, `#DevOps`, `#incident response`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：密集安全修复并启动后量子迁移](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，包含大量 bug 修复，其中一些具有安全影响。发布说明称，在 10.6 到 10.7 之间的 2.5 个月内提交的变更数量超过整个 2025 年，变更列表还包括新密码算法和总体安全收紧。项目将此次发布定位为对古典密码学日益增长不确定性的首次回应，特别点名有限域密码学和 256 位素域椭圆曲线密码学。其优先事项是尽快推动向后量子密码学迁移，在尚不可行时优先采用安全裕度更高的过渡古典算法，并从安全裕度最低的算法开始加速淘汰。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是广泛部署的 SSH 客户端与服务器实现；10.7 是继 10.6 之后的点版本，两者相隔约 2.5 个月。发布说明称，这段间隔内提交的变更数量超过 2025 年全年，为本次发布所称的“前所未有的 bug 修复数量”提供了参照。

**「影响」** 按项目给出的路线，仍依赖安全裕度最低古典算法的部署会更早面临淘汰，升级前需要评估后量子或过渡算法的兼容性，并关注后续默认值变化。

**「社区讨论」** 有评论者欢迎移除传输层压缩，认为这更符合关注点分离，并可避免压缩带来的密码学风险；也有人追问，若转向 ECDSA 是否会重新引入 nonce 复用风险，以及虚拟机是否应使用 virtio-rng 等运行指引。另有评论者希望有一个只保留现代加密与认证协议的最小化 OpenSSH 子集，用于小栈和 Tailscale 等场景，并提及 Ubuntu 24.04 LTS 上提供 openssh-pq（目前为 10.6p2）的早期预览 PPA。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum cryptography`, `#security`, `#open source`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群。官方称该集群支持 10 万亿参数以上 AI 训练，AI 算力为 240 EFLOPS，系统内存 25PB、存储 350PB，并采用十万卡单体液冷超节点设计，运行稳定性在 95%以上，系统功率 185MW。摩尔线程同时发布 AI 训练套件，包括训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax，并称支持强化学习常用框架。上述性能和稳定性数据均为厂商提供，尚无独立验证或进一步技术细节。

telegram · zaihuapd · 12月29日 04:22

**「夸娥与 MUSA 生态」** MUSA 是摩尔线程的 GPU 计算生态，夸娥（KUAE）则是其面向大模型训练等场景的智算集群产品线；摩尔线程在 MUSA 开发者大会上发布了该产品线的 3.0 版本。此次配套推出的 KUAE Insight、SimuMax 等工具，属于夸娥集群的训练诊断与性能仿真软件层，目的是与十万卡硬件方案一起支撑大规模训练。

**「影响」** 对于计划部署该集群的机构，185MW 系统功率意味着需要提前评估供电和液冷条件；在缺少独立基准测试的情况下，10 万亿参数训练能力、95%稳定性和套件框架兼容性仍需通过试点验证后再纳入采购和负载规划。

**标签**: `#Moore Threads`, `#AI computing clusters`, `#AI hardware`, `#large-scale AI training`, `#MUSA ecosystem`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因资金不足而停止维护，该项目是 Linux 开发者和系统管理员获取手册页的重要来源。现有材料没有说明它是否会恢复维护、是否有新的维护者接手，也没有说明是否会采用替代托管方式。对依赖这些手册页的用户而言，后续内容更新和勘误可能就此停滞。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目长期由 Michael Kerrisk 自 2004 年至 2021 年主持维护，他在交接前贡献了大量手册页的撰写与审校工作。此次维护因资金短缺而停止，延续了该项目在 Kerrisk 移交之后由继任者接手的维护脉络。

**「影响」** 维护停止后，依赖 Linux man-pages 追踪内核和系统调用接口的开发者不能再假定手册页会随上游变化更新，查阅近期接口变更时需转向其他文档来源或自行提交补丁。

**「社区讨论」** 评论者回顾，Linux man-pages 在 2004 至 2021 年间由 Michael Kerrisk 维护；接任者如今也停止维护，这被视为重大损失。另一部分讨论集中在 AI 能否替代文档工作：有人称技术写作岗位因此受到严重冲击，也有开发者报告 Claude 生成的文档仍混杂废话、过度解释和需要人工纠正的内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**标签**: `#linux`, `#documentation`, `#open-source`, `#funding`, `#man-pages`

---

<a id="item-tech-news-5"></a>
### [40C3 演讲：Starlink 用户终端安全研究](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

在 40C3 大会上，一场题为“A SpaceX Odyssey: Hacking the Starlink User Terminal”的演讲介绍了针对 SpaceX Starlink 用户终端的安全研究，活动页面仅提供录像链接。现有材料没有给出漏洞细节、受影响终端型号、固件版本或修复可用性，因此无法确认具体技术问题或补丁范围。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 星链用户终端（俗称“Dish”）是接入卫星星座的入口；SpaceX 广泛使用带硬件背书客户端凭证的 mTLS，以阻止未授权设备接入。Starlink 目前为约 160 个国家和地区的用户提供宽带互联网服务。

**「社区讨论」** 一名评论者称，SpaceX 在收到报告当天修复了 TFTP 守护进程，并支付 10 万美元、邀请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余栈；这些是评论者叙述，未经会议材料或独立来源确认。另有评论者质疑为何通知 SpaceX 而不是乌克兰方面，并有人提醒录像链接位于页面中部、描述标题上方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://en.wikipedia.org/wiki/Starlink">Starlink - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#security research`, `#hardware hacking`, `#embedded systems`, `#vulnerability disclosure`

---

<a id="item-tech-news-6"></a>
### [检测 Claude Desktop 隐藏设备检查的工具](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 上出现名为 Umber-Finch-check 的检查工具，旨在让 Claude Desktop 用户确认所称的“隐藏设备检查”是否曾在本机运行。该工具面向关注本地遥测与隐私的用户，但所给材料没有说明其检测方式、适用版本或实际结果，因此不能据此确认检查是否发生或其数据范围。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** Umber-Finch-check 是 LayoutXML 发布的检测工具，用来回答 Claude Desktop 是否在这台电脑上运行过其隐藏的设备检查；据对该工具的介绍，它只读取本地 Claude 文件，在 Windows 与 macOS 上均可运行且不需要管理员权限，并会显示服务器是否已接收这份报告。之所以需要外部工具来确认，是因为这项检查由 Claude Desktop 自身发起，用户无法从应用界面直接看到是否执行以及结果是否被上传。

**「用户可采取的措施」** 据 Anthropic 的 Addy Osmani 表示，该设备检查是针对部分账号的测试，并已在 12 月 28 日发布的 20.3155.2 和 19.39161.8 版本中移除对应文件；因此，升级到这两个版本的用户不会再运行这一检查，而仍在使用更早版本的用户可以用该工具确认本机是否执行过该检查。由于 Anthropic 尚未公开检测的确切范围，需要留存合规记录的组织应自行核对本地文件与日志。

**「社区讨论」** 部分评论者质疑该检查未在隐私政策中披露，认为可能涉及违法；也有人反问它与常见的回传遥测有何不同，并指出许多应用都可能收集类似数据。另有评论者抱怨下载脚本难以审计，认为应直接说明受影响路径和操作步骤。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://www.comss.ru/page.php?id=23733">Как узнать, проверял ли Claude Desktop ваш компьютер скрытым...</a></li>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop ’s hidden device check</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#AI desktop apps`, `#security`, `#open-source tooling`

---

<a id="item-tech-news-7"></a>
### [中国机构报告针对 Windows AI 开发环境的挖矿窃密木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，通过延时休眠和反调试等手段规避检测，调用 CPU 与 GPU 算力运行 7 款挖矿程序、挖掘 30 余个币种。同时，它会窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。上述内容为机构通报的技术分析，未披露受影响规模或具体样本来源。

telegram · zaihuapd · 12月28日 06:00

**「背景信息」** Claude Code、Cursor 等 AI 编程工具以及 Telegram、Discord 和浏览器通常会在本机配置文件或凭据存储中保存 API 密钥或登录会话，因此具备本地文件读取权限的恶意程序可以一并读取这些保存的登录凭据。国家计算机病毒应急处理中心此前曾发布预警，称冒充“DeepSeek”等 AI 应用的木马已在 Windows 和 macOS 上出现；此次通报的对象则从仿冒 AI 应用转向直接针对真实的 AI 开发环境。

**「影响」** 在 Windows 上使用 Claude Code、Cursor 等工具并保存了登录凭据的开发者，需留意 CPU/GPU 异常占用的迹象，并考虑更换可能已泄露的 AI 平台、通信软件与浏览器账号密码，同时排查是否存在伪装成系统服务的可疑驻留程序。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhidx.com/p/466673.html">警惕！ “DeepSeek”可 能 是 木 马 病 毒 - 智 东西</a></li>

</ul>
</details>

**标签**: `#malware`, `#AI development security`, `#credential theft`, `#cryptojacking`, `#China cybersecurity`

---

<a id="item-tech-news-8"></a>
### [中国首部人工智能法草案提请人大初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议；该草案共 6 章 81 条，目前仍处于立法审议阶段。草案从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制和覆盖全生命周期的安全风险防治体系，建立分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 在此之前，中国对人工智能的规范主要依托网络安全法等既有法律中的相关条款和针对特定应用场景的部门规章，尚未有统一的人工智能基础性法律。此次提请初次审议的草案共 6 章 81 条，涵盖发展、治理和国际合作，并建立分级分类治理机制，为各行业应用预留制度空间。该草案目前仅处于全国人大常委会初次审议阶段，需经后续审议和表决才能通过并生效。

**「企业合规影响」** 草案一旦通过，不履行安全义务、导致安全风险或严重后果的行为将被明确追责，开发者和部署方还需按分级分类治理机制对应的风险层级承担相应合规义务。目前草案仅处于初次审议阶段，具体义务范围、分级标准与生效时间仍待后续修改和配套规则确定；作为人工智能领域的基础性、综合性立法，其最终条款将决定企业的实际合规负担。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sputniknews.cn/20261228/1074846501.html">中国 人 工 智 能 法 草 案 首次提请全国 人 大常委会审议 - 2026 年12月28...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#risk-based regulation`

---

<a id="item-tech-news-9"></a>
### [Cacti 特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被披露存在一个 CVSS 评分为 9.8 的严重漏洞，影响 1.2.0 至 1.2.31 版本。当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户；目前尚无修复版本，概念验证代码已公开，漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪且还没有 CVE 编号。研究人员已在实验室复现，并表示有三种配置方式可阻止攻击；目前没有确认的攻击事件，建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是基于 PHP 的网络监控平台，常见部署由 nginx 将 PHP 请求转交 PHP-FPM 执行；只有当 nginx 跳过“请求的 PHP 文件是否存在”的检查时，这种路径解析差异才会暴露。该问题已在 GitHub 安全公告 GHSA-qpc4-4j9q-wc9g 中公开。

**「修复前的配置层缓解与审计」** 受影响实例在修复版本发布前无法通过升级消除风险，运营者需将 Cacti 限制在可信网络、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审计管理员账户及 SNMP 字符串是否被篡改。第三方测试显示，采用相应配置修正后，未登录请求不再创建账户，且正常登录、退出和强制改密仍可工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 482B MoE 扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，在 40 层中联合去噪视频与立体声音频；其 36 个 MoE 层、每层 4,096 个路由专家，以及 720p 咖啡片段中约 22.7 万个视频 token 的稠密注意力，使部署同时受限于显存与算力。

**「方案」** vLLM-Omni 按路由头切分专家：每个 token 在 16 个头中各选 8 个专家，八卡 Ulysses 下每卡负责 2 个头及其 512 个专家；系统在专家选择前发送投影激活、归约后返回结果，使通信量不随激活专家数膨胀。FlashInfer 则按专家聚合并批处理矩阵乘。在 8×B300 的同一 10 秒咖啡提示、16 步设置下，路由专家由 BF16 换为 MXFP8/NVFP4 后，峰值显存从 173.42 GiB 降至 114.73/89.41 GiB，耗时分别为 113.36、114.15 和 111.58 秒；但作者提醒每档只运行一次，1.78 秒加速未必可复现，且 NVFP4 的 RGB 平均误差升至 7.23，音频与口型未评分。对仍占主导的注意力，Sol-Attn 以块级摘要跳过部分视频交互，同时保持音频、文本和参考块稠密；在约 9.4 万 token 的算子测试中，它相对 FlashAttention-2 在 RTX PRO 6000/5090 上分别加速 3.55×/3.31×，不过 B300 视频基准仍使用稠密注意力。作者还报告了 H100 上的预取停顿、B200 上 8 与 22 个常驻层的传输/计算权衡，以及 Ascend 950 的 EagleQBSA 稀疏注意力和融合多专家算子。

**「启示」** 作者的结论是，通过专家按路由头切分、专家量化与稀疏注意力等协同设计，可以在有限 GPU 上服务超大规模音视频 MoE 扩散模型；但这些收益的量化证据仍局限于预发布权重、少量提示和有限重复运行，且多项加速选项会改变输出。

**标签**: `#Mixture-of-Experts`, `#Diffusion Models`, `#Inference Optimization`, `#Quantization`, `#Distributed Inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨平台 RL 训练提速与一致性](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** RL 训练需要让 rollout 与策略更新重叠，但长序列下的请求调度、权重同步和训练—推理不一致会拖慢并污染训练，训练栈还要适配多种加速器。

**「方案」** vime v0.4.0 将完全异步 rollout 扩展到多节点：worker 按需拉取任务，全局调度器组装样本批次，PipelineRL 在同步权重时暂停解码但保留 KV cache；作者在 2×16 NPU、Qwen3.5-35B-A3B、GRPO、batch 256 下报告 rollout 时间降低 15.15%、端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer；稀疏 delta 由 Megatron worker 逐位比较分片快照，仅发送变化值与索引，在 Qwen3-30B-A3B 上把平均负载从 56.87 GiB 降至 0.38 GiB（−99.33%），关闭 packing 时同步时间从 31.63 秒降至 12.58 秒（−60.2%），并称与完整 checkpoint 产生相同的 token、logprob 和结束原因。在线投机解码让 DSpark/EAGLE3 draft 复用 Actor 资源训练并热更新到 vLLM；在 8 GPU、Qwen3-30B-A3B、30 轮 GRPO、k=3 下，DSpark 将 rollout 从 93.1 秒降至 46.0 秒（2.02×），整步从 178.3 秒降至 147.0 秒（1.21×），冻结/在线消融显示在线 draft 的接受优势随训练扩大。可靠性上，作者建议先核对权重与上下文，再查 kernel、并行或数值：Weight Checker 清零目标权重后比较校验和以防漏传，Trace Replay 固定序列定位首个概率分歧，Score Centering 配合 TIS 减轻梯度漂移；此外还支持请求续跑、引擎隔离重启以及 Ascend NPU 和 ROCm。这些是给定配置下作者自报的结果，稀疏同步的快照内存、比较开销及负载降幅远大于耗时降幅的原因未被展开。

**「启示」** 真正可迁移的经验是先把权重与上下文对齐，再排查 kernel 和数值，并用清零目标权重、校验和与固定序列把偶发的训练—推理漂移变成可验证、可定位的工程问题。

**标签**: `#RL training infrastructure`, `#speculative decoding`, `#weight synchronization`, `#distributed training`, `#train-rollout consistency`

---