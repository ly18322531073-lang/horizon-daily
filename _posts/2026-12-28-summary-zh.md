---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [特朗普拒签芯片出口管制法案，法案仍将于 2027 年 1 月 1 日生效](#item-tech-news-1) ⭐️ 8.0/10
2. [GPU 上的 JSON 解析算法与 pleasant 库](#item-tech-news-2) ⭐️ 7.0/10
3. [Epoch AI：英伟达 AI 芯片占用全球 6–9% 的 EUV 产能，2023 年约为 1%](#item-tech-news-3) ⭐️ 7.0/10
4. [Asahi Linux 发布 7.4 进展报告：持续推进 Apple Silicon 底层支持](#item-tech-news-4) ⭐️ 7.0/10
5. [Dav1d 1.6.0 Concorde 发布，社区关注多线程调度](#item-tech-news-5) ⭐️ 7.0/10
6. [拉走梯子、锁死未来：AI 访问权之争](#item-tech-news-6) ⭐️ 7.0/10
7. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepMind 为 Gemini Carbon 和 Neon 部署密码分析防护](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润同比增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [特朗普拒签芯片出口管制法案，法案仍将于 2027 年 1 月 1 日生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

据 AP 报道，美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”，会损害美中关系并对美国国家安全“极其有害”，但他表示不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。法案把 AI 芯片的总处理性能、DRAM 带宽等门槛写入联邦法律，明确禁止英伟达 Blackwell 级等顶级 AI 芯片对华出口，并要求商务部在 60 天内就境外云数据中心远程访问受控芯片出台许可规则。法案还要求逐笔审批代工厂对华出货，同型号受控芯片对华及澳门累计出货量不得超过其在美国境内交付量的 50%，并把 ASML 光刻机、东京威力科创设备等盟友设备的维护服务纳入许可；三星和 SK 海力士在华存储厂获豁免，但仍需每年申请特定设备许可。法案同时把模型蒸馏纳入管制范围，将单次违规民事罚款上限提高至 120 万美元或交易金额的 4 倍，并要求在批准许可证前提前 15 天通知国会。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依赖商务部的行政规则，具体性能门槛和许可范围可由行政部门调整，总统或商务部拥有较大自由裁量权。该法案的核心变化是把这些限制法律化，因此未来若要放松，需经国会修法而非行政部门单方面放行。

**「影响」** 对 ASML、东京威力科创等设备商而言，已售设备的维护与技术服务也被纳入许可，相关厂商需要把对华服务合同和技术支持纳入许可规划；荷兰已就该域外管辖条款表示反对。

<details><summary>参考链接</summary>
<ul>
<li>Congress Just Passed ‘Significant’ New Export-Control Legislation. Here’s What It Would Do. | Kharon</li>

</ul>
</details>

**标签**: `#chip export controls`, `#Nvidia`, `#AI chips`, `#semiconductor supply chain`, `#US-China tech policy`

---

<a id="item-tech-news-2"></a>
### [GPU 上的 JSON 解析算法与 pleasant 库](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者在博文中介绍了一种在 GPU 上解析 JSON 的算法，并推出了名为 pleasant 的库，同时讲解其底层机制以及性能优化方向。作者称正在本地着手让该解析器在原始吞吐量和能效两方面都超越 simdjson，并借助 graph.profile\(\) 观察计算图中各阶段的 GPU 耗时以指导优化。不过目前尚未提供考虑数据传输开销的完整评测数据。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** GPU 上的 JSON 解析并非全新方向：ASPLOS 发表的 cuJSON 就专门针对 GPU 架构设计了低分支、高并行度的解析算法，并在其评测中与多种 CPU 和 GPU JSON 解析器进行了对比（tool-2-1、tool-2-3）。此外，StringZilla 的主分支已包含 NVIDIA、AMD 和 Apple 的 GPU 后端（tool-3-2），其作者还提到在 UStore 数据库中用它衔接 OLTP 与 OLAP，通过 io\_uring/SPDK/cuFile 把数据搬入驻留 GPU 的环境（tool-3-1）。

**「实际影响」** 讨论指出，对于小文档，GPU 启动与数据搬运的开销很可能抵消并行解析的收益，因此更值得关注的是大批量或大文件场景下的性能阈值，尤其是解析结果能够留在 GPU 上时（resarytrew）。在缺少计入数据传输的测量前，这一实现更适合作为并行扫描的演示而非可直接选型的方案。

**「社区讨论」** 评论者 resarytrew 认为小文档上 GPU 难以带来收益，并指出若不把数据传输计入测量，性能结论仍不完整；yangrq 则质疑该工作是否在重复 cuJSON。另有评论（halflife）赞赏文中对前缀和（prefix sum）并行计算的讲解，以及把状态机建模为幺半群的思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/epdf/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>
<li>ashvardanian (Ash Vardanian) · GitHub</li>
<li>StringZilla/README.md at main · ashvardanian/StringZilla · GitHub</li>

</ul>
</details>

**标签**: `#JSON parsing`, `#GPU computing`, `#performance optimization`, `#parsing algorithms`, `#simdjson`

---

<a id="item-tech-news-3"></a>
### [Epoch AI：英伟达 AI 芯片占用全球 6–9% 的 EUV 产能，2023 年约为 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的一项数据洞察估算，2026 年英伟达 AI 芯片使用了全球极紫外（EUV）光刻产能的 6–9%，而 2023 年这一比例约为 1%。该区间是 Epoch AI 的建模估算，并非英伟达或 ASML 公布的官方数据，所给材料未展开具体测算方法。Epoch AI 与 Tech Bytes 的报道给出了相同的 6–9% 区间；Tech Bytes 另称这轮增长中约 60% 由 HBM（高带宽内存）拉动。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV 光刻用于打印芯片最先进的层，全球 EUV 产能即由各国晶圆厂中 EUV 光刻机的产出能力构成。Epoch AI 的同一组估算显示，2023 年英伟达 AI 芯片对应的比例仅约 1%，因此当前的 6–9% 意味着三年间其占用量成倍上升。

**「影响」** 据 Tech Bytes 对同一报告的转述，这轮增长中约 60% 来自 HBM，说明占用先进光刻产能的不只是 GPU 的逻辑晶粒，还有为 AI 加速器配套的高带宽内存。对关注供应链的人而言，这意味着 HBM 扩产会与逻辑芯片争夺同一批有限的 EUV 机台时间。

**「社区讨论」** 评论者追问这些产能具体花在哪里：londons\_explore 好奇剩下的约 91% 被什么占用，认为只有 CPU、GPU 和矿机需要最先进制程；simpaticoder 则称约 50% 的 EUV 产能用于仅供 AI 数据中心的 HBM，并担忧这种高度资本密集的路径让初创公司难以用商品化硬件创新（该 50% 说法未在所给材料中得到核实）。waynecochran 指出 EUV 设备只有一家荷兰公司能造，认为这是供应链的脆弱点。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Epoch AI</li>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Tech Bytes</li>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Tech Bytes</li>

</ul>
</details>

**标签**: `#Nvidia`, `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#HBM`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux 发布 7.4 进展报告：持续推进 Apple Silicon 底层支持](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布 7.4 进展报告，梳理该项目为 Apple Silicon Mac 提供 Linux 支持的底层硬件适配与逆向工程工作。报告随 Linux 7.4 内核发布，属于面向开发者的阶段性更新，内容集中在驱动与内核层面，而不是面向普通用户的功能版本或路线图承诺。可获取的材料中没有报告正文，具体机型支持范围与修复条目仍需以原报告为准。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 的进展报告通常与上游内核版本同步发布，本次对应 Linux 7.4。据检索到的报道摘要，此次更新涉及面向 Apple Silicon 设备的新上游内核补丁，包括初期的 M5 系列 DeviceTree 以及 M3 CPU 相关工作，但摘要经过截断，细节应以原报告为准。

**「社区讨论」** 评论普遍肯定报告的技术密度，多位读者特别提到关于 Apple 触控板与 Taptic Engine 的拆解，以及“采样率问题”一节所需的逆向工程功力。也有读者表示会在 Touch ID 获得支持前暂不安装，另有人把 Asahi 形容为主要靠人工编写、对新机型支持偏慢，并询问它与其他 Linux-on-Apple-Silicon 项目相比如何——这属于个人评价而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li>Blog - Asahi Linux</li>
<li>Asahi Linux Progress Linux 7.4 (asahilinux.org) | Tech Bytes</li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-5"></a>
### [Dav1d 1.6.0 Concorde 发布，社区关注多线程调度](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

开源 AV1 解码器 dav1d 发布 1.6.0，代号 “Concorde”。社区讨论集中在多线程任务调度：有评论指出，1.5.5 中线程每次取任务都会唤醒另一个线程，后者往往加锁、检查队列、发现无任务后再睡眠，造成空转和上下文切换开销；目前可见的讨论主要围绕 1.6.0 是否改善了这一问题。对通过 FFmpeg 等调用 dav1d 的媒体工具和依赖 AV1 软解的用户，调度效率是本次版本讨论中最值得核实的技术点。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区维护的 AV1 解码器，定位为小巧、快速、可移植且正确；1.6.0 是 “Concorde” 系列的首个版本。发布报道把这次更新描述为主要改善多核 CPU 上的线程扩展和内存使用，并提到在 Cortex-A53、A55 等 ARM 核心上的开发者基准有提升。

**「影响」** 对在高核心数 CPU 上运行并行 AV1 解码的开发者，减少“取任务即唤醒”的空转应能降低线程争用，但实际收益会随核心数、码流和调度策略变化；低核数或功耗受限设备是否同样受益，需要用目标负载复测。升级时还应关注相关调度改动对实时播放延迟和 FFmpeg 集成行为的影响。

**「社区讨论」** 评论中，JoelJacobson 将 1.5.5 的线程唤醒开销类比为 PostgreSQL 19 之前 LISTEN/NOTIFY 的上下文切换问题，认为两者都是唤醒后无事可做的空转；mariusmg 则询问 dav1d 的改进是否会扩展到 AV2。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav1d 1.6.0 Concorde | Jean-Baptiste Kempf</a></li>
<li><a href="https://gadgetlistings.com/blog/videolan-dav1d-1-6-0-concorde-av1-decoder-scheduler-december-2026">VideoLAN&#x27;s dav1d 1.6.0 Concorde makes AV1 decoding faster on ...</a></li>

</ul>
</details>

**标签**: `#AV1`, `#codecs`, `#dav1d`, `#open source`, `#performance`

---

<a id="item-tech-news-6"></a>
### [拉走梯子、锁死未来：AI 访问权之争](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange 在个人博客文章《Pulling Up the Ladder, Locking Down the Future》中主张，领先的 AI 实验室正在削弱人工智能作为“均衡器”的潜力，并通过规则、隐私与法律手段收紧外界对 AI 的访问。文章属于个人评论而非技术发布，没有给出可验证的技术细节、版本或数据；其引发的 Hacker News 讨论集中在谁应当控制 AI 研究入口，以及企业守门与法律不公之间的关系。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 这篇评论发布在 joshstrange.com，页面自述讨论 AI、大语言模型、Anthropic、OpenAI 与隐私，并以“梯子被一只巨眼拉走”的插画作为封面，指向前沿实验室收紧准入的论点。外部检索结果仅确认文章存在及其主题定位，未提供新的技术事实，因此文中关于企业守门的具体主张仍只是作者观点。

**「社区讨论」** 一位评论者以 Terence Tao 向开放模型提问数学问题的截图为例，担心未来研究能力会集中于少数美国企业部门。另一组评论者赞同作者“法律不等于正义”的论述，列举废奴、废除种族隔离与婚姻平权等依靠违抗当时法律才实现的变化；skybrian 则不同意以平等为目标，主张更现实的目标是独立，即准备好切换到其他模型，因为 Anthropic 无法真正禁止预训练。作者本人回应称，他删去了若干细节，包括为何认为前沿模型应属于公共领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/">Pulling Up the Ladder , Locking Down the Future · Josh Strange</a></li>

</ul>
</details>

**标签**: `#AI access`, `#open models`, `#corporate control`, `#tech regulation`, `#tech ethics`

---

<a id="item-tech-news-7"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”开发，并比原计划提前启动量产，先行投产八层 32 GB 版本。该版本由 8 颗 32 Gb DRAM 裸片垂直堆叠，采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装。SK 海力士称其每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%；彭博社称此举正值该公司与三星电子竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM 是通过垂直堆叠 DRAM 裸片为 AI 加速器提供高带宽的内存，HBM4E 是继 HBM4 之后的下一代产品。SK 海力士今年 6 月已开始 12 层 48 GB 版本的送样，而此次先行量产的是八层 32 GB 版本。

**「影响」** 对采用 HBM 的 AI 加速器厂商而言，初期量产供应将集中在单堆栈 32 GB 的八层版本；容量更高的 12 层 48 GB 版本此前虽已送样，但本次并未先行投产，需要更高单堆栈容量的设计要按这一量产节奏安排。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#AI hardware`

---

<a id="item-tech-news-8"></a>
### [DeepMind 为 Gemini Carbon 和 Neon 部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布已开始为最新 Gemini 模型 Carbon 和 Neon 部署密码分析防护，并更新生成式 AI 禁止使用政策，禁止利用模型削弱广泛使用的加密方案。DeepMind 表示，防护只影响极少数特定请求：开发者仍可用 Gemini 协助迁移到后量子加密、开展安全审查，教学和数学证明生成也不受限制。公司承认防护可能误拒合法请求，正在改进以降低误报。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 据 DeepMind 博客，现代密码学支撑互联网通信、金融系统和软件更新等基础设施。此次防护推出前，美国机构于 12 月 2 日呼吁加快向后量子加密迁移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#cryptography`, `#Gemini`, `#Google DeepMind`, `#AI policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润同比增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额 7.45 万亿元人民币（约 1.12 万亿美元）。其中电子设备制造商利润同比激增 103.1%，统计局称人工智能相关设备的持续需求带动了利润增长。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 这是国家统计局按月发布的规模以上工业企业盈利数据，14.8%是 2026 年 1—11 月累计利润相对上年同期的增速，而不是当月增速。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1376956.shtml">New growth drivers lift China &#x27;s industrial profits 14 . 8 pct in first 11 ...</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#macro data`, `#electronics manufacturing`, `#AI demand`

---
{% endraw %}
