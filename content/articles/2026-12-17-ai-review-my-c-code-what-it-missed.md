---
title: 'I Asked an AI to Review My C Code. Here Is What It Missed.'
slug: 2026-12-17-ai-review-my-c-code-what-it-missed
author: 'Hadeel Almutairi'
date: '2026-12-17T09:00:00+08:00'
source_url: 'https://medium.com/@15797/i-asked-an-ai-to-review-my-c-code-here-is-what-it-missed-d85606a057dc'
status: processed
image: covers/2026-12-17-ai-review-my-c-code-what-it-missed.svg
excerpt: >-
  Holberton School 学生把自己的 _printf 项目（5 文件，支持 10 种格式符，仅用 write 无动态内存）交给 Gemini 当代码审查员——目标不是修代码，是「审查审查者」。结果：每行号全对、没编造任何东西、INT_MIN/(null)/递归安全判断全对；但它错过了**焦点区最危险的 bug**——%5d 的 5 不被读取、%5 当文本打出，后续 %s 把 42 当字符串地址→段错误（prompt 直接问过 malformed formats）；漏掉 [% d] 输出错但返回 8 的隐藏错误（只查返回值的测试会过）；没比较 abc% 先打印 abc 再返回 -1 而真 printf 什么都不打；switch 建议没触及真因（handle_specifier 只收一个字符无法前看）；忽略 prompt 里给的项目规则（main.h 原型要求）并误报 stddef.h。教训：AI 读代码但不跑代码——「把它当成一个从不运行代码的聪明同事，听它的，然后测试一切」。
---

<!-- REWRITE_START -->

# 我让 AI 审查我的 C 代码。这是它漏掉的。

