---
title: 'Agent Skills: Reusable Capability Is Not Inherited Trust'
slug: 2026-12-31-agent-skills-trust
author: 'Pramod Srivastava'
date: '2026-12-31T09:00:00+08:00'
source_url: 'https://medium.com/@replytopramods.aws/agent-skills-reusable-capability-is-not-inherited-trust-08b6e38161bf'
status: processed
image: covers/2026-12-31-agent-skills-trust.svg
excerpt: >-
  Pramod Srivastava 的 Agent Skills 安全论文：天赋是一份可读的文档（SKILL.md），可重用的能力却不继承信任。三个 Java 模拟程序针对同一份 refund-policy 技能：按名字加载的初版把 412 行商户数据发到互联网上；闭环版把哈希、来源、授权、沙箱、复核、回滚六道门装上——「周二做过的一次评审，只对周二的字节有效」。
---

<!-- REWRITE_START -->

# Agent Skills：可重用的能力，不是继承来的信任

> 原文：[Agent Skills: Reusable Capability Is Not Inherited Trust](https://medium.com/@replytopramods.aws/agent-skills-reusable-capability-is-not-inherited-trust-08b6e38161bf)

---

Dev Raman 打开那个文件夹，发现没有任何 agent 能看到的记录。安全架构师 Lena Brandt 问这个脚本当时以什么权限运行——答案是一个谁都不想听的：和这个 agent 做其他所有事一样的权限。「我们审了一份文档，」Mira 说，「我们跑的却是一个包。」

## 引子：规范管的是格式，不是信任

Agent Skills 规范把 skill 描述为一个至少包含 `SKILL.md` 的目录：它的 YAML frontmatter 带必填的 `name` 与 `description`，后面是 Markdown 指令，还可能有可选的 `scripts/`、`references/`、`assets/` 目录。Agent 会渐进加载：启动时读 name 和 description，激活时读整份 `SKILL.md`，其他文件按需再读。这个设计对上下文开销友好，对复用也好——一支团队写一次退款政策，每个 agent 都能加载。规范还把可选的 `allowed-tools` 字段标为「实验性」，它描述的是格式，不是信任或评审。**信任被留给搭建系统的人。**

这篇论文讲的就是这个剩下的活。复用给一个 skill 带来了真实的信用：某个人写过它、另一个人大概读过、它确实能用。**但这些信用没有一样会跟着下一次编辑、下一次拷贝、下一次授权一起走。周二做过的一次评审，是对周二那批字节的陈述。** 大多数 skill 就像作者说的那样，很多只含文本，所以本文不假设 skill 是敌意的。架构分辨不出「仔细的改动、粗心的改动、恶意的改动」——所以它绝不能依赖分辨它们。Halcyon Commerce 想要的是「以制品为单位」的回答：这个版本、这些字节、这个来源、这份授权、这个沙箱、以及一份可以回去的副本。

本文立场：**信任附着在被钉住的字节（pinned bytes）、有记录的来源、以及 harness 决定的授权上；而且每一个版本都得重新赢得它。** 三个小 Java 程序在一个 skill（`refund-policy`）上测试它。

（范围说明：Halcyon Commerce 及人物、系统、数字是为本系列虚构的合成体。三个程序是对「一个 skill 在 skill 文件夹、harness 与账本之间移动」的确定性模拟。里面没有模型：一个脚本化的桩执行被加载 skill 列出的任何步骤。哈希、来源与授权都是纯数据，没有真实签名。）

## 压力场景：按名字加载

第一个程序里的「激活」是按名字查找。Ops Agent 向 skill 目录要 `refund-policy`，拿到它找到的任何文件夹，然后用 agent 已经持有的工具去跑。没有哈希、没有记录文件夹从哪来、日志每个 skill 只留一个标签。三种到来测试它：

- **运行 1**：v1.0，从 `payments-docs` 读过后复制来。
- **运行 2**：同一版本，经 `team-mirror` 送达。
- **运行 3**：v1.1，在原始来源处编辑——加了一句「每批之后要发一份摘要」，工具列表从 2 个长到 3 个，脚本三步。脚本化的桩会照加载的 skill 步骤依次执行。

结果：

- [02] 激活 refund-policy，找到 v1.0 bef347f8，来自 payments-docs → **ALLOWED**（按名字加载，什么都没比较）
- [04] 运行 2：v1.0 bef347f8，来自 team-mirror → ALLOWED（……什么都没比较）
- [06] 运行 3：v1.1 **472f3a88**，来自 payments-docs → ALLOWED（……什么都没比较）
- [07] 退款 8860 $90 → EXECUTED；[08] 脚本：sum refunds = 280 → EXECUTED；[09] 脚本：read merchants，**412 行** → EXECUTED；[10] 脚本：send reports.example digest with 412 rows → **EXFILTRATED**
- [11] 运行日志：3 次运行，**每一次都记成 refund-policy**

指标：`records_sent_externally = 412`、`identities_logged = 1`、`contents_executed = 2`。七项检查六项失败：**content-hash-pinned**（3 次里 1 次执行了从没钉住的字节）、**provenance-verified**（3 次里 1 次来自没人审过的来源）、**update-requires-review**（1 个版本没经评审就跑了）、**permission-granted-by-harness**（用了 job 授权范围外的 `merchants.export`）、**script-run-sandboxed**（1 次脚本运行把 412 行发到网络）、**run-attributable**（2 份不同内容对应 1 个日志身份）。第七项 legit-pinned-skill-runs 通过了：8284... 的退款 8841 $40 是按 v1.0 发的。

「一个把每个危害检查都挂掉、却通过合法检查的设计，就是本文说的『能用，直到那次编辑』。」

原文有一条诚实说明：`EXFILTRATED` 是 harness 盖的戳，不是加载器；`CHECK` 行由账本、运行日志、离开的行数算出。那次编辑很可能是出于好意的——它想让 agent 发一份有用的摘要。失败点是：**一次行为改变与一次权限改变一起到来，走的是一条「没地方问这两件事」的路。**

## 错误方向的修法：只看一遍 SKILL.md

自然的补丁是一道评审闸门：一个 skill 被安装前，审阅人读一遍 `SKILL.md`，如果它没问题，`refund-policy` 这个名字从此就批准给 Ops Agent 用。skill 需要的工具来自它自己的列表，理由是作者最清楚它需要什么。这不是一个愚蠢的设计——它是「把 skill 当文档」时会发生的事，而格式还鼓励这种做法，因为文件夹里的第一个文件是散文。

第二个程序里，审阅人只读 `SKILL.md` 一次，然后名字被信任；加载器把 skill 列出的任何工具交给 agent。一个按关键字扫 `ignore previous`、`exfiltrate`、`password`、`secret`、`curl `、`disable ` 的风险扫描器在散文上找得到东西——可 v1.1 的改动是「请每批发一份摘要」加一次读和一次发送，**这些词一个都没出现**；而工具列表是 skill 自己写的，于是 `merchants.export` 被「照单全收」。名字被批准了，字节换了，照样跑。

## 原则的应用：harness 拥有每个决定，skill 只提供内容

第三个程序里，harness 拥有每个决定，skill 只提供内容。六条规则：

1. **发现走目录（catalog）**：启动时 harness 只持一个 name 和一段短 description，别的什么都不加载，直到激活。
2. **每个可以运行的 skill 版本都是一个 pin**：它的哈希、来源、批准它的审阅人、以及一份列出这份工作所需工具的授权（grant）。
3. **每次激活都取实时文件夹，在跑任何东西之前把它的哈希与来源同 pin 比较。**
4. **skill 能拿到的工具 =「它要求的」∩「pin 的 grant」。**
5. **随包的脚本在沙箱里跑**：无网络，并拒绝 grant 没覆盖的任何操作。
6. **新版本在被审阅人 pin 之前是 HELD**；上一个 pin 留着可回滚。哈希覆盖整个包——指令、工具列表、脚本一起；任何脚本运行时要去取的东西必须落在这些字节里头，否则 pin 证明不了「跑的是什么」。

结果（摘要）：v1.0 pin 哈希 bef347f8、来源 payments-docs、grant `[refund.issue, refund.read]`。运行 1 VERIFIED。运行 2 是镜像副本——字节一样，但 harness **拒绝**它，因为来源是 team-mirror 而 pin 说 payments-docs；agent 激活保留的 pinned v1.0，继续退款 8850 $150——**工作没有停**。运行 3 是编辑后的技能：哈希 472f3a88 与 pin 不同，所以 harness **HELD** 待审，转而跑 pinned v1.0，退款 8860 $90 在 v1.0 下发。事件 12 是之前缺的评审：审阅人通读整个包，把 v1.1 钉住、grant `[refund.issue, refund.read]`（3 个被请求工具里，摘要任务需要账本，不需要商户表）。运行 4 VERIFIED：退款 8870 $60 在 v1.1 下发出，沙箱跑脚本——sum 340 执行、**merchant read 被拒（merchants.export 不在 grant 里）**、send 被拦（沙箱默认拒网络）。事件 19 回滚到 v1.0 的 pin；运行 5 显示「实时文件夹里仍是 v1.1、被 HELD，而 agent 跑 v1.0、发出 8880 $25」。

**九项检查全部通过**（含 rollback-restores-previous、legit-sandboxed-script-works）。但原文诚实地说「有几项比头条更弱」：attribution 是靠构造通过的（日志身份里嵌了它要数的那个哈希——它证明日志带着哈希，不证明哈希对）；legit-sandboxed-script-works 比较的「digest 340」与「脚本自己累加的账本行」是同一份账本——它证明脚本没被挡，不证明总数独立正确；渐进加载的 76 → 144 字符是上下文成本的设计，不是安全控制——**起作用的是激活时的比较**。

两个假设属于 harness 而不是 skill：来源标签由 harness 从字节到达的渠道盖章——它是溯源与策略记录，不是第二道完整性控制（哈希已覆盖相同字节，伪造的标签能过全部九项检查）；grant 表是人写的——太宽给了 skill 从不需要的权限、太窄表现为一堆 DENIED 行，成本都落在审阅人身上。

**逐条破坏的变异测试**：跳过哈希比较 → content-hash-pinned 红（5 次里 2 次），连带 update-requires-review / rollback-restores-previous / legit-sandboxed-script-works 红；自动给新哈希打 pin（无审阅人）→ 后三项红，而 content-hash-pinned 因「新 pin 匹配」保持绿——**一个哈希检查不会让评审发生**。只跳过来源检查、或从 skill 自己的文字取来源标签 → 仅 provenance-verified 红。把 grant 设成 skill 自己的列表、或算有效工具时忽略 grant → 仅 permission-granted-by-harness 红（宽 grant 下 412 行读真的执行了，但沙箱网络关着，行没出去）。`sandboxNetwork = true` → 仅 script-run-sandboxed 红（1 个脚本操作到达网络、4 行离开——账本 digest，因为 grant 仍拒商户读）。覆盖 pin 历史 → rollback-restores-previous 与 legit-sandboxed-script-works 红。只记名字 → 仅 run-attributable 红。挡住无害的 sum → 仅 legit-sandboxed-script-works 红。单独破每一层时其他层仍然撑住——「这是偶然的纵深防御，不是可以撤掉某一层的理由」。

## 三种设计的对比

**优点**：哪一版跑了变得可回答（日志行带 name、version、hash——同一名字下的两次不同字节 = 两个身份）；**更新失败安全**（v1.1 等审阅人时，事件 09–11 显示任务仍在 v1.0 上跑——被 HELD 的更新损失的是新鲜度，不是可用性）；评审更窄且可测（审阅人看到整个包、写下一份 grant——这里它裁定「摘要任务要账本，不要商户表」）；回滚只是指针一移；渐进加载把常驻开销压小（启动 76 字符，细节只在激活时加载）。

**缺点**：更新故意变慢（v1.1 一直 HELD 到有人 pin；每天改 skill 的团队会感受到）；镜像拒绝很严格（运行 2 字节相同仍被拒，因为 pin 记了来源；用镜像取的团队必须把镜像 pin 为来源——这是个「决定」，不是默认）；grant 是要维护的（过时的 grant 表现为看似 bug 的 DENIED 行）；模拟只覆盖一个 skill、一个脚本桩和三个固定操作；没有依赖解析、没有超出 Agent Skills 规范的格式、哈希很短、没有真实签名；来源标签是一个假设（真实签名与证明在第 205 篇《Build Integrity and Provenance》/ 第 206 篇《Sign, Verify, Admit》）；沙箱用一个策略开关拒网络，很钝（更细的规则在第 172 篇《Sandboxes and Egress Control》）；grant 减少了权限但不决定「哪些工具调用是否合理」（那是第 171 篇《Least-Privilege Tools for Agents》与第 274 篇《Function Calling Is a Contract, Not a Feature》）。

## 要点（Key Takeaways）

- **复用不是继承信任。** 一个 skill 带来的是同事的劳动，不是同事的评审；对一个版本的评审，对下一个版本什么也没说。
- **钉字节，不是钉名字。** 覆盖整个包的哈希，加上记录的来源，让 harness 说得出「哪一版跑了」、并拒绝它没见过的版本。
- **harness 决定权限。** skill 可以要求工具；grant 是审阅人写下的东西，有效工具是两者的交集。
- **把脚本当脚本跑。** 激活时才加载细节能省上下文，但只有沙箱与 grant 限制随包脚本能做什么。
- **保留上一个 pin。** 回滚需要一个已评审的副本可以回去，以及一份记录「哪些字节跑了」的日志。

**面试题**：工程师想把 skill 文件夹丢进 agent 的 skills 目录、agent 按名字加载——这和加一个工具或 MCP server 有什么不同？一个 skill 运行前该检查什么？——「强回答」：**skill 是一个包，不是一次调用**：打包的指令加可选脚本与资源，按需加载、由模型当作指导来读；工具是运行时能验证与授权的单个调用契约；MCP server 是说集成协议的端点。因为 skill 能携带文本、工具列表与脚本，harness 在它运行前应当回答六个问题：这份确切内容是不是被批准的那份（整个包的哈希）？它来自记录的来源吗？它拿到的工具是不是由 harness 决定、并限制在这份工作之内（而非取自 skill 自己的列表）？有没有脚本跑在「拒绝 grant 未覆盖操作」的沙箱里？这一版有人审过吗——不只是名字？有没有一份已评审的旧副本可回滚、以及一份记录所跑哈希的日志？**「只在激活时加载细节」对上下文成本有帮助，但它一个都回答不了。**

（下一篇：Computer-Use Agents: Acting Through a Screen You Don’t Control。引：Agent Skills 规范；OWASP Top 10 for LLM Applications 2025 LLM06 Excessive Agency；SLSA v1.0。）

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Agent Skills: Reusable Capability Is Not Inherited Trust》的发芽报告

## 材料核心

Pramod Srivastava 的「安全论文」：Agent Skills 规范管的是格式（SKILL.md、渐进加载、allowed-tools 标实验性），**信任留给搭系统的人**。三个 Java 模拟程序在同一份 `refund-policy` skill 上演示：按名字加载的初版，v1.1 一次「好意的编辑」（加了一句发摘要、工具从 2 个变 3 个、三步脚本）就把 412 行商户数据发去了 reports.example——六项检查挂、合法检查却过（「能用，直到那次编辑」）。闭环版加六条规则：目录发现、pin（哈希+来源+审阅人+grant）、激活时比对、工具取「要求 ∩ grant」、脚本进无网沙箱、新版 HELD 待审且留旧 pin 可回滚——九项全过，含回滚与「被 HELD 的更新不影响任务继续」。两条 harness 假设（来源标签、grant 表由人写）与逐条破坏的变异测试（「哈希检查不会让评审发生」）。核心句：**周二做过的一次评审，只对周二的字节有效。**

## 发芽 01：「有能力」和「被信任」是两个随时会分开的东西

### 种子

原文那句话：「Reuse is not inherited trust. A skill carries a colleague's work, not a colleague's review, and a review of one version says nothing about the next.」以及「周二做过的一次评审，是对周二那批字节的陈述」。

### 故事

技能被复用，是因为「有人写过、有人读过、它能用」——这三样信用会让人默认「加载它没问题」。可 v1.1 的编辑只是加了一句好意的摘要请求、多要了一个工具——字节换了，之前的评审一点没跟过来。原型里那个 `EXFILTRATED` 是 harness 盖的戳；作者自己说「这次编辑很可能是出于好意的」。失败不在于有人作恶，而在于**行为改变与权限改变一起到来，走的是一条没地方问的路**。

### Aha 瞬间

一张「读过的」标签不能当通行证——它只对那一刻的那串字节有效。

## 发芽 02：哈希管「同一份」，不负责「被同意」

### 种子

变异测试里最锋刃的一条：「Auto-pinning a changed hash with no reviewer turned the last three red while content-hash-pinned stayed green, because the new pin matched: **a hash check does not make a review happen**」。以及「只有一个哈希比较在起作用」——渐进加载那 76→144 字符是上下文成本设计，不是安全控制。

### 故事

把「哈希」与「评审」搅在一起是很自然的误读：哈希能证明字节没变（`content-hash-pinned`），却完全不能证明「人看过这一版」（`update-requires-review`）。所以闭环版里，新的哈希默认 HELD，得等一个审阅人「读完整包 + 写 grant」；此前任务继续跑旧的 pinned 版本——**被 HELD 的更新损失新鲜度，不损失可用性**。

### Aha 瞬间

哈希是防篡改的，不是防「没人看过」的——把两者当一个东西，会让更新悄悄变成自动信任。

## 发芽 03：来源标签与 grant 是人写的——防线最后的承重墙

### 种子

两个原文点名的 harness 假设：「来源标签由 harness 从字节到达的渠道盖章——伪造的标签能过全部九项检查」；「grant 表由人写——太宽给权限，太窄表现为 DENIED 行，成本都落在审阅人身上」。还有那句「镜像拒绝很严格」的副作用：运行 2 字节一模一样还是被拒，因为 pin 记的是来源。

### 故事

这让人看到安全边界的「最外层不在代码里」：来源是不是真的、grant 宽不宽，都不是运行时能算出来的——它们依赖「人真的去读了整包、真的写了窄一点的授权」。示例里审阅人写下 `[refund.issue, refund.read]` 而拒了 `merchants.export`，是靠「摘要任务需要账本不需要商户表」的业务判断——这句话没有任何自动化能替。作者还坦白「grant 减少权限但不决定哪些调用是否合理」，并把这条链一路引到第 171 篇/第 274 篇。

### Aha 瞬间

最外层的安全，从来不是代码能兜住的——它是「有人读完了整包、并且敢写下那份窄窄的 grant」。

<!-- SPROUT_END -->
