---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库因零日漏洞遭入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 发布：大量安全修复与经典密码调整](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请初审](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 曝 9.8 分漏洞：特定 nginx 配置下可免登录建管理员](#item-tech-news-5) ⭐️ 8.0/10
6. [Claymation：用 Three.js 制作黏土定格动画的开源项目](#item-tech-news-6) ⭐️ 7.0/10
7. [CCC 演讲：Starlink 用户终端漏洞利用与修复](#item-tech-news-7) ⭐️ 7.0/10
8. [中国发现针对 AI 开发环境的 Windows 木马，窃取凭据并盗用算力](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 MAGI-2 的工程拆解](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件高性能 RL 训练](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [CNBC 六张图回顾 2026 年：AI 交易、伊朗战争与美联储转向](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据 LWN 邮件列表转发的公告，Linux man-pages 项目因缺乏资金而不再维护。该项目负责记录 Linux 内核与 C 库提供给用户空间程序的接口，是 man 手册页的主要来源之一。公告未说明后续由谁接手或何时恢复维护。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目长期由 Michael Kerrisk 维护，他在 2004 年至 2021 年间负责该项目，之后将维护工作移交他人。man7.org 上的在线手册页即来自该项目，并汇集了其他自由软件项目的页面。

**「影响」** 由于该项目记录的是内核与 C 库的用户空间接口，停止维护意味着这些接口的文档更新将不再有统一维护者，依赖 man 手册页的开发者可能需要转向内核源码或其他文档来源。

**「社区讨论」** 有评论者认为技术写作岗位受 AI 冲击最大，并担心企业裁撤文档工程师后由谁承担这类工作；也有人分享用大模型撰写文档的经验，称产出混杂了有用信息、错误和过度解释，仍需大量人工指导。另有评论者回顾 Michael Kerrisk 的贡献，认为维护者接连退出是巨大损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li>The Linux man-pages project</li>
<li>man-pages(7) - Linux manual page</li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#funding`, `#man-pages`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库因零日漏洞遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据 Lava Security 的博客，Ansible 官方 Galaxy 注册表发生重大入侵，影响使用 Ansible collections 和 roles 的用户。社区评论引述的公告称，攻击发生于 2026 年 12 月 7 日，自该日起直接或经镜像、缓存下载过 collections 的组织应校验完整性。已披露信息尚未完整说明攻击范围及影响。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态中分发 roles 和 collections 的官方注册表，playbook 和自动化流程常直接从中拉取依赖，因此它是供应链攻击的高价值目标。Lava Security 称，攻击者利用一个零日漏洞侵入了其生产系统；攻击发生在 2026 年 12 月 7 日，Lava 于 12 月 26 日发现。

**「影响」** 最直接的影响是：自 2026 年 12 月 7 日起直接或经镜像、缓存从 Ansible Galaxy 下载过 collections 的组织，需要校验这些依赖的完整性；在验证前，应将其视为可能已被篡改。Ansible Galaxy 已被下线，依赖该注册表的安装和构建流程无法正常拉取包。

**「社区讨论」** 评论中，andreashaerter 补充了排查思路：列出已安装 collections 和 roles 的版本、路径、来源与安装日期，并在 Ansible 论坛提供了交叉帖；frostbyte64 和 devsda 则分别强调包管理器仓库是当前最高风险，以及应通过 VPN 收窄暴露面。这些是社区经验和观点，不是对本次事件范围的确认。

<details><summary>参考链接</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Lava Uncovers Major Breach of Ansible’s Official Registry, Raising Software Supply Chain Risks | Security Boulevard</li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy taken offline after Lava Security reports a zero-day compromise of its production infrastructure | ForeThreat</li>
<li>Ansible Galaxy taken offline after zero-day… · Deniz Genc</li>

</ul>
</details>

**标签**: `#supply chain security`, `#Ansible Galaxy`, `#open source security`, `#malicious packages`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布：大量安全修复与经典密码调整](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。发布说明称，这一版本包含异常大量的缺陷修复，其中部分具有安全影响；在 10.6 到 10.7 之间的 2.5 个月里，提交的变更数量超过整个 2025 年。该版本也是项目对经典密码——尤其是有限域密码和 256 位素数域椭圆曲线密码——日益增长的不确定性的初步回应，但公开摘录在密码细节处被截断，具体范围仍不完整。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 紧随 10.6 之后发布；外部报道指出，该项目的重点是推动向后量子密码迁移，并称下一版将默认关闭客户端的有限域 Diffie-Hellman，以及在服务端默认关闭小于 384 位的素数域椭圆曲线 Diffie-Hellman。也就是说，10.7 的密码改动是在为后续更严格的默认策略铺路。

**「影响」** 运维团队在升级前应重点验证与旧客户端、旧设备的互通性，因为此版本在修复大量安全问题的同时开始调整经典密码支持；仍依赖旧式算法的环境可能需要改配置或安排淘汰。

**「社区讨论」** 评论中，OneManHorde 认为把压缩移出 SSH 层是好事，既更符合关注点分离，也能减少密码学隐患；yayachiken 则追问回归 ECDSA 后的 nonce 重用风险、虚拟机熵源配置等运维细节。另有 rao-v 询问是否存在只保留现代密码和认证协议、可缩小攻击面的 OpenSSH 精简方案。

<details><summary>参考链接</summary>
<ul>
<li>OpenSSH 10.7 released</li>
<li>OpenSSH 10.7: What to Check Before You Upgrade</li>
<li>OpenSSH 10.7 ships unprecedented bug fixes and post-quantum defaults | LavX News</li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#open source`, `#networking`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。目前该文本仍处初次审议阶段，尚未成为生效法律。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 所谓“初次审议”，是指草案首次提交全国人大常委会会议审议，后续仍可能修改并继续走立法程序。因此，当前可确认的是立法方向与草案框架，而非最终的适用规则。

**「影响」** 对在中国开发或部署人工智能系统的企业和机构而言，草案释放的合规方向是安全风险防治覆盖全生命周期、治理实行分级分类，并可能在不履行安全义务时承担法律责任；但现阶段不应把草案条文当作已生效义务。相关方需关注后续审议稿对适用范围、分类标准和责任条款的调整。

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#tech industry`

---

<a id="item-tech-news-5"></a>
### [Cacti 曝 9.8 分漏洞：特定 nginx 配置下可免登录建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 存在一个可未授权创建管理员账户的漏洞，CVSS 评分为 9.8。只有在 nginx 未先确认请求的文件是否存在、就把请求转交给 PHP-FPM 的配置下，攻击者才能无需登录创建永久管理员账户。该漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，目前既没有 CVE 编号，也没有修复版本，概念验证代码已公开；研究人员在实验室完成复现，并指出有三种配置可以阻断攻击。目前尚无确认的在野利用报告。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 风险源于 nginx 与 PHP-FPM 组合时常见的路径处理方式：按 URI 后缀匹配的 PHP location 会把请求转给 PHP-FPM，却不校验该脚本是否真实存在于磁盘上，于是 PHP-FPM 可能把 URI 中多出的路径当作 PATH\_INFO，转去执行前面的脚本。因此，判断实例是否受影响要看实际的 nginx 配置，而不只是 Cacti 的版本号。

**「影响与处置」** 对外网开放且使用这类 nginx 配置的 Cacti 实例，实际上等于允许任何能访问该端点的人创建管理员账户，而该账户是永久的，不会随重启失效。运维方应先限制访问来源，在 PHP location 中加入文件存在检查或设置 cgi.fix\_pathinfo=0，并审计现有管理员账户与 SNMP community 字符串，以排查是否已被植入账户；在官方补丁发布前，这些配置层的措施是目前唯一可用的防护手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://siberhavadis.com/siber-guvenlik-haber/cacti-ghsa-qpc4-4j9q-wc9g-nginx-kimlik-dogrulamasiz-yonetici/">Cacti Güvenlik Açığı GHSA - qpc 4 - 4 j 9 q - wc 9 g | Siber Havadis</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-6"></a>
### [Claymation：用 Three.js 制作黏土定格动画的开源项目](https://github.com/fournarin/claymation) ⭐️ 7.0/10

GitHub 上的开源项目 Claymation 在 Hacker News 上获得关注，它用 Three.js 在浏览器中制作黏土质感的定格动画。项目强调可互动的绘制式体验，面向创意编程和希望轻松上手动画制作的用户。现有材料未提供具体版本、性能数据或浏览器兼容范围，社区讨论主要围绕使用体验和代码实现展开。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** Claymation 的 GitHub 仓库称其为 Three.js 的定格黏土套件：画出内容，它便以黏土形式动起来，并带有面向编码代理的技能（tool-2-1）。该项目的 1.0.0 版本说明把这一技能描述为：将一句话转成定格黏土场景、循环、网页或游戏，全部输出为 Three.js 代码（tool-2-3）。

**「社区讨论」** 评论者 bensyverson 称黏土绘制界面的交互体验令人愉悦，amadeusw 则报告孩子很喜欢这个非暴力工具，随后还去玩真实黏土；这些是用户体验反馈，并非对技术指标的验证。pmorita 从代码层面指出，recipe.js 的表面痕迹采样调用 pair\(p\[2\], 0\)，会让每个样本浪费 12 位，属于具体实现批评。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - fournarin/claymation: Draw something and it comes alive in clay. A stop-motion clay kit for three.js, with a skill for your coding agent. · GitHub</li>
<li>Release claymation 1.0.0 · fournarin/claymation · GitHub</li>

</ul>
</details>

**标签**: `#Three.js`, `#creative coding`, `#WebGL`, `#open source`, `#interactive graphics`

---

<a id="item-tech-news-7"></a>
### [CCC 演讲：Starlink 用户终端漏洞利用与修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 2026 的一场演讲披露了针对 Starlink 用户终端的安全研究：研究者获取并分析固件，发现并利用了 TFTP 守护进程中的远程代码执行漏洞。据演讲记录，SpaceX 在报告当天完成修补，并支付 10 万美元赏金。SpaceX 还采用 PAC、MDWE 和 seccomp 加固了终端软件栈。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 该演讲涉及的漏洞被追踪为 CVE-2026-90478：Starlink 用户终端的 sxtftpd 存在栈溢出，并与 Linux io\_uring 的 CVE-2025-40364 串联，可从本地网络获取 root 权限；相关版本已修补。

**「影响」** 对 Starlink 终端用户而言，实际风险取决于设备是否已安装包含修复的固件。对嵌入式开发者而言，这个案例说明暴露在本地网络的 TFTP 服务需要与 PAC、MDWE、seccomp 等缓解措施一起评估。

**「社区讨论」** 评论者 george\_max 称赞 SpaceX 当天修复、支付 10 万美元并邀请两名学生赴 Redmond 加固其余栈，认为多数 IoT 和路由器厂商的响应远慢；solyin 则质疑为何只向 SpaceX 披露而不通知乌克兰方面。

<details><summary>参考链接</summary>
<ul>
<li>Starlink User Terminal (Dishy) sxtftpd Stack Overflow (CVE-2026-90478) Chained with Linux io_uring CVE-2025-40364 for Local-Network Root (Patched)</li>

</ul>
</details>

**标签**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-8"></a>
### [中国发现针对 AI 开发环境的 Windows 木马，窃取凭据并盗用算力](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

国家计算机病毒应急处理中心等机构通报，中国境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，并通过延时休眠、反调试等手段规避检测。通报称，它可运行 7 款挖矿程序、挖掘 30 余个币种，占用本机 CPU 和 GPU 算力；同时窃取 Claude Code、Cursor IDE 等 AI 编程助手，Telegram、Discord 等即时通信软件，以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。通报未披露感染规模、样本数量或专杀工具，上述能力均为机构方描述。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心是中国负责发布计算机病毒预警的机构，此次预警经由观察者网等多家媒体同步转载。这类窃密之所以可行，是因为 AI 编程助手、即时通信软件和浏览器都会把登录凭据保存在本机；木马一旦取得主机控制权，就能直接读取这些凭据，而不必攻破厂商服务器。

**「影响」** 对使用 Claude Code、Cursor 等工具的开发者和企业来说，本机保存的登录凭据不应再被视为安全边界，一旦凭据被获取，攻击者就可能冒用账号、访问相关代码仓库或调用额度。由于该木马伪装成系统服务，异常且持续的 GPU 占用或来源不明的 Windows 服务，可能是值得排查的入侵信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_28_914254.shtml">我 国 境 内 发 现针对AI 开 发 环 境 的 木 马 病 毒</a></li>

</ul>
</details>

**标签**: `#AI security`, `#malware`, `#credential theft`, `#cryptojacking`, `#Windows`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 MAGI-2 的工程拆解](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可联合生成视频与立体声；其 36 层 MoE 每层有 16 个路由头、每头 256 个专家并取 top-8，令显存、通信和延迟成为首日部署难点。

**「方案」** vLLM-Omni 按路由头切分专家：八路 Ulysses 下每个 worker 持有两个头及 512 个专家，先本地计算再经两次 all-to-all 交换激活，每次负载仅为每 token 每头一个 512 维向量。在 B300 上把 FlashInfer routed experts 从 BF16 换成 NVFP4，峰值显存从 173.42 GiB 降到 89.41 GiB（48.4%），生成时间从 113.36 秒变为 111.58 秒；作者强调只跑了一次，1.78 秒不能视为稳定加速，NVFP4 的 RGB 误差也升到 7.23。Sol-Attn 对视频块做近似、对音频/文本/参考块保持稠密，在 93,795 token 的算子测试中于 RTX PRO 6000 上约 3.55×；H100 四秒片段用 Sol-Attn 时 4096 次预取有 256 次未按时完成，平均等 180 ms/GPU，但服务器时间仍从 62.16 秒降到 39.81 秒。B300 上八卡优化构建把三个十秒请求的中位均值从 131.12 秒降到 120.57 秒（8.0%），四卡从 306.87 秒降到 246.03 秒（19.8%），但卡数变化伴随解码布局和权重放置变化，不能单独归因。

**「启示」** 其核心结论是，MoE 扩散模型的可用性取决于通信、精度、稀疏注意力和卸载的联合设计；作者对单次测量与不可比条件的说明，也让这些加速数字保有可信边界。

**标签**: `#MoE routing`, `#all-to-all communication`, `#NVFP4 quantization`, `#diffusion inference`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件高性能 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练规模化后，rollout 与训练并行、策略权重同步和跨加速器部署成为瓶颈；vime v0.4.0 在初版基础上加深 vLLM 集成，试图以统一流程覆盖多节点和多硬件。

**「方案」** 作者将 rollout 调度、打分和样本过滤分散到 Ray 节点，由全局调度器组装训练批次，并用 PipelineRL 在权重同步时保留 KV cache；作者报告 2×16 NPU 的 GRPO 测试中单步 rollout 时间下降 15.15%，端到端吞吐提升 19.22%。权重更新通过 vLLM 原生 Weight Transfer 解耦协调与张量传输，稀疏增量同步仅发送逐位比较后变化的参数及索引；Qwen3-30B-A3B 上平均每次更新载荷从 56.87 GiB 降至 0.38 GiB，同步时间从 31.63 秒降至 12.58 秒，但尚未使用打包传输。在线投机解码让 DSpark/EAGLE3 草稿模型随策略更新，DSpark 带来 2.02 倍 rollout 提速和 1.21 倍完整训练步提速，且在线草稿相对冻结草稿的接受率优势随训练扩大；此外，Weight Checker 和 Trace Replay 用于定位训练-rollout 不一致，配合请求恢复与检查点回滚，硬件上新增原生 Ascend NPU 支持并改进 AMD ROCm。

**「启示」** 作者的核心结论是，RL 训练的效率与可靠性需要把 rollout、权重同步、一致性和容错作为整体设计，而统一加速器接口能让这套流程跨硬件复用。当前收益仍属作者给出的特定模型与硬件基准上的自报结果，尚待更广泛验证。

**标签**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed training`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 六张图回顾 2026 年：AI 交易、伊朗战争与美联储转向](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 回顾 2026 年市场时指出，标普 500 在 10 月 6 日创下 7,818.93 点的收盘纪录，随后在 11 月回调。伊朗战争令霍尔木兹海峡航运量较战前下降近 96%，美国汽油价格从 2 月底的 2.98 美元/加仑升至 3 月底的 3.98 美元；美联储则在 9 月和 12 月加息，将基准利率区间提高到 4.00%-4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 霍尔木兹海峡是波斯湾通往公海的唯一海上通道；凯文·沃什于 2026 年 5 月接任美联储主席。这两点分别构成了油价冲击和货币政策转向的背景。

**「影响」** 美国驾车者年底仍面对每加仑 3.35 美元的汽油，比一年前高 50 美分；美联储基准利率升至 4.00%-4.25%，会通过浮动利率贷款等渠道抬高家庭和企业的借贷成本。

<details><summary>参考链接</summary>
<ul>
<li>Kevin M. Warsh | Federal Reserve History</li>
<li><a href="https://www.britannica.com/place/Strait-of-Hormuz">Strait of Hormuz | Map, Importance, Conflict and Closure, Control, Oil ...</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#oil markets`, `#AI capex`, `#equity markets`, `#Nvidia`

---
{% endraw %}