> 原文：[I Asked an AI to Review My C Code. Here Is What It Missed.](https://medium.com/@15797/i-asked-an-ai-to-review-my-c-code-here-is-what-it-missed-d85606a057dc) — Hadeel Almutairi

## 1. 引言

在 Holberton School，我和队友做了自己的 C 版 printf，叫 _printf。它支持 %c、%s、%%、%d、%i、%b、%u、%o、%x 与 %X，全部输出用 write 完成，不使用动态内存。项目通过了所有检查。

这次我做了一件不同的事：**把完整代码（5 个文件）交给 Gemini，让它扮演代码审查员。**

我的目标不是修代码。我的目标是**审查审查者**：AI 什么时候是对的？什么时候是错的？它漏掉了什么？

仓库：https://github.com/Hadeelt-1/holbertonschool-printf

## 2. 焦点区：格式字符串解析

队友选了错误处理，我选了**格式字符串解析与格式符解析**。理由有二：

- **每个字符都要过解析器**。主循环逐字符读格式串，遇到 % 就把下一个字符交给 handle_specifier。这里出错影响一切；
- **解析器决定读取哪个参数**。C 里每个格式符从参数列表取下一个参数；解析器读错格式，下一个格式符就会取错参数——**那是未定义行为，可以让程序崩溃**。

## 3. 提示词

这是我用的确切提示词，之后贴上带行号的全部五个文件：

```text
You are reviewing a C implementation of printf written by students
at Holberton School. Act as a code reviewer only.

Constraints of the original project:
- C89 (gnu89), compiled with -Wall -Werror -Wextra -pedantic
- Only write(), va_start/va_arg/va_end, malloc/free allowed
- Betty style: max 40 lines per function, max 5 functions per file
- Required specifiers: c, s, %, d, i, b, u, o, x, X

Give feedback on:
1. Code structure and readability
2. Logical correctness
3. Memory safety and low-level concerns
4. Edge cases and undefined behavior
5. Efficiency and architectural decisions

Pay special attention to format string parsing and specifier
resolution: how the loop reads the format, how specifiers are
detected and dispatched, and what happens with malformed formats.

For every issue, cite the file and line, and say how confident
you are. Do NOT rewrite, optimize, or fix the code.
```

我故意加了项目规则——**没有它们，AI 可能建议项目不允许的东西**。

## 4. AI 反馈摘要

Gemini 给出了清晰有条理的审查。简言之：

- **解析**：循环正确。末尾孤立的 % 返回 -1。未知格式符打印 % 和该字符；
- **结构**：if 链可以换成 switch 或查表；一些 helper 函数不该放在头文件里；
- **正确性**：write 的返回值并非总是被检查；
- **内存**：无堆内存，无泄漏；递归安全因为很短；缺 `<stddef.h>` 才有 NULL；
- **边界**：INT_MIN 处理正确；NULL 字符串打印 (null)；
- **效率**：每个字符一次 write 调用，长文本会慢。

**它给的每一个行号都是对的。它没有编造任何东西。**

## 5. 批判性评估

我没有盲信这份审查。我写了测试，把我们的 _printf 与真 printf 对比。

**Gemini 说对的**：未知格式符在标准 C 里是未定义行为——真；递归安全——真（unsigned int 最多 32 个二进制位，函数最多递归 32 次）；write 的错误处理不好——我测了：**输出关闭时 `_printf("abc")` 返回 -3 而不是 -1**。

**Gemini 错过的：焦点区里最危险的 bug**

我们的解析器在 % 后只读一个字符。所以 `%5d` 里它看到 5、不认识，把 %5 当文本打印，然后把 d 当普通字母打出——**数字从未被读取**。

当后面还有另一个格式符时，这就变得危险：

```c
_printf("[%5d%s]", 42, "hi");
```

%5 没有拿走数字 42。于是 **%s 把 42 当作字符串的地址——程序段错误崩溃**。我用测试确认了这一点。

提示词里明确问过：「malformed formats 会发生什么？」**Gemini 正确描述了代码，却没有看到这个后果。**

**Gemini 错过的：一个隐藏的错误**

```c
_printf("[% d]", 42);   /* prints [% d] */
printf("[% d]", 42);    /* prints [ 42] */
```

输出是错的，**但两个函数都返回 8。一个只检查返回值的测试会通过。错误被藏住了。**

**Gemini 没有做的比较**

对 `abc%`，Gemini 说函数返回 -1——正确。**但它没说我们的 _printf 在返回 -1 之前已经把 abc 打印出去了。真 printf 什么都不打印。**

**Gemini 流于表面的地方**

它建议用 switch 替代 if 链，但没解释问题所在。10 个 case 下两者一样。**真正的限制是 handle_specifier 只接收一个字符，无法向前多看——这才是 %5d bug 背后的真因。**

它警告了错误的进制值与计数溢出。两者都纯属理论：代码只用 2、8、16 进制；溢出计数需要打印超过 20 亿个字符。

**Gemini 错误的地方**

它说 helper 函数不该放在 main.h——但项目要求所有原型都在 main.h 里。**它无视了我给它的规则。**

它说缺 `<stddef.h>` 才有 NULL——但在我们的系统上 `<unistd.h>` 已经定义了 NULL（POSIX 要求如此），代码用全部严格 flag 编译无任何警告。

## 6. 反思：AI 作为代码审查员

**优点**：快、覆盖整个代码库；解释清晰、行号正确；知道常见 C 规则（INT_MIN、未定义行为）。

**局限**：**它读代码，但不运行代码**——它没发现任何一个只在运行时出现的 bug；它添加理论性风险，让审查显得完整；它忘记项目规则，即使规则写在提示词里。

**风险**：每一个论点的语气都同样自信，强的和弱的都是。**初学者可能全部相信。在 C 里，一个听起来自信的错误答案是危险的，因为这些 bug 是静默的：程序可能打印错误输出，或者在之后崩溃。**

## 7. 结论

我会把 AI 审查员当作**第一步**：快速获得概览和一份「待检查清单」。**我不会让它做 C 代码的最终裁判。**

我焦点区里最重要的 bug 不在 AI 的审查里。**我是写了一个测试、运行了它才找到的。**

我的教训：**把 AI 当成一个从不运行代码的聪明同事。听它说，然后测试一切。**

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《I Asked an AI to Review My C Code》的发芽报告

## 材料核心

Hadeel Almutairi（5 min，Holberton School 学生）：目标反转为「审查审查者」——把通过全部检查的 _printf（5 文件 10 格式符/仅 write/无动态内存）交给 Gemini 扮演审查员，提示词含项目约束（C89/-Wall -Werror/Betty 风格/十种格式符）并明确问 malformed formats。Gemini 战绩：每个行号正确、零编造、INT_MIN/(null)/递归上界（32 位=至多 32 层）全对、write 错误处理缺陷真实（输出关闭返回 -3 非 -1）。漏掉三件：①**焦点区最危险的 bug**——%5d 的 5 不被读取、%5 当文本打印，后续 %s 把 42 当字符串地址段错误（prompt 直接问过 malformed formats；真因=handle_specifier 只收一个字符无法前看）；②[% d] 输出错但返回 8——只查返回值的测试会过；③abc% 先打印 abc 再返回 -1 而真 printf 什么都不打印（没做比较）。表面处：switch 建议未触及真因；理论性风险（进制/20 亿字符溢出）让审查显得完整。错误处：无视 prompt 里的项目规则（main.h 原型要求）+stddef.h 误报（unistd.h POSIX 已定义 NULL 编译零警告）。反思三段：强（快/全覆盖/行号准/常识规则）；弱（读不跑/理论风险充数/忘规则）；险（**每个论点同样自信，初学者可能全信——C 的静默 bug 让自信的错误答案危险**）。结论：AI 审查员当第一步（概览+待查清单），最终裁判是你写的测试。

## 发芽 01：「审查审查者」——把评测姿态从求答案反转成考答案

### 种子

「我的目标不是修代码。我的目标是审查审查者：AI 什么时候是对的？什么时候是错的？它漏掉了什么？」

### 故事

这次实验的方法论姿态是它最大的价值：使用者没有把 AI 当「给答案的权威」，而是当「被考核的考生」——预先划定焦点区、给出含项目约束的精确提示词、然后用自己的测试核对每一条论断。这个反转让报告里出现了一种罕见的诚实账本：正确清单（行号全对/递归上界 32 层正确）与错误清单（漏掉段错误级 bug/误报 stddef.h）并列，而非只挑 AI 说得好的部分。这与 12-09 silver medal 译文「审查审查者：差点接受评委判断去改正确的 Agent」同一个自我防备动作——**在 AI 输出面前，工程师的正确姿势不是评估自己的代码，是先评估评审者的可信度**；两者相隔一周独立成文，说明这正在从个案教训变成行业共识。

### Aha 瞬间

**AI 审查的可信度本身是需要被审查的对象——正确姿势是先给评审者出一份带已知答案的考卷（自己的测试），把「AI 说的」降级为「待核实的线索清单」，而不是升格为结论。**

## 发芽 02：「它读代码，但不运行代码」——静默 bug 是静态审查的结构性盲区

### 种子

「%5 没有拿走数字 42。于是 %s 把 42 当作字符串的地址——程序段错误崩溃……提示词里明确问过：『malformed formats 会发生什么？』Gemini 正确描述了代码，却没有看到这个后果。」以及「[% d] 输出是错的，但两个函数都返回 8。一个只检查返回值的测试会通过。」

### 故事

两个漏掉的 bug 有一个共同形状：**它们都活在「执行的后果」里，而不在「代码的文本」里**。%5d→%s 段错误需要理解「解析器只读一个字符」在参数队列上的传递效应——代码文本里没有任何一行写着「崩溃」；[% d] 的隐藏错误更需要一次带真实参数的运行对比才能显形（返回值相同、输出不同）。静态阅读无论多仔细，覆盖的都是「代码说了什么」；这两类 bug 住在「代码做了什么」里。这不是 Gemini 的缺陷而是整个静态审查类别的边界——作者的结论（AI 当第一步概览、最终裁判是你写的测试）等于给两类工具划了司法管辖权：**静态审查管「代码与规则的一致性」，动态测试管「代码与世界的一致性」**；%5d 恰好骑在边界上（文本可推出风险，后果只有运行可见）。这与 12-08 trust agent 译文「注入首测通过、重复三遍 2/3 中招——让 Agent 正确表现一次与可靠表现是两件事」同一认识论：**行为证据只能来自运行。**

### Aha 瞬间

**静态审查的结构性盲区是「只在运行时成立的命题」——解析器歧义引发的参数错位、返回值正确但输出错误的静默偏差，都需要一次带真实输入的运行才显形；AI 审查的正确用法是把它的清单当成测试计划的输入，而不是测试的替代品。**

## 发芽 03：同样自信的语气——理论风险充数与「显得完整」的审查

### 种子

「它警告了错误的进制值与计数溢出。两者都纯属理论：代码只用 2、8、16 进制；溢出计数需要打印超过 20 亿个字符……每一个论点的语气都同样自信，强的和弱的都是。初学者可能全部相信。」以及「它无视了我给它的规则。」

### 故事

这份审查的第三类失败最隐蔽：它不是错，是**用真风险包装的噪音把报告填成了「完整」的形状**——进制错误（代码只用三种进制）与计数溢出（需 20 亿字符输出）都是字面真实、实际不可能的警告，它们让报告读起来面面俱到，同时稀释了真正的焦点区问题。而语气统一意味着读者无法从置信度上区分「段错误级」与「理论级」——作者点出的「初学者可能全部相信」正是 AI 审查进入教育场景的最大风险：新手恰恰最缺分辨强弱论点的经验。加上无视 prompt 内项目规则（建议违反 main.h 约定）与 stddef.h 误报（POSIX 环境已有定义），三件事合起来指向同一课：**AI 审查的输出必须经过「按爆炸半径重排置信度」的后处理，而这个排序能力正是初学者还没有、也最需要练的**。这与 12-09 cdcore 隐藏榜译文「hedge 最坏情况」一样，都是把「不确定性分级」当作工程产出的必备部分。

### Aha 瞬间

**一份语气均匀的审查报告，其危险不在错误而在无差别——理论性风险与段错误级风险穿着同样的自信外衣；使用者必须自带「按爆炸半径重排」的后处理能力，而这恰是初学者最缺的一环，AI 审查在教育场景的真正的险。**

<!-- SPROUT_END -->
