---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 32 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [腾讯 HyMath：开源 Hy4 与 Lean 证明器解出 65/140 道开放数学题](#item-tech-news-1) ⭐️ 8.0/10
2. [NSA 拟限制 AI 密码学研究，谷歌、OpenAI、Anthropic 暂停](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [奔驰与劳方达成初步协议：保留德国全部工厂](#item-finance-news-1) ⭐️ 7.0/10
2. [纳斯达克启动每周 5 天 23 小时交易模式](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [腾讯 HyMath：开源 Hy4 与 Lean 证明器解出 65/140 道开放数学题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯 HyMath 研究页面声称，其开源 Hy4 模型与多智能体 Lean 证明系统 HyProver 在 140 道开放数学题中解出 65 道。按页面说法，其中 52 道由 Hy4 单独解出，另外 13 道在接入 HyProver 后完成；这些数字来自厂商，尚未见到独立复现。社区评论补充称 Hy4 为 800B 参数、50B 激活，并称较小的 Hy4-Flash 在 Lean 形式化任务上表现突出，但相关参数与第三方基准成绩均非本页独立验证。对关注开源模型数学推理与 Lean 形式化的研究者而言，这是一项值得跟进的厂商能力声明。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景」** Lean 是一个交互式定理证明器，其形式化证明可以由机器逐条核验，因此既被用作衡量模型数学推理能力的基准，也被多智能体证明系统当作“试错—反馈”的执行环境。腾讯此前已在 Hugging Face 上发布 Hy4 系列的开放权重预览版本，使研究者可以在自托管环境中运行该模型。

**「实际影响」** 对打算把这类系统用于研究的团队来说，部署重点会落在 Lean 工具链、证明检查和搜索预算上，而不是只比较模型参数；Hy4 在 Artificial Analysis 智能指数上为 35，说明该数学成绩不能直接外推为通用推理能力。

**「社区讨论」** 评论区的核心争论是这类结果应归功于模型能力还是 Lean 的试错反馈循环：有评论者认为本质上是可投入的 token 与时间问题，真正的主角是 Lean，而非操作循环的模型。另有人报告在 AutoFormBench 的 74 题子集上，Hy4-Flash 的 Lean 形式化得分为 32%，低于 Astra 6.2 的 74% 和 6.0 的 63%，但高于其列出的多个模型；这些是个人测试结果，未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>
<li><a href="https://artificialanalysis.ai/models/tencent-hy4">Tencent Hy4: Intelligence, Performance &amp; Price Analysis</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#open-source LLMs`, `#Lean theorem proving`, `#multi-agent systems`, `#model benchmarks`

---

<a id="item-tech-news-2"></a>
### [NSA 拟限制 AI 密码学研究，谷歌、OpenAI、Anthropic 暂停](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士报道，美国国家安全局（NSA）正考虑限制 AI 公司的密码学研究，措施包括要求相关研究人员持有安全许可，并让 NSA 优先审阅 AI 破解密码的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究。报道指出，若安全许可要求落地，这将是 1990 年代以来美国最严格的密码技术限制；OpenAI 和 Anthropic 周六回应称，放缓正当研究无法阻止对手取得类似发现。该政策仍处于考虑阶段，报道依据匿名消息源，尚无已确认的正式规则或技术细节。

telegram · zaihuapd · 12月7日 01:24

**「背景」** AI 密码学研究把机器学习用于密码分析与密码设计，相关发现可能直接影响现有加密方案的安全性。路透社的报道称，若 NSA 要求研究人员持有安全许可，这将是美国自 1990 年代以来最严格的密码技术限制；目前该措施仍处于“考虑”阶段，尚无公开的正式政策或技术标准。

**「对研究与市场的影响」** 若安全许可要求落地，参与 AI 密码学研究的门槛将从技术能力变为安全审查，研究人员和高校团队可能被排除在相关发现之外，公开发表也会受 NSA 优先审阅安排影响。眼下谷歌、OpenAI 和 Anthropic 已按要求暂停相关工作；据 investinglive 转述路透社报道，市场对加密被削弱的担忧已令比特币明显下跌。

**「社区讨论」** 评论者将此举与 1990 年代的加密出口管制相提并论，并质疑 NSA 依据何种法律权限限制研究；也有人推测 NSA 可能已掌握或担心 AI 实验室发现主流密码方案的重大弱点。另有评论担心政府与前沿实验室合作会导致权力集中，并认为美国的影响力正在下降。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://investinglive.com/cryptocurrency/nsa-weighs-clearances-for-ai-code-breaking-work-as-three-top-ai-labs-pause-research/">NSA weighs clearances for AI code-breaking work as three top AI ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#NSA`, `#AI research regulation`, `#security`

---

<a id="item-tech-news-3"></a>
### [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

谷歌 DeepMind 已在 GitHub 开源 Formal Papers，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，初始版本覆盖分布在 43 个仓库中的近 2.8 万篇论文。项目将其中 1,109 篇标注为“关键结论被证伪”，但 DeepMind 预计这些标注中存在错误，定理表述也可能偏离原论文，因此该标签不等于原论文结论已被独立推翻。

telegram · zaihuapd · 12月7日 00:19

**「背景：Lean 4 内核检查与 PaperLib」** Lean 4 是一种交互式定理证明器，其内核会逐条检查证明项；只有通过内核检查的证明，才算机器验证成立，而不依赖人工阅读或同行评审。Formal Papers 中的形式化代码并未各自从头写起，而是构建在 PaperLib 之上：PaperLib 是一个共享库，提供可复用的定义、结构和定理，使不同论文的形式化能够复用同一套基础概念（tool-2-1）。这也意味着每条记录所“证明”的是被改写成 Lean 命题后的版本，因此当命题表述偏离原论文时，被否定的对象是这条形式命题，而不一定是论文本身。

**「使用影响」** 对使用这批形式化代码的研究者和开发者来说，这 1,109 条标记应优先作为人工复核与定位形式化偏差的线索，而不能直接当作原论文错误的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#DeepMind`, `#AI for mathematics`, `#open source`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奔驰与劳方达成初步协议：保留德国全部工厂](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部工厂，并向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）；员工每周无偿多工作 2.5 小时且不加薪。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前奔驰管理层曾把关闭两家德国工厂摆上桌面，并在 11 月冻结本土新增投资；员工此次放弃每周 35 小时工作制，以工时让步换取工厂保留。

**标签**: `#Mercedes-Benz`, `#labor agreement`, `#German auto industry`, `#factory investment`, `#working time`

---

<a id="item-finance-news-2"></a>
### [纳斯达克启动每周 5 天 23 小时交易模式](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

据来源消息，纳斯达克于当地时间 2026 年 12 月 6 日启动每周 5 天、每天 23 小时交易模式，其中常规交易时段为北京时间 22:30 至次日 05:00。

telegram · zaihuapd · 12月7日 02:41

**「背景」** “23/5”指每周五个交易日、每天 23 小时可交易；纳斯达克说明，这一扩展安排从 2026 年 12 月 6 日美东时间晚 9 点开始，在原有交易时段之外增加盘前、盘后和隔夜交易，使美股接近连续交易。

**「市场影响」** 纳斯达克延长交易时段意在承接全球投资者对美股的需求；若按报道所述时段实施，将与 A 股交易时间重叠，影响同时关注两市的投资者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>
<li><a href="https://www.sidley.com/en/insights/newsupdates/2026/12/235-trading-begins-december-6-a-reminder-for-nasdaq-and-new-york-stock-exchangelisted-companies">23/5 Trading Begins December 6: A Reminder for Nasdaq- and ...</a></li>
<li><a href="https://www.cnbctv18.com/market/nasdaq-joins-exchanges-in-move-to-round-the-clock-trading-19570619.htm">Nasdaq joins exchanges in move to round-the-clock trading</a></li>

</ul>
</details>

**标签**: `#Nasdaq`, `#extended trading hours`, `#market structure`, `#US equities`, `#A-share linkage`

---