---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 33 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Debian anacron 2.3-46 至 2.3-53 被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 扩展模型、KV 缓存与前端能力](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布：Rust 重写去中心化 P2P 网络](#item-tech-news-3) ⭐️ 7.0/10
4. [Ruby 4.1.0 发布，改进内存、PQC 与 ZJIT](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Debian anacron 2.3-46 至 2.3-53 被植入后门](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

据 LWN 报道，Charlie Schaezlein 披露 Debian 的 anacron 软件包被植入后门，影响 2.3-46 至 2.3-53 版本；该后门于 2025 年 12 月作为一项错误修复加入，其公告附有用于检查是否受影响的 Python 脚本。随附的 Telegram 消息称，攻击者可借此以 root 权限运行 4 KB 载荷，并称已于 12 月 23 日通知 Debian。Ubuntu 已发布更新包 2.3-50ubuntu1.1，但截至报道时 Debian 尚无安全公告（DSA）或更新包。

rss · LWN.net · 12月25日 17:18

**「背景」** 该后门被分配为 CVE-2026-159651，属于本地代码执行类问题：能够创建内容匹配特定 SHA-256 哈希的 /tmp 文件的用户可触发它。据外部报道，Debian 13（Trixie）搭载的 anacron 2.3-43 早于后门引入的版本，因而不受影响，但 Ubuntu 26.10 和 Kali Linux 曾随附受影响的软件包。

**「影响」** Ubuntu 用户可升级至 2.3-50ubuntu1.1；Debian 用户目前没有官方更新包，应先用公告附带的脚本检查系统，并等待 Debian 的安全公告或后续修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali, Ubuntu )</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu ...</a></li>

</ul>
</details>

**标签**: `#Debian`, `#anacron`, `#supply-chain security`, `#backdoor`, `#package vulnerability`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 扩展模型、KV 缓存与前端能力](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM v0.36.0 发布，包含 1,055 次提交和 427 名贡献者，其中 107 名为新贡献者。该版本新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，并扩展 Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex 等多模态、语音与嵌入模型。内核方面新增 Hopper SM90 原生 FP8-KV FlashAttention 4、与滑动窗口层 FP8 搭配的 NVFP4 KV 缓存，以及 \`--attention-backend CAKE\`；发布说明称 GLM-5.3-Flash 专用解码和 Humming WNA16 线性层等改动带来吞吐提升。ROCm 10.1 镜像升级至 PyTorch 2.14、AITER v0.1.31.post1 和 \`amd-kernels v20261201.00\`，Rust 前端新增 Anthropic \`/v1/messages\`、\`/v1/responses/render\`、beam search 与 gRPC KV 缓存事件流。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源大语言模型推理与服务框架，用户通常通过 PyPI wheel 或按硬件平台分发的 Docker 镜像部署。其版本发布同时覆盖模型接入、注意力与 KV cache 后端、量化内核及前端 API，因此升级时需要按目标硬件与软件环境选择对应制品。

**「升级注意」** 升级时需按平台切换制品：默认 PyPI wheel 面向 CUDA 13.2 并采用 \`cp311-abi3\` 标签，ROCm 10.1 用户需使用独立的 wheel 索引。Rust 前端移除了 \`oss-harmony\`，依赖该路径的 gpt-oss 部署应改用新的原生 Harmony 渲染器与统一解析器。

**标签**: `#vLLM`, `#LLM inference`, `#open source`, `#quantization`, `#KV cache`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写去中心化 P2P 网络](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 项目发布了 1.0 版本，并以 Rust 重写这个去中心化 P2P 网络，面向关注隐私、匿名通信和抗审查能力的用户与开发者。评论者指出，它不是 2000 年代初的同一个 Freenet，但同由 Ian Clarke 发起；原项目后来更名为 Hyphanet，另一个项目 Locutus 则转用了 Freenet 名称。现有材料没有给出性能、兼容性或采用数据，实际部署条件仍需核实。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 这个名字可追溯到 Ian Clarke 于 1999 年发起的项目，而 1.0 是对该项目的重新架构；Clarke 表示相关调整在项目 FAQ 中有说明。社区讨论指出，原来的 Java 实现后来更名为 Hyphanet，此次新版则是 Rust 重写，两者同源但并非同一实现。

**「影响」** 对考虑在个人设备上试用的人，评论中报告的卸载问题值得先评估：执行 \`freenet service uninstall\` 并关闭 Mac 应用后服务仍在运行，且留下需要手动删除的 root 权限符号链接。

**「社区讨论」** 讨论中最突出的观点来自匿名性：有评论者认为，若 Freenet 不能提供强匿名性，它就相对现有互联网缺乏独特卖点，而匿名性同时会带来有害内容和真正言论自由。还有评论者澄清了其与旧版 Hyphanet 及 Locutus 的名称关系，并指出平台虽基于 WebAssembly，但各宿主自定义 ABI 会让工具链自动适配变得困难。

<details><summary>参考链接</summary>
<ul>
<li>Freenet reaches 1.0 after a year live, promising app compatibility | Global Eye 24</li>
<li>Ian Clarke Releases Freenet 1.0 as Decentralized Web Alternative — TechNewsReel</li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized networks`, `#P2P`, `#Rust`, `#privacy`

---

<a id="item-tech-news-4"></a>
### [Ruby 4.1.0 发布，改进内存、PQC 与 ZJIT](https://lwn.net/Articles/1116502/) ⭐️ 7.0/10

Ruby 项目于 2026 年 12 月 25 日发布 Ruby 4.1.0，延续其每年圣诞发布版本的惯例。此次版本的主要变化包括降低内存占用、加入后量子密码（PQC）支持、改进并行执行，以及提升 ZJIT 的性能。ZJIT 是在 Ruby 4.0 中引入的即时编译器，定位为 YJIT 的下一代；完整变更见 NEWS 文件。

rss · LWN.net · 12月25日 17:25

**「背景」** Ruby 项目按惯例在圣诞节发布年度版本，4.1.0 是 2026 年 10 月发布的 4.1.0-preview1 之后的正式版。ZJIT 是 Ruby 4.0 引入、作为 YJIT 下一代的即时编译器，4.1 对它的性能改进延续了这条新编译器的演进路线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/">Ruby 4.1.0 Released | Ruby - Ruby Programming Language</a></li>
<li><a href="https://www.ruby-lang.org/en/news/2026/10/12/ruby-4-1-0-preview1-released/">Ruby 4.1.0-preview1 Released | Ruby - Ruby Programming Language</a></li>

</ul>
</details>

**标签**: `#Ruby`, `#programming languages`, `#JIT compilers`, `#post-quantum cryptography`, `#software releases`

---