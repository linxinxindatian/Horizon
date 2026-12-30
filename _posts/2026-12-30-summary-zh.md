---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 37 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [26 年 glibc 漏洞被指可无密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置存在远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌确认测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram 开源 TinyASR：支持 75 种语言的端侧语音识别模型](#item-tech-news-4) ⭐️ 8.0/10
5. [机密虚拟机原位内存转换的状态跟踪与内核、QEMU 待办工作](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [中国公布 2027 年设备更新和消费品以旧换新政策：总体延续上一年支持范围](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年 glibc 漏洞被指可无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章声称，glibc 中存在一个已延续 26 年的本地权限提升漏洞，可使本地用户无需密码获得 root 权限。所给材料没有文章正文，也未提供受影响版本、利用前提、补丁或独立验证结果，因此该说法目前只能视为研究者报告。讨论区评论者称，问题涉及特权环境变量黑名单遗漏 \`OUTPUT\_CHARSET\`，以及字符集名称可携带可编程替换规则、未知选项被忽略和以 NUL 分隔的字符串打包方式；这些技术细节未获原文或工具结果证实。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是多数 Linux 发行版的基础 C 库，而 su 等 setuid 程序会以提升后的权限运行，并继承调用者传入的环境变量。根据 Red Hat 的漏洞说明，CVE-2026-136270 的成因是 OUTPUT\_CHARSET 在传入高权限安全进程前未被正确净化，本地攻击者可通过构造该环境变量影响这些程序。

**「影响与应对」** 在受影响的 glibc 版本上，用户设置的 OUTPUT\_CHARSET 会保留到 setuid 程序的安全执行环境中，本地用户因此可能借此提升权限。使用 glibc 的 Linux 发行版需按各自分支核对补丁状态并升级，不能假定安全执行模式已剥离该环境变量；相关跟踪页面正记录哪些 glibc 发布分支和发行版已提供修复。

**「社区讨论」** 有评论者将漏洞归因于一连串不必要的字符串操作，包括特权环境变量黑名单漏掉 \`OUTPUT\_CHARSET\`、字符集名称接受可编程替换规则、未知选项被忽略，以及以 NUL 分隔的字符串打包在 UTF-7 编码下改变长度计算。另有评论者认为，此类发现支持了对桌面 Linux 栈安全性的批评；也有人指出原文未提供 \`exploit.py\`，因而无法自行复现测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/suominen/CVE-2026-136270">GitHub - suominen/CVE-2026-136270: Tracking the glibc ...</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#privilege escalation`, `#open source`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置存在远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了名为 ConfusedTCP 的 Linux 内核漏洞，影响默认配置，可造成远程内核内存破坏。当前条目没有给出受影响内核版本范围、触发路径或修复版本等关键细节。讨论中提及一条修正后的 iptables 命令，用于丢弃特定 ICMP destination-unreachable 报文，但该命令在邮件列表存档中被转义破坏。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题的技术根因可追溯到 Linux 3.6（2012 年 9 月 30 日）起的行为：内核会跟随指针定位每 CPU 统计计数器并对其递增。这一操作会破坏内核内存，可能导致内核崩溃或潜在的远程代码执行。

**「影响与临时缓解」** 该漏洞编号为 CVE-2026-157840，远程未认证攻击者可触发越界读取，并将读出的值作为指针进行递增，因此对默认配置下暴露的 Linux 主机构成远程内核内存破坏风险。在官方修复可用前，讨论中给出了一条 iptables 缓解规则，按报告所述应通过 u32 匹配丢弃从非 loopback 接口进入的 ICMP destination-unreachable 报文；评论者指出该命令在 openwall 邮件列表存档中被截断，并给出了完整版本。

**「社区讨论」** jwilk 指出邮件列表存档把命令中的部分内容误当成电子邮件地址而转义，并给出了修正后的命令：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`。grey-area 则称漏洞说明后文写明 7.4 不受影响，因此“所有版本均受影响”的说法不正确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP`, `#memory corruption`, `#network security`

---

<a id="item-tech-news-3"></a>
### [谷歌确认测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日，其托管 Gemini 模型的独立云测试环境遭到网络入侵；攻击者利用与员工凭据相关的漏洞，获取了已广泛提供的 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本。谷歌安全团队表示，已阻断攻击者对该测试环境的访问，没有发现模型被篡改或存在内部人员参与，客户、用户及训练数据未遭未授权访问，尚未发布的下一代模型也未受到影响。谷歌表示正配合执法部门调查，并指出针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据 BBC 报道，涉事的 Gemini 4 Hydrogen 和 Gemini 4 Carbon 均于 11 月发布，代码并未公开，其中 Carbon 能力更强，二者都侧重代表用户执行自主任务。谷歌所称的独立云测试环境，是用于托管这些模型、与正式服务分离的测试设施；此次事件涉及模型代码副本，谷歌同时表示没有迹象显示用户数据被未授权访问。

**「影响与应对关注点」** 对使用 Gemini 的客户和开发者来说，谷歌表示客户、用户及训练数据均未被未授权访问，也未发现模型被篡改或内部人员参与，因此这次披露没有附带任何需要客户采取的动作。更值得关注的是入口：攻击者据称利用了与员工凭据相关的漏洞进入独立的云测试环境，才拿到两款已广泛提供模型的代码副本；这意味着测试环境凭据与模型代码本身需要和面向客户的生产系统同等级别的隔离与防护。谷歌同时称，针对 AI 公司模型代码的窃取与蒸馏尝试正在持续增多。

**「社区讨论」** 评论中有人指出，谷歌先称员工凭据被用于获取两款广泛提供模型的“代码”，随后又强调未访问“其他模型”，这种措辞让人难以判断失窃范围是推理引擎还是模型本身。另有评论者质疑，在用户数据未受影响的情况下谷歌为何主动公开此事，并把此事与前沿实验室限制访问、开放权重模型被怀疑提取前沿权重的争论联系起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>

</ul>
</details>

**标签**: `#AI model security`, `#Google Gemini`, `#data exfiltration`, `#cybersecurity incident`, `#proprietary code`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR：支持 75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 已在 GitHub 和 Hugging Face 开源 TinyASR 语音识别库，其中包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型大小约 30–38 MiB。该模型可在手机、电脑和浏览器（WebAssembly）上运行，并可免费用于个人项目。Telegram 创始人 Pavel Durov 声称，TinyASR 在 Hugging Face 全类别排名第一，也是这 75 种语言中最好的端侧语音转文字模型；但现有材料未提供独立验证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 在端侧语音识别中，模型体积和内存占用通常决定它能否在手机、桌面或浏览器中离线运行。TinyASR 采用 INT4 量化的 Zipformer 模型来压缩体积：其 GitHub 仓库与 Hugging Face 页面显示，每个模型约 30–38 MiB，覆盖 75 种语言及文字变体，运行时内存占用约 100 MiB。

**「影响」** 对希望在设备端或浏览器内集成多语言语音识别、避免依赖云端推理的开发者而言，TinyASR 提供了一个可选方案；但每个约 30–38 MiB 的模型会增加应用包或浏览器加载体积，并且排名第一这一说法目前仅来自 Telegram 创始人，生产使用前应按目标语言独立评估准确率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open-source models`, `#on-device AI`, `#model quantization`, `#multilingual NLP`

---

<a id="item-tech-news-5"></a>
### [机密虚拟机原位内存转换的状态跟踪与内核、QEMU 待办工作](https://lwn.net/Articles/1113887/) ⭐️ 7.0/10

LWN 报道了 KVM Forum 2026 上连续两场关于机密虚拟机（confidential VM）内存页在私有与共享状态之间原位转换的演讲。报道聚焦于跟踪页状态所需机制，以及 Linux 内核和 QEMU 中仍有待完成的工作。会议中机密计算约占全部演讲的五分之一，但所给材料未披露具体实现细节或交付时间。

rss · LWN.net · 12月29日 14:20

**「背景：guest\_memfd 与私有/共享页转换」** 在机密虚拟机中，guest\_memfd 承载访客内存，并需要区分私有页与共享页；传统上在这两种状态之间切换要先拷贝页面内容。KVM Forum 2026（11 月 12–13 日，温哥华）上的一场演讲把原地转换描述为 guest\_memfd 的最新核心改动：页面的私有/共享状态可以在不拷贝内容、甚至不破坏原有内容的前提下切换，这也为 pKVM 等场景省去来回拷贝（bounce buffer）打开空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kvm-forum.qemu.org/2026/">KVM Forum 2026</a></li>
<li><a href="https://pretalx.com/kvm-forum-2026/talk/XZNHGA/">State of the State: Tracking Memory Conversions in guest ...</a></li>

</ul>
</details>

**标签**: `#confidential computing`, `#virtualization`, `#KVM`, `#QEMU`, `#Linux kernel`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国公布 2027 年设备更新和消费品以旧换新政策：总体延续上一年支持范围](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部印发经国务院同意的通知，部署 2027 年设备更新和消费品以旧换新工作，总体延续 2026 年的支持内容。具体支持范围包括住宅电梯更新和老旧小区加装电梯、新能源乘用车和皮卡换购新购、家庭清洁机器人购置，以及厨房燃气安防和卫生间节水的适老化改造；通知未披露补贴规模和具体标准。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 2026 年版的“两新”政策同样由国家发展改革委、财政部印发，明确了当年的支持范围、补贴标准和工作要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/lianbo/202512/content_7053217.htm">优化支持范围！2026年“两新”政策部署来了__中国政府网</a></li>

</ul>
</details>

**标签**: `#fiscal-policy`, `#consumer-subsidies`, `#equipment-renewal`, `#new-energy-vehicles`, `#robotics`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划部署 9 项发展指标、5 个重点任务和 7 个重大工程，明确建设改造地下管网 77 万公里，并补强综合交通和停车设施、完善供水供热及无障碍适老化设施，强化燃气、排水防涝和道路桥梁的安全韧性。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”规划是指中国从 2026 年开始实施的中长期发展蓝图，因此这份城市基础设施专项规划是在该五年周期启动之际公布的。

**「影响范围」** 据国务院政策例行吹风会数据，我国城市地下管网总长度约 390 万公里，此次 77 万公里建设改造约相当于对现有管网的二成进行更新，涉及市政供水、供热、燃气企业，以及管道建材和施工行业的相应工程，居民层面则对应频繁的道路开挖和管线施工。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202505/20/content_30074160.html">坚持科学决策民主决策依法决策 高质量完成“ 十 五 五 ” 规 划 编制 工 作</a></li>
<li><a href="https://www.gov.cn/lianbo/202606/content_7071450.htm">“十五五”我国将建设改造城市地下管网约77万公里__中国政府网</a></li>

</ul>
</details>

**标签**: `#China policy`, `#Infrastructure`, `#Urban development`, `#15th Five-Year Plan`, `#Construction`

---