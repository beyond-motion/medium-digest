---
title: 'Why Does JAX Make You Split a Random Key?'
slug: 2026-11-30-jax-random-key-split
author: 'Ali Nawaz'
date: '2026-11-30T09:00:00+08:00'
source_url: 'https://medium.com/@alleynawaz/why-does-jax-make-you-split-a-random-key-cc8db97bd00d'
status: processed
image: covers/2026-11-30-jax-random-key-split.svg
excerpt: >-
  NumPy 的生成器记住自己在序列中的位置（两次调用两个不同数组），JAX 的 key 调用后原封不动（同 key 同设定=同结果）——fresh draw 必须自己供 fresh key；dropout 复用同一 key 时权重在更新、mask 却每步相同（bug 极易漏检）；fold_in(root, step) 让调试第 700 步可以直接造出那一步的 key；两图各自持 key 后裁剪结果与处理顺序无关——可并行、可复现、可单图调试，这就是 JAX 显式随机数的设计理由。
---

<!-- REWRITE_START -->

# JAX 为什么逼你拆分随机密钥？

> 原文：[Why Does JAX Make You Split a Random Key?](https://medium.com/@alleynawaz/why-does-jax-make-you-split-a-random-key-cc8db97bd00d) — Ali Nawaz

---

*复用同一个 key 会发生什么、它为什么关系到 dropout，以及如何得到「既新鲜又可复现」的随机抽取。*

这段代码向 JAX 要两组随机数。猜猜它打印什么？

```python
import jax.numpy as jnp
from jax import random

key = random.key(42)
first = random.normal(key, shape=(4,))
second = random.normal(key, shape=(4,))
print(jnp.array_equal(first, second))
```

它打印 `True`。两个数组装着同样的四个数、同样的顺序。

如果你想复现实验，这很有用；如果你想要两次全新的抽取，第二行没干你以为的事。这就是 JAX 示例里那句常见代码背后的谜题：

```python
key, subkey = random.split(key)
```

搞懂「抽完之后 key 身上发生了什么」，这行代码就好读了。

## 种子与密钥各干各的活

**种子（seed）**是随机序列的起始数字（例里的 `42`）。**密钥（key）**是 JAX 从种子造出来的东西：你把它传给随机函数（如 `random.normal()`），或者用它造更多的 key。

容易绊倒人的地方在这：**调用 `random.normal(key)` 之后，`key` 原封不动。**同样的 key、同样的设定再调一次，JAX 拿到同样的输入、产出同样的结果——调用的先后顺序不会给第二次调用任何新信息。

## NumPy 里为什么两调用不一样

从 NumPy 过来的人会预期 JAX 像 NumPy：

```python
rng = np.random.default_rng(42)
first = rng.normal(size=4)
second = rng.normal(size=4)
```

NumPy 的生成器 `rng` **记得自己在随机序列中的位置**，每次要数就往前走——所以两次调用给你两个不同数组。JAX 的 key 没有会走动的位置：**想要新抽取，就自己供新 key。**这让每一次随机抽取都能追溯到代码里「选中这把 key」的那一处。

## `random.split()` 到底做了什么

`random.split()` 从现有 key 造新 key，默认两个：

```python
root_key = random.key(42)
first_key, second_key = random.split(root_key)
```

现在每次抽取有自己的 key。同样的种子与设定重跑，你会得到与第一次相同的两个数组——**拆分 key 这个动作本身也是可复现的**。JAX 由此同时给你「运行中的新鲜抽取」与「事后的可复现」。

你也常见这种写法：

```python
key, subkey = random.split(key)
value = random.normal(subkey)
```

Python 先算右侧：拿旧 `key` 拆分、把两个结果赋回去。`key` 留着以后用，`subkey` 服务眼前这次抽取。起见名的要求：

```python
next_key, sample_key = random.split(key)
value = random.normal(sample_key)
key = next_key
```

`split()` 给出的两个 key 都可以继续抽数或继续造 key——名字帮你记住哪个已经用过。

## 每个数都要新 key 吗？

不必。一把 key 能供一整个数组：要 1,000 个正态噪声，`random.normal(noise_key, shape=(1_000,))` 一次搞定。**按「随机操作」思考**：造噪声是一个操作，打乱一组下标是另一个操作，各配各的 key——哪怕函数不同（一个 `normal()`、一个 `permutation()`），共用一把 key 也会在结果之间造出不想要的关联。

## 真实案例：重复出现的 dropout 掩码

训练时 **dropout** 随机把模型的一些值置零（通常作用于层输出/激活值）。把 dropout 想成一排开关：`True` 保留、`False` 置零，整排开关叫**掩码（mask）**。

```python
@jax.jit
def apply_dropout(activations, dropout_key):
    keep_probability = 0.75
    mask = random.bernoulli(dropout_key, p=keep_probability,
                            shape=activations.shape)
    output = jnp.where(mask, activations / keep_probability, 0.0)
    return output, mask
```

每个位置 75% 概率保留；保留的值除以 0.75 让输出均值尺度不变。

现在试试每一步都传同一把 key：

```python
activations = jnp.arange(1, 9, dtype=jnp.float32)
dropout_key = random.key(42)
for step in range(3):
    output, mask = apply_dropout(activations, dropout_key)
```

三行打印出**同一张** `True/False` 图案——哪怕激活值在步间变化，只要 key、形状、保留率不变，掩码就重复。

这正是这个 bug 容易漏掉的原因：**模型的权重在更新、loss 在变化，而你的代码一直在同样的位置丢值。**`jax.jit` 编译了函数，传进去的那把 key 仍然支配着抽取。

## 给每个训练步自己的 key

短实验（三步）可以预先拆好所有 key：

```python
root_key = random.key(42)
step_keys = random.split(root_key, num=3)
for step, step_key in enumerate(step_keys):
    output, mask = apply_dropout(activations, step_key)
```

注意变的是什么：dropout 函数一字未改，**变的是循环每次供的 key**。两次新抽取仍可能碰巧产生同一张掩码（小掩码尤其容易）——如同抛两次硬币都是正面：结果重复了，但你确实做了两次独立抽取。

## 循环要跑几千步怎么办？

用 `random.fold_in()` 从起始 key+步号造 key：

```python
dropout_root = random.key(42)
for step in range(10_000):
    step_key = random.fold_in(dropout_root, step)
    output, mask = apply_dropout(activations, step_key)
```

还有一个实用红利：调试第 700 步时，可以直接造出那一步的 key——

```python
step_700_key = random.fold_in(dropout_root, 700)
```

只要同一起始 key+步号即可。（真实训练里复现「整步」还需要相同的模型状态与批次；key 复现的是那一步的随机性。）

## 在训练循环里的样子

假设训练要随机初始化权重、每个 epoch 打乱数据、每步用 dropout。先给每份工作自己的 key：

```python
root_key = random.key(42)
init_key, shuffle_root, dropout_root = random.split(root_key, num=3)
```

再按各工作的节奏造 key：初始化一次、每 epoch 打乱一次、每步一次 dropout：

```python
params = initialize_model(init_key)
global_step = 0
for epoch in range(num_epochs):
    shuffle_key = random.fold_in(shuffle_root, epoch)
    for batch in make_shuffled_batches(dataset, shuffle_key):
        dropout_key = random.fold_in(dropout_root, global_step)
        params, loss = train_step(params, batch, dropout_key)
        global_step += 1
```

注意 `epoch` 与 `global_step` 的区别：如果用「每个 epoch 归零」的批次计数器， dropout key 会在每个 epoch 开头重复出现。**一个只增不减的计数器，才能给每个训练步自己的 key。**

## 整条序列还能复现吗？

把 dropout 实验跑两遍（同一 seed、各自内部拆步 key）：两次运行的 step 0/1/2 各自拿到相同的 key——这就是「单一起始种子复现一整串新鲜抽取」的原理。

试一个小改动：把 `random.key(seed)` 挪进循环内、每轮直接传它——两次运行仍互相一致，但**运行内每一步都重复同一张掩码**。这就是为什么调试随机性时，值得检查「单次运行之内」发生了什么。

## JAX 为什么选这个设计？

想象两张图 A、B 要随机裁剪。用共享生成器：先处理的图拿第一次抽取——**交换处理顺序，就会改变每张图的裁剪**。

给每张图自己的 key 再处理：A 用 key A、B 用 key B——无论 A 先、B 先还是并行，各自的裁剪不变。这在批量处理、跨设备分发时有用；调试某张裁剪奇怪的图时更有用：**拿原图与它的 key，就能单独重放那次裁剪。**

这也接上作者此前关于 `jax.jit` 的文章：在 dropout 例子里，读函数签名就能看清随机性从哪来——

```python
def apply_dropout(activations, dropout_key):
```

`activations` 告诉 JAX **对什么值操作**；`key` 告诉它**用哪一次随机抽取**。

## 下次随机结果一直重复时

顺着 key 往回读代码：是不是每步传了同一把 key？是不是在循环内从同一种子重建了它？是不是步计数器在每个 epoch 开头归零了？

把 `42` 改成 `43` 能给你一张不同的掩码；但如果继续把这把新 key 传给每一步，你只是重复了另一张掩码。

**这就是 `key, subkey = random.split(key)` 在替你做的事：一把 key 给眼前这次抽取，另一把留给之后要用的那些抽取。**

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Why Does JAX Make You Split a Random Key?》的发芽报告

## 材料核心

Ali Nawaz（7 min）讲 JAX 显式随机数设计：种子（序列起点）与 key（从种子造出的凭据）分工；`random.normal(key)` 不改变 key——同 key 同设定=同结果（对比 NumPy 生成器记住序列位置、逐调用前进）；fresh draw 须供 fresh key→`random.split()`（默认两把：眼前抽取用一把、将来用一把）；按「随机操作」配 key（造噪声与 permutation 各一把——不同函数共用 key 也造关联）；dropout 案例：每步传同 key→权重更新而掩码图案不变（易漏检的静默 bug）；`fold_in(root, step)` 从根 key+步号直接造任意步的 key（调试第 700 步免重放）；训练循环三层 key 结构（init/shuffle per epoch/dropout per global_step——epoch 归零计数器会导致 key 重复，只增计数器才每步唯一）；两图各持 key 后裁剪与处理顺序无关（可并行/可复现/可单图调试）；函数签名即文档：activations 说对什么操作、key 说用哪次抽取。

## 发芽 01：会走动的生成器与不会走动的凭据——两种随机性哲学

### 种子

「NumPy 的生成器记得自己在随机序列中的位置，每次要数就往前走。JAX 的 key 没有会走动的位置：想要新抽取，就自己供新 key。」

### 故事

NumPy 与 JAX 的分歧不是 API 口味，是**随机性的所有权模型**：NumPy 把「序列状态」藏在生成器对象里（隐式游标），调用行为自带副作用——省心，但「某次抽取来自哪里」只能靠回放整条调用史来回答；JAX 把状态显式化为可传递、可复制的值（key），任何一次抽取的随机性都能追溯到「谁、在哪一行、选择了这把 key」。代价是样板（split/fold_in 的仪式感），收益是三件结构性的事：并行安全（无共享游标即无顺序依赖）、可复现（key+种子即完整随机性凭据）、可定位调试（fold_in 直达任意步）。与 11-29 Go 钱包译文（显式幂等键替代隐式会话）同一设计哲学的两处落地：**隐式状态方便到某个规模，之后显式状态的每一个样板字符都在为你购买可追溯性。**

### Aha 瞬间

**「随机数 API 的设计」暴露的是状态所有权的立场——藏在对象里（NumPy）换取简洁，摊开在参数里（JAX）换取可追溯；规模越大、越并行的系统，越付不起隐式游标的账。**

## 发芽 02：权重在更新、掩码在重复——静默 bug 的温床结构

### 种子

「三行打印出同一张 True/False 图案——哪怕激活值在步间变化……模型的权重在更新、loss 在变化，而你的代码一直在同样的位置丢值。这正是这个 bug 容易漏掉的原因。」

### 故事

dropout 复用 key 的案例展示了一类最危险 bug 的完整解剖：系统里一半在动（权重更新、loss 变化）、一半冻结（掩码图案恒定），**运动的部分提供了「一切正常」的全部表象，冻结的部分默默扭曲训练**。它不会崩溃、不报错、loss 曲线照常下降——只是模型在某一组固定神经元上持续被惩罚。作者给的排障仪式（顺 key 回读：每步同 key？循环内重建？计数器归零？）本质是把「随机性」从背景噪声升级为受审计的显式变量。与 11-26 延迟标签译文（观察到的准确率变化可能只反映上报差异）同族：**监控信号正常≠系统健康；缺失的那一半（谁在重复/谁没上报）必须成为一等检查对象。**

### Aha 瞬间

**最贵的 bug 是「一半系统正常运转」掩护下的另一半冻结——训练在跑、loss 在降、唯独随机性从未前进；任何随步数演进的过程，都要审计它的「每步差异源」是否真的每步不同。**

## 发芽 03：fold_in 与「顺序无关的随机性」——把可复现性做成地址而不是轨迹

### 种子

「调试第 700 步时，可以直接造出那一步的 key：`step_700_key = random.fold_in(dropout_root, 700)`。」以及两图各自持 key 后「无论 A 先、B 先还是并行，各自的裁剪不变」。

### 故事

fold_in 的深意是把随机序列从「轨迹模型」（要第 700 次抽取必须走完前 699 次）改写为「地址模型」（第 700 步的随机性是一个可由 (根， 700) 直接计算的地址）。三种能力随之免费获得：随机访问调试（直达任意步）、顺序无关并行（各持 key 的单元结果与调度顺序解耦——Giannou 手写循环 Transformer 那类确定性系统也依赖这一性质）、以及序列级复现（同种子重跑，步 0/1/2 各归各位）。文中那个「把 key(seed) 挪进循环→运行内每步重复同一掩码」的反例则是地址模型的边界演示：地址对了，但地址空间里只有一个住户。训练循环的三层 key 结构（init/shuffle_root/dropout_root 各自 fold_in）正是地址模型的工程化——每类随机操作一个根、每个时间坐标一把 key。

### Aha 瞬间

**把随机性从轨迹改写成地址，是函数式系统送給调试者的最大礼物——「重放第 700 步」从「重跑 700 步」变成「算一个哈希」；凡是可以 fold_in 的状态，都不该被做成只能顺序回放的磁带。**

<!-- SPROUT_END -->
