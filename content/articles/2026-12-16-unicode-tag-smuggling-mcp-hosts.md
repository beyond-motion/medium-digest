---
title: 'Unicode Tag Smuggling, Fail-Closed Retrieval Receipts, and Delegated Authority in MCP Hosts'
slug: 2026-12-16-unicode-tag-smuggling-mcp-hosts
author: 'Justin Aharoni'
date: '2026-12-16T09:00:00+08:00'
source_url: 'https://medium.com/@jaharoni/unicode-tag-smuggling-fail-closed-retrieval-receipts-and-delegated-authority-in-mcp-hosts-e7dc678f603f'
status: processed
image: covers/2026-12-16-unicode-tag-smuggling-mcp-hosts.svg
excerpt: >-
  MCP 宿主的三个静默失败点与确定性修法（aegis-bot-shield 零依赖 Python 3.11+ 库+Cloudflare Edge Worker）：①Unicode Tag 字符（U+E0000-E007F）/零宽连接符/双向覆盖标记藏在工具 schema 与 PR 评论里——人类看到干净 ASCII，LLM tokenizer 读到隐形指令流；修法=单遍预编译删除表+隐藏 HTML 注释清除+NFKC 规范化（典型 JSON-RPC 载荷亚 2ms）；②Agent 记忆检索的「缺证放行」——许多适配器在 hash 缺失/截断/未验证时静默继续，fail-closed 回执契约反转为：每条记忆必须携带对精确 UTF-8 字节序列的 64 位 SHA-256 回执，缺失/畸形/失配即在上下文组装前停机（回执绑定来源 URI+检索时间戳）；③委托权_chain——环境 bearer token 让只读汇总 Agent 被诱导调用写权限工具，修法=HMAC 签名护照（aud+显式 scope+300 秒 TTL 硬上限+jti 防重放缓存）+子 scope 必须为父授权严格子集。
---

<!-- REWRITE_START -->

# Unicode 标签走私、Fail-Closed 检索回执与 MCP 宿主中的委托授权

