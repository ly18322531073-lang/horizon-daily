---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：Qwen4 MoE 与 FP8-KV 注意力](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌称 Debian anacron 软件包被植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 发布：Rust 重写、基于 WebAssembly](#item-tech-news-3) ⭐️ 7.0/10
4. [日本数字厅 Mynaportal 等系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：Qwen4 MoE 与 FP8-KV 注意力](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 已发布，包含 1,055 个提交、427 名贡献者，其中 107 名是新贡献者。该版本新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，并加入 Molmo3 多模态、SigLIP2 NaFlex 嵌入等模型适配。引擎侧增加 Hopper SM90 上基于 FlashAttention 4 的原生 FP8-KV 注意力、全注意力 NVFP4 KV 缓存配合滑窗层 FP8，以及 \`--attention-backend CAKE\`，并扩充 Rust 前端的 Anthropic \`/v1/messages\` 等接口。默认 PyPI 包和 Docker 镜像使用 CUDA 13.2，另提供 ROCm 10.1、XPU 和 CPU 产物。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大模型推理与服务引擎，用户通过 Python wheel、Docker 镜像和 Rust 前端部署模型。其版本发布通常同时更新模型实现、注意力/KV 缓存后端及不同加速器的构建产物，因此升级时需要核对目标硬件对应的包和后端选项。

**「影响」** 使用 Rust 前端的部署需处理一项兼容性变化：发布说明列出以原生 gpt-oss Harmony 渲染器和统一解析器取代 \`oss-harmony\`，依赖旧组件的配置或集成应在升级前迁移。

**标签**: `#vLLM`, `#LLM inference`, `#multimodal`, `#KV cache`, `#release`

---

<a id="item-tech-news-2"></a>
### [谷歌称 Debian anacron 软件包被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称，在 Debian 的 anacron 软件包中发现后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行特定的 4 KB 载荷。该团队称后门自 2025 年 12 月起存在，藏在一项错误修复代码中，载荷内容未知，推测用于加载更多代码。团队表示已在本地验证后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 的周期任务调度器；此次问题被追踪为 CVE-2026-159651，属于软件包供应链植入。受影响版本通过 Debian 的 unstable、testing 和 experimental 分支分发，并进入 Kali Linux 与 Ubuntu 26.10，而 Debian 13 稳定版和 Ubuntu LTS 版本不受影响。

**「影响」** 受影响系统一旦被利用，攻击者获得的是 root 级代码执行；由于载荷内容未知、被推测只用于加载更多代码，处置时不能假定影响仅限于该 4 KB 载荷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>

</ul>
</details>

**标签**: `#Debian`, `#anacron`, `#supply-chain security`, `#backdoor`, `#root code execution`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写、基于 WebAssembly](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 发布 1.0 版本，这是这个去中心化点对点系统的首个大版本号发布；条目未附带发布说明，具体功能与兼容性需以官方公告为准。评论者指出，它并非 2000 年代初那个同名项目：原 Java 实现已改名为 Hyphanet，另一个名为 Locutus 的项目接手了 Freenet 这个名字，而 1.0 是同一作者 Ian Clarke 参与下的 Rust 重写。有评论者称该平台以 WebAssembly 为基础，并抱怨各 Wasm 宿主各自定制 ABI。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Hyphanet 自 2000 年起持续开发，其 2008 年发布的 0.7 版是一次大幅重写并引入 darknet 模式，这是理解此次改名与代码重写的前提。Hyphanet 官网首页目前挂有「Looking for Locutus?」的指引，显示 Freenet 这一名称已由新项目承接。

**「试用前需注意」** 一位评论者报告，执行 \`freenet service uninstall\` 并关闭 macOS 应用后进程仍在运行，最终发现 Freenet 安装了 root 所有的符号链接，需要手动删除；打算在本机试装的人应先确认卸载路径与权限影响，再决定是否长期运行。

**「社区讨论」** 有评论者认为，如果 Freenet 不能提供强匿名性，它在现有互联网之上就几乎没有独特价值，并强调匿名既可能滋生有害内容，也是言论自由的必要条件；另一位开发者则认可其 WebAssembly 路线，但指出各平台自定义 ABI 使工具链难以自动适配。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#peer-to-peer`, `#decentralization`, `#Rust`, `#privacy`

---

<a id="item-tech-news-4"></a>
### [日本数字厅 Mynaportal 等系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日表示，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号和 1.1 万人的账户号码。数字厅在 12 月 19 日检测到异常并于当天停用相关服务，目前尚未确认二次损害，目标是明年 1 月尽早恢复。该厅同时说明，上述受影响人数可能随调查进展变动。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal 是日本数字厅运营的线上行政申请入口，法人设立一站式服务则处理企业设立相关手续；此次通报的核心风险不只是姓名和住址，还包括个人编号和账户号码这类敏感信息。

**「影响」** 服务停用期间，需要办理相关行政申请或法人设立手续的用户无法按原线上流程操作，恢复时间目前仅表示为明年 1 月尽早。由于数字厅称约 9000 人的个人编号和 1.1 万人的账户号码可能受影响，且人数仍可能随调查变化，相关个人需等待官方确认具体范围后再判断风险。

**标签**: `#cybersecurity`, `#data breach`, `#Japan Digital Agency`, `#MyNumber`, `#government digital services`

---
{% endraw %}
