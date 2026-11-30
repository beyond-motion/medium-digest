---
title: 'Looped Transformers: One Block, Many Laps'
slug: 2026-11-30-looped-transformers
author: 'Carmine De Stefano'
date: '2026-11-30T09:00:00+08:00'
source_url: 'https://medium.com/towards-artificial-intelligence/looped-transformers-one-block-many-laps-674556bc42f7'
status: processed
image: covers/2026-11-30-looped-transformers.svg
excerpt: >-
  循环 Transformer：深度不必买新权重，可以用时间买——k 层块跑 L 圈=计算 k×L、内存只存 k；四行代码的思想两年内走出论文（Universal Transformer→ALBERT→Giannou 手写权重把循环块变成可编程计算机→Saunshi「L 圈≈L 步思维链」→Huginn 潜在推理→Ouro 2.6B 比肩 8B、TRM 七百万参数 ARC-AGI-1 45%）；循环不增加存储（两种模型都约 2 bits/权重）、代价是时间与训练稳定性；11-30 更正：Thinking Machines 11-20 已发布 26.4B 的 Inkling 2 Mini（中层每 token 跑 3 圈）。
---

<!-- REWRITE_START -->

# 循环 Transformer：一个块，跑很多圈

> 原文：[Looped Transformers: One Block, Many Laps](https://medium.com/towards-artificial-intelligence/looped-transformers-one-block-many-laps-674556bc42f7) — Carmine De Stefano

---

*一次关于「用思考时间换内存」的研究巡礼，以及已经按这个方式造出来的小模型。*

一个 700 亿权重的模型，按 16-bit 存储，**一个字还没读就要 140 GB 内存**。多年来，让语言模型更聪明的配方是把它做深：更多层、每层自己的权重、每层多买一份内存。

循环 Transformer（looped transformers）质疑这个配方：**深度真的需要新权重吗？还是同一小撮层反复使用，就能干同样的活？**

这个想法四行代码就能写下，最近两年也已走出理论论文——有今天就能下载的循环模型，也有越来越多的证据说明它们能做什么、不能做什么。

## Transformer 是一栋每层住着不同工人的楼

Transformer 读文本的方式：把每个 token 变成数字向量，让向量穿过一叠层。每层干两件事——注意力让每个 token 看别的 token，前馈网络重写每个 token 的向量。最后一层之后，一个收尾步骤挑出下一个 token。

每层有自己的训练习得的权重。第 5 层知道第 6 层不知道的事。32 层的模型就是一栋 32 层的楼，每层住着不同的专家。

## 循环：一层楼，多次造访

循环 Transformer 只保留一个块（单层或短层组），把输出喂回同一块的输入。代码里整个想法四行：

```
h = embed(tokens)
for lap in range(r):
    h = block(h)   # 每一圈同一套权重
logits = head(h)
```

k 层的块跑 L 圈，花费 k×L 层的计算量，只存 k 层的权重。**这就是全部交易：深度用时间买，内存账单保持不变。**这个领域的其余一切，都是关于怎么让这个把戏真正好用：怎么训练、怎么喂输入、何时停、以及它能证明什么。

## 简短历史

这个想法比当前这波语言模型浪潮还老。它始于好奇，变成压缩技巧，再变成计算的理论，最近成了推理的理论。**Universal Transformer**（Dehghani 等，Google，2018）让所有深度共享一个块并加了「停止」机制：序列中的每个位置可以提前收工（自适应计算时间）。**ALBERT**（Lan 等，2019）用同样的共享缩小 BERT，把省下的内存花在更宽的模型上，反超了原版。

然后是理论。Giannou 等（ICML 2023）**手写**了一个循环 Transformer 的权重：模型把输入当作一沓打孔卡（指令+数据），每圈执行一条指令，模拟出一个基础计算器、一个小型线性代数库、甚至一个学习算法。**循环，就是让固定权重跑一个比堆叠深度更长的程序。**Yang 等（ICLR 2024）训练循环 Transformer 从提示词的例子里学简单函数（稀疏线性函数、决策树），用少得多的权重击败标准 Transformer。

与语言模型最接近的结果来自 Google 的 Saunshi 等（ICLR 2025）：合成推理任务上，k 层循环 L 圈的 Transformer **几乎追平 k×L 层不循环的 Transformer**。他们还证明 T 圈可以模拟 T 步思维链——那种模型先写推理再答的做法。**循环，说白了，是一种不写字的思考。**

## 一个现代循环模型的解剖

第一次大规模测试来自 2025 年初的 Jonas Geiping 及合作者（Huginn）：一个「循环深度」模型，大部分层共享、小部分独占，在潜空间里迭代思考后再解码。追问「跑多少圈由谁决定」的研究给出四种答案：固定圈数、按熵等信号自适应停、**Mixture of Recursions**（让模型学会把简单 token 只跑一圈、难的 token 深入），以及 **Ouro**——学一个带熵正则目标的「出口闸门」，防止闸门总选同一深度。

## 今天就能试的模型

**Ouro**（ByteDance 与 UC Santa Cruz）发布 1.4B 与 2.6B 两个尺寸，7.7 万亿 token 训练，Apache 2.0 开放在 Hugging Face。作者报告两模型在广泛基准上比肩最高 12B 的标准模型；Thinking 变体（四圈）在数学与科学测试上更进一步——1.4B 与 4B 掰手腕，2.6B 持平或胜过 8B。（这是作者自己的数字，我尚未找到独立复现。）Huginn 亦开放（Apache 2.0），`num_steps` 参数定圈数；Mixture of Recursions 代码公开，带 3.6 亿权重的标准/递归/路由三种预训练检查点。

还有两个循环但不属于语言模型的：**分层推理模型 HRM**（Sapient Intelligence，仅 2,700 万参数，两个不同速度的小循环模块）与**微型递归模型 TRM**（Samsung SAIL Montreal，按任务 500-700 万参数，循环一个双层网络）。都解谜题。ARC-AGI-1（抽象视觉谜题）上 TRM 报告 45%、更难的 ARC-AGI-2 上 8%；Sudoku-Extreme 达 87.4%（HRM 为 55%）。**一个比聊天模型单层还小的网络，干出了这么多推理。**

我没有找到大厂公开确认使用循环的前沿模型——上面每个都是研究发布，最大的 35 亿权重。**这个想法在几百亿规模上是否成立，是开放问题。**

## 静默思考

思维链让模型靠「写」来推理：每一步，模型 held 住一个由几千个数字构成的丰富画面，把它挤成一个 token，只保留那个 token。**循环跳过了挤压**——状态保持为数字、再绕一圈、直到答案就绪才落笔。研究者称之为**潜在推理（latent reasoning）**。

Ouro 团队声称这种静默推理比思维链**更忠实**（其轨迹与最终答案的一致性更好）。谨慎对待：Huginn 的批评研究在循环内部没找到多少逐步推理的证据；而且静默模型更难检查——思维链人能读，状态向量读不了。

## 循环买不到什么

Ouro 团队在合成数据上做了受控实验：循环与标准模型的每权重知识存储都约 **2 bits**。**循环不增加存储。**它改进的是模型「如何使用」知识，尤其在组合事实、需要多步的任务上——小循环模型比小标准模型更会推理，但事实储备仍少于大模型。

第二是速度：r 圈要 r 倍算力，**循环省内存、费时间**。朴素实现还付缓存代价（每圈为每个 token 留下自己的 key/value）——这正是 Mixture of Recursions 要解决的问题。第三是训练：学习信号要回流过每一圈，是梯度爆炸/消失的教科书场景，训练配方与架构同等要紧。

## 接下来盯什么

三件事决定循环 Transformer 能否成为标配：**规模**（我写作时没有几百亿权重的已发布循环模型）、**评估**（最强的主张都来自各模型作者，批评者已在找极限）、**采用**（大厂发布一个循环模型，会比任何论文更快解决前两个问题）。

Ravel 的《波莱罗》把同两段旋律重复约十五分钟，戏剧性来自环绕它们变化的东西。循环 Transformer 押同一个注：**保留块，改变流经它的状态。**

**更新（2026-11-30）：**本文原说「尚无几百亿权重的循环模型发布」——错了。Thinking Machines Lab 已于 11 月 20 日发布 **Inkling 2 Mini**：264 亿权重的开放循环模型，其中间层每个 token 跑三圈。感谢指出此点的读者。

## 延伸阅读

Dehghani 等《Universal Transformer》2018；Lan 等《ALBERT》2019；Giannou 等《Looped Transformers as Programmable Computers》2023；Yang 等《Looped Transformers are Better at Learning Learning Algorithms》2023；Bae 等《Relaxed Recursive Transformers》2024；Saunshi 等《Reasoning with Latent Thoughts》2025；Geiping 等《Scaling up Test-Time Compute with Latent Reasoning》2025；Wang 等《Hierarchical Reasoning Model》2025；Jolicoeur-Martineau《Less is More: Recursive Reasoning with Tiny Networks》2025；Bae 等《Mixture-of-Recursions》2025；Zhu 等《Scaling Latent Reasoning via Looped Language Models》2025。

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Looped Transformers: One Block, Many Laps》的发芽报告

## 材料核心

Carmine De Stefano（9 min，Towards AI）循环 Transformer 巡礼：700 亿权重 16-bit=140GB 内存开题——「深度必须买新权重」的配方被质疑。核心交易：k 层块跑 L 圈=计算 k×L、存储仅 k（深度用时间买）。历史四阶段：Universal Transformer 2018（共享块+自适应停止 ACT）→ALBERT 2019（共享省内存换宽度反超 BERT）→Giannou 2023 手写权重（循环块=可编程计算机：输入当打孔卡、每圈一条指令）→Yang 2023（少权重学会上下文学习）→Saunshi 2025（k×L 圈≈k×L 层；**T 圈模拟 T 步思维链——不写字的思考**）。现代解剖：Huginn 2025（循环深度+潜在推理）、MoR（学会简单 token 少跑圈）、Ouro（熵正则出口闸门）。可试模型：Ouro 1.4B/2.6B（ByteDance+UCSC，7.7T token，Apache 2.0，比肩 12B；Thinking 四圈 1.4B 敌 4B、2.6B 敌 8B——作者数字无独立复现）、HRM 27M 双模块、TRM 5-7M（ARC-AGI-1 45%/ARC-AGI-2 8%/Sudoku-Extreme 87.4% vs HRM 55%）。静默思考=潜在推理（CoT 每步把丰富状态挤成一个 token，循环跳过挤压；Ouro 称更忠实 vs Huginn 批评未找到逐步推理证据；状态向量不可读=更难检查）。三限：不增存储（两种模型均约 2 bits/权重——改进的是知识的使用）、r 倍算力+每圈 KV 缓存、梯度跨圈爆炸/消失。11-30 更正：Thinking Machines 11-20 发布 Inkling 2 Mini（264 亿权重、中层每 token 三圈）——「无几百亿循环模型」的原判断被读者纠错。

## 发芽 01：「不写字的思考」——潜在推理对思维链的挤压批评

### 种子

「思维链让模型靠写来推理：每一步把一个由几千个数字构成的丰富画面，挤成一个 token，只保留那个 token。循环跳过了挤压——状态保持为数字、再绕一圈，直到答案就绪才落笔。」

### 故事

这是对思维链本质的一次重新定价：CoT 的「可读性」是有代价的——每一步推理都必须压缩成离散 token，丰富态到单 token 的投影是有损的。循环 Transformer 把推理留在连续状态空间里迭代（潜在推理），省掉每一拍的压缩税。Saunshi 的结果（T 圈≈T 步 CoT）说明两条路在算力上等价，但质量属性不同：Ouro 称静默推理与最终答案更一致（更「忠实」），代价是 Huginn 批评指出的可检查性崩塌——思维链能被人审计，状态向量不能。这与 11-27 信任问题译文「能力跑在验证前面」呼应：潜在推理是又一次「能力前进、验证后退」的移动。

### Aha 瞬间

**思维链是人类可读性与推理保真度之间的一笔交易——循环模型退掉这笔交易、拿回全部带宽，同时退掉了可审计性；「思考是否必须说出口」从此成为模型设计的一张选择单，而选择静默的那一侧同时选择了不可审。**

## 发芽 02：k×L 计算、k 存储——把深度从资产改写成开支

### 种子

「k 层的块跑 L 圈，花费 k×L 层的计算量，只存 k 层的权重。深度用时间买，内存账单保持不变。」以及 TRM：500-700 万参数在 ARC-AGI-1 拿 45%、Sudoku-Extreme 87.4%——比聊天模型单层还小的网络干出这么多推理。

### 故事

传统架构把深度当作必须一次性购买的固定资产（每层一份权重、常驻内存）；循环 Transformer 把深度改记为按次支付的开销（每圈付一次算力）。这个会计学转换的直接后果是推理模型的小型化爆发：TRM 用七百万参数（比大模型的一层还少）在抽象推理基准上超过数亿参数的 HRM——说明「会推理」所需的权重可能远小于「装知识」所需的权重，两者此前被捆在同一份深度账单里。与 11-15 Kamzik 译文（小 MLP 胜 LoRA）与 11-30 Ouro「2 bits/权重」呼应成一条线：**推理的容量需求与知识的容量需求是两个独立的预算科目，循环架构第一次把它们拆开记账。**

### Aha 瞬间

**「深度」其实是两种成本enses 的混记账目——知识存储（必须常驻的权重）与思考步数（可以按次支付的算力）；循环架构拆开账本之后，小型推理模型的爆发只是重新记帐的自然结果。**

## 发芽 03：作者数字、读者纠错与 2 bits 天花板——循环派的三道诚实关卡

### 种子

三处诚实标记：①Ouro 的比肩数字「这是作者自己的数字，我尚未找到独立复现」；②「循环不增加存储：两种模型都约 2 bits/权重——它改进的是知识的使用」；③11-30 更正框：「本文原说尚无几百亿循环模型发布——错了。Inkling 2 Mini 已于 11-20 发布，264 亿权重。感谢指出此点的读者。」

### 故事

这篇综述的方法论样本价值不亚于其内容：作者给每个厂商数字标注「无独立复现」、给每个反直觉结论附受控实验（2 bits/权重说明循环不增加存储、只改善使用——划清「推理更好」与「知道更多」的界线）、并在发表后用更新框公开认错（Inkling 2 Mini 的存在恰好把「规模是否成立」这个开放问题的答案推进了一格——264 亿已落地）。三次诚实恰好对应循环派要过的三道关卡：独立复现、存储天花板、规模验证。与 11-30 另一篇译文（延迟标签监测的「区间 vs 点估计」）与 11-22 TabPFN（25 配对折）同属一个谱系——**在 AI 叙事通胀期，评估纪律本身就是内容。**

### Aha 瞬间

**一篇好的技术综述的价值密度，藏在它给自己观点预埋的翻车开关里——「作者数字未复现」「循环不增存储」「本文原判断有误已更正」这三道关卡，比任何基准分数都更能告诉你哪些结论值得带走。**

<!-- SPROUT_END -->
