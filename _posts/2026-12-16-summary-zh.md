---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Oxide 技术评审 RFD 讨论 LLM 代码注释与自审](#item-tech-news-1) ⭐️ 8.0/10
2. [GTA Online 启动优化：修复 JSON 解析循环将耗时缩短约 70%](#item-tech-news-2) ⭐️ 8.0/10
3. [shadow-utils 配合 AccountsService 存在本地提权漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [《Principles of Loop Engineering》谈 AI 智能体反馈回路](#item-tech-news-4) ⭐️ 7.0/10
5. [用户演示 GPT-6.3 Astra 视频与 3D 建模能力](#item-tech-news-5) ⭐️ 7.0/10
6. [Ethan Marcotte 批评 Figma AI 功能与产品激励](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 演示 Skydive：语音与实时画面操控电脑](#item-tech-news-7) ⭐️ 7.0/10
8. [开源项目 keytremor 用 MacBook 运动传感器推断按键](#item-tech-news-8) ⭐️ 7.0/10
9. [BPF 补丁集提案统一执行中取消与资源释放](#item-tech-news-9) ⭐️ 7.0/10
10. [英伟达据报暂停对华供应四款 AI 芯片](#item-tech-news-10) ⭐️ 7.0/10
11. [欧盟成员国投票支持特斯拉 TAD 获欧盟型式认证](#item-tech-news-11) ⭐️ 7.0/10
12. [iOS 27.3 被指重现 iCloud 私人中继 IP 泄露漏洞](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [深圳发布电动自行车新规：号牌有效期 5 年，个人违规改装最高罚 5000 元](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Oxide 技术评审 RFD 讨论 LLM 代码注释与自审](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 8.0/10

Oxide 的 RFD 0801 讨论代码评审实践，其中第 4.2 节专门批评由 LLM 撰写代码注释：作者认为，写说明文字是自审的第一步，交给模型会剥夺这一过程，而且模型文风有明显痕迹，反而让他人更难评审。评论者 bcantrill 表示，该 RFD 源于 Oxide 内部观察到的实际张力，并希望了解其他组织是否有类似写作。Hacker News 讨论中，有从业者分享了用 AI 预审 PR 并按风险决定是否追加人工审查的做法。

hackernews · steveklabnik · 12月14日 19:25 · [社区讨论](https://news.ycombinator.com/item?id=50895419)

**「背景」** 在 Oxide，RFD（Request for Discussion）既用于讨论尚未成型的想法，也作为较成熟方案的长期记录；RFD 801 就是一份公开的工程流程文档，专门讨论技术审查实践。参与讨论的 Oxide 工程师称，这份文件源于公司内部围绕审查责任的真实分歧，评论中也提到，已有其他团队尝试用 AI 审查结果来决定是否升级为人工复核。

**「影响」** 对采用 AI 辅助评审的团队而言，这份 RFD 指出了一个具体取舍：把代码注释交给 LLM 不只是省事，还会削弱作者通过写作完成的自查，并增加审阅者识别机器文风的负担。对关键模块和设计说明，保留作者亲自撰写与人工审查因此仍有明确依据。

**「社区讨论」** 评论者 Manuel\_D 表示，其公司用 Greptile 评审 PR，评分为 5/5 时可不要求人工审，但关键模块仍受 CODEOWNERS 限制而必须人工审；评论者 f3408fh 则称，其公司用 Claude 评估 PR 风险，开发环境从不强制额外人工审，生产环境则视风险而定。还有评论认为，人工审查正上移到接口和抽象层，类似很少有人直接阅读编译后的机器码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/">RFD | Oxide</a></li>

</ul>
</details>

**标签**: `#code review`, `#AI-assisted development`, `#software engineering process`, `#LLM comments`, `#engineering culture`

---

<a id="item-tech-news-2"></a>
### [GTA Online 启动优化：修复 JSON 解析循环将耗时缩短约 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 8.0/10

这篇写于 2021 年的技术文章记录了作者对 GTA Online 启动过程的逆向分析和性能排查。文章称，启动时一个约 10MB 的 JSON 解析循环中，嵌套循环反复计算字符串长度，形成平方级开销，是数分钟加载等待的关键原因。修复后，作者报告加载时间缩短约 70%；分析摘要称，该修复后来被 Rockstar 采纳。

hackernews · ohy · 12月14日 18:00 · [社区讨论](https://news.ycombinator.com/item?id=50893962)

**「背景」** GTA Online 自 2013 年上线以来，PC 版进入线上模式的加载时间长达数分钟，玩家长期抱怨，而 Rockstar 虽多次表示改进了匹配，问题多年未解；作者 T0ST 在 2021 年发文前也提到，一项玩家投票显示逾 80% 的人受此困扰，高端游戏 PC 的线上模式加载仍需约两分钟。此前公开讨论多把原因归结为 P2P 网络架构或“游戏太复杂”，缺少针对启动代码的性能剖析，这促使 T0ST 自行用任务管理器等工具排查瓶颈。

**「影响」** 对维护大型客户端启动流程的开发者，该案例提供了可操作的排查路径：先按启动阶段剖析耗时，再检查解析循环是否重复执行 strlen 等线性操作，从而把隐蔽的平方级退化定位到具体代码路径。

**「社区讨论」** 有评论者举出《Guilty Gear Strive》首发时类似的启动耗时案例，称有人发现其连接服务器时连续发出约 127 个 HTTP 请求，并自行编写工具进行排查。另一位评论者把这类逐步累积的性能退化称为“青蛙煮水”，认为它尤其隐蔽，需要组织层面主动防范。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/">How I cut GTA Online loading times by 70% &quot;How I cut GTA Online loading times by 70%&quot; - GTAForums Gamer Finds Way To Cut GTA Online Loading Times By 70% - GameByte How I cut GTA Online loading times by 70% : r/gtaonline - Reddit GTA Online Player Cuts Load Times By 70%, Asks Rockstar For ... GTA Online Modder Says Rockstar Could Fix Loading Times ... - IGN</a></li>
<li><a href="https://gtaforums.com/topic/969261-how-i-cut-gta-online-loading-times-by-70/">&quot;How I cut GTA Online loading times by 70%&quot; - GTAForums</a></li>

</ul>
</details>

**标签**: `#performance-optimization`, `#reverse-engineering`, `#game-development`, `#code-profiling`, `#json-parsing`

---

<a id="item-tech-news-3"></a>
### [shadow-utils 配合 AccountsService 存在本地提权漏洞](https://lwn.net/Articles/1114185/) ⭐️ 8.0/10

Alejandro Colomar 公开披露了 shadow-utils 与 AccountsService D-Bus 服务配合使用时存在的本地权限提升（LPE）漏洞，并同时在八条分支上发布了修复版本：4.20.5、4.19.5、4.18.1、4.17.5、4.16.1、4.15.4、4.14.9 和 4.13.1。公告称该漏洞对应的代码路径已存在数十年，因此可假定所用 shadow-utils 版本均受影响。维护者建议使用 AccountsService 的系统立即升级，未使用的系统也应尽快升级；公告本身未说明具体利用机制或漏洞编号。

rss · LWN.net · 12月15日 14:56

**「背景」** shadow-utils 是 Linux 上管理用户与组账户的核心工具集，而 AccountsService 是通过 D-Bus 向非特权程序提供账户信息查询与变更的服务，两者在多数桌面发行版中常同时存在。公告作者 Alejandro Colomar 表示，引发此次本地提权的缺陷已存在数十年，因此几乎可以假定现有 shadow-utils 版本都受影响，并据此发布了多个分支的修复版本。

**「影响与应对」** 使用 AccountsService 的系统管理员应立即按所处分支升级到对应修复版本（4.20.5、4.19.5、4.18.1、4.17.5、4.16.1、4.15.4、4.14.9 或 4.13.1），因为修复分布在八个不同的稳定分支上，单一版本号并不覆盖所有安装。未使用 AccountsService 的部署风险较低，但仍需按公告建议评估升级，原因是该缺陷代码路径已存在数十年，公告假定现有版本均受影响。

<details><summary>参考链接</summary>
<ul>
<li>Shadow-utils local privilege escalation via AccountsService patched in eight stable branches</li>
<li>Local privilege escalation via AccountsService and shadow-utils [LWN.net]</li>
<li>Local privilege escalation via AccountsService and shadow-utils - Linux News</li>

</ul>
</details>

**标签**: `#security`, `#vulnerabilities`, `#linux`, `#privilege-escalation`, `#shadow-utils`

---

<a id="item-tech-news-4"></a>
### [《Principles of Loop Engineering》谈 AI 智能体反馈回路](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

《Principles of Loop Engineering》是一篇评论文章，把使用 AI 智能体进行软件开发框定为反馈回路工程，并围绕这一思路提出实践原则。它讨论的是开发方法和智能体运行框架，而不是发布新工具、版本或独立实测结果。该文在 Hacker News 引发 199 条评论，讨论集中在测试驱动开发、形式化验证作为 AI 代码保障手段，以及复杂智能体框架是否仍有必要。

hackernews · goatley · 12月15日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50903585)

**「背景」** 测试驱动开发和自动化测试长期被用来约束软件行为、防止回归，是开发者熟悉的反馈手段。当 AI 编码代理需要自主完成多步任务时，实践者开始讨论如何用测试、形式化验证和代理运行框架构成“行动—评估—修正”的循环，这篇文章即在这样的背景下提出所谓 loop engineering 的原则。

**「社区讨论」** 评论者 Geof25 认为测试驱动开发只是反馈驱动开发的第一步，有助于防止回归并锚定软件行为；zumtrotz 则提出用最弱前置条件演算和 Hoare 逻辑等形式化方法，为孤立运行的 AI 生成代码提供后备保障。关于智能体框架，jrflo 根据自身经验称，过去为让智能体长时间运行而搭建的复杂框架大多已可由详细指令替代，前沿模型本身更擅长长时程任务；bearinmind 则表示，即便有测试经验，自己仍需大幅调整与智能体协作的流程，且仍不满意。

**标签**: `#AI agents`, `#software engineering`, `#feedback loops`, `#test-driven development`, `#LLM tooling`

---

<a id="item-tech-news-5"></a>
### [用户演示 GPT-6.3 Astra 视频与 3D 建模能力](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 7.0/10

一份被广泛讨论的报告称，GPT-6.3 Astra 在视频创作和 3D 建模上较此前模型有明显提升。评论者报告了具体使用体验：有人称其二战工业 3D 设计质量已明显超过此前领先的 Claude Opus 5.5，完成同等工作的 token 消耗约为每月 200 美元套餐额度的 20%–30%，而此前需用掉整周额度。相关说法主要来自演示和个体体验，尚无独立基准验证。

hackernews · bigwheels · 12月15日 00:41 · [社区讨论](https://news.ycombinator.com/item?id=50899404)

**「背景」** GPT‑6.3 Astra 是 OpenAI 新发布的模型，官方介绍强调其编码能力、原生音频与视频理解，以及面向长时间运行任务的新 Persistent Mode（持久模式）。据 OpenAI 开发者社区和第三方介绍，该模式可通过 ChatGPT 桌面端和 Codex 中的无穷（∞）开关启用，或设置最长 24 小时的截止时间；社区讨论中关于视频与 3D 建模的演示，也主要围绕这一模式展开。

**「影响」** 对正在评估视频或 3D 建模工作流的团队而言，这些演示和成本个案提供了值得复现的测试方向；但在迁移前应自行核对生成质量、错误率和实际 token 消耗，因为现有证据并非受控评测。

**「社区讨论」** 有评论者展示了自己的对比基准：让模型设计车祸模拟引擎、渲染和物理效果并加入糖浆，称此前 Fable 5.2 已让其认为基准饱和，而 Astra 6.3 表现明显更强，并给出 Astra 6.2 的参照。另一条评论则指出，据称由 Astra 用 3 小时生成的场景仍有人类一眼可见的错误、部分区域明显变慢；也有人注意到它生成六张图后编写 C++ 动画引擎，认为这体现了代码变便宜后的新工作方式。

<details><summary>参考链接</summary>
<ul>
<li>Introducing GPT‑6.3 Astra with Stronger coding, native audio and video understanding, and persistent mode - Announcements - OpenAI Developer Community</li>
<li>How to Make 3D Models with GPT-6.3 Astra and Tripo</li>

</ul>
</details>

**标签**: `#AI models`, `#3D modeling`, `#video generation`, `#LLM evaluation`, `#cost efficiency`

---

<a id="item-tech-news-6"></a>
### [Ethan Marcotte 批评 Figma AI 功能与产品激励](https://ethanmarcotte.com/wrote/no-home/) ⭐️ 7.0/10

Ethan Marcotte 发表文章，批评 Figma 的一项 AI 功能是不受欢迎、可能带有监控倾向的产品设计，并将其归因于团队在指标与优先级上的组织激励。这是对产品决策过程的评论，而非对 Figma 数据实践的技术审计；有评论者补充称，演示中的功能带有蓝色麦克风图标，但该细节来自社区描述。对设计师和产品团队而言，争点在于：当用户没有主动请求某项 AI 能力时，团队应如何证明其必要性以及对用户数据的正当处理。

hackernews · mikhael · 12月14日 18:15 · [社区讨论](https://news.ycombinator.com/item?id=50894248)

**「被点名的功能是什么」** Marcotte 的原文刻意不点名具体应用，只描述了界面细节：蓝色麦克风图标配一个灰色向上箭头，下方列出“Create variants”“Make an alternate color scheme”“Define a component”和灰显的“More options”。评论区中 antiloper 指出这就是 Figma，并说明该面板可通过画框右上角的“AI 星形”按钮在画布上触发，同时附上了演示视频。

**「对使用者的影响」** 对于在 Figma 中处理客户或敏感项目的设计师和团队，这篇文章及讨论凸显的实际问题是：带麦克风的 AI 入口被嵌入画布界面——评论者演示称，除画布本身外，点击画布帧右上角的通用 AI 图标也会弹出相关控件。团队在采用前应确认该语音功能是否默认启用、输入数据会被如何处理，以及工作区是否有可关闭该功能的组织级设置；争议的核心正是这类功能在缺少明确同意的情况下被推向用户。

**「社区讨论」** 有评论认为，这反映了产品管理职业化后以互动、增长和留存指标为先的激励错位；另有评论强调，每一项功能都体现组织的优先级，并追问内部是否曾有人对这类设计提出异议。也有人以 iOS 音乐默认开启新功能为例，说明用户对未被请求的改动会产生被冒犯感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethanmarcotte.com/wrote/no-home/">No home . — Ethan Marcotte</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#privacy`, `#product design`, `#Figma`, `#software industry`

---

<a id="item-tech-news-7"></a>
### [OpenAI 演示 Skydive：语音与实时画面操控电脑](https://openai.com/index/meet-skydive/) ⭐️ 7.0/10

OpenAI 公开展示了名为 Skydive 的演示，呈现用户通过语音与持续观看桌面画面的模型协作、以免手方式操作电脑的交互方式。据评论中引述的说明，Skydive 会在操作执行期间持续发送整个桌面的实时视频，并把用户语音作为音频 token 流直接送入模型；应用中的图像、视频和音频不会被存储或保留。现有材料主要是演示和宣传内容，未给出可用范围、性能指标或独立验证结果，因此应将其视为展示中的能力，而非已确认可用的产品。

hackernews · amima · 12月14日 19:02 · [社区讨论](https://news.ycombinator.com/item?id=50895017)

**「背景」** Skydive 把 ChatGPT 的桌面能力从对话延伸到直接操作屏幕：据 OpenAI 介绍，用户只需说话即可完成电脑上的任务，Skydive 一边接收语音输入，一边持续观察屏幕并代为执行操作。TechRadar 报道称，该产品是在一场约半小时的直播中由 Altman 开场、开发者实际演示的，定位为最终常驻桌面、监听语音并代为操作的语音应用，而非仅限 Mac 的语音控制；另有报道称其演示了每分钟 300 次点击的速度和一套实时 AI 安全系统。

**「隐私与权限边界」** 由于 Skydive 会持续把整个桌面画面和语音送入模型，用户和组织在启用前需要先界定屏幕上可以暴露什么：有评论者担心密码和信用卡信息被实时上传。OpenAI 表示不会保留 Skydive 应用中的视频或音频，也不会用这些数据训练模型；但据 VentureBeat 报道，发布博客同时提醒可能保留其他数据。该功能目前可跨 Mac 应用操作，因此这些应用之间的访问权限边界也需要事先约定。

**「社区讨论」** Hacker News 评论者对语音优先操作的实用性和心理负担持保留态度：有人认为键盘鼠标更精确，演示也省略了创作过程中的犹豫与试错；还有人表示对着 AI 说话会产生“表演焦虑”，并担心思考被迫转为语言形式。另有评论以 Skydive 连续发送桌面实时画面和音频流为由，明确拒绝将密码、支付信息等敏感数据交给该服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techradar.com/ai-platforms-assistants/openais-skydive-is-so-much-more-than-voice-control-for-your-mac-and-its-demo-nearly-brought-me-to-tears">OpenAI ’s Skydive is so much more than voice control for... | TechRadar</a></li>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://ciomonitor.com/articles/video-editing-by-voice-alone-skydive-puts-chatgpt-on-the-desktop">OpenAI Skydive : Voice -Controlled Computer Use — CIO Monitor</a></li>
<li>Skydive | Hacker News</li>
<li>OpenAI unveils Skydive, a persistent audio-visual agent that controls your entire computer by voice in near realtime | VentureBeat</li>
<li>OpenAI Skydive Speeds Desktop Automation but Raises Privacy and Access Concerns | Welcome.AI</li>

</ul>
</details>

**标签**: `#OpenAI`, `#voice interfaces`, `#human-computer interaction`, `#AI assistants`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [开源项目 keytremor 用 MacBook 运动传感器推断按键](https://github.com/ds-kimi/keytremor) ⭐️ 7.0/10

开源项目 keytremor 展示了如何利用 MacBook 内置运动传感器的数据推断用户输入的按键，相关隐私与安全风险随之受到关注。该项目将这一硬件侧信道演示公开，面向关注 macOS 安全、传感器权限和输入隐私的研究者与用户。现有材料尚未说明按键识别准确率、适用机型范围或实际攻击条件，因此还不能据此判断其广泛影响。

hackernews · daRealDodo · 12月14日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=50896804)

**「背景」** MacBook 内置的加速度计和陀螺仪可感知机身运动，而敲击键盘会在机身中产生细微振动，这构成了从运动传感器数据推断按键的物理前提。

**「安全影响」** 对 MacBook 用户而言，这类攻击能否实际发生，取决于应用程序能否取得原始运动传感器数据：相关研究指出，macOS 通过 TCC 管理摄像头和麦克风访问，却没有向第三方应用提供受支持的 API 来读取机身加速度计或陀螺仪的原始数据（tool-3-2）。因此，系统不会像调用麦克风或摄像头那样弹出传感器权限提示，防护重点也随之转向是否安装并信任相应程序；不过，该演示并未提供准确率或大范围可利用性的证据。

**「社区讨论」** 有评论者质疑为何应用访问此类传感器不需要用户授权，并指出移动浏览器通常默认开启运动传感器且不弹出提示，这使其可能被用于按键记录、粗略定位或指纹识别。另有评论认为麦克风是更直接的替代途径，提到早期的 acoustic-keylogger 项目，并设想先隔离并聚类单个按键声、再破解替换密码。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - ds-kimi/keytremor: Your MacBook can feel what you type: reads keystrokes from the built-in motion sensor (accelerometer + gyroscope). A browser game, the full evaluation, and defenses. · GitHub</li>
<li><a href="https://arxiv.org/html/2609.21569">Et Tu, MacBook? Unprivileged Keystroke Inference andContext...</a></li>

</ul>
</details>

**标签**: `#hardware side-channel`, `#macOS security`, `#motion sensors`, `#keystroke inference`, `#privacy`

---

<a id="item-tech-news-9"></a>
### [BPF 补丁集提案统一执行中取消与资源释放](https://lwn.net/Articles/1112695/) ⭐️ 7.0/10

Kumar Kartikeya Dwivedi 提交了一组 BPF 补丁，提议为内核中的 BPF 程序提供统一的执行中取消机制，并在取消时自动释放程序持有的资源。此前，循环运行过久、递归函数占用过多栈或显式调用 bpf\_throw\(\) 等异常退出情形分别采用不同方式实现。该补丁集目前仍是提案而非已合并功能，并拟对 BPF 程序的加载施加新的安全限制。

rss · LWN.net · 12月15日 14:50

**「背景」** BPF 程序此前已经可能因运行过久的循环、消耗过多栈的递归或显式调用 bpf\_throw\(\) 而异常退出，但这些情况分别采用了不同的实现方式。理解这项补丁的关键在于，它试图把这些分散的中止路径统一起来，并在此基础上处理程序所持资源的释放。

**「影响」** 若该机制被采纳，内核有望在比当前更多的情况下取消 BPF 程序，并由取消路径自动清理其资源；但补丁集同时拟对 BPF 程序的加载施加新的安全限制，因此相关程序在加载阶段将面临额外约束。

**标签**: `#BPF`, `#Linux kernel`, `#resource management`, `#kernel security`, `#patch sets`

---

<a id="item-tech-news-10"></a>
### [英伟达据报暂停对华供应四款 AI 芯片](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 7.0/10

路透社援引两名知情人士称，英伟达已通知中国客户，暂停供应 L20、RTX Pro 5000、RTX Pro 6000D 等四款符合美国出口管制规定的 AI 芯片。知情人士还称，英伟达取消了原定于 12 月小批量交付 RTX Pro 5500 的计划。报道指出，目前尚不清楚此次暂停发货的原因和期限。

telegram · zaihuapd · 12月15日 06:31

**「出口管制背景」** 美国出口管制对输华 AI 芯片设有性能门槛，芯片厂商需提供符合这些门槛的型号，才能继续向中国客户销售。L20 与 RTX Pro 系列属于此类合规产品，因此此次暂停涉及的是原本可用于对华供货的型号。

**「客户影响」** 中国内地客户原计划采购的这些符合美国出口管制的芯片将暂时无法交付，其中包含 L20、RTX Pro 5000 和 RTX Pro 6000D。有报道称，字节跳动等客户的数十亿美元订单可能因此受阻；由于暂停原因和期限都未公布，采购方短期内也难以安排替代供应或调整部署计划。

<details><summary>参考链接</summary>
<ul>
<li>EXCLUSIVE: Nvidia halts China shipments of several AI chips that meet US export rules, sources say | Reuters</li>
<li>Nvidia Stops China Shipments of L20 and RTX Pro Chips — Chip Dispatch</li>
<li>Nvidia Hits the Brakes on China Sales! Chipmaker Said to Suspend Shipments of Four Compliant AI Chips, Putting Billions in Orders from ByteDance and Others in Jeopardy — BigGo Finance</li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#US export controls`, `#China`, `#semiconductor supply chain`

---

<a id="item-tech-news-11"></a>
### [欧盟成员国投票支持特斯拉 TAD 获欧盟型式认证](https://x.com/teslaeurope/status/2132784551839637855) ⭐️ 7.0/10

12 月 15 日，欧盟成员国在欧盟机动车辆技术委员会会议上投票通过提案，授权荷兰向特斯拉 TAD 辅助驾驶系统授予欧盟型式认证。TAD 是特斯拉原 FSD 监督版在欧洲的更名版本。特斯拉表示，将在欧盟委员会正式公布审批决定后启动推广，但具体生效时间、覆盖国家及各功能的使用条件尚未公布。

telegram · zaihuapd · 12月15日 12:56

**「前置背景：荷兰此前的临时认证」** 欧盟型式认证通常由成员国的批准机构签发并在全联盟生效，本案的签发机构是荷兰车辆管理局（RDW）。RDW 在 2026 年 4 月 10 日的说明中曾表示，当时对特斯拉辅助驾驶系统的认证仅适用于荷兰，之后才可能获准进入整个欧盟；这为本次成员国授权荷兰授予欧盟范围认证提供了前置基础。

**「实际影响」** 该投票为特斯拉通过荷兰取得欧盟型式认证扫清了一步，但并不等于相关功能已在欧洲上线；实际推广仍取决于欧盟委员会的正式公布，而且不同国家或功能可能受到尚未说明的条件限制。

<details><summary>参考链接</summary>
<ul>
<li>RDW explanation of European type approval Tesla with provisional validity in the Netherlands | RDW</li>

</ul>
</details>

**标签**: `#Tesla`, `#EU type approval`, `#driver assistance`, `#autonomous driving regulation`, `#FSD`

---

<a id="item-tech-news-12"></a>
### [iOS 27.3 被指重现 iCloud 私人中继 IP 泄露漏洞](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 报告称，iOS 27.3 使此前修复过的 iCloud 私人中继漏洞重现：WebTransport 可绕过中继直接建立连接，并泄露用户 IP 地址。苹果此次改动原本是让 WebTransport 遵循代理配置，在没有兼容代理服务器时连接应失败而非绕过代理，但同一改动也绕开了私人中继。Mysk 推测，部分原始修复提交未进入处理代理改动的同一分支；该消息来自二手摘要，尚无苹果官方确认或修复时间表。

telegram · zaihuapd · 12月15日 13:39

**「背景」** iCloud 私人中继会通过苹果和第三方中继转发 Safari 流量，以隐藏用户的真实 IP 地址。此次问题涉及 WebKit 中 WebTransport 连接是否遵循代理配置；Mysk 称，这类绕过中继的漏洞此前已被修复，但在 iOS 27.3 中复发，苹果尚未确认该报告。

**「影响」** 对已启用 iCloud 私人中继的 iOS 27.3 用户，使用 WebTransport 的应用或网站可能直接看到其源 IP，使私人中继隐藏网络地址的保护失效；在苹果确认并修复前，该版本应被视为存在这一回退风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.switchingtomac.com/ios-27-3-icloud-private-relay-ip-leak/">iOS 27.3 reportedly reintroduces an iCloud Private Relay IP ...</a></li>

</ul>
</details>

**标签**: `#iCloud Private Relay`, `#iOS 27.3`, `#Privacy`, `#Network Security`, `#WebTransport`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [深圳发布电动自行车新规：号牌有效期 5 年，个人违规改装最高罚 5000 元](https://www.sz.gov.cn/cn/xxgk/zfxxgj/zcfg/content/post_13112454.html) ⭐️ 7.0/10

12 月 15 日，深圳市政府公布《深圳市电动自行车管理规定》（市政府令第 373 号），自 2027 年 1 月 15 日起施行，电动自行车号牌有效期为 5 年，个人非法加装、改装车辆处 500 元至 5000 元罚款。号牌 5 年有效期不等于车辆强制报废，存量车辆号牌起算时间、总量调控和累积记分制度的实施细则仍有待公布。

telegram · zaihuapd · 12月15日 11:21

**「背景」** 该规定以深圳市政府令（第 373 号）形式发布，属于地方政府规章，共 59 条。新规明确号牌有效期 5 年并不等于车辆满 5 年强制报废，存量车辆号牌有效期的具体起算时间、总量调控及累积记分制度的实施细则仍有待公布。

**「影响」** 电动自行车销售与维修改装门店若情节严重，最高可被罚款 10 万元；住宅小区、园区、医疗机构等车辆密集场所需依法设置停车区域和充换电设施，可能增加相应管理成本。

**标签**: `#electric bicycles`, `#Shenzhen regulation`, `#traffic enforcement`, `#fines and penalties`, `#charging infrastructure`

---