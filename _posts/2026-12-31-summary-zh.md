---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [美五机构呼吁加速后量子密码迁移，NIST 明确算法禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器引擎发布 Windows alpha 版](#item-tech-news-2) ⭐️ 7.0/10
3. [40C3 演讲：用转义序列指纹识别终端仿真器](#item-tech-news-3) ⭐️ 7.0/10
4. [Qwen 发布 Qwen-Image-3.5：支持多轮编辑与 RGBA 透明输出](#item-tech-news-4) ⭐️ 7.0/10
5. [小米发布 Xiaomi-Robotics-2 具身模型](#item-tech-news-5) ⭐️ 7.0/10
6. [中国首个 L2 辅助驾驶强制性国标发布，2027 年起实施](#item-tech-news-6) ⭐️ 7.0/10
7. [开源工具 nv-uefi-unlocker 解锁 RTX 40 系软屏蔽核心](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示官员预计进一步加息](#item-finance-news-1) ⭐️ 8.0/10
2. [工信部、市场监管总局现场督导比亚迪、赛力斯等企业优化账期](#item-finance-news-2) ⭐️ 7.0/10
3. [外卖补贴规范十条发布：平台不得强制商家、骑手承担补贴成本](#item-finance-news-3) ⭐️ 7.0/10
4. [据报三星要求苹果移动 DRAM 涨价约 30%，2027 年一季度合约价或最高涨 21%](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 明确算法禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家政府机构 12 月 30 日发布联合声明，呼吁加速迁往后量子密码；美国国家标准与技术研究院（NIST）同日更新指南，规定小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用。声明把 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的三类，要求立即采取缓解措施，并把 P-256、Ed25519 等椭圆曲线算法一并列入清单。指南还称，RSA 等算法在 2028 年底后弃用，2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** NIST 曾于 2024 年 8 月发布抗量子密码标准，并在 2026 年 10 月以 IR 8547 给出从量子易受攻击算法迁移到后量子算法的总体路线图（tool-2-2、tool-2-1）。此次五机构联合声明与同日指南更新，是在该路线图基础上把弃用和禁用时间点进一步落到具体算法类别与具体算法上。

**「影响」** 凡是代码、协议配置或证书链中依赖 P-256、Ed25519 等小于 384 位椭圆曲线的软件和维护者，都需要在 2027 年 12 月 31 日前完成算法替换或双栈过渡，这意味着要先清点现有依赖并排定替换顺序，而不是等到禁用日临近再处理。

**「社区讨论」** 评论者对这份文件是否只是旧公告的重复存在分歧：LawnGnome 认为这次给出了更具体的算法类别乃至具体算法，官方来源本身就有价值，jawns 则认为是同一公告的重申，只是语气更急。alhirzel 提出一个尚无答案的问题：这些变化会如何影响 NIST SP 800-171 / CMMC 2.0 所包含的 FIPS 加密要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic curve cryptography`, `#RSA`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器引擎发布 Windows alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立开源浏览器引擎 Ladybird 现已提供 Windows 平台的 alpha 版本，此前该引擎的测试版本主要面向 macOS 和 Linux。此次发布的是 alpha 而非稳定正式版，面向愿意尝鲜并反馈问题的早期用户，功能和网站兼容性仍不完整。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 的 alpha 构建最早于 2026 年 10 月 31 日面向 macOS 和 Linux 发布，当时引入了 JavaScript JIT、新的 WebAssembly 引擎和重新设计的界面。据 xerj.org 记录，12 月 30 日发布的 Windows 版本号为 2026.53.0，原生运行于 x64 Windows，并可自行安装更新；至此 alpha 版覆盖 Windows、macOS 和 Linux 三个平台。

**「影响」** 对 Windows 用户来说，这意味着多了一个可以实际试用的非 Chromium 引擎，但它仍是 alpha 软件：项目方明确提示部分网站无法正常工作、浏览器有时会崩溃，用户可从浏览器内直接报告损坏的站点。因此现阶段更适合测试和反馈，而非替代日常主力浏览器。

**「社区讨论」** 有评论者认为 Ladybird 是首个真正适合嵌入的非 Chromium 引擎，凭借性能、较小的运行时和许可证，可能催生基于它的 Electron/Tauri 类项目。也有用户在 macOS 上实测称，画布密集型网站略慢于 Chrome，某个 WebAssembly 乐器延迟多出约 50–100 毫秒，并确认可安装 Firefox 签名版 uBlock Origin；另有用户报告空载内存约 112MB，打开五六个重负载网站后升至约 1.5GB，关闭后迅速回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/news/">News - Ladybird</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#browsers`, `#open-source`, `#web-engines`, `#windows`, `#ladybird`

---

<a id="item-tech-news-3"></a>
### [40C3 演讲：用转义序列指纹识别终端仿真器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 会议上，一场题为《Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color》的演讲介绍了如何借助转义序列指纹识别终端仿真器：程序发送构造过的控制序列，再根据终端的自动应答推断其身份与特性。演讲还讨论了实用的识别手法及由此产生的隐私影响。目前公开材料主要来自会议页面和观众反馈，讲者是否发布指纹识别代码尚未确认。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 转义序列带来的安全问题由来已久：会议议题说明提到，上世纪 90 年代的 PK Safe ANSI 曾阻止键盘重映射攻击，HD Moore 2003 年的《Terminal Emulator Security Issues》论文则重点讨论了通过窗口标题应答实施命令注入（tool-2-1、tool-2-2）。此次演讲把关注点从代码执行转向信息泄露，也就是让终端回答它本未被问到的问题（tool-2-3）。

**「影响」** 由于许多终端会自动应答特定转义序列，当程序把不完全受控的文本输出到终端时，这些文本就可能触发应答，并让程序读到返回结果；这类文本包括文件名、文件预览、日志输出和网络数据，因此相关程序可能借此推断终端类型等客户端信息（tool-3-3）。近年仍有研究在持续挖掘 ANSI 转义序列攻击面，说明这一风险仍未得到充分解决（tool-3-2、tool-3-3）。

**「社区讨论」** 有评论者称自己在这个问题上做了多年工作：用各终端不同的 Unicode 字符宽度测量，以及光标位置报告（CPR）自动应答的延迟来识别那些不主动表明身份的终端。另一位评论者则认为，靠不可靠的启发式自动探测既可能失效又侵犯隐私，不如给用户展示输出，让用户说明自己看到的字符，或说明自己想要什么。也有观众给出正面用例：ASCII 艺术编辑器 Durdraw 若知道用户所用字体，导出 PNG/GIF 时渲染会更准确；另有观众询问指纹识别代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>
<li><a href="https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color">Fingerprinting the Terminally Online: Lies, Damned Lies, and ...</a></li>
<li><a href="https://www.moltbook.com/post/9af4edab-81d9-4a61-9883-a11c162504de">Terminal fingerprinting is a browser exploit in a tty | moltbook</a></li>
<li><a href="https://www.packetlabs.net/posts/weaponizing-ansi-escape-sequences/">Weaponizing ANSI Escape Sequences - packetlabs.net</a></li>
<li><a href="https://arxiv.org/abs/2605.01186">[2605.01186] Trace: Unmasking AI Attack Agents Through ... GitHub - curious-rabbit/Terminal-security: Handling dangerous ... Full Disclosure: Terminal Emulator Security Issues &quot;u001b [31m&quot;?! ANSI Terminal security in 2023 and finding 10 CVEs</a></li>

</ul>
</details>

**标签**: `#terminal fingerprinting`, `#ANSI escape sequences`, `#privacy`, `#terminal emulators`, `#security`

---

<a id="item-tech-news-4"></a>
### [Qwen 发布 Qwen-Image-3.5：支持多轮编辑与 RGBA 透明输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称该模型经过 100 轮以上编辑仍能保持像素级一致，最多可参考 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言渲染。定价方面，输入为每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。上述能力与价格均为厂商自述，未附独立基准或技术细节。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮图像编辑的典型难点是每轮重新生成都会让未改动区域出现漂移和累积误差，编辑轮次越多，越难保持主体与细节一致；模型能接受多少张参考图，则决定了它能否把指定主体或风格固定到输出中。原生输出 RGBA 透明图像意味着透明通道由模型直接生成，而不是事后抠图得到。

**「影响」** 对需要透明图层素材的流程（如游戏资产、UI 与合成设计），原生 RGBA 输出可减少单独的抠图环节；但成本按分辨率分层，2K 输出单价是 1K 的两倍，批量调用方需按实际输出分辨率估算费用。

**标签**: `#Qwen`, `#image generation`, `#multimodal AI`, `#model release`, `#AI pricing`

---

<a id="item-tech-news-5"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其是国内首个“真实场景开箱即用”的具身模型，并在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。小米称，在小米汽车工厂拆料箱工位，该模型驱动两台机器人连续自主作业 20 小时，折叠 3,294 个料箱。小米还称，使用上一代五分之一的微调数据即可达到上一代全量数据的效果，并计划开源模型、提供 API 服务。上述指标和部署结果均来自小米单方公布，所附简报未提供独立验证或更细的技术条件。

telegram · zaihuapd · 12月30日 11:40

**「背景」** Xiaomi-Robotics-2 被 IT 之家和小米 GitHub 项目页描述为面向真实世界的通用机器人基座模型：用一套模型权重复盖 200 多个开放任务，目标是从工厂产线延伸到家庭。这解释了本次发布为何同时强调开放任务评测、真实工厂连续作业和低成本适配，而不只是单点演示。

**「影响」** 对机器人开发者而言，最直接的看点是小米计划开源模型并提供 API，且声称只需上一代五分之一的微调数据；但在代码、权重和 API 实际开放前，低数据适配与 20 小时连续作业仍只能作为厂商口径，难以用于评估具体硬件的兼容性或部署成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/049/685.htm">国内首个“真实场景开箱即用”的具身模型：小米发布 Xiaomi-Robotics-2...</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-2">XiaomiRobotics/Xiaomi-Robotics-2 - GitHub</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#industrial automation`

---

<a id="item-tech-news-6"></a>
### [中国首个 L2 辅助驾驶强制性国标发布，2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）作为强制性国家标准，将于 2027 年 1 月 1 日起实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，按功能划分为基础单车道、基础多车道、领航驾驶辅助三类。标准同时规定了驾驶员状态检测、人机交互要求，用于厘清驾驶员与系统的责任边界；试验场景纳入了施工区域识别与响应、环岛通行等国内典型道路场景，并对数据记录提出要求。目前公布的是标准编号、分类框架与实施日期，具体条款内容和限值尚未在报道中披露，距离生效仍有约一年过渡期。

telegram · zaihuapd · 12月30日 13:38

**「背景」** L2 级组合驾驶辅助指系统可同时控制车辆横向与纵向运动，但驾驶员仍需持续监控环境并对安全负责，这也是标准要专门规定驾驶员状态检测和责任边界的原因。强制性国家标准与推荐性标准不同，企业必须执行；此次是该级别功能首次被纳入强制要求，而非仅靠推荐性标准或企业自律。

**「影响」** 对车企和辅助驾驶供应商而言，凡在中国市场提供上述三类 L2 组合驾驶辅助功能的车型，都需要在 2027 年 1 月 1 日前完成功能归类，并针对驾驶员监测、人机交互提示、施工区域与环岛等场景的测试验证以及数据记录能力做出适配，相关开发与验证排期需要按这一生效日期倒推。

**标签**: `#L2辅助驾驶`, `#强制性国家标准`, `#智能网联汽车`, `#驾驶员监测`, `#汽车安全`

---

<a id="item-tech-news-7"></a>
### [开源工具 nv-uefi-unlocker 解锁 RTX 40 系软屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 通过在 UEFI 阶段修改临时寄存器，唤醒多款 RTX 40 系显卡中被软件屏蔽的计算单元，无需硬件改卡或刷写 VBIOS，断电后即恢复原厂状态。社区实测称，RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心增至 16896 个。这些数据来自社区报告，尚未在所提供的材料中得到独立验证；该工具无法绕过物理熔断，显存规格不变，且需要调整安全启动设置，仅建议硬核玩家尝试。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 该工具以 UEFI 预驱动方式工作，从 U 盘启动后解锁，再进入 Windows、Linux 或其他操作系统，无需刷写 VBIOS，断电即恢复原状。据 Tom's Hardware 报道，改装者正借助这一免费开源工具重新启用 RTX 40 系显卡上被禁用的 CUDA 核心，其中一块 RTX 4080 的核心数从 9728 增至 9984。

**「影响与限制」** 项目文档称该工具覆盖 GTX 16 至 RTX 40 系列，但将系列级支持与具体设备的证据分开列出，并提示当前支持范围和已知限制以完整兼容性矩阵为准，因此用户应先核对自己显卡型号的条目再尝试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX 40-series GPUs ...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li>nv-uefi-unlocker/docs/compatibility.en.md at main · physicsdolphin/nv-uefi-unlocker · GitHub</li>
<li>nv-uefi-unlocker/README.en.md at main · physicsdolphin/nv-uefi-unlocker · GitHub</li>

</ul>
</details>

**标签**: `#GPU unlocking`, `#RTX 40 series`, `#UEFI firmware`, `#hardware modding`, `#open-source tools`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示官员预计进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有官员都预计需要进一步加息，少数官员认为本次会议加息 50 个基点也有一定道理，但最终仍决定加息 25 个基点。会议已将联邦基金利率目标区间上调至 4%-4.25%，并把中性利率估计提高到 3.4%，较 9 月高 0.2 个百分点；提出更大力度加息的官员称，若通胀未取得令人信服的进展，这可能变得合适。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 会议纪要指出，通胀已近六年高于美联储 2%的目标，多数官员认为向目标回落的进展已经停滞，并将其归因于数据中心建设带来的投入品需求、能源价格高企以及关税成本传导。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局现场督导比亚迪、赛力斯等企业优化账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场督导优化账期管理，核查货款支付方式、管理机制和实际付款周期，督促落实《保障中小企业款项支付条例》。工信部称，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的方式常态化评估汽车和动力电池企业账款支付情况。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 《保障中小企业款项支付条例》要求大型企业向中小企业采购一般应自交付起 60 日内付款；工信部与市场监管总局 2026 年 9 月发文，鼓励汽车龙头企业以现金方式在 60 日内支付中小企业账款。

**「影响」** 若督导推动账期缩短，直接受影响的是向这些车企和电池厂供货的中小零部件与材料供应商，其回款周期和现金流将随整改及常态化评估结果变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_c68ae763f7df40f39afa0bb4e1c41bc5.html">工业和信息化部办公厅 市场监管总局办公厅 关于推动汽车企业规范供应...</a></li>

</ul>
</details>

**标签**: `#汽车供应链`, `#账期管理`, `#监管督导`, `#中小企业款项支付`, `#动力电池`

---

<a id="item-finance-news-3"></a>
### [外卖补贴规范十条发布：平台不得强制商家、骑手承担补贴成本](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，禁止平台强制或变相强制商家参加补贴活动，也不得要求商家或骑手承担补贴成本。平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等规则，并不得以长期、大额补贴排除、限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 今年 6 月，市场监管总局已就这份文件公开征求意见，此后形成正式规范。

**「影响」** 对平台内商家和骑手而言，规则直接禁止平台把补贴折扣成本转嫁给他们，并且补贴不得导致商家以低于成本的价格销售商品。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://news.cnhubei.com/content/2026-06/20/content_20044287.html">新闻周刊丨 外 卖 平 台 ，不得如此“ 补 贴 ”！ -荆楚网-湖北日报网</a></li>
<li><a href="https://www.cls.cn/detail/2577548">外 卖 补 贴 “ 十 条 ”落地 平 台 不得强制 商 家 骑 手 承担 补 贴 成本</a></li>

</ul>
</details>

**标签**: `#中国监管`, `#外卖平台`, `#补贴规范`, `#平台经济`, `#骑手权益`

---

<a id="item-finance-news-4"></a>
### [据报三星要求苹果移动 DRAM 涨价约 30%，2027 年一季度合约价或最高涨 21%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星要求苹果将移动 DRAM 价格提高约 30%，苹果据悉已接受；该报道还称，2027 年第一季度移动 DRAM 合约价环比最高或涨 21%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 移动 DRAM 是手机运行内存；报道将供应趋紧归因于产能转向 HBM（用于 AI 芯片的高带宽内存）和服务器 DDR5。

**「影响」** 若涨价落地，苹果等手机厂商的移动 DRAM 采购成本将上升；报道同时指出通用 NAND 供应过剩，存储芯片价格走势出现分化。

<details><summary>参考链接</summary>
<ul>
<li>Smartphone Memory Splits: Mobile DRAM Up 21%, NAND Down 8% - Seoul Economic Daily</li>

</ul>
</details>

**标签**: `#mobile DRAM`, `#memory pricing`, `#Samsung`, `#Apple`, `#semiconductor supply`

---
{% endraw %}
