---
title: 'DeepSeek V4.1 Flash 1214, Explained: What DeepSeek''s New Agent Model Can Actually Do'
slug: 2026-12-17-deepseek-v4-1-flash-1214-explained
author: 'OpenUncensored Team'
date: '2026-12-17T09:00:00+08:00'
source_url: 'https://medium.com/@info_20028/deepseek-v4-1-flash-1214-explained-what-deepseeks-new-agent-model-can-actually-do-5be9b2482fcb'
status: processed
image: covers/2026-12-17-deepseek-v4-1-flash-1214-explained.svg
excerpt: >-
  DeepSeek 12 月 14 日发布 V4.1 Flash 1214（今秋第三个 V4.1 Flash 版本）：763B 参数发布权重（读提示每 token 仅激活 8B、写时 16B）、1M token 上下文（文本+图像）、思考模式 1-100 推理力度旋钮、MIT 许可权重上 HuggingFace。进步聚焦长难 Agent 工作：Terminal-Bench 4.1 从 39.2→61.1、Terminal-Bench Science 0.1 四倍 11.3→46.5、SWE-sweep 4.9→13.1（超过 GPT-6.2 Sol 与 Claude Opus 5.5）、OSWorld 74.9→83.3。1M 上下文为何便宜：编码器/解码器分离+注意力层共享 keys 与稀疏索引+4bit 缓存=每 token 890 字节全局 KV（前代四分之一），百万 token 上下文缓存不足 1GB，外加 1960 亿参数 Engram 记忆近零算力查找+投机解码。**关键实践教训（DeepSeek 自己的模型卡）：同一模型在 DeepSWE 上得分 65.5-74.2 取决于外围 Agent scaffold——在你要实际使用的工具里测它**。并行工具调用：token 数相近但往返更少任务更快。
---

<!-- REWRITE_START -->

# DeepSeek V4.1 Flash 1214 解读：DeepSeek 的新 Agent 模型到底能做什么

