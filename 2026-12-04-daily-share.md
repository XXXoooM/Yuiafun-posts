---
title: "2026-12-04 大模型动态"
published: 2026-12-04 10:01:03 +0800
description: "2026年12月04日 大模型动态，包含最新技术动态"
image: "https://images.xxapi.cn/images/acg/pc/t01d9d19937b93bba5c.jpg"
tags:
  - 大模型
  - LLM
  - 技术动态
  - 每日分享
  - AI生成
category: "技术"
---

# 2026年12月04日 大模型动态

## 今日概要

According to the sources, as of today, 2026-12-04, the latest updates on LLMs include: Anthropic's release of the Claude 3 series in March 2024, which includes Haiku, Sonnet, and Opus models, with Opus surpassing GPT-4 in various dimensions. In June 2024, Anthropic announced plans for frequent updates to the Claude 3 series, introducing new features like tool usage, interactive coding, and advanced agent capabilities. The sources also mention updates to various models like GPT-4.5, Gemini 2.0, and Qwen3, highlighting advancements in world knowledge, agent capabilities, and multi-language performance respectively. These updates reflect ongoing developments in the field of large language models.

---

### 1. 从ChatGPT到Claude到Gemini：大模型发展脉络 | 尺墨素笺

### 2023：军备竞赛

 3月 — OpenAI 发布 GPT-4，多模态（文本+图像输入），在各类考试中达到人类前10%水平。跨越了从"好用"到"强大"的门槛。
 3月 — Anthropic 发布 Claude 1，主打安全性和"Constitutional AI"，一种不依赖人工标注的对齐方法。
 7月 — Meta 开源 LLaMA 2，7B/13B/70B 三个规格，第一次让开源模型达到可用水平。开源社区爆发。
 10月 — Anthropic 发布 Claude 2，上下文窗口达到 100K token，长文档处理能力领先。
 12月 — Google 发布 Gemini 1.0（Ultra/Pro/Nano），原生多模态架构，不是"在 LLM 上接视觉模块"而是从训练开始就是多模态的。

这一年的关键词：规模化 + 多模态 + 开源。

### 2024：深化与分化 [...] 这一年的关键词：规模化 + 多模态 + 开源。

### 2024：深化与分化

 2月 — Google 发布 Gemini 1.5 Pro，百万 token 上下文窗口，Mixture of Experts（MoE）架构，在长上下文理解上大幅领先。
 3月 — OpenAI 发布 GPT-4 Turbo（128K 上下文），Claude 3 系列发布（Haiku/Sonnet/Opus），Opus 在推理任务上首次与 GPT-4 旗鼓相当。
 4月 — Meta 开源 LLaMA 3（8B/70B），性能逼近 GPT-3.5，开源社区基准线再次提升。
 5月 — OpenAI 发布 GPT-4o（"o" for "omni"），原生多模态输出（文本+语音+图像），端到端延迟大幅降低。实时语音对话成为可能。
 6月 — Qwen2（通义千问）开源，中文能力出色，阿里系模型进入全球竞争。
 9月 — OpenAI 发布 o1，引入"思考链"（Chain-of-Thought）推理模式，在数学、编程、科学推理上大幅提升。标志着从"快速回答"到"深度推理"的范式转变。
 11月 — DeepSeek-V3 发布，MoE 架构（671B 总参数/37B 激活），以极低训练成本达到顶尖水平，挑战"必须烧大钱"的共识。

### 2025：收敛与落地 [...] ### 2025：收敛与落地

 1月 — DeepSeek-R1 开源，在推理能力上对标 o1，开源模型首次在高难度推理任务上达到闭源前沿水平。引发行业震动。
 2月 — OpenAI 发布 GPT-4.5，更强的世界知识和减少幻觉；Anthropic 发布 Claude 3.5 Sonnet 更新版，编程能力突出。
 3月 — Google 发布 Gemini 2.0，强化 Agent 能力，工具调用和多步规划。
 4月 — Qwen3 发布，混合思考模式，在多语言和工具调用上表现出色。
 上半年 — Claude 3.5 推出 Computer Use 能力，模型直接操控电脑完成任务，AI Agent 从概念走向实际。

