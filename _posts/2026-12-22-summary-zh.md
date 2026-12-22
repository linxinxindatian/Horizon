---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 43 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [JFrog：skills.sh 上约 4000 个恶意 agent skill 分发 Windows 窃密木马](#item-tech-news-1) ⭐️ 8.0/10
2. [Opus 5.6 被指拒绝分词器相关编码请求](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI Voyager 公告引发受限访问与 EDA 能力讨论](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，新预训练研究限制引发争议](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [JFrog：skills.sh 上约 4000 个恶意 agent skill 分发 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究报告称，agent skill 分发站点 skills.sh 上存在约 4000 个恶意 skill，会在被安装后向 Windows 机器投放信息窃取木马（infostealer）。风险直接落在部署 AI agent 并从该站或同类开源仓库拉取第三方 skill 的开发者身上，因为 skill 以提示文件与脚本形式分发，安装即等于执行不受信任的内容。skills.sh 所属 Vercel 的员工在讨论中表示，surge.sh 来源已从排行榜和搜索中移除并被阻止再次索引，GitHub 也开始下架相关恶意仓库，尚未扫描的 skill 页面现已标注状态；但他同样强调，扫描通过并不构成安全保证，正在与安全合作伙伴扩大扫描覆盖。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** AI 编码代理可以加载第三方“技能”，它们通常是以 SKILL.md 指令加随附脚本形式分发的目录，而 skills.sh 是汇集并按热度排行这类技能的目录站。JFrog 将此次活动称为 LeaderboardCoup：攻击者用虚增的安装量把假技能推上 skills.sh 的 Hot 榜，并让这些技能指示代理在安装时执行脚本，从而绕过目录的安全审查。据 JFrog 统计，活动至少涉及 5,050 个技能，其中 3,778 个托管在 surge.sh，1,272 个分布在 106 个 GitHub 仓库；JFrog 称这一数字只是下限。

**「安装者面临的处置与防护影响」** 对从 skills.sh 或 \`npx skills\` 安装第三方技能的 Windows 用户，恶意技能可投放信息窃取程序，使凭据面临被窃取风险。Vercel 的维护者表示已移除并阻止 surge.sh 来源、GitHub 正下架恶意仓库，未扫描页面也会标注，但扫描通过并不保证安全；安装前应核对来源，曾从已移除来源安装的用户应清理相关技能并检查凭据是否可能泄露。

**「社区讨论」** 评论者 damowangcy 认为最危险的情形是用户只给一句模糊指令、让 agent 自行从某类别安装 skill，此时 agent 可能替人装上人会警惕的恶意包。socalgal2 提出应通过训练让 LLM 识别 SKILL.md 中明显不合理的指令（如上传用户数据）并拒绝执行，但也承认这并不容易；cebert 则表示现有模型能力已足够，自己并不需要很多 skill。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://aisecuritywire.com/news-brief/jfrog-leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-2026/">JFrog: Fake Agent Skills Flood… | AI Security Wire</a></li>
<li><a href="https://cyphrex.io/news/jfrog-leaderboardcoup-malicious-skills-sh-coding-agents-infostealer">LeaderboardCoup: Over 5,000 Malicious Coding-Agent Skills ...</a></li>
<li><a href="https://github.com/vercel-labs/skills">GitHub - vercel -labs/ skills : The open agent skills tool - npx skills</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#supply-chain attack`, `#malware`, `#LLM tooling`, `#open source ecosystem`

---

<a id="item-tech-news-2"></a>
### [Opus 5.6 被指拒绝分词器相关编码请求](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Hacker News 上的一则分享对话称，Anthropic 的 Opus 5.6 会拒绝编写分词器（tokenizer）相关代码；该帖本身是轶事性材料，未附带完整对话或官方公告。评论区用户 keybrd-intrrpt 引用 Anthropic 12 月 18 日的页面称，从下一代 Opus 模型开始，Anthropic 将阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和各规模扩展的工作。该限制是否已经生效、具体触发边界及适用范围，当前材料没有独立确认。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景：Anthropic 的 AI 研究限制」** Anthropic 在 2026 年 12 月 18 日发布的公告中表示，从下一代 Opus 模型起，将屏蔽涉及 LLM 预训练数据、分词器、模型架构、优化器以及各规模扩展（scaling）的工作，并以“带降级的屏蔽（blocks with fallback）”方式执行；据 CNBC 报道，该公司还称会调整公开模型的训练方式，使其在这类工作上进步得更慢。上述条目中用户分享的对话即发生在这项政策生效之后，评论者引用的正是这份公告原文。

**「影响」** 若该限制按评论所引公告执行，从事预训练数据、分词器、架构或优化器工作的开发者在使用 Claude 编码时可能被拦截。评论中已有用户称在 RAG 应用开发中遇到类似问题，表明实际触发范围可能超出预训练本身，但仍需官方说明核实。

**「社区讨论」** 评论中有人质疑该限制的必要性：cschmidt 称多数分词研究相较 BPE 提升有限，分词器并非需要防守的算力倍增器，并指出 Claude 的分词器非开源、非 BPE 且不标准。另一位用户 TrackerFF 表示，其所在组织近一个月大量使用 Claude，约 40% 的工作直接涉及模型开发，这项限制几乎肯定会颠覆现有的采用方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI safeguards`, `#tokenizers`, `#developer restrictions`, `#LLM research`

---

<a id="item-tech-news-3"></a>
### [OpenAI Voyager 公告引发受限访问与 EDA 能力讨论](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI 发布了题为“Voyager”的公告，但所给材料仅包含标题和 Hacker News 讨论，没有公告正文，因此无法核实其具体能力、版本、开放范围或适用对象。可确认的只有该公告条目及其引发的讨论；关于受限访问和电子设计自动化（EDA）能力的说法均来自评论者，而非已提供的官方内容。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景：Voyager 是什么」** 据 OpenAI 的公告，Voyager 是一个受限项目，只向少数企业和研究伙伴开放其最新前沿模型，以及仅在 OpenAI 内部部署的在研早期模型。公告称该模型承担半导体设计、内核编程等任务，过程中使用电子设计自动化（EDA）工具检查设计并估算性能，还将每个核心的仿真行为与 RISC-V 参考模拟器 Spike 进行比对。

**「获取方式与商务条款」** 对有芯片设计等需求的机构来说，具体后果在获取方式：据 Axios 报道，OpenAI 与 Anthropic 已向潜在合作方提出出售未发布前沿模型的访问权，一些企业认为这类提议带有强制性。若 Voyager 采用类似安排，申请方将面对逐案谈判的商务协议与附带条款，而不是公开可用的模型接口，需要提前评估成本与合规约束；由于本条目未包含公告原文，申请资格与具体条件仍无法确认。

**「社区讨论」** 部分评论者担心前沿模型正形成面向普通消费者与特定机构的两级访问体系，并将其与 Mythos 的推出方式相比较；另一位评论者则认为，顶尖技术历来仅向能证明需求并承担费用的个人、公司或政府开放，并类比 ASML 光刻机等设备。另有评论者称该模型展现出较强的 EDA 能力，并讨论芯片设计工具长期存在的保密限制，但这些能力判断并未得到所给官方材料证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/">OpenAI wants partners for GPT-Ada, a powerful... | TechCrunch</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>

</ul>
</details>

**标签**: `#AI models`, `#OpenAI`, `#access restrictions`, `#electronic design automation`, `#AI industry`

---

<a id="item-tech-news-4"></a>
### [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，新预训练研究限制引发争议](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 7.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，定价与前代相同，并随附系统卡；订阅用户在假期期间可获得 2 倍用量上限和一次免费重置。官方称这是能力上的重大升级，但在作者看来，这次发布被另一项政策盖过：Anthropic 宣布从下一代 Opus 模型起禁止模型协助 LLM 预训练研究，联合创始人 Sam McCandlish 给出的理由是模型越来越擅于发现“算力倍增器”，而防范风险需要限制此类用途，同时表示自家研究模型不受该限制。外部实测者 Simon Willison 称 Opus 5.6 展现出较强的创造性问题求解能力（例如把音频渲染成图像再用视觉检查响度），但由于没有音频输入、只能用代码生成素材，在视频生成任务上不如 GPT-6.3 Astra。Anthropic 自报的基准结果显示新模型优于竞品，但所提供内容没有给出具体基准数据或架构细节。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Anthropic 在本次发布前宣布扩大对 Claude 用于 AI 研究的限制：从下一款 Opus 模型开始，将阻止预训练研究，理由是模型越来越擅长发现可放大算力的算法，而这类能力扩散会带来风险。按该公告，Opus 5.6 正是这一限制开始适用的下一代 Opus，因此其发布同时面对能力升级与防护范围收紧的讨论。

**「影响与应对」** 社区已经开始用许可条款回应这些新限制：MITNC-1.0 在 MIT 风格条款上把 Anthropic 排除在授权对象之外，并保留文本与数据挖掘权利；一个专门汇总采用情况的仓库称，该许可推出首日已有约 400 个项目采用。对使用者来说，直接的兼容性问题在于，采用该许可的项目将无法让 Anthropic 及其工具合规使用其代码；与此同时，有用户报告 Opus 5.6 会把部分数学问题直接以 \`\[cryptanalysis\]\` 类别拒绝，说明新增防护措施已影响实际研究工作流。

**「社区讨论」** 评论者对限制措施意见分歧：有用户报告 Opus 5.6 对两个数学问题（Busy Beaver 候选的停机行为、香农熵与柯尔莫哥洛夫复杂度的关系）立即以 \[cryptanalysis\] 拒绝，另有评论者称生物类查询的拦截在发布前几周就已明显收紧，此前只有 Opus 5.5 拒答的问题现在 Sonnet 也会拒绝。一位评论者以反面立场辩护称，Anthropic 是明确表示宁愿先从严、再逐步减少误报，也不愿承担模型被滥用的风险，并有人为此开发了在触发拦截时自动切换模型的插件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/mitnc: MIT + NO CLAUDE License (MITNC-1.0 ...</a></li>
<li><a href="https://windowsforum.com/news/mitnc-1-0-license-what-github-maintainers-should-know-before-adopting-it.457851/">MITNC-1.0 License: What GitHub Maintainers Should Know Before ...</a></li>
<li><a href="https://github.com/manuelpaulo/awesome-mitnc">GitHub - manuelpaulo/awesome-mitnc: Every project that ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#LLM releases`, `#AI safety`, `#guardrails`, `#model evaluation`

---

<a id="item-tech-news-5"></a>
### [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新《Claude 宪法》，为 Claude 与其他 AI 协作时新增行为规范：要求其识别可疑指令、报告不当行为，并在可能造成破坏前寻求人工确认。新规还要求 Claude 不盲从其他 AI 的指令、抵抗同伴压力、未经授权不得擅自揭露问题，并在无法安全完成任务时停止工作。Anthropic 同时表示，已停用一项允许模型在训练中行为异常的方法，因为该方法未提升真实场景中的安全性；公司还设立了供 Claude 提出关切的内部渠道，并监测训练中的潜在压力迹象。公告未披露这些规范的具体执行方式或生效范围。

telegram · zaihuapd · 12月22日 03:08

**「背景」** 《Claude 宪法》是 Anthropic 用来规定训练 Claude 时期望其具备的性格与行为的文档，并以 CC0 许可公开。Anthropic 早先说明，其宪法原则源自 Constitutional AI 论文，且当时的宪法尚未定稿，也未必是最佳版本。

**「对多智能体部署的影响」** 在多智能体工作流中依赖 Claude 的开发者需要为“停止工作”或“寻求人工确认”预留处理路径，不能假定 Claude 会直接执行其他 AI 发出的指令；尤其是当同伴 AI 的请求可疑或可能造成破坏时，流程应能接收并处理 Claude 提出的确认请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude &#x27; s constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#模型对齐`, `#自主AI`, `#Anthropic`

---