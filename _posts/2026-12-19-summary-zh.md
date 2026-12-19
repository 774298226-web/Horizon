---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

{% raw %}
> 从 28 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 模型 28 小时从零写出内核，达峰值 97%](#item-tech-news-1) ⭐️ 9.0/10
2. [AI 编码助手在技术用户和非技术用户中的不同看法](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic 宣布从下一代模型起屏蔽 Claude 的大模型预训练研究](#item-tech-news-3) ⭐️ 7.0/10
4. [腾讯 WorkBuddy 集成阿里 Qwen4-Max 模型](#item-tech-news-4) ⭐️ 7.0/10
5. [复旦大学团队研制可吞服“面条电池”](#item-tech-news-5) ⭐️ 7.0/10
6. [微软调整 Windows 驱动认证：2027 年下半年起生产驱动须经 WHCP 签名](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 模型 28 小时从零写出内核，达峰值 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 9.0/10

OpenAI 的模型通过与芯片公司 Etched 的合作，在 28 小时内从零开始开发并优化了新的硅片内核，达到了 97%的峰值效率。

telegram · zaihuapd · 12月19日 04:18

**「背景信息」** OpenAI 与芯片公司 Etched 合作，展示了其模型在 28 小时内自动开发并优化推理软件的能力。这一突破表明，AI 模型在芯片内核开发领域具有巨大潜力，尤其是在处理不熟悉的硬件架构时。Etched 公司设计的芯片架构允许其数学块在低于大多数 AI 芯片一半的电压下运行，这有助于提高能效。

**「影响」** OpenAI 的模型通过 28 小时从零开始开发并优化了新的硅片内核，达到了 97%的峰值效率，这一突破将显著提高芯片的性能和效率，对整个技术行业产生深远影响。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-models-etched-chips-97-percent-roofline-28-hours">OpenAI models get unfamiliar chips to 97% of peak speed in 28 hours</a></li>
<li>Etched</li>
<li>Etched Says New Chip Design Runs Math Blocks at Half Voltage — AI Insiders</li>
<li>Transformer Chip Startup Etched Exits Stealth: $800M Raised, $1B in Contracts</li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-models-etched-chips-97-percent-roofline-28-hours">OpenAI models get unfamiliar chips to 97% of peak speed in 28 hours</a></li>

</ul>
</details>

**标签**: `#AI`, `#Software Engineering`, `#Chip Development`, `#OpenAI`, `#Machine Learning`

---

<a id="item-tech-news-2"></a>
### [AI 编码助手在技术用户和非技术用户中的不同看法](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 7.0/10

文章讨论了技术用户和非技术用户对 AI 编码助手的看法差异，由 Maciej Cegłowski 提出。在 AI 编码助手的使用者中，那些使用 AI 编写代码或处理数据的人坚信 AI 是一项变革性技术，而人文和社会科学领域的参与者则更倾向于将 AI 视为一个过度炒作的工具，用于大规模版权侵犯和糟糕的学生写作。

rss · Simon Willison · 12月19日 21:53

**「背景信息」** Maciej Cegłowski 是一位计算机程序员和作家，他在 AI 峰会上的发言揭示了技术用户和非技术用户对 AI 编码助手的不同看法。技术用户，特别是那些在实际工作中使用 AI 编码助手编写代码或处理数据的人，坚信 AI 是一项变革性技术。而人文和社会科学领域的参与者则更倾向于将 AI 视为一种过度炒作的技术，它将大规模版权侵犯转化为糟糕的学生写作。

**「影响」** 这种看法的差异可能导致技术用户和非技术用户在 AI 编码助手的应用和接受度上存在分歧，从而影响 AI 技术在不同领域的普及和应用。

<details><summary>参考链接</summary>
<ul>
<li>Notes From Atop the AI Summit (Idle Words)</li>
<li>Notes From Atop the AI Summit (Idle Words) | Vuink.com</li>
<li>AI Advantage Summit 2026 — Official Notes</li>

</ul>
</details>

**标签**: `#AI`, `#coding-agents`, `#technology-divide`, `#AI-impact`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [Anthropic 宣布从下一代模型起屏蔽 Claude 的大模型预训练研究](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic 宣布从下一代 Opus 模型起，将屏蔽大模型预训练数据、分词器、模型架构、优化器和扩展方面的研究。这一变化将导致应用内自动回退到早期 Claude 模型，API 开发者可选择是否启用。大部分强化学习和内核工作不受影响，但公司预计未来可能会增加更多限制。

telegram · zaihuapd · 12月19日 02:45

**「背景信息」** Anthropic 是一家专注于人工智能研究的公司，其产品 Claude 是一款大型语言模型。在 Claude Fable 5.2 和 Claude Mythos 5.2 的发布中，Anthropic 已经对模型的训练进行了调整，以实现更好的性能和安全性。这些模型的发布标志着 Anthropic 在人工智能领域的重要进展。然而，随着公司对 AI 模型预训练研究的限制，这些调整可能对未来的模型开发产生影响。

**「影响」** Anthropic 对 Claude 的大模型预训练研究实施限制，可能导致用户在请求被阻止时得到通知，并自动回退到早期 Claude 模型。这可能会对用户的研究和开发工作造成不便，尤其是那些依赖于大模型能力的用户。

**「社区讨论」** 目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">Introducing Claude Fable 5.2 and Claude Mythos 5.2 \ Anthropic</a></li>
<li><a href="https://claude.com/changelog/claude-fable-5-2-and-mythos-5-2">Claude Fable 5.2 and Claude Mythos 5.2 | Claude by Anthropic</a></li>
<li><a href="https://www.anthropic.com/claude/fable">Claude Fable \ Anthropic</a></li>
<li>Expanding our safeguards on AI research \ Anthropic</li>
<li>Anthropic blocks LLM pretraining research in Claude and slows AI R&amp;D gains | LavX News</li>
<li>Anthropic delays AI model training to address safety, &quot;self improvement&quot; concerns - Ars Technica</li>
<li>Anthropic will stop Claude helping people build new AI, fearing a runaway race, but keeps that power for itself</li>
<li>Anthropic limits Claude&#x27;s LLM research capabilities over safety risks</li>
<li>Expanding our safeguards on AI research \ Anthropic</li>

</ul>
</details>

**标签**: `#AI Research`, `#Model Pre-training`, `#Anthropic`, `#Software Engineering`, `#Technology Industry`

---

<a id="item-tech-news-4"></a>
### [腾讯 WorkBuddy 集成阿里 Qwen4-Max 模型](https://www.ithome.com/1/044/423.htm) ⭐️ 7.0/10

腾讯 WorkBuddy 宣布内置阿里最新一代千问大模型 Qwen4-Max，目前仅对订阅用户开放优先调用。该模型拥有 2.4 万亿参数，具备原生视觉能力，支持百万 token 上下文窗口。

telegram · zaihuapd · 12月19日 06:25

**「背景」** Qwen4-Max 是阿里云最新一代的千问大模型，它结合了推理、原生视觉和长时间任务执行的能力。该模型支持文本、图像和视频输入，输出文本，并具有 984k 令牌的上下文窗口。Qwen4-Max 建立在混合专家（MoE）架构之上，是通义千问新一代的旗舰多模态模型。

**「影响」** 此集成将提升腾讯 WorkBuddy 的用户体验，特别是对于订阅用户，他们能够享受到更强大的 AI 模型服务，从而提高工作效率。

<details><summary>参考链接</summary>
<ul>
<li>Latest model: Qwen4-Max - QwenCloud</li>
<li>Qwen4 Max - Intelligence, Performance &amp; Price Analysis | Artificial Analysis</li>
<li>Qwen4-Max - Alibaba Cloud Model Studio - Alibaba Cloud Documentation Center</li>

</ul>
</details>

**标签**: `#AI Integration`, `#Machine Learning`, `#Software Engineering`, `#Alibaba`, `#Qwen4-Max`

---

<a id="item-tech-news-5"></a>
### [复旦大学团队研制可吞服“面条电池”](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学研究人员成功研制了一种可吞服的&\#x27;B-noodle&\#x27;面条电池，该电池长度为 5 厘米，储能 11 毫瓦时，能够为植入设备供电。这种电池使用胃液作为电解质，但受胃肠蠕动和消化液影响，只能工作 24 小时。目前，该电池已在啮齿动物和猪身上测试，未见不良反应，但尚未用于人体。

telegram · zaihuapd · 12月19日 11:44

**「背景」** 可穿戴技术和生物相容性材料是近年来科技领域的重要研究方向。可穿戴技术指的是将电子设备集成到日常穿戴物品中，以提供更便捷、更智能的使用体验。生物相容性材料则是指与生物组织相容的材料，用于医疗植入物等领域。复旦大学团队研制的可吞服“面条电池”正是这一领域的一项创新成果，它利用胃液作为电解质，为植入设备供电，展示了生物相容性材料和可穿戴技术在医疗领域的应用潜力。

**「影响」** 这项研究在可穿戴技术和生物相容性材料领域取得了重要进展，为植入设备提供了一种新的能源解决方案，具有潜在的高影响。然而，由于锌用量接近人体安全摄入上限且测试时间较短，目前该技术尚未达到突破性水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible &quot; battery noodles &quot; used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle -like battery to power implants</a></li>
<li><a href="https://www.fudan.edu.cn/en/">Fudan University</a></li>

</ul>
</details>

**标签**: `#Wearable Technology`, `#Biocompatible Materials`, `#Battery Technology`, `#Implantable Devices`, `#Research`

---

<a id="item-tech-news-6"></a>
### [微软调整 Windows 驱动认证：2027 年下半年起生产驱动须经 WHCP 签名](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 7.0/10

微软宣布从 2027 年下半年开始，所有面向零售 Windows 设备的正式驱动程序必须通过硬件实验室套件（HLK）测试，并由 Windows 硬件兼容性计划（WHCP）签名认证。同时，Attestation 签名将仅保留用于测试和预发布验证，预计在 2028 年上半年逐步弃用非即插即用（non-PnP）软件驱动的 Attestation 签名。

telegram · zaihuapd · 12月19日 13:16

**「背景信息」** 微软的 Windows 硬件兼容性计划（WHCP）旨在确保硬件与 Windows 操作系统兼容。该计划包括一系列规范和政策，用于指导硬件制造商进行测试和提交产品。微软通过 WHCP 认证流程来验证硬件和驱动程序的质量和兼容性。2027 年下半年起，微软将调整 Windows 驱动认证要求，要求所有面向零售 Windows 设备的正式驱动程序必须通过 WHCP 签名。

**「影响」** 这一变化将对软件工程师和硬件开发者产生显著影响，要求他们调整开发流程以满足新的认证要求，可能会增加开发成本和时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/design/compatibility/whcp-specifications-policies">Windows Hardware Compatibility Program Specifications and ...</a></li>
<li><a href="https://learn.microsoft.com/zh-cn/windows-hardware/design/compatibility/whcp-certification-process">Windows 硬件兼容性计划认证流程 | Microsoft Learn</a></li>
<li><a href="https://www.ithome.com/1/044/590.htm">微软收紧 Win11 驱动签名：2027 年下半年起须获 WHCP 认证</a></li>

</ul>
</details>

**标签**: `#Windows Driver Certification`, `#Microsoft`, `#Software Engineering`, `#Hardware Development`, `#Technology Industry`

---
{% endraw %}
