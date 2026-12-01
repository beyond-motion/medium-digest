---
title: 'Visualisation 101: Choosing the Best Visualisation Type'
slug: 2026-12-01-visualisation-101
author: 'Mariya Mansurova'
date: '2026-12-01T09:00:00+08:00'
source_url: 'https://medium.com/data-science/visualisation-101-choosing-the-best-visualisation-type-3a10838b150d'
status: processed
image: covers/2026-12-01-visualisation-101.svg
excerpt: >-
  TDS Archive 经典：分析师的主产物是影响数据驱动的决策而非数字本身——Anscombe 四重奏证明只看汇总统计会翻车；Cleveland & McGill 1984 视觉编码准确度排序（位置>长度>斜率>角度>面积>体积>色相饱和度）；Stephen Few 七用例选图框架逐一套解（时间序列折线不强制零基线 vs 条形图必须零基线；饼图不推荐因为角度比长度难读；直方图要归一化；多类目分布用箱线图），附全套 Plotly/Matplotlib/Seaborn 实操。
---

<!-- REWRITE_START -->

# 可视化 101：如何选出最合适的那张图

> 原文：[Visualisation 101: Choosing the Best Visualisation Type](https://medium.com/data-science/visualisation-101-choosing-the-best-visualisation-type-3a10838b150d) — Mariya Mansurova（TDS Archive）

---

*不同可视化场景的综合指南。*

我认为分析师的首要使命，是帮助产品团队**基于数据做出正确的决策**。这意味着分析师工作的主产物不是某些数字或面板，而是对合理的数据驱动决策的影响。所以，呈现研究结果是分析师日常工作的关键一环。

你有没有过这种经历：某个明显的异常，直到画成图才发现？你不是一个人。几乎没人能从干巴巴的数字表格里提取洞见——这就是我们需要可视化的原因：把数据中的洞见揭示出来。作为数据与产品团队之间的桥梁，数据分析师必须在可视化上出彩。

这就是我想聊聊数据可视化的原因，并从「为你的场景选出最合适的图型」这个框架开始。

## 我们为什么需要可视化？

只看汇总统计是很诱人的：比较均值和方差，根本不看数据。但这可能导致对数据的误读和错误的决策。

最著名的例子之一是 **Anscombe 四重奏**：统计学家 Francis Anscombe 构造的 4 组数据，描述统计几乎完全相同（均值、方差、相关性），但画出来一看——**天差地别**。

（想看更炸裂的例子，甚至有「恐龙」形状的数据集共享相同统计量，见 Autodesk 的《Same Stats, Different Graphs》。）

这个例子清楚地说明离群值能怎样扭曲汇总统计，以及为什么必须把数据画出来。除了离群值，可视化也是呈现研究结果更好的方式：图更容易理解，还能容纳大量数据。所以这是分析师必须修炼的领域。

## 语境是起点

开始为任务构思可视化时，先定义它的首要目标或语境。做图有两大用途：**探索性**与**解释性**分析。

**探索性可视化**是你与数据的「私下对话」——寻找洞见、理解内部结构。这类图可以少花心思在设计与细节上（省略标题、不必跨图统一配色），因为只有你自己看。我通常从一堆快速图表原型起步。但即便如此，图型选择依然要紧：**对的可视化帮你找到洞见，错的图会藏起线索。**

**解释性可视化**是为了向受众传达信息。这时必须更关注细节与语境。我构思解释性可视化时会问自己几个问题，把目标想得 crystal clear：我的受众是谁？他们有什么背景？我需要向他们解释什么？他们在乎什么？我想达成什么？他们可能有哪些顾虑？我能展示什么信息来达成目标？我展示的是全貌吗？需不需要换一个视角，让受众拿到做知情决策的全部信息？

可视化决策还取决于媒介——现场演讲还是 Slack/邮件。举例：现场演讲时图上可以少放注释（需要的语境你可以讲），邮件则最好补全所有细节；一大堆数字的表格在现场演讲行不通（信息过载的幻灯片会分散听众对演讲的注意），但在书面沟通里完全没问题——受众可以按自己的节奏读完所有数字。

所以选图型时，**不要孤立地想可视化**：始终结合首要目标与受众。

## 可视化的感知

你知道多少种图？折线图、条形图、桑基图、热力图、箱线图、气泡图……但你有没有更细粒度地想过：可视化的**基本构件**是什么？读者如何感知它们？

William S. Cleveland 与 Robert McGill 在 1984 年《美国统计协会杂志》的论文《Graphical Perception: Theory, Experimentation, and Application to the Development of Graphical Methods》里研究了这个问题：视觉感知——从图中解码信息的能力。作者识别出可视化的构件——**视觉编码**（visual encodings），如位置、长度、面积、颜色饱和度——并实验测出人们对不同编码解码的准确度差异。按准确度从高到低排序：

1. **位置**——如散点图；
2. **长度**——如条形图；
3. **方向或斜率**——如折线图；
4. **角度**——如饼图；
5. **面积**——如气泡图；
6. **体积**——3D 图；
7. **色相与饱和度**——如热力图。

（只列了分析日常任务里最常用的元素。）可视化的首要目标是传达信息，而我们在乎受众的正确理解——所以我通常尽量用列表顶部的视觉编码：它们最容易被人正确解读。

## 工具

下面会看到很多图的例子，先快速说下工具。可视化的选项很多：Excel/Google Sheets、Tableau 或 Superset 这类 BI 工具、Python/R 的库。多数时候我偏爱 Python 的 **Plotly**——轻松做出好看的交互式图。偶尔用 Matplotlib 或 Seaborn：比如直方图我就偏爱 Matplotlib，因为默认效果正合我意，Plotly 则不然。

## 用什么图型？

面对这么多图型，你常常会卡住。有几个有用的工具：「Storytelling with Data」博客里非常趁手的 **Chart Chooser**，可以帮你找起点。另一个我觉得很有用的思路来自 Stephen Few 的文章《Eenie, Meenie, Minie, Moe: Selecting the Right Graph for Your Message》——他归纳了数据可视化的**七个常见用例**并给出对应图型：

- 时间序列
- 名义比较
- 偏差
- 排名
- 部分与整体
- 频率分布
- 相关性

我们逐一过，并讨论每种场景的示例。我并不完全同意作者对图型的建议，会附上我自己的看法。

（下图示例均基于合成数据，另有说明除外。）

### 时间序列

**场景**：最常见的用例——看一个或多个指标随时间的变化。

**图型建议**：最直接的选择（尤其多指标时）是**折线图**：突出趋势、给受众完整全貌。比如我用折线图展示各平台会话数随时间的变化——一眼可见 iOS 是增长最快的细分，其余基本持平。用折线（而非散点）很关键，因为**折线靠斜率强调趋势**。

用 Plotly Express 画折线很省事，传数据、标题、覆写标签即可：

```python
import plotly.express as px

px.line(
    ts_df,
    title = '<b>Sessions by platforms</b>',
    labels = {'value': 'sessions', 'os': 'platform', 'month_date': 'month'},
    color_discrete_map={
        'Android': px.colors.qualitative.Vivid[1],
        'Windows': px.colors.qualitative.Vivid[2],
        'iOS': px.colors.qualitative.Vivid[4]
    }
)
```

（设计与 Plotly 微调是个巨大的话题，值得另写一篇，此处不展开。）

折线图通常把时间放在 x 轴、数据点等距。**一个常见误解：y 轴必须从零开始。折线图并非如此**——某些情况下零基线甚至会掩盖洞见。对比下面两张图：第一张里会话数看起来很平稳，第二张里 12 月中旬的骤降一目了然——**同一份数据，只是 y 轴范围不同。**

时间序列也不限于折线图：数据点少、想强调单个数值而非趋势时，条形图可能更好。Plotly 画条形图同样简单：

```python
fig = px.bar(
    df,
    title = '<b>Sessions</b>',
    labels = {'value': 'sessions', 'os': 'platform', 'month_date': 'month'},
    text_auto = ',.6r'   # 条形标签格式
)
fig.update_layout(xaxis_type='category')  # 防止字符串被转成日期
fig.update_layout(showlegend = False)     # 用不到图例就隐藏
```

### 名义比较

**场景**：跨细分比较一个或多个指标。

**图型建议**：数据点只有几个时，**直接在文本里放数字**就好——简洁、不杂乱，我很喜欢这种做法。

多数情况下**条形图**最顺手。竖向条形图更常见，但**细分名称很长时横向条形图更好**。比如比较不同地区的人均年度 GMV（商品交易总额）：

```python
fig = px.bar(df,
    text_auto = ',.6r',
    title = '<b>Average annual GMV</b> (Gross Merchandise Value)',
    labels = {'country': 'region', 'value': 'average GMV in GBP'},
    orientation = 'h'
)
fig.update_layout(showlegend = False)
fig.update_xaxes(visible = False)  # 隐藏 x 轴
```

**要紧的注：条形图的轴必须从零开始**，否则会误导受众。

数字多到条形图装不下时，我偏爱**热力图**：用颜色饱和度编码数值——这并不精确，所以要同时保留数字标签。比如给平均 GMV 再加一个维度（地区 × 年龄组）：

```python
fig = px.imshow(
    table_df.values,
    x = table_df.columns,
    y = table_df.index,
    text_auto=',.6r', aspect="auto",
    labels=dict(x="age group", y="region", color="GMV in GBP"),
    color_continuous_scale='pubugn',
    title = '<b>Average annual GMV</b> (Gross Merchandise Value) in GBP'
)
```

### 偏差

**场景**：突出各值与基准（benchmark 或预测）之间的差异。

**图型建议**：比较各细分的指标与基准时，最直观的表达是**条形图+基准线**的组合。我在之前关于酒店评论主题建模（BERTopic）的研究里就这么做：比较各酒店连锁的评论提到特定主题的占比与基准（全部评论的平均占比），并用颜色高亮显著偏离的细分。

另一个常见任务是**展示与预测的偏差**：用折线图对比预测与实际的动态。我偏爱把预测画成**虚线**，强调它不如事实「实」。这种情况比前面的折线复杂些——需要用 Plotly Graphical Objects 自定义：

```python
import plotly.graph_objects as go

fig = go.Figure()
# 预测：虚线
fig.add_trace(go.Scatter(
    mode='lines', x=df.index, y=df.forecast,
    line=dict(color='#696969', dash='dot', width=3),
    showlegend=True, name='forecast'
))
# 实际：实线
fig.add_trace(go.Scatter(
    mode='lines', x=df.index, y=df.fact,
    marker=dict(size=6, opacity=1, color='navy'),
    showlegend=True, name='fact'
))
fig.update_layout(width=800, height=400,
    title='<b>Daily Active Users:</b> forecast vs fact')
fig.update_xaxes(title='day')
fig.update_yaxes(title='number of users')
```

### 排名

**场景**：与名义比较相似——跨细分比较指标，但要强调**顺序**。比如年度 GMV 最高的前 3 个地区、ROI 最高的前 3 个营销活动。

**图型建议**：还是条形图（同名义比较），唯一要紧的细节是：**按你关心的指标给细分排序**。比如画出年度 GMV Top 3 地区。

### 部分与整体

**场景**：看总量被哪些 subdivisions 分割——单个细分或多个细分同时（比较它们的结构）。

**图型建议**：最直接的方案是**条形图**显示每个类目的占比，**按降序排列**让图更好读。单细分或多细分都适用。

有时用**堆叠条形图**更容易比较结构：比如看不同地区按年龄划分的客户占比。

饼图在这种场合很常用，但**我不推荐**。视觉感知研究告诉我们：比较角度或面积比比较长度更难——**条形图更可取**。

还要看**结构随时间的演变**时，理想选项是**面积图**：它同时显示各细分的分割与斜率传达的趋势（优于「月份当类目」的普通条形图）。Plotly 用 `px.area`：

```python
px.area(
    df,
    title = '<b>Customer age</b> in Switzerland',
    labels = {'value': 'share of users, %',
              'age_group': 'customer age', 'month': 'month'},
    color_discrete_sequence=px.colors.diverging.balance
)
```

### 频率分布

**场景**：接触新数据时我通常从这里开始——看值的分布：正态吗？单峰吗？有没有离群值？

**图型建议**：首选**直方图**（无类目间距的竖向条形图）。我通常偏好**归一化直方图**——比绝对数值更好解读。要同时看多个指标的分布，可以并排画多个直方图；此时归一化至关重要：否则组内对象数不同就没法比较分布。比如对比英国与瑞士客户的年度 GMV 分布（这次我用 Matplotlib——直方图我更喜欢它的默认设计）：

```python
from matplotlib import pyplot

hist_range = [0, 10000]
hist_bins = 100

pyplot.hist(
    distr_df[distr_df.region == 'United Kingdom'].value.values,
    label = 'United Kingdom', alpha = 0.5,
    range = hist_range, bins = hist_bins, color = 'navy',
    # 用权重得到归一化直方图
    weights = np.ones_like(distr_df[distr_df.region == 'United Kingdom'].index)*100/distr_df[distr_df.region == 'United Kingdom'].shape[0]
)
pyplot.hist(
    distr_df[distr_df.region == 'Switzerland'].value.values,
    label = 'Switzerland', color = 'red', alpha = 0.5,
    range = hist_range, bins = hist_bins,
    weights = np.ones_like(distr_df[distr_df.region == 'Switzerland'].index)*100/distr_df[distr_df.region == 'Switzerland'].shape[0]
)
pyplot.legend(loc = 'upper right')
pyplot.title('Distribution of customers GMV')
pyplot.xlabel('annual GMV in GBP')
pyplot.ylabel('share of users, %')
pyplot.show()
```

要跨**很多类目**比较分布时，同一张图上读很多直方图就太挤了——这时推荐**箱线图**：它信息更少（只有中位数、四分位、离群值）且需要受众有一些背景知识，但多类目场景下可能是最佳选项。比如看各地区「站内停留时长」的分布。

忘了箱线图怎么读的话：**箱体**是 IQR（四分位距，25%–75% 分位）；**箱中的线**是中位数；**须**等于 1.5×IQR（或数据集的 min/max，取不更极端者）；比 1.5×IQR 更极端的数字（离群值）以点的形式呈现。

Plotly 生成箱线图的代码如下——我用 Graphical Objects 而非 Express，以便把离群点从图里去掉（数据里有极端离群值或离群值太多时很顺手）：

```python
fig = go.Figure()
fig.add_trace(go.Box(
    y=distr_df[distr_df.region == 'United Kingdom'].value,
    name="United Kingdom",
    boxpoints=False,  # 不显示数据点
    marker_color=px.colors.qualitative.Prism[0],
    line_color=px.colors.qualitative.Prism[0]
))
# Germany / France / Switzerland 同理，配色 Prism[1..3]
fig.update_layout(title='<b>Time spent on site</b> per month')
fig.update_yaxes(title='time spent in minutes')
fig.update_xaxes(title='region')
```

### 相关性

**场景**：理解两个数值型数据集之间的关系——一个值是否随另一个增长。

**图型建议**：**散点图**是展示相关性的最佳方案；可以再加趋势线强调关系。

数据点很多时散点图会遇到问题：点互相叠加，看不清结构。**降低不透明度**能帮你揭示关系——对比下面两张图，第二张对数据分布的理解好得多。

这张图相当定制化，用 Plotly Graphical Objects，需要两条 trace——散点与回归线：

```python
import plotly.graph_objects as go

fig = go.Figure()
fig.add_trace(go.Scatter(
    mode='markers', x=corr_df.x, y=corr_df.y,
    marker=dict(size=6, opacity=0.1, color='grey'),
    showlegend=False
))
fig.add_trace(go.Scatter(
    mode='lines', x=linear_corr_df.x, y=linear_corr_df.linear_regression,
    line=dict(color='navy', dash='dash', width=3),
    showlegend=False
))
fig.update_layout(width=600, height=400,
    title='<b>Correlation</b> between revenue and customer tenure')
fig.update_xaxes(title='months since registration')
fig.update_yaxes(title='monthly revenue, GBP')
```

**回归线必须作为第二条 trace 添加**，否则会被散点盖住。

另外，把两个变量各自的频率分布也展示出来会很有洞见——听起来麻烦，但 seaborn 的 **jointplot** 一行搞定：

```python
import seaborn as sns

sns.set_theme(style="darkgrid")
g = sns.jointplot(
    x="x", y="y", data=corr_df,
    kind="reg", truncate=False,
    joint_kws={'scatter_kws':dict(alpha=0.15), 'line_kws':{'color':'navy'}},
    color="royalblue", height=7)
g.set_axis_labels('months since registration', 'monthly revenue, GBP')
```

### 这些就是全部图型了吗？

坦白讲，我时不时会遇到上面的建议不够用、需要别的图的时候。比如：**桑基图或旭日图**画客户旅程地图；**Choropleth**（填色地图）展示地理数据；**词云**给文本一个非常高层的概览；**迷你图（sparklines）**看多行的趋势。找灵感时，我常用热门可视化库的画廊，比如 Plotly 或 seaborn 的示例库。也可以直接问 ChatGPT 有哪些呈现选项——它的建议相当合理。

## 总结

这篇文章讨论了数据可视化的基础：为什么需要可视化？动手之前该问自己什么问题？基本构件有哪些、哪些最容易被受众感知？常见的可视化用例有哪些、分别可以用什么图型？

希望这个框架能帮你在琳琅满目的选项面前不再卡壳，为你的受众做出更好的可视化。

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Visualisation 101》的发芽报告

## 材料核心

Mariya Mansurova（16 min，TDS Archive 2024-01，Wise 数据与产品分析负责人）：分析师主产物=影响数据驱动的决策。为什么可视化：Anscombe 四重奏（四组统计几乎相同的数据画出天壤之别）证明汇总统计会被离群值扭曲。语境先于图型：探索性（私聊数据、快速原型、可省细节）vs 解释性（受众三问：是谁/达成什么/是否全貌）+媒介决定（现场少注释、书面补细节；表格现场有害书面无害）。感知科学底座：Cleveland & McGill 1984 视觉编码准确度排序——位置>长度>斜率>角度>面积>体积>色相饱和度（尽量用表顶编码）。Stephen Few 七用例框架逐一套解：时间序列（折线靠斜率强调趋势；y 轴不必零基线——同一数据仅 y 范围不同即呈现平稳与骤降两样故事；条形图轴必须零基线——两处规矩相反且各有道理）、名义比较（少数据点直接文字放数字；长名称用横向；数据多到装不下用热力图但保留数字标签）、偏差（条形+基准线；预测虚线事实实线）、排名（按指标排序）、部分与整体（降序条形/堆叠/面积图看时间结构；**饼图不推荐**——角度面积比长度难读）、频率分布（归一化直方图+Matplotlib；多类目转箱线图——IQR/中位/1.5×IQR 须/离群点）、相关性（散点+趋势线+降不透明度；回归线必须后加否则被盖；seaborn jointplot 带边际分布）。超出七用例：桑基/旭日（客户旅程）、Choropleth（地理）、词云、迷你图；找灵感看库画廊或问 ChatGPT。

## 发芽 01：Anscombe 四重奏与「2 bits」——可视化是对统计摘要的降噪

### 种子

「四组数据的描述统计几乎完全相同——均值、方差、相关性——但画出来一看，天差地别。」（以及 Autodesk 那个连恐龙形状都能共享相同统计量的数据集生成器。）

### 故事

这篇开篇的 Anscombe 四重奏与 11-30 循环 Transformer 译文里的「2 bits/权重」形成一组有趣的跨域呼应：两者都在讲「汇总量的信息上限」。统计摘要（均值/方差/相关）是对数据的极端压缩——Anscombe 证明四份完全不同的数据可以压缩出同一份摘要；也就是说，**汇总统计的有损压缩在特定分布上会彻底失真**。可视化之所以不可替代，是因为它保留的是分布形状本身——一种比数字更高保真的编码。作者由此立论「分析师的主产物是影响决策」，而影响决策的前提是你的呈现不丢掉决策需要的形状信息。DALL·E 3 封面、 dinosaurs 数据集、2024 年的老文——这段论证在 GenAI 生成海量「看起来对」的汇总叙事的今天，只增不减其效力。

### Aha 瞬间

**统计摘要是可视化的一种有损压缩格式，而 Anscombe 四重奏是它的解码失败案例——在把数据交给任何汇总量之前，先画图看一眼形状，是分析师最便宜的一道质检。**

## 发芽 02：两套相反的零基线规矩——图型伦理藏在感知科学里

### 种子

「折线图 y 轴不必从零开始——某些情况下零基线甚至会掩盖洞见」vs「要紧的注：条形图的轴必须从零开始，否则会误导受众。」

### 故事

全文最容易被截图传播的细节，是一对方向完全相反的规矩：折线图的 y 轴不必零基线（否则 12 月的骤降会被压成平稳），条形图的 y 轴必须零基线（否则长度不再与数值成比例，误导受众）。同一句「别误导人」，在不同图型上推导出相反的操作——因为两种图的「信息载体」不同：折线靠斜率说话（斜率只依赖相对变化，与零点无关），条形靠长度说话（长度从零起算才有意义）。这正好接上 Cleveland & McGill 的感知排序（长度第二准、斜率第三准）：**每条作图规矩的背后都是一条感知科学的实验结论——「图表伦理」不是审美偏好，是编码准确度的应用题。**饼图被逐出部分与整体场景（角度比长度难读）也是同一条原理的执行。

### Aha 瞬间

**数据可视化的规矩冲突（零基线该不该有）在感知科学里是统一的——先问「这张图靠什么编码信息」（长度/斜率/角度），规矩自然推导出来；背规矩会忘，懂编码不会。**

## 发芽 03：七用例框架与「探索/解释」的分野——可视化的需求分析学

### 种子

「探索性可视化是你与数据的私下对话」「解释性可视化的受众三问」；Stephen Few 的七用例（时间序列/名义比较/偏差/排名/部分与整体/频率分布/相关性）+作者补充的超出清单（桑基/Choropleth/词云/迷你图）与「可以直接问 ChatGPT」。

### 故事

作者把选图困难症拆解成了两级需求分析：第一级问「图给谁看」（探索=自己、解释=受众——前者可以糙，后者的每处细节都要过受众三问）；第二级问「数据关系的类型是什么」（Few 的七用例本质是把「数据之间的关系」枚举成七种谓词：随时间、跨类目、对基准、分先后、占比、分布、共变）。两级答完，图型几乎是被推导出来的。这个框架与 11-22 部署契约八问、11-24 失败模式清单同属一个谱系：**把「凭感觉选」的开放问题，重组为「逐格填空」的封闭清单**——而作者对超出七用例的部分（桑基/词云……）与对 ChatGPT 的态度（「它的建议相当合理」）保持了 2024 年写作者的开放：框架管常规，长尾交给画廊与工具。

### Aha 瞬间

**选图困难症的解药不是记住更多图型，是把问题拆成两级封闭清单——「给谁看」决定精致度预算，「数据关系属于七种谓词中的哪一种」决定图型；开放问题一旦被枚举化，选择就从审美变成了查表。**

<!-- SPROUT_END -->
