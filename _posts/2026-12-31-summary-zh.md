---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [NIST 加密算法过渡页面引发后量子迁移讨论](#item-tech-news-1) ⭐️ 7.0/10
2. [USB-C 的隐性复杂性与诊断工具](#item-tech-news-2) ⭐️ 7.0/10
3. [美国五机构发布后量子密码迁移后续声明](#item-tech-news-3) ⭐️ 7.0/10
4. [40C3 演讲：终端模拟器可被转义序列指纹识别](#item-tech-news-4) ⭐️ 7.0/10
5. [Ladybird 独立浏览器引擎推出首个 Windows alpha 构建](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [市场监管总局发布外卖补贴规范十条](#item-finance-news-1) ⭐️ 8.0/10
2. [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导优化账期管理](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 加密算法过渡页面引发后量子迁移讨论](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

Hacker News 用户 jacobedawson 于 2026 年 12 月 30 日提交了 NIST 的“加密算法过渡”项目页面，但本次提供的抓取内容没有页面正文，因此无法从来源核实具体算法、版本或生效日期。评论者称该页面给出了更激进的后量子迁移时间表，并引用一项说法：2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用；这些细节仅来自讨论区引述，尚未由提供的来源内容确认。另有评论者认为这些时间表仍然过长，或猜测背后可能存在尚未公开的进展。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST IR 8547 最终版给出了 NIST 将加密标准与指南从易受量子计算攻击的公钥算法（如 RSA 和椭圆曲线密码 ECC）迁移到后量子密码（PQC）的官方路线。NIST 的加密算法迁移项目页进一步列出时间表：2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的 ECC 等量子易受攻击算法将被弃用。

**「迁移影响」** 仍在 TLS、SSH 等系统中依赖 RSA/ECC 的组织，需要把加密资产盘点和算法迁移列入近期工作，而不只是升级到更大的椭圆曲线。可行的第一步是先在 TLS 1.3 中测试 X25519MLKEM768 等混合方案，同时验证现有客户端、证书和密钥管理链路的兼容性，因为 NIST IR 8547、CNSA 2.0 及行业路线给出的弃用期限并不一致。

**「社区讨论」** 评论区对时间表是否足够激进意见不一：有人引用“2028 年后弃用 RSA 与 P-384 及以上 ECC”的说法，认为期限过长；也有人猜测 NIST 可能在 1 月中旬公布更具体的计划，甚至推测 256 位 EC 的破解来自经典攻击。还有非密码学背景的用户询问当前生成 SSH 密钥和 JWT 应使用哪些算法，讨论未给出确定答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://quantumgate.ae/blog/nist-ir-8547-final-pqc-migration/">NIST IR 8547 Final: PQC Deadlines and What Changed</a></li>
<li><a href="https://blog.ogwilliam.com/post/pqc-readiness-guide-tls-ssh-openssl">Post - Quantum Cryptography (PQC) Readiness: TLS , SSH , and...</a></li>
<li><a href="https://www.qcecuring.com/blog/rsa-ecc-deprecation-timeline">RSA and ECC Deprecation Timeline: When to Sunset Classical...</a></li>
<li><a href="https://www.cyberiack.com/en/articles/post-quantum-cryptography-where-things-stand-in-october-2026/">Post - quantum ( NIST IR 8547): RSA and ECC deprecated after 2030</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptographic standards`, `#security migration`

---

<a id="item-tech-news-2"></a>
### [USB-C 的隐性复杂性与诊断工具](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇技术长文深入梳理 USB-C 在线缆、充电与兼容性方面的隐性复杂性，并汇集了社区中的实际故障报告与诊断工具。由于未提供文章正文，可供核实的内容主要来自条目摘要和评论：讨论集中在接口形状统一后转移到线缆与供电层面的“静默失败”，以及非合规充电器和电阻配置造成的兼容问题。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景：CC 引脚电阻与 USB-C 握手」** USB-C 设备作为受电端（sink）时，需在 CC（配置通道）引脚上各接一个 5.1 kΩ 下拉电阻到地，符合规范的 USB-C/PD 充电器才会据此识别设备并输出 5 V 电压；如果电阻值不正确，或电阻接到 VBUS 上，设备就可能只能使用不支持 PD 的旧式 USB-A 充电器。这类诊断依赖系统已获取的 USB-C 与 USB Power Delivery 协商信息；社区提到的 WhatCable 和 usbeehive 等工具就是将这些信息整理成线缆能力、充电功率和端口设备上下文。

**「影响」** 有评论者报告，一些带 USB-C 充电口的廉价设备无法从合规的 PD 充电器取电，只能用 USB-A 转 USB-C 线缆充电；对希望减少线缆种类的人来说，这意味着仍需保留旧接口线缆作为兼容手段。

**「社区讨论」** 评论对 USB-C 的评价分歧明显：有人批评复杂性只是被“推深一层”，换来更难定位的静默故障，也有人表示在逐件确认设备后可真正统一到 USB-C。另有评论者推荐 whatcable（macOS）和 usbeehive（Linux，Rust 实现）等工具，用于识别已连接线缆的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.whatcable.uk/">WhatCable: Know what your USB-C cable can really do</a></li>
<li><a href="https://khayalincotech.com/blog/usb-c-not-charging/">USB C Not Charging? Check the CC Resistors on Your Board</a></li>
<li><a href="https://github.com/abrauchli/usbeehive">GitHub - abrauchli/usbeehive: Tells you what each USB device ...</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware`, `#power delivery`, `#cables`, `#consumer hardware`

---

<a id="item-tech-news-3"></a>
### [美国五机构发布后量子密码迁移后续声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

美国国家安全局等五家机构于 12 月 30 日发布后续联合声明，敦促尽快迁往后量子密码；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组和配对密码为最脆弱、需立即缓解的类别，同时列出 P-256、Ed25519 等椭圆曲线算法。指南还称，RSA 等算法将在 2028 年底后弃用，并拟在 2032 年底后全面禁用。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 美国联邦层面的密码迁移安排此前主要依据面向 FIPS 140-3 的 NIST SP 800-131A 算法过渡标准，以及 NSA 的 CNSA 2.0 等指南；外部资料显示，NIST IR 8547 曾提出 2030 年后弃用 112 位强度的 RSA 与椭圆曲线参数、2035 年后禁用所有经典公钥算法。此次五机构联合声明和 NIST 同日更新，把小于 384 位椭圆曲线的弃用及 2027 年底禁用期限进一步提前并具体化。

**「迁移影响」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线的系统（如 TLS 证书、代码签名、身份认证等场景）需要在 2027 年 12 月 31 日禁用期限前完成算法清点与替换，采用 RSA 等算法的系统迁移窗口则延长至 2032 年底。评论中提出的疑问是，遵循 NIST 800-171 / CMMC 2.0 的 FIPS 加密要求如何与这一新增的弃用时间表衔接，相关合规团队仍需等待更明确的说明。

**「社区讨论」** 评论对这份声明是否只是重复旧公告看法不一：有评论者认为它给出了更具体的算法类别和个别算法指引，官方来源本身有价值；也有人认为它只是以更强的紧迫感重提此前信息。另有评论者追问，这些变化将如何影响 NIST 800-171 与 CMMC 2.0 中的 FIPS 加密要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.safelogic.com/blog/nist-releases-draft-of-sp-800-131a-rev3-for-upcoming-algorithm-transitions">NIST Releases Draft of SP 800 - 131 A Rev 3 for Upcoming Algorithm...</a></li>
<li><a href="https://fieldguide.lamarrlabs.com/Breaking-Today&#x27;s-Cryptography-MOC">Breaking Today&#x27;s Cryptography MOC</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptography`, `#security standards`, `#government policy`, `#software engineering`

---

<a id="item-tech-news-4"></a>
### [40C3 演讲：终端模拟器可被转义序列指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 的一场技术演讲中，讲者梳理了终端模拟器如何因对转义序列的自动响应、响应时序以及 Unicode 字符宽度处理等差异而暴露可识别特征。内容涉及通过数 KB 精心构造的转义序列探测终端行为，并讨论由此带来的隐私与安全影响。由于提供材料只有演讲条目和评论、没有正文或演示记录，具体测试覆盖范围和结论强度无法从现有信息核实。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景：终端转义序列与实现差异」** 终端模拟器通过转义序列接收颜色、光标位置等控制指令，相关控制序列有 ECMA-48、ANSI X3.64、ISO/IEC 6429 等标准背景。不同终端软件对这些序列的支持和应答方式并不一致，因此当程序发出查询类序列时，终端的响应内容与行为差异可被用来区分具体实现。

**「影响」** 对在远端会话中运行不受信任程序的用户，终端模拟器可能在不访问本地文件的情况下，仅凭对探测序列的响应就被远端识别；因此不能把终端模拟器类型当作对远端程序保密的信息。

**「社区讨论」** 有评论者称自己已研究该问题多年，指出 Unicode 宽度测量和光标位置报告（CPR）的自动响应延迟都能用于识别终端软件；另一名评论者则质疑这类自动探测是否可靠，认为应直接展示输出让用户选择，并称基于启发式的探测有点像侵犯隐私。也有人给出正面用例：ASCII 艺术编辑器若能知道用户所用字体，就能更准确地导出 PNG 或 GIF；此外有观众询问演示中“客户端泄露”的指纹代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_emulator">Terminal emulator - Wikipedia</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#escape sequences`, `#security`

---

<a id="item-tech-news-5"></a>
### [Ladybird 独立浏览器引擎推出首个 Windows alpha 构建](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 项目发布了首个 Windows alpha 构建，使这款从零编写的非 Chromium 浏览器引擎可以在 Windows 上运行和试用。该项目仍处于早期开发阶段，本次是平台移植的 alpha 版本，而非稳定发布，也没有附带的版本细节或系统要求说明。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零编写、不依赖 Chromium 或 Firefox 的独立浏览器引擎。根据搜索结果，该项目的首个公开 alpha 构建于 2026 年 11 月面向 macOS 和 Linux 发布，Windows 当时尚未在支持范围内；此次发布的 Windows alpha（版本 2026.53.0）是将同一引擎扩展到新平台。

**「影响」** 对 Windows 用户而言，现在可以在本地试用 Ladybird 这一独立引擎，但项目将其定位为 alpha 软件，明确提示部分网站可能无法正常显示、浏览器也可能崩溃，并鼓励用户从浏览器内上报故障站点。因此现阶段更适合测试和反馈，不宜作为依赖稳定渲染的日常主力浏览器。

**「社区讨论」** 评论者 Rezo 认为，Ladybird 是第一个非常适合嵌入的非 Chromium 引擎：性能好、运行时体积小、API 好用；他还称，自己已把它用作终端图形框架的渲染后端，并预期日后会出现基于 Ladybird 的 Electron 类应用。gregsadetsky 在 macOS 上测得，高度依赖 Canvas 的站点略慢于 Chrome，重度 WebAssembly 乐器延迟约高出 50–100 毫秒；但他表示，对一个从零写起的独立引擎而言，这仍令人印象深刻。他还指出，Ladybird 可以安装 Firefox 签名的 uBlock Origin 扩展。spapas82 报告的内存占用为：空白启动时 112MB、打开 Google 时 204MB、播放 YouTube 视频时 570MB、同时打开 5–6 个重站点时约 1.5GB；关闭这些站点后，内存马上回落到约 180MB。oybng 则称，这是他启动后没有立即发出外联请求的第一个浏览器。rfsiqueira 在引用项目页面时提到：“没有默认搜索交易、加密代币或其他用户变现方式”这一说明，并表示这让他对项目更有信心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org Ladybird Windows Alpha: Direct3D, GPU, Sandbox Ladybird brings its from-scratch browser engine to Windows in ... Ladybird Browser Windows Alpha Launches for Windows 10 and 11 ... Ladybird Browser Alpha: Engine Benchmarks &amp; Caveats</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non -profit.</a></li>

</ul>
</details>

**标签**: `#browser-engines`, `#Ladybird`, `#open-source`, `#cross-platform`, `#web-rendering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，要求平台不得强制或变相强制商家参加补贴活动，也不得要求商家和外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前监管部门已多次就外卖补贴问题介入：市场监管总局在 2025 年 9 月表示已约谈主要外卖平台，并密切关注行业竞争情况；2025 年以来，监管部门多次约谈淘宝闪购、美团、京东等平台，同年年底《外卖平台服务管理基本要求》国家标准发布实施。

**「影响」** 新规之下，外卖平台需自行消化补贴成本、提前七日公开补贴规则，商家和骑手不再被要求或变相要求分摊；美团、淘宝闪购和京东外卖已表态将对照规定自查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.nbd.com.cn/articles/2025-09-09/4054131.html">m.nbd.com.cn/articles/ 2025 -09-09/4054131.html</a></li>
<li><a href="https://m.163.com/dy/article/KVQ43NT905568W0A.html?spss=news-hotlist-wap-index">1分钱 外 卖 要凉了|全体 外 卖 骑手兄弟| 补 贴 战 _手机网易网</a></li>
<li><a href="https://www.samr.gov.cn:8085/xw/zj/art/2026/art_351c7447805047c38ab0ac4e529852a0.html">市场监管总局关于发布 外卖平台补贴行为规范十条的公告</a></li>
<li><a href="https://finance.sina.com.cn/wm/2026-12-30/doc-inkfxrrw9282796.shtml">美团、淘宝闪购、京东回应“外卖十条”_新浪财经_新浪网</a></li>
<li><a href="https://www.sohu.com/a/1122032685_639898">外卖平台补贴“十条”出台，美团、淘宝闪购、京东外卖集体表态_活动_竞...</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#food delivery platforms`, `#platform subsidies`, `#merchants and riders`, `#competition policy`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导优化账期管理，核查货款支付方式与实际付款周期，督促企业落实《保障中小企业款项支付条例》并及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「监管背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，要求大型企业从中小企业采购货物、工程、服务时，原则上应自交付之日起 60 日内付款，并禁止约定以收到第三方付款作为向中小企业付款的条件。

**「影响」** 按计划建立的常态化监督检查机制，将使比亚迪、赛力斯等整车和动力电池企业的中小供应商账款支付情况接受定期核查和公开评议，直接影响这些供应商的回款周期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://www.gov.cn/zhengce/202503/content_7015644.htm">修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子...</a></li>
<li><a href="https://www.stdaily.com/web/gdxw/2026-12/30/content_638718.html">工业和信息化部、市场监管总局组织开展推动汽车、动力电池企业优化账...</a></li>
<li><a href="https://www.yicai.com/news/103513897.html">工信部、市场监管总局组织开展推动汽车、动力电池企业优化账期管理专...</a></li>

</ul>
</details>

**标签**: `#产业政策`, `#汽车产业链`, `#动力电池`, `#中小企业账款`, `#监管督导`

---