## 关键技术突破

### RLHF -> DPO -> GRPO

大模型对齐技术的演进：

RLHF（2022）— 训练奖励模型 + PPO 强化学习。有效但复杂，需要维护奖励模型，训练不稳定。

DPO（2023）— Direct Preference Optimization，直接用偏好数据优化策略模型，不需要显式的奖励模型。简化了训练流程，降低了门槛。

GRPO（2025, DeepSeek）— Group Relative Policy Optimization，在 R1 中使用。用组内相对排序替代绝对奖励，进一步简化，且在推理任务上效果更好。

### Mixture of Experts (MoE)

MoE 不是新概念，但 2024 年开始大规模应用：

 Gemini 1.5 Pro：MoE 架构实现百万 token 上下文
 Mixtral 8x7B（Mistral）：开源 MoE 的标杆
 DeepSeek-V3：671B 总参数但只激活 37B，训练成本仅约 560 万美元

来源：[https://www.cmsj.in/post/cong-chatgpt-dao-claude-dao-gemini-da-mo-xing-fa-zhan-mai-luo](https://www.cmsj.in/post/cong-chatgpt-dao-claude-dao-gemini-da-mo-xing-fa-zhan-mai-luo)

---

### 2. 国内外知名大模型及应用——模型/应用维度（2026/11/24）

### 6月更新

   Claude：国外闭源组更新 Agent 模型Claude Sonnet 5，新增 Agent 模型Claude Fable 5 / Mythos 5；
   GPT：国外闭源组更新 Agent 模型GPT-5.6；
   豆包：国内闭源组更新 Agent 模型Seed-Doubao-2.1；
   GLM：国内开源组更新Agent 模型GLM-5.2；
   MiMo：国内开源组新增推理模型MiMo-V2.5-Pro-UltraSpeed。
   Step：国内开源组更新推理模型Step-3.7-Flash；
   MiniMax：国内开源组更新 Agent 模型MiniMax M3。

### 5月更新

   Claude：国外闭源组更新Agent模型Claude Opus 4.8，推理模型Claude Opus 4.8 Thinking；
   Qwen：国内闭源组更新Agent模型Qwen3.7-Max；
   Google Deepmind：国外闭源组更新通用模型 Gemini-3.5-Flash；新增生视频模型 Gemini Omni；
   Enrie：国内闭源组更新通用模型 Enrie-5.1；
   Grok：国外闭源组更新 Agent 模型 Grok-4.3；
   GPT：国外闭源组新增通用模型GPT-5.5 Instant。

### 4月更新 [...] ### 9月更新

   Claude：国外闭源组更新 Agent 模型Claude Sonnet 5.5，Claude Fable 5.1/Mythos 5.1；
   Gemini：国外闭源组更新 Agent 模型Gemini 4.0 Argon，Gemini 3.8 Flash，视频模型Gemini Omni 1.1；
   GPT：国外闭源组更新 Agent 模型 GPT-6.1 Sol，GPT-6 Sol，GPT-6 Luna和GPT-6 Astra；
   Claude：国外闭源组更新 Agent 模型Claude Opus 5.5；
   Grok：国外闭源组更新 Agent 模型Grok 4.7；
   MiMo：国内开源组更新 Agent 模型MiMo-2.6-Flash/MiMo-2.6-Pro 和​​技术报告；
   Step：国内闭源组新增 Agent 模型 Step 5 Preview，更新音频模型StepAudio 3 tts；新增音乐模型StepAudio 3 Music；
   GPT-Image：国外闭源组更新图像模型 GPT-Image 2.5；
   Lyrics：国外闭源组更新音乐模型 Lyrics 3.5；
   Muse Spark：国外开源组更新 Agent 模型 Muse Spark 1.3；
   World Labs：国外闭源组新增世界模型Atlas。

### 8月更新 [...] ### 3月更新

   GLM：国内开源组新增通用模型GLM-5.1；
   MiMo：国内闭源组新增Agent模型MiMo-V2-Pro；
   GLM：国内闭源组新增Agent模型GLM-5-Turbo；
   MiniMax：国内闭源组更新Agent模型MiniMax 2.7。
   ChatGPT:国外闭源组更新通用模型 GPT-5.4，推理模型 GPT-5.4-Thinking。

### 2月更新

   Gemini：国外闭源组更新更新生图模型 Gemini 3.1 Flash Image(Nano Banana 2)，推理模型 Gemini 3.1 Pro；
   Claude：国外闭源组更新通用模型 Claude Sonnet 4.6；
   Lyrics：国外闭源组新增音乐模型 Lyrics 3；
   Qwen：国内开源组更新通用模型 Qwen 3.5，推理模型 Qwen 3.5-Thinking。
   字节豆包：国内闭源组更新通用模型 Doubao-Seed-2.0 Lite/Mini，推理模型 Doubao-Seed-2.0 Pro；
   MiniMax：国内开源组更新通用模型MiniMax M2.5；国内闭源组更新音乐模型Music-2.5；
   GLM：国内开源组更新通用模型GLM-5；
   Seedance：国内闭源组更新生视频模型Seedance 2.0；
   Claude：国外闭源组更新通用模型 Opus 4.6，推理模型Opus 4.6 Adaptive Thinking；
   可灵AI：国内闭源组更新生视频模型可灵视频 3.0和3.0 Omni，生图视频可灵图像 3.0 和 3.0 Omni；
   Step：国内开源组新增推理模型Step-3.5-Flash。

### 1月更新

来源：[https://zhuanlan.zhihu.com/p/670574382](https://zhuanlan.zhihu.com/p/670574382)

---

### 3. LLM（十一）| Claude 3：Anthropic发布最新超越GPT-4大模型 - 文章 - 开发者社区 - 火山引擎

`2024年3月4日，Anthropic发布最新多模态大模型：Claude 3系列，共有Haiku、Sonnet和Opus三个版本。 Opus在研究生水平专家推理、基础数学、本科水平专家知识、代码等10个维度，超过OpenAI的GPT-4。 Haiku模型更注重效率，能以3秒时间阅读一份10,000 tokens的论文；Sonnet比之前的Claude 2/2.1版本更智能，适用于知识检索等任务。 这三个模型目前都支持20万上下文窗口。Anthropic表示，它们也支持100万上下文，需要消耗巨大AI算力，只提供给特定用户。 用户可免费使用Claude 3 Sonnet模型（ 版本需要开通会员；Haiku 模型即将推出。`

下面是对官网文章\的翻译：

`今天，我们宣布推出Claude 3模型系列，并为一系列认知任务设定了新的行业基准。该系列包括三个最先进的模型，按能力升序排列：Claude 3 Haiku、Claude 3 Sonnet 和 Claude 3 Opus。每一个连续的模型都提供了越来越强大的性能，允许用户为其特定应用程序选择智能、速度和成本的最佳平衡。 Opus和Sonnet现在可以在claude.ai和Claude API中使用，后者现在在159个国家普遍可用，Haiku将很快推出。`

一、Claude 3 模型家族

二、智能新标准 [...] 十二、更智能、更快、更安全

`我们不认为模型智能已经接近极限，我们计划在未来几个月内频繁发布Claude 3模型系列的更新。我们还很高兴能够发布一系列功能来增强我们模型的功能，特别是针对企业用例和大规模部署。这些新功能将包括工具使用（也称为函数调用）、交互式编码（也称为REPL）和更高级的代理功能。 当我们突破人工智能能力的极限时，我们同样致力于确保我们的安全防护措施与这些性能的飞跃保持同步。我们的假设是，处于人工智能发展的前沿是引导其走向积极社会成果的最有效方法。 我们很高兴看到你用Claude 3创造了什么，希望你能给我们反馈，让Claude成为一个更有用的助手和创造性的伙伴。要开始与Claude合作，请访问anthropic.com/Claude。`

参考文献：

\ 

\ 

\ 

\ 

\ 

\ 

\ [...] 五、更少的拒绝

`以前的Claude模型经常做出不必要的拒绝，这表明缺乏上下文理解。我们在这一领域取得了有意义的进展：与前几代模型相比，Opus、Sonnet和Haiku拒绝回答接近系统安全边界的提示的可能性要小得多。如下所示，Claude 3模型显示出对请求的更细致理解，识别出真正的危害，并更少地拒绝无害的提示。`

六、准确性提高

`各种规模的企业都依赖我们的模型为客户服务，因此我们的模型输出必须在规模上保持高精度。为了评估这一点，我们使用了一大组复杂的事实问题，这些问题针对当前模型中的已知弱点。我们将反应分为正确答案、错误答案（或幻觉）和承认不确定性，其中模型说它不知道答案，而不是提供不正确的信息。与Claude 2.1相比，Opus在这些具有挑战性的开放式问题上的准确性（或正确答案）提高了两倍，同时错误答案的水平也有所降低。 除了产生更值得信赖的回答外，我们很快将在Claude 3模型中启用引用，以便他们就可以在参考材料中指向精确的句子来验证他们的答案。`

七、长语境和近乎完美的回忆

`Claude 3系列模型最初将在发布时提供200K上下文窗口。然而，这三种模型都能够接受超过100万个tokens的输入，我们可以将其提供给需要增强处理能力的精选客户。 为了有效地处理长上下文提示，模型需要强大的回忆能力。“大海捞针”（NIAH）评估衡量了模型从大量数据中准确回忆信息的能力。我们通过每个提示使用30个随机针/问题对中的一个，并在不同的众包文档语料库上进行测试，增强了该基准的稳健性。Claude 3 Opus不仅实现了近乎完美的回忆，准确率超过99%，而且在某些情况下，它甚至可以识别出评估本身的局限性，即“针”句子似乎是由人类人工插入到原始文本中的。`

八、负责任的设计

来源：[https://developer.volcengine.com/articles/7387287341863469068](https://developer.volcengine.com/articles/7387287341863469068)

---

### 4. LLM 概览 - Large Language Model - wangzf

- 语言模型 API
  
  - OpenAI-o1
  - OpenAI-o1 mini
  - GPT-4o
  - GPT-4o mini
- Fine-tuning models
  
  - GPT-4o
  - GPT-4o mini
  - GPT-3.5-turbo
  - davinci-002
  - babbage-002
- Embedding 模型 API
  
  - text-embedding-3-small
  - text-embedding-3-large
  - ada v2
- Assistants API
  
  - Code Interpreter
  - File Search
- Image models
  
  - DALL·E 3 Standard
  - DALL·E 3 HD
  - DALL·E 2
- Audio models
  
  - Whisper
  - TTS
  - TTS HD

#### Claude 系列

Claude 系列模型是由 OpenAI 离职人员创建的 Anthropic 公司开发的闭源语言大模型。 最早的 Claude 于 2023 年 3 月 15 日发布，在 2023 年 7 月 11 日，更新至 Claude-2， 并在 2024 年 3 月 4 日更新至 Claude-3。 Claude 3 系列包括三个不同的模型，分别是 Claude 3 Haiku、Claude 3 Sonnet 和 Claude 3 Opus， 它们的能力依次递增，旨在满足不同用户和应用场景的需求。

#### PaLM 和 Gemini 系列 [...] - 通用人工智能: Artificial General Intelligence, AGI
  - 一个拥有 1750 亿参数的巨大模型，它在很多 NLP 任务上无须进行特定训练即可达到很好的效果， 显示出令人惊叹的零样本(zero-shot)和小样本(few-shot)学习能力
- ChatGPT(2022.11.30, OpenAI)
  
  - 基于 GPT-3.5 模型调优的新一代对话式 AI 模型。该模型能够自然地进行多轮对话， 精确地回答问题，并能生成编码代码、电子邮件、学术论文和小说等多种文本
- LLaMA(2023.2.24, Meta)
  
  - Meta 开源的大模型，其性能超越了 OpenAI 的 GPT-3
- GPT-4(2023.3.14, OpenAI)
  
  - 多模态模型，其回答准确度较 GPT-3.5 提升了 40%，在众多领域的测试中超越了大部分人类的水平， 展示了 AI 在理解复杂任务方面的巨大潜力
- Vicuna-13B(2023.3.31, 加州大学伯克利分校、CMU、斯坦福、UCSD、MBZUAI)
  
  - 拥有 130 亿参数的模型仅需要 300 美元的训练成本，为 AI 领域带来了成本效益上的重大突破
- PaLM 2 AI(2023.5.10, Google)
  
  - 支持对话导出、编码生成以及新增视觉搜索和图像生成功能
- Claude 2(2023.7.12, Anthropic)
  
  - 支持多达 100k token(4 万至 5 万个汉字)的上下文处理，在安全性和编码、数学及推理方面表现出色， 提升了 AI 在处理长文本和复杂问题方面的能力
- LLaMA 2(2023.7.19, Meta)

来源：[https://wangzhefeng.com/note/2024/03/24/llm](https://wangzhefeng.com/note/2024/03/24/llm)

---

### 5. 大型语言模型 (LLMs)：工作原理 - Ultralytics

以下是一些 2024 年广受欢迎的 LLM 示例：

- GPT-4o：GPT-4o 于 2024 年 5 月发布，是 OpenAI 推出的多模态模型。它可以处理文本、图像、音频和视频输入。
- Claude 3.5：Claude 3.5 于 2024 年 6 月由 Anthropic 推出，在 Claude 3 系列的基础上提升了自然语言处理和问题解决能力。
- Llama 3：Meta 于 2024 年 4 月发布了 Llama 3 系列，其中包含参数量高达 700 亿的模型。这些开源模型以成本效益高以及在各类基准测试中表现出色而闻名。
- Gemini 1.5：Gemini 1.5 于 2024 年 2 月由 Google DeepMind 发布，是一种能够处理文本、图像及其他数据类型的多模态模型。

### LLM 的关键组成部分\#

大语言模型（LLMs）由多个关键组成部分协同工作，以理解并回应用户提示。其中一些组成部分按层组织，每一层都负责语言处理流程中的特定任务。

例如，嵌入层会将单词或词语片段转换为数值向量，以表示它们之间的关系。

在此基础上，前馈层会分析这些向量以发现模式。同时，位置编码帮助模型跟踪词语顺序。

另一个重要组成部分是注意力机制。它能帮助模型聚焦输入中最相关的部分，让模型优先关注关键词或短语，而不是不太重要的内容。以将“The cat sat on the mat”翻译成法语为例：注意力机制会确保模型将“cat”对应到“le chat”，将“mat”对应到“le tapis”，从而保留句子的含义。这些组成部分协同工作，逐步处理并生成文本。

### 不同类型的 LLM\#

所有 LLM 都有相同的基础组成部分，但可以针对特定用途构建和定制。以下是不同类型的 LLM 及其独特能力的一些示例：

来源：[https://www.ultralytics.com/zh/blog/from-code-to-conversation-how-does-an-llm-work](https://www.ultralytics.com/zh/blog/from-code-to-conversation-how-does-an-llm-work)

---

