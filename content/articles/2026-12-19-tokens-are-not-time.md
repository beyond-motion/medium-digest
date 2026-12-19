---
title: 'Tokens Are Not Time: Making Multi-Agent LLM Systems More Efficient'
slug: 2026-12-19-tokens-are-not-time
author: 'Xinyan Hu, Haoxiang Guo, Forrest Zhu, Chenrui Yan, Zixuan Lu, Tuo Zhang'
date: '2026-12-19T09:00:00+08:00'
source_url: 'https://medium.com/@lzx201012023/tokens-are-not-time-making-multi-agent-llm-systems-more-efficient-3b9e54f1539e'
status: processed
image: covers/2026-12-19-tokens-are-not-time.svg
excerpt: >-
  哥大高性能机器学习课程项目实测四种多 Agent 协作形态：token 数与 GPU 时间是两回事——共享前缀重排让 dense debate 多处理 76% 的 token 反而省 15.2% GPU 时间；「精简修订」指令砍掉 52.6% GPU 开销而准确率只动 0.11 个百分点；路由策略改了没用，因为缓存占用早已打满。
---

<!-- REWRITE_START -->

# Token 不是时间：让多 Agent LLM 系统更高效

> 原文：[Tokens Are Not Time: Making Multi-Agent LLM Systems More Efficient](https://medium.com/@lzx201012023/tokens-are-not-time-making-multi-agent-llm-systems-more-efficient-3b9e54f1539e) — Xinyan Hu, Haoxiang Guo, Forrest Zhu, Chenrui Yan, Zixuan Lu, Tuo Zhang（Columbia University 高性能机器学习课程项目）

---

## 为什么多 Agent LLM 系统这么贵？

大语言模型可以协作解题：多个 Agent 各自生成答案、互相比较推理过程、再修订结论——答案质量确实能提高。但代价是多次 LLM 调用，计算成本、显存占用和响应时间全部上涨。

业界通常用「处理了多少 token」来估算推理成本。哥伦比亚大学高性能机器学习课程团队在课程项目里追问了一个简单的问题：**少用 token 就一定等于少用 GPU 时间吗？我们能否在不牺牲准确率的前提下降低多 Agent 系统的 GPU 开销？**答案是否定的——这正是标题「Token 不是时间」的含义。

## 四种多 Agent 协作形态

团队研究了四种多 Agent 方案：**Self-consistency**（多个 Agent 独立解同一题，取最常见答案）、**Dense debate**（每个 Agent 审阅所有其他 Agent 的答案再修订）、**Sparse debate**（每个 Agent 只审阅部分同伴的答案）、**Mixture of Agents**（多个 Agent 出提案，再由一个 Agent 汇总）。四种方案在通信结构、token 用量与调度方式上各不相同。

实验栈：Qwen3-4B-Instruct-2507 + vLLM，GSM8K 与 MMLU-Pro 基准，NVIDIA A100 与 L4 GPU。度量不止 token 计数，还包括 GPU 时间、延迟、吞吐、显存、能耗与准确率。

## 为什么 token 数会骗人

LLM 推理分两个阶段：**Prefill**（处理输入 prompt）与 **Decode**（逐个生成输出 token），中间的注意力信息存在 **KV cache** 里。关键机制是**前缀缓存（prefix caching）**：当多个请求共享相同的 prompt 开头时，推理引擎可以复用已算好的部分——**不是每个 token 的计算成本都一样**。一个处理更多 token 的系统，如果复用得更多、调度得更好，完全可能更快。

## 用并行执行榨 GPU

第一个优化很直接：相互独立的请求并行跑，而不是排队。多个 Agent 各自生成初稿时本就无需互相等待。在 30 道 GSM8K 题上，八 Agent 三轮的 sparse debate **并行执行比串行平均快 5.68 倍**。但并行会推高显存与 KV cache 压力——这把问题引向了 prompt 的组织方式。

## 更长的 prompt 反而更快？

辩论中各 Agent 收到的信息高度重叠（原题+其他 Agent 的答案）。团队把 prompt 重排：**共享信息放前面、Agent 专属指令放后面**，让引擎复用更多缓存。在单张 A100、11 GiB KV cache 预算、32 并发、300 道 GSM8K、三种子平均的设置下：

- 每题输入+输出 token：共享前缀版 dense debate **46,202** vs sparse debate 26,301（多 76%）；
- 每题全程 GPU 秒：**1.915 vs 2.257（dense 反而省 15.2%）**；
- 前缀缓存命中率：**79.8% vs 11.3%**。

多处理 76% 的 token 却少用 15.2% 的 GPU 时间——token 计数根本解释不了推理性能。

## 让 Agent 说话更短

缓存复用之外，Agent 还在浪费大量 token 重复前几轮的推理。团队测了四种 prompt 设计（基线/共享前缀/明确指定修订对象/修订+精简指令），六 Agent 三轮、32 并发、同 300 题：

- 基线：2.806 GPU 秒/题，准确率 92.44%
- 共享前缀：1.562，92.44%
- 明确指定修订对象：1.823，91.78%（**反而变差**——输出变长）
- **修订+精简：0.740，92.33%**

对比共享前缀版，精简指令让生成 token 减少 45.1%、每题全程 GPU 时间减少 **52.6%**，单题平均延迟从 45.71 秒降到 21.59 秒，准确率只动 0.11 个百分点，缓存命中率 84.3%（原 85.2%）。至于「为什么 GPU 每题只花 0.740 秒、答案却要等 21.59 秒」——因为多题同时跑：延迟是一题的等待时间，GPU 每题开销是把总时长摊到所有完成的题上。

## 减少不必要的通信

第三个方向是砍通信量。Sparse debate 下比较两种路由：固定邻居的 **Ring routing** vs 按调度随机选同伴的 **Random routing**（每个 Agent 读两个同伴）。随机路由平均只省 **2.1%** GPU 时间，且三种子共用同一随机调度——这点差异可能取决于恰好选了谁。更重要的是：两种策略都打满 100% 峰值缓存占用、平均每次运行约 **1,120 次抢占**——换邻居根本缓解不了内存压力。团队还给 MoA 做了个优化：不等全部 6 份提案、凑齐前 4 份就汇总，32 并发下每题 GPU 时间降 **16.6%**，Holm 校正后与六提案版满足预设的准确率等价判据（±3 个百分点）。

## 速度之外：准确性验证

更快的系统如果更不准就没有意义。团队用配对 McNemar 检验+bootstrap 95% 置信区间比较同题答案：**45 项检验（覆盖所有 prompt 布局与路由策略）经多重比较校正后无一显著**；探索性的 ±3 个百分点等价边界内，14 组 prompt 比较与独立的路由比较全部通过——支持「准确率相近」，但不等于完全相同。

## 我们学到了什么：Token 不是时间

多 Agent LLM 系统的性能取决于：请求如何调度执行、计算与 KV cache 复用得多好、Agent 生成了多少废话、Agent 之间怎么通信、GPU 资源用得多满。在测试设置内，**优化 serving 系统与 prompt 设计能在保持准确率的同时大幅压缩 GPU 时间**——但这些结论依赖模型、硬件、负载与内存配置，向更大模型外推仍需实验。最终一句话：**建高效的多 Agent 系统，必须越过 token 计数，去看底层推理系统到底在怎么工作。**

（项目由哥大 Kaoutar El Maghraoui 博士的高性能机器学习课程支持，基准框架与统计复现脚本已开源；团队 Xinyan Hu、Haoxiang Guo、Forrest Zhu、Chenrui Yan、Zixuan Lu、Tuo Zhang。）

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Tokens Are Not Time》的发芽报告

## 材料核心

哥大高性能机器学习课程六人项目（7 min）：四种多 Agent 协作（self-consistency/dense debate/sparse debate/MoA）× Qwen3-4B + vLLM × A100/L4 的实测账本。核心命题「token 不是时间」：每 token 计算成本不均匀（prefill/decode 分离、KV cache、前缀缓存复用）。三个可用优化：①共享前缀重排 prompt——dense debate 多处理 76% token 反省 15.2% GPU 时间（缓存命中 79.8% vs 11.3%）；②「修订+精简」指令——token -45.1%、GPU 时间 -52.6%、延迟 45.71→21.59s、准确率仅动 0.11pp（注意中间态「明确指定修订对象」反而变差，因输出变长）；③MoA 前 4 份提案就汇总——GPU 时间 -16.6%。无效项同样重要：换路由只省 2.1%（缓存已 100% 打满、~1,120 次抢占）。统计纪律：45 项 McNemar 校正后无一显著、±3pp 等价边界全过。

## 发芽 01：计量单位的暴政——「token 数」是成本代理，不是成本本身

### 种子

「A common way to estimate the cost of LLM inference is to count the number of tokens processed. However, this does not always reflect how efficiently the underlying hardware is being used.」以及标题本身：Tokens Are Not Time。

### 故事

这篇文章最锋利的地方，是它拆穿了行业最常用的成本直觉。token 数好数、好报账、好比较，于是它成了事实上的成本货币——但 GPU 时间真正花在哪里，由 prefill/decode 结构、KV cache 生命周期、前缀复用率和调度并行度共同决定，token 计数对这一切视而不见。最戏剧性的证据就是那组对照：dense debate 吃进 46,202 token（比 sparse 多 76%），GPU 时间反而少 15.2%——**当你的计量单位与真实成本脱钩，你优化的方向就是错的**。这与 12-18 Meta GPU 译文「利用率必要非充分」是同一条度量学主线：坏的不是指标本身，是把「容易测的」当成了「要优化的」。

### Aha 瞬间

**任何容易计数的代理指标都会悄悄变成优化目标，而它与真实成本脱钩的那一刻，整个团队就在高效地优化一个错误的方向——「token 不是时间」是对所有成本代理指标的一次通用警告。**

## 发芽 02：一句话指令的杠杆——「精简修订」的 52.6% 与中间态陷阱

### 种子

「Compared with the shared prompt, concise revision reduced generated tokens by 45.1% and full-run GPU time per question by 52.6%.」以及「Explicit revision alone increased output length and GPU time.」

### 故事

优化路径上最有意思的是那个中间态：只告诉 Agent「修订这份答案」明确对象，输出反而变长、GPU 时间上升（1.823 > 共享前缀的 1.562）——**给了 Agent 编辑焦点，却没给它删减许可，它就用更多文字把「修订」表演出来**。加上一句精简指令后，同一个机制反转：token -45.1%、GPU -52.6%、延迟砍半，而准确率只动 0.11 个百分点。这说明多 Agent 辩论的预算大头不是「思考」而是「复述」——Agent 把前几轮推理原样重抄一遍。一个组织学的同构立刻浮现：会议里让人「对着这份文档提意见」而不说「只说增量」，参会者就会把全文复述一遍再加意见。**指令的措辞是系统级的性能参数，不是风格偏好**。

### Aha 瞬间

**多 Agent 系统最大的浪费不是推理而是复述——「修订」与「修订且只说增量」两句话之差值 52.6% 的 GPU 时间；缺少删减许可的明确指令，会让执行者用更长输出来证明自己完成了任务。**

## 发芽 03：优化也要看瓶颈在哪层——换路由省 2.1% 的教训

### 种子

「Both strategies reached 100% peak cache occupancy and averaged about 1,120 preemptions per run. Changing neighbors did little to ease memory pressure.」

### 故事

路由策略实验是全文的反面教材：ring 换 random 只省 2.1% GPU 时间，而且两种策略都打满缓存峰值、每次运行上千次抢占。为什么无效？因为内存才是瓶颈层——通信拓扑在 CPU/网络侧怎么优化，都绕不开 KV cache 已满、请求被反复抢占抢占的事实。这与发芽一的「代理指标脱钩」互补：**优化之前先问瓶颈在哪一层，否则你调的是空闲的旋钮**。对照正向案例：共享前缀重排之所以砍掉 15.2%，恰因为它直接作用于缓存命中率（11.3%→79.8%）这个瓶颈变量；MoA 前 4 份提案汇总省 16.6%，作用的是等待时间。三个有效优化各打一个真实瓶颈，无效的那个打错了层。任何系统调优都值得先画这张「瓶颈层地图」再动手。

### Aha 瞬间

**优化的收益取决于它落在瓶颈层上：缓存打满 100% 时换任何路由拓扑都是给空闲旋钮抛光——先找到那个 1,120 次抢占背后的资源墙，再决定动哪个参数。**

<!-- SPROUT_END -->