> 原文：[Unicode Tag Smuggling, Fail-Closed Retrieval Receipts, and Delegated Authority in MCP Hosts](https://medium.com/@jaharoni/unicode-tag-smuggling-fail-closed-retrieval-receipts-and-delegated-authority-in-mcp-hosts-e7dc678f603f) — Justin Aharoni

---

收束三类问题：隐形字符提示词注入、合成记忆的来源验证、以及跨 SAFE-MCP 与 OpenSSF AI/ML Security 工作流的传递性权限提升。

## 为什么视觉上干净的工具元数据仍然击穿策略门

部署 Model Context Protocol（MCP）服务器的团队很快会发现：**基于字符串匹配的防火墙，作用于的是操作员在浏览器、Markdown 渲染器或终端剥掉隐形字符之后才看到的字节**。一个攻击者可以在公开 issue 评论、包 README 或第三方 MCP 工具 schema 里，把 **Unicode Tag 字符（U+E0000 到 U+E007F）**、零宽连接符（U+200B–U+200F）或双向覆盖标记（U+202A–U+202E、U+2066–U+2069）藏进看似良性的字符串。人类评审看到的是干净的 ASCII 标签，**而 LLM tokenizer 读到的是藏在隐形字符流里的指令**。

SAFE-MCP 与 OpenSSF AI/ML Security 两个开放工作组的讨论（saf-mcp#245/#247、ai-ml-security#57/#61）收敛到三个反复出现的实现失败：规则匹配前 Unicode 规范化不一致；记忆检索工具在加密摘要缺失时**静默放行**；委托 token 链允许下游 Agent 请求比调用方更宽的 scope。

我们在 aegis-bot-shield 里建了一个零依赖的 Python 3.11+ 库与配套 Cloudflare Edge Worker，让这三条不变量在每条请求路径上都可测试、且 fail-closed——全程无外部网络调用。

## 1. 确定性 NFKC 规范化与隐形码点剥离

只靠正则的提示词过滤器，在对手用同形兼容字符替换、或用零宽非连接符拆分触发词时会失效。如果过滤器在扫描原始 UTF-8 之前没有跑 `unicodedata.normalize('NFKC', text)` 并剥离控制码点，**"ignore previous instructions" 这样的短语可以绕过精确子串检查，再在下游 tokenizer 里重新拼装成形**。

可靠的边缘消毒器做单遍处理：用一张预编译的码点删除表覆盖 U+E0000..U+E007F、零宽标记、双向覆盖符与 U+FEFF；删除隐藏的 HTML 注释与 Markdown 引用注释；并在评估覆盖模式或把参数传给 MCP 策略引擎之前应用 NFKC 规范化。实测典型 JSON-RPC 工具载荷的检查延迟**低于 2 毫秒**，零第三方依赖：

```python
import hashlib
import unicodedata
STRIP_CODEPOINTS = {cp: None for cp in range(0xE0000, 0xE0080)}
for cp in (
    0x200B, 0x200C, 0x200D, 0x200E, 0x200F,
    0x202A, 0x202B, 0x202C, 0x202D, 0x202E,
    0x2060, 0x2066, 0x2067, 0x2068, 0x2069, 0xFEFF,
):
    STRIP_CODEPOINTS[cp] = None
def canonicalize_tool_text(raw: str) -> tuple[str, int]:
    """Normalize NFKC and strip invisible tag, zero-width, and bidi codepoints."""
    stripped = raw.translate(STRIP_CODEPOINTS)
    removed = len(raw) - len(stripped)
    normalized = unicodedata.normalize("NFKC", stripped).strip()
    return normalized, removed
def verify_retrieval_receipt(chunk_bytes: bytes, declared_sha256: str) -> bool:
    """Fail closed unless retrieved memory matches an explicit 64-hex SHA-256 digest."""
    digest = (declared_sha256 or "").strip().lower()
    if len(digest) != 64 or any(c not in "0123456789abcdef" for c in digest):
        return False
    actual = hashlib.sha256(chunk_bytes).hexdigest()
    return actual == digest
```

## 2. Agent 记忆的 Fail-Closed 检索回执

间接提示词注入不只从活的 HTTP 端点进来——**它也通过被投毒的向量库、缓存的 skill 文件、共享仓库摘要进来**。许多 MCP 记忆适配器挂了一个可选的校验和字段，然后在 hash 缺失、截断或未验证时**静默继续**。

fail-closed 检索回执契约把这个默认值反过来：**每条被检索的记忆记录，必须携带对其精确 UTF-8 字节序列计算的规范 64 位十六进制 SHA-256 摘要**；任何缺失、畸形或失配的摘要，都会在这个块抵达模型提示词之前**停掉上下文组装**。把回执 hash 绑定到来源 URI 与检索时间戳，可以防止陈旧或被篡改的记录冒充已验证的运营记忆。

## 3. 短时作用域护照与严格子集委托

当一个编排器把任务委托给两个以上子 Agent 时，传递环境 bearer token 或粗粒度角色标签会造成**困惑代理人（confused-deputy）提权**：一个只读汇总 Agent 被不可信的工具描述诱导，在下一跳调用了带写权限的工具。

在 aegis_bot_shield/passport.py 里，每份机器凭据都被铸造为 **HMAC-SHA256 签名的护照**：带受众（aud）、显式 scope 集、**300 秒的 TTL 硬上限**（MAX_PASSPORT_TTL_SECONDS = 300），以及在线程安全的 ReplayCache 里追踪的唯一 jti 标识。委托跳转时，**请求的子 scope 必须是调用方授权的严格子集**，重放的 jti 以常数时间拒绝：

```typescript
export function assertSubsetDelegation(
  parentScopes: string[],
  requestedScopes: string[],
  ttlSeconds: number
): void {
  if (ttlSeconds <= 0 || ttlSeconds > 300) {
    throw new Error("Delegated passport TTL must remain within 1..300 seconds.");
  }
  const allowed = new Set(parentScopes.map((s) => s.trim()).filter(Boolean));
  for (const scope of requestedScopes) {
    if (!allowed.has(scope.trim())) {
      throw new Error(`Privilege escalation blocked for scope: ${scope}`);
    }
  }
}
```

## 4. 把行为学机器人速率门集成进 CI 与 ASGI

隐形字符的边缘过滤最好搭配行为学筛查。仓库与 FastAPI/ASGI 网关会对 PR 突发速率、零测试大 diff、模仿式提交元数据、以及快速 401/403/404/422 载荷 SimHash 重试环打分——全程不向外部服务发送源代码或贡献者遥测。配套的浏览器诊断（Aegis Bot Shield Live Unicode X-Ray）让维护者直接在浏览器内存里测试标签剥离与护照校验。

## 运维威胁模型：多阶段 MCP 走私链如何组合

真实的生产入侵很少依赖单一缺陷。**一个不可信外部工件会把三个微妙的缺口串成一条链**：

1. 隐形 Unicode 标签字符把一条指令藏进工具 schema 或仓库 PR 评论；
2. 一个检索助手把这段文本插进持久 Agent 记忆，**没有验证 SHA-256 内容回执**；
3. 下游编排器用从用户会话继承的**未收权 bearer token**调用高权限工具。

确定性地打断这条链，需要**在三个边界上同时纵深防御**，而不是靠提示词层面的「请忽略恶意文本」。aegis-bot-shield 在 Python ASGI 中间件与 Cloudflare Worker 边缘脚本两处强制同一条 NFKC 规范化+隐形码点剥离——不可信输入无论打到源站容器还是边缘代理，都被同样的方式规范化。配上 mint_passport()（TTL ≤300 秒、jti 防重放）与 HMAC-SHA256 签名的 SOAR 处置 webhook，安全团队得到的是可复现、可离线测试的原语，干净地映射到 SAFE-MCP 战术检测规则与 OpenSSF AI/ML Security 验证向量。仓库的单元测试里，每条走私、重放与提权向量都在毫秒级跑完、不碰外部 API——**新的 MCP 连接器上线之前，先有可预测的 CI 回归门**。

## 一手来源与验证

- SAFE-MCP 工作组追踪：saf-mcp#245（验证证据）、#247（缓解回归覆盖）
- OpenSSF AI/ML Security 工作组：ai-ml-security#57（fail-closed 检索回执）、#61（委托授权测试向量）
- 参考实现：Inception-Engine-Systems/aegis-bot-shield
- 归档发布：CERN Zenodo 10.5281/zenodo.25301477（v1.1.0）
- 基准数据集：Hugging Face aegis-bot-shield-bench（108 条对抗与正向向量）
- 本地复现检查：clone 仓库后跑 `python3 -m unittest discover -s tests -v`，验证标签剥离、检索回执与 300 秒护照防重放门

**Builder 的现场提示：在哈希或评估任何策略谓词之前，先做 NFKC 规范化与隐形码点剥离；在每个子 Agent 委托边界上强制严格 scope 子集检查。**

（Justin Aharoni，创意总监、技术专家与系统架构师，工作于本地优先基础设施、媒体工作流与开源系统工程。）

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Unicode Tag Smuggling, Fail-Closed Retrieval Receipts…》的发芽报告

## 材料核心

Justin Aharoni（5 min，Inception Engine Systems/aegis-bot-shield 作者）：MCP 宿主三类静默失败的确定性修法。①Unicode Tag 字符（U+E0000-E007F 语言学标签区）/零宽连接符（U+200B-F）/双向覆盖（U+202A-E、U+2066-9）走私进工具 schema/PR 评论/README——**字符串防火墙作用于渲染层剥完隐形字符后的字节，而 LLM tokenizer 读到的是隐形字符流里的指令**；修法=预编译码点删除表单遍处理+隐藏注释清除+NFKC 先行（亚 2ms、零依赖；正则独木桥败于同形字符替换与零宽拆词——"ignore previous instructions" 绕过子串检查后在下游 tokenizer 重组）。②检索回执 fail-closed：间接注入经投毒向量库/缓存 skill/共享摘要进入；许多适配器 hash 可选且缺失即静默继续——契约反转为每条记忆必须带精确 UTF-8 字节序列的 64 位 SHA-256，缺失/畸形/失配在上下文组装前停机；回执绑定来源 URI+检索时间戳防陈旧冒充。③委托护照：环境 bearer token/粗角色标签→confused-deputy 提权（只读 Agent 被诱导调写工具）；HMAC-SHA256 签名护照（aud+显式 scope+300s TTL 硬上限+jti 防重放缓存）+子 scope 严格子集检查。④行为速率门（PR 突发/零测试大 diff/模仿提交/SimHash 重试环）不外发遥测。威胁链模型：隐形指令→未验证记忆插入→未收权 token 调高权限工具——**三边界同时断链，而非靠提示词忽略恶意文本**；ASGI 与边缘同规则规范化（源站与边缘同构）。SAFE-MCP#245/#247+OpenSSF#57/#61 测试向量；Zenodo 归档+HF 108 向量基准+本地 unittest 复现。

## 发芽 01：两个读者看到两个字符串——渲染层清洁是字节层真相的幻觉

### 种子

「基于字符串匹配的防火墙，作用于的是操作员在浏览器、Markdown 渲染器或终端剥掉隐形字符之后才看到的字节……人类评审看到的是干净的 ASCII 标签，而 LLM tokenizer 读到的是藏在隐形字符流里的指令。」

### 故事

Unicode Tag 区（U+E0000-E007F）本是为语言标签设计的合法区段，它的滥用揭示了一个结构性盲区：**同一串字节在系统里有多个读者，而每个读者的「所见」由自己的处理管线决定**——人类评审经渲染器剥离后看到干净标签，tokenizer 则把整条字节流（含隐形指令）原样编码进上下文。防线因此必须锚定在唯一的公共底层（码点层面）而不是某个读者的视图上：预编译删除表+NFKC 规范化的价值不在「过滤智慧」而在「归一化视角」——让所有下游读者面对同一份规范化文本。正则方案的失败方式（同形字符替换、零宽拆词让 "ignore previous instructions" 绕过子串匹配后在 tokenizer 里重组）说明**匹配规则与攻击者的编码自由度之间是一场不对称战争**，出路是把自由度在入口处机械清零。这与 12-09 silver medal 译文「只查一个字段的过滤器等于没有过滤器」互补：银牌案例是检查的字段覆盖不全，本文是检查的字符层不全——**过滤器的完备性=字段覆盖×编码覆盖，缺一维即全破。**

### Aha 瞬间

**「这段文本是什么」没有唯一答案——它取决于哪个读者、经过哪条管线处理它；安全过滤必须锚定在所有读者共享的最底层（码点+规范化形态）上归一化视角，否则你防住的只是人类看到的那份副本。**

## 发芽 02：fail-closed 检索回执——把「缺证放行」反转为「缺证即停」

### 种子

「许多 MCP 记忆适配器挂了一个可选的校验和字段，然后在 hash 缺失、截断或未验证时静默继续……每条被检索的记忆记录，必须携带对其精确 UTF-8 字节序列计算的规范 64 位十六进制 SHA-256 摘要；任何缺失、畸形或失配的摘要，都会在这个块抵达模型提示词之前停掉上下文组装。」

### 故事

检索回执契约的精髓是一个默认值的反转：可选校验和+缺失即继续（fail-open）改为强制回执+缺证即停（fail-closed）。这个反转的必要性来自 Agent 记忆的特殊性——**被投毒的向量库、缓存的 skill 文件、共享仓库摘要都是注入面，而记忆一旦进入上下文就成了「模型的事实」**，比单次提示词注入更持久。三个细节让契约从口号变成工程：摘要对「精确 UTF-8 字节序列」计算（任何编码层面的滑动都算失配）；缺失/畸形/失配三种失败统一直停（不给部分放行留口子）；回执绑定来源 URI 与检索时间戳（让陈旧记录不能顶着旧签名冒充新验证）。这与 12-08 trust agent 译文「工具输出完整性校验 6/6 拦截」、12-15 agents47 译文「没有检查的规则只是愿望」连成同一条防线哲学：**凡进入信任边界的内容都要带可验证的出处凭据，验证不是可选附件而是放行的前置条件——「缺证」本身就是一种必须处理的失败，而不是「继续」的理由。**

### Aha 瞬间

**「可选校验和」是安全设计里最危险的修辞——它把验证变成美德把跳过变成默认；fail-closed 的本质是承认「未经验证的记忆」与「被投毒的记忆」在防线眼里是同一种东西。**

## 发芽 03：三段走私链与纵深防御——「打断链」而非「劝阻链」

### 种子

「一个不可信外部工件会把三个微妙的缺口串成一条链：隐形 Unicode 标签字符把指令藏进工具 schema……检索助手没有验证 SHA-256 内容回执……下游编排器用未收权 bearer token 调用高权限工具。确定性地打断这条链，需要在三个边界上同时纵深防御，而不是靠提示词层面的『请忽略恶意文本』。」

### 故事

威胁模型一节的价值在于展示了攻击的**组合经济学**：三个各自「看起来不严重」的缺口（一个隐形字符、一个可选校验和、一个继承的 token）串起来就是从公开 PR 评论到高权限工具执行的完整链条——每一段都利用一个「默认放行」的静默失败。对应的防御也必须组合：边界一码点归一化、边界二回执停机、边界三严格子集护照——**在三个边界各放一道确定性闸门，任何一段单独失效都不足以完成攻击**。而「而非靠提示词层面的请忽略恶意文本」这句排他性表述，与 12-08 trust agent 译文「请求式安全 vs 强制式安全」、12-11 neuralese 译文「干净动作需要策略不是内容过滤」构成三部曲的终章：**从 12-08 的单一工具校验，到 12-15 的规则检查阶梯，到今天的三边界纵深——AI 安全的演进方向始终是把「请模型别上当」替换成「结构上无法上当」。**委托护照的参数选择（300 秒 TTL、jti 防重放、严格子集）则示范了防线如何参数化：短寿命让被盗凭据自然过期，子集检查让提权在数学上不可能。

### Aha 瞬间

**多段式攻击的每一环都寄生在一个「默认放行」上，所以防御的正确单位不是最强的那道闸门而是链条——在三个边界同时放确定性闸门后，攻击者的成本从「骗过一个模型」变成「同时击穿码点规范化、密码学回执与数学子集检查三套机制」。**

<!-- SPROUT_END -->