> 原文：[DeepSeek V4.1 Flash 1214, Explained: What DeepSeek's New Agent Model Can Actually Do](https://medium.com/@info_20028/deepseek-v4-1-flash-1214-explained-what-deepseeks-new-agent-model-can-actually-do-5be9b2482fcb) — OpenUncensored Team

---

DeepSeek 在 12 月 14 日发布了 DeepSeek V4.1 Flash 1214——今秋 V4.1 Flash 的第三个版本。这个名字低估了它：**这不是一次小修小补**。按 DeepSeek 自己的数字，它在困难终端任务上的得分提升过半，终端里的科学计算得分翻了四倍，操作桌面系统的能力已接近 DeepSeek 对比表中最强的闭源模型。

本文讲清：这个模型是什么、改了什么、独立测试者发现了什么、它适合谁。

## 一分钟版模型卡

- 发布权重 **7630 亿参数**，其中**读提示时每 token 只激活 80 亿、写时 160 亿**；
- **100 万 token 上下文**，文本与图像输入；
- 思考模式下 **1 到 100 的推理力度旋钮**，外加快速的非思考模式；
- **MIT 许可**，权重在 Hugging Face。

## 1214 在哪里变强了

增益（均为 DeepSeek 对照 10 月版本 1017 的报告）集中在**长、难的 Agent 工作**上：

- **Terminal-Bench 4.1**：39.2 → 61.1
- **Terminal-Bench Science 0.1**：11.3 → 46.5（近四倍）
- **SWE-sweep**：4.9 → 13.1——DeepSeek 表中的最佳成绩，**超过 GPT-6.2 Sol（11.6）与 Claude Opus 5.5（10.1）**
- **OSWorld V2.1**：74.9 → 83.3，仅落后 Claude Opus 5.5（87.2），在同一离线子集上领先 GPT-6.2 Sol 近 8 分
- **THU-ResearchMath**：42.7 → 65.7

还有一个实践中要紧的安静改进：**1214 会并行调用工具**。它写出的 token 数与 1017 相近，但往返次数更少，任务完成得更快。DeepSeek 的编码 Agent 测试是在 Claude Code 里跑的——**这些数字描述的是模型在一个人们真实使用的 harness 里的表现**。

## 独立测试者发现了什么

Vals AI 在发布日评估了 1214：Vals Index **61.46%**、Vibe Code Bench **72.93%**、Finance Agent **65.22%**。在 Fireworks 的 CyberGym 排行榜（测模型能否从安全公告复现真实漏洞）上，上一版以 **95.4%** 名列所有有成绩模型之首，**每任务 $0.23**。

DeepSeek 自己的模型卡里有一条实用教训：**harness 很要紧。同一个 V4.1 Flash 模型，在 DeepSWE 上得分随外围 Agent scaffold 不同，从 65.5 到 74.2 不等。在你实际要用的工具里测它。**

## 为什么 1M 上下文在这里是便宜的

大多数模型能接受长提示，很少能便宜地服务长提示。V4.1 Flash 就是为这个问题设计的，DeepSeek 论文的标题起得恰如其分：**《Pushing the Limits of KV Cache Compression》**。

三个想法承担了主要工作。**模型拆成负责读的编码器与负责写的解码器**，读提示只激活 80 亿参数。**注意力层共享并复用彼此的 keys 与稀疏索引**，而不是各算各的。**缓存以 4 bit 存储**。结果是**每 token 890 字节的全局 KV 缓存——约为上一代 Flash 的四分之一**，满额百万 token 上下文的缓存**不足 1GB**。

在这之上还有两件：一个 **1960 亿参数的「Engram」记忆**，按 token 查找、几乎零算力；以及一个**投机解码器**，一次起草多个 token。

## 旋钮上的思考

思考模式下你可以选 1 到 100 的推理力度：low/high/max 快捷方式映射到 50/75/100，默认 75。DeepSeek 的头条分数用的是 max。**在 Agent 里，有用的模式是按步骤设定力度**：规划或调试用 max，例行的工具调用用 low 或非思考模式。

## 它能看

图像从预训练之初就在，不是后来贴上去的。每张图像最多变成 1,024 个 token，可以出现在对话的任何位置——**这正是 OSWorld 成绩得以成立的原因：模型直接读屏幕。**

## 谁该用它

- **编码 Agent 构建者**：Flash 价位的终端与仓库工作；
- **计算机使用与浏览器 Agent**：原生视觉加 OSWorld 分数；
- **长文档工作**：便宜的 1M 上下文改变了什么算可行；
- **安全团队**：该家族在 CyberGym 上的领先。

## 试一试

权重约 510 GB，需要多 GPU 服务器，所以多数人会从 API 开始。在 OpenUncensored 上它跑在我们自己的 GPU 上，名为 DeepSeek V4.1 Flash 1214 Uncensored——这个确切模型的 abliterated 构建，在保持原模型 MMLU 分数的同时，会回答原模型拒绝的请求。**$0.33/百万输入 token，缓存 $0.015，输出 $1.32**，无需账号：

```python
from openai import OpenAI
client = OpenAI(base_url="https://api.openuncensored.com/v1", api_key="ou-...")
r = client.chat.completions.create(
    model="deepseek-v4.1-flash-1214-uncensored-thinking",
    reasoning_effort="max",
    messages=[{"role": "user", "content": "Find the race condition in this Go code: ..."}],
)
print(r.choices[0].message.content)
```

完整指南（架构细节、完整基准表、最佳结果技巧、图像/工具/Claude Code 代码）见 OpenUncensored 博客：DeepSeek V4.1 Flash 1214: capabilities, benchmarks and how to use it。

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《DeepSeek V4.1 Flash 1214, Explained》的发芽报告

## 材料核心

OpenUncensored Team（4 min，模型 API 供应商视角）：DeepSeek 12-14 发布 V4.1 Flash 1214（今秋第三版）。模型卡：763B 发布权重/读 8B 写 16B 每token激活/1M 上下文图文/思考 1-100 旋钮（low-high-max=50-75-100 默认 75 头条分数用 max）/MIT 权重开源。增益聚焦长难 Agent 工作：Terminal-Bench 39.2→61.1、TB-Science 11.3→46.5（四倍）、SWE-sweep 4.9→13.1 超 GPT-6.2 Sol 与 Claude Opus 5.5、OSWorld 74.9→83.3 仅次 Claude Opus 5.5、THU-ResearchMath 42.7→65.7；**并行工具调用**（token 相近往返更少）；测试在 Claude Code 里跑。独立评估：Vals Index 61.46%/Vibe Code Bench 72.93%/Finance Agent 65.22%；CyberGym 上代 95.4% 每任务 $0.23 居首。**模型卡教训：同一 V4.1 Flash 在 DeepSWE 得分 65.5-74.2 随 agent scaffold 而变——在你要用的工具里测**。1M 便宜的三个机制：编码器读/解码器写分离、注意力层共享 keys 与稀疏索引、4bit 缓存=890B/token（前代 1/4）百万上下文缓存 <1GB；外加 196B Engram 近零算力查找+投机解码。视觉原生预训练（每图 ≤1024 token）支撑 OSWorld。适用四类人群；权重 510GB 需多 GPU，API 价 $0.33/百万输入。

## 发芽 01：「harness 很要紧」——一个模型卡里最该被放大的一句话

### 种子

「DeepSeek 自己的模型卡里有一条实用教训：harness 很要紧。同一个 V4.1 Flash 模型，在 DeepSWE 上得分随外围 Agent scaffold 不同，从 65.5 到 74.2 不等。在你实际要用的工具里测它。」

### 故事

65.5 到 74.2 的摆幅来自「同一个模型、不同的脚手架」——这个数字藏在模型卡里，却是全文对使用者最有决策价值的一句话：**它意味着任何基准分数都隐含地绑定了它的测试脚手架，模型选型比较的是「模型+脚手架」的组合而非模型本身**。厂商把这写进模型卡（而非只发头条分）是披露文化的进步；而头条分数全部用 reasoning effort=max 生成这件事（文中顺带披露）则提醒另一面——**发布方选择的展示配置本身就是一种营销选择**。这与 12-10 cdcore 开篇译文「分数是三个选择的乘积（数据集/评分器/汇总规则）」严格互补：cdcore 拆的是评测的生产端，本篇补的是消费端——同一模型在不同 harness 下的分数差可以超过多数模型间的差距，**所以「在你实际要用的工具里测」不是保守建议，是唯一有效的选型方法。**

### Aha 瞬间

**基准分数是「模型×脚手架」组合的属性，不是模型的属性——同一模型 65.5 与 74.2 之间隔着整个选型决策；厂商披露 harness 的诚实值得称赞，而使用者的职责是复现自己 harness 下的那个数字。**

## 发芽 02：读 8B 写 16B——「不对称激活」是长上下文经济学的一半

### 种子

「7630 亿参数……其中读提示时每 token 只激活 80 亿、写时 160 亿」加上「每 token 890 字节的全局 KV 缓存——约为上一代 Flash 的四分之一，满额百万 token 上下文的缓存不足 1GB。」

### 故事

1M 上下文的便宜不是单一技巧，是一条**架构级的成本压缩链**：先按读写角色拆分模型（读路径 8B 激活——提示词 token 数远大于输出，把便宜放在用量最大的一侧）；再让注意力层共享 keys 与稀疏索引（不做重复计算）；再 4bit 压缓存（890B/token，百万上下文不足 1GB）。三步每一环都指向同一个经济学目标：**让「持有长上下文」的边际成本趋近于零**——这正是 Agent 场景的死穴（长对话、多工具、常驻记忆），也是它与 12-09 gpt2 译文「KV cache 是笔记、长对话贵在每 token」的直接对话：那篇讲「为什么贵」，这篇讲「贵怎么被架构性地砍掉」。而 196B 的 Engram 记忆「按 token 查找、几乎零算力」则是第三种路径——**不压缩、不共享，而是把一部分知识移出前向传播、变成可查询的外存**。三条路线并列展示了长上下文工程的设计空间远未收敛。

### Aha 瞬间

**长上下文的成本是一条可分段的账单——读与写的激活不同、注意力层可共享、缓存可压到 4bit、知识可外移成查找表；「1M 上下文贵」不是物理常数，是一份还没被架构拆解的账单。**

## 发芽 03：推理力度旋钮与并行工具调用——Agent 场景的两个使用侧杠杆

### 种子

「在 Agent 里，有用的模式是按步骤设定力度：规划或调试用 max，例行的工具调用用 low 或非思考模式。」以及「1214 会并行调用工具。它写出的 token 数与 1017 相近，但往返次数更少，任务完成得更快。」

### 故事

模型卡披露的第二个使用侧事实是：思考深度已经成为一个**逐步骤可调的运行时参数**——max 用于规划与调试、low 用于例行工具调用。这把「思考多少」从模型属性变成了应用的调度决策，与 12-09 silver medal 译文「存活与吞吐是两个问题，先答第一个」同构：**每一步先判断它属于哪类（需要深思还是例行公事），再分配推理预算**。而并行工具调用的改进方式同样值得注意：token 产出不变、收益来自「往返次数减少」——在 Agent 的成本结构里，**延迟的主要成分常常不是生成而是编排轮次**，让模型一次发多个工具调用等于压缩编排层。两件事共同指向同一个结论：Agent 的性能优化有一半不在模型权重里，在「怎么调用」的使用侧——这与 12-10 gpt2 译文「笔记本身变成你要付的钱」并列成第三条：**调用方式本身也是你要付的钱。**

### Aha 瞬间

**推理力度与工具并行度是使用侧的两个免费杠杆——同一个模型，「规划用 max、例行用 low」加上「一次发多个工具调用」，可以在不换模型的前提下改变任务时长与成本；模型选型之后，调用架构仍是一半的性能。**

<!-- SPROUT_END -->
