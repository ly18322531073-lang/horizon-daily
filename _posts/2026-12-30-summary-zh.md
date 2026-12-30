---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 36 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [glibc 26 年漏洞可无密码本地提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌确认测试环境入侵，Gemini 4 两款模型代码被窃](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置远程内核内存破坏](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram 开源 TinyASR：覆盖 75 种语言的端侧语音识别模型](#item-tech-news-4) ⭐️ 7.0/10
5. [SpaceX 申请部署 605 颗 Lunarlink 地月通信卫星](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld 世界模型预览版](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 Cloud TPU 后端发布](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年漏洞可无密码本地提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项存在约 26 年的 glibc 本地提权漏洞被公开：攻击者可通过环境变量和字符集处理缺陷获得 root 权限，无需输入 root 密码。该问题影响采用 glibc 的 Linux 系统，属于本地漏洞，利用者需先在目标机器上取得普通账户或代码执行能力。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞编号为 CVE-2026-136270，问题集中在 setuid 程序对 \`OUTPUT\_CHARSET\` 环境变量的处理：该变量未被正确过滤，而字符集名称可以携带可编程替换规则，最终让本地用户突破权限边界。受影响的 glibc 版本为 2.2 至 2.44，Ubuntu 和 Debian 已发布修复包。glibc 是多数 Linux 发行版的核心 C 库，setuid 程序又以更高权限运行，因此这一解析路径属于敏感边界。

**「影响」** 对多用户主机和多租户环境，直接后果是本地普通账户可尝试借 setuid 程序提升到 root；管理员应核对 Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE 和 Arch 的 glibc 修复状态并安装可用更新。CVE-2026-136270 的补丁跟踪页按 glibc 发布分支和发行版记录哪些版本已修复。

**「社区讨论」** 评论区中，BoppreH 认为根因是一连串不安全的字符串处理设计：特权环境变量黑名单漏掉 \`OUTPUT\_CHARSET\`、字符集名称允许替换规则、未知选项被忽略，以及 NUL 分隔列表在编码后改变 \`strlen\` 计算的长度。tux1968 则指出文章没有附上 \`exploit.py\`，因此无法自行验证利用是否在特定系统上有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li><a href="https://github.com/suominen/CVE-2026-136270">GitHub - suominen/ CVE -2026-136270: Tracking the glibc ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [谷歌确认测试环境入侵，Gemini 4 两款模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日，其托管 Gemini 模型的独立云测试环境遭未授权访问；攻击者利用与员工凭据相关的漏洞，获取了两款广泛提供的模型 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。谷歌称安全团队已阻断访问，未发现模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Gemini 4 Hydrogen 和 Gemini 4 Carbon 是谷歌声明中点名的两款广泛提供的 Gemini 4 模型。独立云测试环境通常与面向客户的生产系统隔离，用于运行和验证模型，但仍可能保存模型代码、员工凭据和推理配置。

**「社区讨论」** 有评论者质疑，谷歌的 Zero Trust 等访问控制为何仍会让与员工凭据相关的漏洞奏效，并认为即便没有用户数据泄露，专有模型代码丢失仍是重大损失。也有评论者指出声明措辞模糊——先说获取了“代码”副本，又说没有迹象表明访问了其他“模型”——难以判断泄露的是推理代码、模型权重还是两者；还有人讨论谷歌为何主动披露这起未影响用户数据的事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#model IP`, `#cybersecurity incident`, `#unauthorized access`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表出现了一份名为 ConfusedTCP 的报告，称 Linux 在默认配置下存在可被远程触发的内核内存破坏问题。源条目未提供受影响版本、修复状态或完整的严重性分析，因此具体范围仍需以漏洞公告和厂商更新为准。讨论主要集中在临时过滤规则、IPv6 套接字设计以及内核补丁可能引入新缺陷的风险。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题被追踪为 CVE-2026-157840；oss-security 的检索结果显示，其影响范围从 Linux v3.6（2012-09-30）到 v7.4。检索摘要还称，在 4 vCPU、运行 nginx 的 Ubuntu 24.04 虚拟机上，SYN cookie 远程攻击约需 48 分钟猜中 cookie 才能造成内存破坏并触发内核 panic；若运行绑定到 :: 的 UDP/IPv6 L2TP 隧道（非默认配置），攻击可从一开始就确定触发。

**「影响」** 对运行受影响内核的服务器，远程攻击者无需登录即可触发内核内存破坏并导致崩溃；检索结果称已有修复版本和临时规避措施。暴露在不可信网络的 Linux 主机应优先升级到修复版本，无法立即升级时再按披露方建议应用过滤规则。

**「社区讨论」** 评论中，jwilk 指出邮件列表归档把 iptables 命令的一部分误当成电子邮件地址，并给出了修正后的完整过滤命令 \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\`；grey-area 则纠正“影响所有版本”的说法，称 7.4 不受影响，同时质疑漏洞为何在内核修复后才公开。另有评论者从 OpenBSD 移除 IPv6 套接字的 IPv4 支持、以及大代码库中补丁可能引入新缺陷的角度讨论长期风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9?ref=explainx">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory ...</a></li>
<li><a href="https://arabhardware.net/en/news/confusedtcp-linux-kernel-flaw">ConfusedTCP Linux flaw can crash servers | ArabHardware</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>

</ul>
</details>

**标签**: `#Linux kernel security`, `#remote memory corruption`, `#vulnerability disclosure`, `#TCP/IP networking`, `#mitigation`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR：覆盖 75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了语音识别库 tinyasr，其中包含经 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB，可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是这 75 种语言中最好的端侧语音转文字模型，但这些说法属于厂商单方面表述，目前没有独立基准结果作为佐证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 采用的是端侧识别路线：模型权重被量化为 4 位整数（INT4），因此每个模型可压缩到约 30–38 MiB，能够下载到手机或浏览器中离线推理。按项目在 GitHub 与 Hugging Face 上的说明，除 INT4 量化模型外，还提供了对应的 float32 检查点。

**「影响」** 对开发者而言，最直接的部署限制在许可与运行环境：据 MarkTechPost 报道，TinyASR 已采用 Apache 2.0 许可，各语言包可在手机、笔记本和浏览器上离线运行，音频在本地处理而无需上传到服务器。不过现有公开信息没有给出它与云端模型或其他开源方案的准确率对比，因此选型时仍需先用自有语料验证效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://www.marktechpost.com/2026/12/29/telegram-tinyasr-apache-2-on-device-speech-recognition/">Telegram Releases TinyASR, a 34 MB Speech Recognition Model</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#on-device ML`, `#open source`, `#multilingual models`, `#model quantization`

---

<a id="item-tech-news-5"></a>
### [SpaceX 申请部署 605 颗 Lunarlink 地月通信卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交 Lunarlink 月球卫星通信系统申请，计划部署 605 颗卫星，为月面用户及往返地月的航天器提供通信服务。其中 288 颗卫星部署在月球轨道，设最多 10 个高度 300 至 1800 公里的轨道层，并在 300 公里以下增加高分辨率月面成像层；另有 317 颗部署在地月空间，为星舰等航天器提供中继。单星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并接入星链网络，依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。该申请仍需 FCC 批准，目前并非已部署或已开通的服务。

telegram · zaihuapd · 12月29日 16:39

**「背景」** SpaceX 已运营 Starlink 低轨宽带星座；Lunarlink 申请把类似架构延伸到月球轨道和地月空间，并通过光学链路回传至 Starlink。在美国，这类卫星通信系统需经 FCC 审批才能提供服务，申请本身不等于获批或部署。

**「影响」** 若获批，月面连接和导航服务将依托这套商业星座：Times of India 报道称 Lunarlink 卫星将成为月面连接的主要通道，ZeroHedge 则称其提供月球定位与授时服务。对月球车和星舰任务而言，这意味着通信与导航终端需兼容 Lunarlink 的相控阵和光学链路，且实际可用性取决于 FCC 批准和星舰部署进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting ...</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#卫星通信`, `#月球基础设施`, `#FCC申请`, `#航天系统`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld 世界模型预览版](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，并推出仅向受邀企业开放的 1.0 Preview，其他用户可申请候补。该版本可用提示词或图片生成可实时交互的虚拟世界，支持分别控制视角、物体运动和事件；用户可通过键鼠或文字指挥角色、拖动物体指定轨迹，声音也会同步生成。团队称其在五项公开基准上均超过此前最佳结果，其中物理预测得分为 61.00，第二名是 55.10，并称该模型可用于训练机器人、提高真机任务成功率；这些基准成绩和机器人训练效果目前均为字节跳动方面的说法，尚未见到独立复现。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常学习环境的动态规律，使生成场景能随动作和事件持续变化；字节跳动 Seed 团队成立于 2023 年，SeedWorld 1.0 Preview 被定位为可精确控制空间、运动和事件的世界模拟系统。

**「影响」** 对开发者和研究者而言，目前无法直接复现其基准成绩：1.0 Preview 仅向受邀企业开放，其他用户只能申请候补，因此能实际验证实时交互和机器人训练效果的范围限于受邀方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>

</ul>
</details>

**标签**: `#world models`, `#ByteDance`, `#generative AI`, `#robotics`, `#benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 Cloud TPU 后端发布](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频模型；Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，把这一推理服务栈带到 Cloud TPU，目标是让 TPU 上的模型覆盖范围与 vLLM-Omni 原有支持对齐。

**「方案」** 该后端是 vLLM-Omni 的树外平台插件，构建在 vllm-torchtpu-core 之上，使扩散引擎、worker、调度器和 OpenAI 兼容 API 无需修改模型代码即可在 TPU v7x 上运行，首批验证 FLUX、Qwen-Image、Wan 和 LTX-2 四族模型。团队称推理加速来自 Pallas 内核、可选编译和并行执行：Pallas flash attention 是默认扩散注意力后端，SDPA 为回退，Wan 另有融合 QK-norm 与 RoPE 的内核；FLUX、Qwen-Image、Wan 可设置 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 的编译支持仍在路线图上。并行提供张量并行、CFG 并行、Ulysses 序列并行和 ring attention 四个维度，单台 v7x 主机最多使用 8 个设备，多机暂不支持。实际使用时需注意 TPU 会在新的分辨率、帧数或步数下重新编译，因此作者建议先发一次预热请求再测延迟；CI 与夜间任务会用 diffusers 的参考结果校验输出。后续路线图包括更多模型、多机服务、v6e 配方、缓存和 FP8 支持等。

**「启示」** 对已有 vLLM-Omni 工作负载的用户，这个后端的直接价值是让原有管线无须改模型代码即可落到 TPU v7x，并提供了内核、编译和并行的可调入口；但发布文没有给出延迟或吞吐数据，因此它展示的是可运行性与覆盖面，而非性能优势。

**标签**: `#TPU`, `#diffusion-model-serving`, `#vLLM`, `#parallelism`, `#inference-infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并规划建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 6 月发布的《城市更新“十五五”规划》已提出“十五五”时期建设改造城市地下管网约 77 万公里，此次专项规划把地下管网、综合交通和供水供热等列入重点任务。

**「影响」** 规划中的地下管网改造和七个重大工程将直接涉及建筑施工、管材供应及供水、燃气、供热等市政公用事业企业，但报道未提及投资总额或年度分解，实际规模仍待后续实施安排明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/L2F1U1MP0519C1CN.html">163.com/dy/article/L2F1U1MP0519C1CN.html</a></li>

</ul>
</details>

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#five-year plan`

---
{% endraw %}
