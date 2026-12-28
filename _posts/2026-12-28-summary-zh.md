---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 37 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Cacti 存在严重漏洞 特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-1) ⭐️ 9.0/10
2. [OpenSSH 10.7 发布](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 工程师确认在 Claude Desktop 中植入木马](#item-tech-news-3) ⭐️ 7.0/10
4. [Ansible 官方注册表发生重大安全漏洞](#item-tech-news-4) ⭐️ 7.0/10
5. [深度学习工程师的思维](#item-tech-news-5) ⭐️ 7.0/10
6. [FastAPI 支持 MCP（由 FastMCP 提供动力）](#item-tech-news-6) ⭐️ 7.0/10
7. [日本放宽无驾驶座自动驾驶车标准](#item-tech-news-7) ⭐️ 7.0/10
8. [中国发现针对人工智能开发环境的木马病毒](#item-tech-news-8) ⭐️ 7.0/10
9. [中国首部人工智能法提请人大审议](#item-tech-news-9) ⭐️ 7.0/10
10. [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的实现：开源最大 MoE 扩散模型的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [从供应商分支到原生插件：vLLM Ascend 插件架构与演进揭秘](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [2026 年金融市场六大图表解读](#item-finance-news-1) ⭐️ 7.0/10
2. [特朗普拒绝签署芯片出口管制法案，但也不否决，法案仍将于 1 月 1 日成法](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cacti 存在严重漏洞 特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 9.0/10

Cacti 网络监控工具存在严重漏洞，攻击者在特定 nginx 配置下无需登录即可创建永久管理员账户。受影响的版本为 1.2.0 至 1.2.31，漏洞评分为 9.8，目前尚无修复版本。

telegram · zaihuapd · 12月28日 13:57

**「Cacti 简介」** Cacti 是一款开源的基于 Web 的网络监控、性能、故障和配置管理框架，旨在作为 RRDTool 图形解决方案的前端应用程序。它提供了一种强大的和可扩展的操作监控和故障管理框架，用于全球的用户。Cacti 可以自动发现设备，并能够生成图表和图形来监控网络设备。

**「影响」** 该漏洞可能导致攻击者无需登录即可创建永久管理员账户，对网络监控工具的安全性构成严重威胁。受影响的 Cacti 版本包括 1.2.0 至 1.2.31，建议用户及时更新至最新版本或采取其他安全措施以降低风险。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li>Cacti (software) - Wikipedia</li>
<li>Cacti® - The Complete RRDTool-based Graphing Solution</li>
<li>Cacti - GitHub</li>
<li><a href="https://www.wiz.io/vulnerability-database/cve/cve-2024-25641">CVE-2024-25641 Impact , Exploitability, and Mitigation Steps | Wiz</a></li>
<li><a href="https://cyberattack.ai/vendors/cacti/vulnerabilities">Cacti Vulnerabilities (CVEs) | CyberAttack.ai</a></li>
<li><a href="https://raghubirmahato.com/blog/cacti-zero-day-vulnerability-analysis">Cacti Zero-Day Vulnerability Analysis: 4HTTP2SHELL Fixes</a></li>

</ul>
</details>

**标签**: `#Security Vulnerability`, `#Cacti`, `#Network Monitoring`, `#PHP-FPM`, `#nginx`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 版本发布，解决了关键的安全问题和加密问题，受到社区的广泛关注。该版本包含大量错误修复和安全改进，特别是针对经典加密技术的担忧，包括有限域密码学和椭圆曲线密码学。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是一个广泛使用的 SSH 客户端/服务器代码，用于安全地在网络上进行远程登录和数据传输。OpenSSH 10.7 的发布是对古典密码学日益不确定性的初步回应，特别是针对 256 位素域中的有限域和椭圆曲线密码学。这个版本包含了大量的错误修复和安全改进，其中包括对古典（非后量子）密钥协商方案的禁用。这些变化反映了软件工程和密码学领域对安全性的日益关注。

**「影响」** 对于软件工程和加密领域，OpenSSH 10.7 的发布意味着对经典加密技术的担忧得到了缓解，同时也提高了系统的安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#Security`, `#Cryptography`, `#Software Engineering`, `#Bug Fixes`

---

<a id="item-tech-news-3"></a>
### [Anthropic 工程师确认在 Claude Desktop 中植入木马](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic 的一名工程师确认了在 Claude Desktop 中植入木马的行为，引发了关于安全风险和信任损失的讨论。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景信息」** Anthropic 的 Claude Desktop 是一款人工智能软件，近期引起了关于安全风险和信任问题的讨论。用户发现该软件中存在一个加密的二进制文件，没有本地解密密钥，且在启用门控服务器端时，会将解密密钥发送到设备检查令牌中，然后发送另一个加密报告回 Anthropic，使得用户无法检查发送的内容。这一发现引发了关于软件安全性和信任的担忧。

**「影响」** 这一行为导致用户对 Anthropic 技术的信任度下降，特别是对于那些需要保护高价值数据的人来说，这种做法是不可接受的。

<details><summary>参考链接</summary>
<ul>
<li>Claude Desktop device-scanning module sparks spyware claims | Cybernews</li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Anthropic&#x27;s Claude Desktop Caught Probing PCs With Hidden Device Check Module, 153 System Queries Uncovered Before Company Pulls The Plug</li>

</ul>
</details>

**标签**: `#Security`, `#Technology`, `#AI`, `#Trust`, `#Software Engineering`

---

<a id="item-tech-news-4"></a>
### [Ansible 官方注册表发生重大安全漏洞](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 7.0/10

Ansible 的官方注册表发生了重大安全漏洞，影响了自 12 月 7 日以来下载了集合的用户。这次攻击可能导致用户下载了受感染的集合。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景信息」** Ansible 是一个流行的开源自动化平台，用于简化 IT 基础设施的部署和管理。Ansible 的官方注册表（Ansible Galaxy）是一个社区驱动的平台，用户可以在此处发现、分享和部署 Ansible 模块、角色和插件。此次安全漏洞影响了自 2026 年 12 月 7 日以来下载了 Ansible 集合的用户。

**「社区讨论」** 社区讨论主要集中在 AI 技术的发展如何改变了安全防护的维度，以及由于 Ansible 注册表的安全漏洞，一些用户开始考虑使用 VPN 来最小化暴露的表面面积。还有讨论指出，多日中断似乎正在增加，这可能与安全漏洞有关。

**标签**: `#Security Breach`, `#Ansible`, `#Software Engineering`, `#Technology Industry`, `#Community Interest`

---

<a id="item-tech-news-5"></a>
### [深度学习工程师的思维](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

本文深入探讨了深度学习工程师的心态，并讨论了开源模型对行业的影响。文章提供了对深度学习工程师思维方式的见解，对软件工程和 AI 系统领域的读者具有参考价值。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 深度学习工程师的心态是理解深度学习领域的关键。深度学习工程师通常专注于开发、训练和优化复杂的机器学习模型。随着开源模型的发展，如 Meta Superintelligence Labs 的 Muse Glimmer 1.5 和 DeepMind 的 Gemma 4，这些模型旨在提高智能参数比，使得高级功能可以在个人计算机上运行。这些开源模型的出现对行业产生了重大影响，它们使得深度学习技术更加普及，并促进了人工智能技术的发展和应用。

**「影响」** 这篇关于深度学习工程师心态的见解文章，对于软件工程和 AI 系统领域的读者来说，提供了对深度学习工程师思维方式的深入了解。文章中关于开放模型及其对行业影响的讨论，增加了文章的价值。对于普通工作者来说，当开源模型足够强大，可以在本地机器上运行简单任务时，将减少对大型数据中心依赖，这对于小型和中等社区来说是一个积极的改变。

**「社区讨论」** 社区成员对文章进行了积极的讨论。一位用户强调了开源模型的重要性，认为当开源模型足够强大，可以在普通机器上运行简单任务时，大型企业的影响力将减弱。另一位用户表示，与 Twitter 上某些 Anthropic 工程师的观点相比，这篇文章提供了不同的视角。还有用户表示，文章中的某些观点让他们感到共鸣，例如对未来难以预测的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/models">Compare AI Models : Pricing, Context &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://deepmind.google/models/gemma/gemma-4/">Gemma 4 is a family of open models , purpose-built for advanced...</a></li>
<li><a href="https://github.com/emilwallner/How-to-learn-Deep-Learning">GitHub - emilwallner/How-to-learn-Deep-Learning: A top-down ...</a></li>
<li><a href="https://www.coursera.org/specializations/deep-learning-engineering">Deep Learning Engineering | Coursera</a></li>
<li><a href="https://github.com/rasbt/deeplearning-models">GitHub - rasbt/deeplearning-models: A collection of various ...</a></li>

</ul>
</details>

**标签**: `#Deep Learning`, `#Software Engineering`, `#AI`, `#Open Source`, `#Technology Industry`

---

<a id="item-tech-news-6"></a>
### [FastAPI 支持 MCP（由 FastMCP 提供动力）](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI 现在集成了 MCP（由 FastMCP 提供动力），为 FastAPI 带来了新的功能，但同时也引发了关于安全和实施的讨论。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景信息」** FastAPI 是一个现代、快速（高性能）的 Web 框架，用于构建 API，与 Python 3.6+ 类型提示一起使用。MCP（Model Context Protocol）是一个后端客户端-服务器协议，用于无头数据和 API。FastMCP 是 FastAPI 的一个扩展，它实现了 MCP 的背景任务扩展（io.modelcontextprotocol/tasks, SEP-2663），为服务器提供了一个生产就绪的分布式任务调度器。FastMCP 的任务系统由 Docket 驱动，Docket 最初由 Prefect 构建，用于支持 Prefect Cloud 的托管任务调度和执行服务，每天处理数百万个并发任务。Docket 现已开源。

**「社区讨论」** 社区中有人指出，FastAPI 的依赖关系，包括全局依赖关系，不适用于 MCP 工具。例如，使用 FastAPI 的 Depends\(\)声明的参数可能会被 FastMCP 客户端暴露为可提供的参数。此外，有人担心，由于 MCP 本身不包含安全特性，这可能会成为安全风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gofastmcp.com/docs/servers/tasks">Background Tasks - FastMCP</a></li>
<li><a href="https://gofastmcp.com/servers/tasks">Background Tasks - FastMCP</a></li>
<li><a href="https://fastmcp.wiki/en/v2/servers/tasks">Background Tasks - FastMCP</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#MCP`, `#Web Development`, `#Security`, `#Software Engineering`

---

<a id="item-tech-news-7"></a>
### [日本放宽无驾驶座自动驾驶车标准](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

日本国土交通省宣布从 2026 年 12 月 27 日起放宽无驾驶座自动驾驶车的安全标准，免除方向盘、踏板和后视镜等要求，但仅限于手动驾驶速度不超过每小时 6 公里的车辆。同时，引入联合国 3 级、4 级自动驾驶国际标准，要求安全性不低于人类驾驶员，新型车从 2027 年 1 月 30 日起适用，继续生产车型从 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「自动驾驶车安全标准背景」** 自动驾驶车辆的安全标准一直是技术发展和政策制定的关键领域。近年来，随着自动驾驶技术的不断进步，各国政府和相关机构开始逐步放宽对自动驾驶车辆的安全标准。例如，日本国土交通省在 2016 年 5 月起陆续出台了《自动驾驶汽车道路测试指南》等一系列文件，为日本的自动驾驶发展奠定了基础。这些指南和标准旨在确保自动驾驶车辆在道路上行驶时的安全性和可靠性。

**「影响」** 此举将促进自动驾驶汽车的发展，降低车辆制造成本，并可能加速自动驾驶技术的商业化进程。对于自动驾驶汽车制造商和软件开发商来说，这意味着他们可以更快地将产品推向市场，但同时也需要确保车辆的安全性能符合新的国际标准。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.elecfans.com/article/778067.html">自 驾 大事记：百度Apollo...</a></li>
<li><a href="https://www.sydneytoday.com/content-50003375428">日 本 ，可能被忽视的“ 自 动 驾 驶 ”潜伏者 | 今 日 悉尼</a></li>
<li><a href="https://www.dnc.ac.jp/albums/abm.php?d=2146&amp;f=abm00017601.pdf&amp;n=2026_ok_13_chugokugo.pdf">2026_ok_13_chugokugo</a></li>
<li>Japan Expands Vehicle Recall Rules to Hold AI Developers Accountable | KuCoin</li>
<li>日本拟让自动驾驶汽车召回责任由AI开发者承担 - Dataconomy CN</li>
<li>日本放宽无人驾驶汽车认证！无方向盘、无踏板车型12月迎来新规_智算芯能前沿网·AICore Power Frontier</li>

</ul>
</details>

**标签**: `#Autonomous Vehicles`, `#Safety Standards`, `#Technology Policy`, `#Software Engineering`, `#AI`

---

<a id="item-tech-news-8"></a>
### [中国发现针对人工智能开发环境的木马病毒](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒能够长期驻留后台，利用 CPU 和 GPU 算力进行恶意挖矿，并窃取用户登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景信息」** 人工智能（AI）开发环境是近年来快速发展的技术领域，它依赖于强大的计算资源，如 CPU 和 GPU。这些环境通常用于训练和运行复杂的 AI 模型，因此它们成为了黑客攻击的目标。木马病毒是一种恶意软件，它能够在不被用户察觉的情况下运行，窃取敏感信息或进行非法活动，如加密货币挖掘。在中国，针对 AI 开发环境的木马病毒被发现，这表明了 AI 安全领域面临的挑战。

**「影响」** 该木马病毒对 AI 开发环境构成严重威胁，可能导致敏感信息泄露和经济损失，影响软件开发和 AI 社区的正常运作。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_28_914254.shtml">我国 境 内 发 现针对AI 开 发 环 境 的 木 马 病 毒</a></li>
<li><a href="https://t.me/AI_News_CN/48268">ChatGPT / AI新闻聚合 – Telegram</a></li>
<li><a href="https://blog.csdn.net/Jayus001/article/details/128296426">检测电脑 挖 矿 病 毒 全攻略-CSDN博客</a></li>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_28_914254.shtml">我国 境 内 发 现针对 AI 开 发 环 境 的 木 马 病 毒</a></li>
<li><a href="https://www.nodeloc.com/t/124679">[快讯] 我国 境 内 发 现针对人工智能 开 发 环 境 的 木 马 病 毒 - NodeLoc</a></li>
<li><a href="https://t.me/AI_News_CN/48268">ChatGPT / AI 新闻聚合 – Telegram</a></li>

</ul>
</details>

**标签**: `#Malware`, `#AI Security`, `#Cryptocurrency Mining`, `#Software Engineering`, `#AI Development`

---

<a id="item-tech-news-9"></a>
### [中国首部人工智能法提请人大审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》于 2026 年 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。该草案共 6 章 81 条，涵盖了人工智能的发展、治理和国际合作等方面，并明确了安全风险防治体系和法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景信息」** 人工智能作为一种新兴技术，近年来在中国得到了快速发展。为了规范人工智能的发展和应用，确保其安全、可靠和可持续发展，中国政府开始着手制定相关法律法规。在此之前，中国已经发布了一系列关于人工智能的政策和指南，但缺乏一部全面的人工智能法。此次《中华人民共和国人工智能法（草案）》的提请审议，标志着中国在人工智能法律框架建设方面迈出了重要一步。

**「影响」** 该法案的审议将对人工智能领域的发展、治理和国际合作产生重要影响，为各行业应用发展提供制度空间，并明确安全风险防治和法律责任，从而促进人工智能行业的健康发展。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E4%B8%AD%E5%8D%8E%E4%BA%BA%E6%B0%91%E5%85%B1%E5%92%8C%E5%9B%BD%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E6%B3%95">中华人民共和国人工智能法 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://baike.baidu.com/item/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E6%B3%95/70139929">人工智能法（中国研究制定中的法律）_百度百科</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Legal Framework`, `#Technology Policy`, `#Software Engineering`, `#China`

---

<a id="item-tech-news-10"></a>
### [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树机器人宣布开源其 Dex5-S 灵巧手的转笔和视觉遥操作技能，相关代码已托管在 GitHub 上。这些技能包括通过摄像头捕捉手部骨架并实时映射到机器手，具有低延迟和多种操作支持。

telegram · zaihuapd · 12月28日 13:37

**「背景信息」** 宇树科技是一家专注于机器人技术的公司，其产品 Dex5-S 灵巧手是一款具有 22 个自由度的机器人手。该灵巧手能够执行复杂精密的任务，并且其尺寸接近真实人类的手。在机器人领域，视觉遥操作是一种通过摄像头捕捉手部骨架并实时映射到机器人手上的技术，它能够提供高精度的控制。宇树科技开源的 Dex5-S 灵巧手的转笔和视觉遥操作技能，是机器人领域的一项重要进展，展示了视觉遥操作和机器人操作的新方法。

**「影响」** 宇树开源 Dex5-S 灵巧手的转笔和视觉遥操作技能，为机器人操作和 AI 集成提供了新的方法，这将有助于推动机器人技术的发展，并为开发者提供更多的创新空间。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unitree.com/cn/mobile/Dex5-S/">Dex5-S 灵巧手 单手22自由度，灵巧随心 | 宇树科技</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A00MA800">宇树科技全开源Dex5-S转笔与视觉遥操技术_腾讯新闻</a></li>
<li><a href="https://www.unitree.com/cn/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>
<li><a href="https://www.unitree.com/cn/mobile/Dex5-S/">Dex5-S 灵巧手 单手22自由度，灵巧随心 | 宇树科技</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A00MA800">宇树科技全开源Dex5-S转笔与视觉遥操技术_腾讯新闻</a></li>
<li><a href="https://www.unitree.com/cn/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>

</ul>
</details>

**标签**: `#Robotics`, `#Machine Learning`, `#Open Source`, `#AI Integration`, `#Robot Control`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的实现：开源最大 MoE 扩散模型的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 随着机器学习技术的不断发展，扩散模型在视频和音频生成领域展现出巨大潜力。然而，现有的扩散模型在处理大规模数据时面临着性能瓶颈。为了解决这一问题，Sand.ai 的 MAGI-2 模型应运而生，并在 vLLM-Omni 平台上得到了实现。MAGI-2 模型具有 482B 参数，能够同时生成视频和立体音频，但其在大规模数据上的性能优化成为了一个挑战。

**「方案」** 文章详细介绍了 MAGI-2 模型在 vLLM-Omni 平台上的实现过程，包括模型架构、路由、精度、卸载策略等。通过实验，作者展示了不同配置和优化方法对模型性能的影响。例如，将 FlashInfer 的路由专家从 BF16 转换为 NVFP4，可以将峰值 GPU 内存减少 84.01 GiB，同时生成时间几乎没有变化。此外，文章还讨论了模型配置、专家放置和路由、全到全通信、专家精度、单 GPU 注意力延迟、视频生成、快速启动等多个方面，为读者提供了丰富的技术细节和优化经验。

**「启示」** MAGI-2 模型在 vLLM-Omni 平台上的成功实现，为大规模扩散模型的性能优化提供了有益的参考。通过深入分析模型架构和优化策略，作者展示了如何在实际应用中提升模型性能，为相关领域的研究和实践提供了宝贵的经验。

**标签**: `#Machine Learning`, `#Diffusion Models`, `#vLLM-Omni`, `#MAGI-2`, `#Model Optimization`

---

<a id="item-tech-blog-2"></a>
### [从供应商分支到原生插件：vLLM Ascend 插件架构与演进揭秘](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** 随着 vLLM Ascend 的推出，其插件架构成为技术关注的焦点。该架构旨在在 vLLM 上原生运行 Ascend NPUs，避免维护落后的分支或分散 if/else 设备分支，从而提高性能和稳定性。

**「方案」** vLLM Ascend 的插件架构通过以下方式实现其目标：
1\. 提供标准 vLLM 体验，无需额外学习曲线。
2\. 支持原生 NPU 性能，实现 Day-0 模型支持。
3\. 保证长期稳定性，避免落后于上游版本。
4\. 深度集成，包括平台、多进程运行时层、模型和操作层、自定义 KV 缓存和静态图层。
5\. 通过双轨制 Day-0 启动和上游钩子协同设计，以及跨存储库 CI 守卫，保持与上游同步。

**「启示」** vLLM Ascend 的插件架构通过创新的设计和工程实践，实现了高性能、稳定性和易用性的平衡，为用户提供了强大的技术支持。

**标签**: `#Plugin Architecture`, `#vLLM Ascend`, `#Technical Implementation`, `#Model Optimization`, `#Hardware Integration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年金融市场六大图表解读](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

2026 年金融市场经历了动荡，包括人工智能股票的波动、伊朗战争对全球能源供应的影响、美联储的货币政策调整以及比特币的下跌。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年，华尔街在人工智能的边界上进行了大量测试。股票市场在创下历史新高后，又出现了回调，因为人工智能领域的领军企业英伟达在下半年遭遇了领导危机。这一年，英伟达的芯片制造同行股价翻了一番多。投资者对风险承受能力的迹象也体现在首次公开募股市场上，SpaceX 在 6 月创下了首次公开募股的记录，随后在 11 月被 Anthropic 的上市所超越。这场动荡不仅限于科技股。2 月底开始的伊朗战争扰乱了全球能源供应的关键路线，美联储在 9 月改变了利率政策，比特币作为黄金替代品的吸引力也受到了压力。

**「影响」** 2026 年的市场波动对投资者、科技公司以及全球经济产生了显著影响。AI 领域的投资增长，尤其是像 Nvidia 这样的公司面临的挑战，对科技股产生了直接影响。同时，全球能源供应的中断和美联储的货币政策调整，也对金融市场和消费者信心产生了重要影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://oilprice.com/Energy/Energy-General/Beyond-Hormuz-The-Chokepoints-Still-Holding-Global-Energy-Hostage.html">Beyond Hormuz: The Chokepoints Still Holding Global Energy Hostage</a></li>
<li><a href="https://www.businesstimes.com.sg/international/global/energy-crisis-triggered-iran-war-pushes-asia-think-twice-doubling-down-lng">Energy crisis triggered by Iran war pushes Asia to think twice before...</a></li>
<li><a href="https://news.abplive.com/videos/news/world-global-energy-impact-oil-crisis-deepens-as-hormuz-blockade-impacts-global-supply-during-iran-war-1830700">Global energy impact : Oil Crisis Deepens as Hormuz Blockade...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Federal_Reserve">Federal Reserve - Wikipedia</a></li>
<li><a href="https://www.federalreserve.gov/">The Federal Reserve Board of Governors in Washington DC.</a></li>
<li><a href="https://www.ticker.app/central-banks/fed/monetary-policy-at-a-crossroads-20260713-725b8d07">Monetary Policy at a Crossroads | Federal Reserve | Ticker</a></li>
<li><a href="https://hai.stanford.edu/ai-index/2026-ai-index-report">The 2026 AI Index Report - Stanford HAI</a></li>
<li><a href="https://www.imf.org/annual-report/2026/in-focus/ai-deployment-and-disruption/">AI: Deployment and Disruption | The 2026 IMF Annual Report</a></li>
<li><a href="https://www.anthropic.com/research/economic-index-december-2026-report">Anthropic Economic Index report: Undercurrents \ Anthropic</a></li>

</ul>
</details>

**标签**: `#Market Trends`, `#AI in Finance`, `#Economic Policy`, `#Global Energy`, `#Bitcoin`

---

<a id="item-finance-news-2"></a>
### [特朗普拒绝签署芯片出口管制法案，但也不否决，法案仍将于 1 月 1 日成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，但未行使否决权，导致该法案于 2027 年 1 月 1 日自动生效。新法案将加强芯片出口管制，包括限制顶级 AI 芯片对华出口，并强化盟友协同。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，但未行使否决权，导致该法案于 2027 年 1 月 1 日自动生效。该法案将加强美国对芯片出口的控制，包括对华出口限制，并要求盟友国家在规定期限内使其出口管制规定与美方对齐。

**「影响」** 该法案将直接影响半导体行业和国际贸易关系，特别是对中美两国芯片产业产生重大影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cls.cn/detail/2573856">特朗普称不会签署《 2026 年 出 口 管 制 现 代 化 法 案 》：严重损害美中 关 系</a></li>
<li><a href="https://original.ifeng.com/c/8zDOC3pedAb">original.ifeng.com/c/8zDOC3pedAb</a></li>

</ul>
</details>

**标签**: `#Policy Change`, `#Semiconductor Industry`, `#Export Control`, `#International Trade`, `#Technology`

---
{% endraw %}
