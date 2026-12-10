---
title: 'Your Kafka Consumer Will Charge the Customer Twice. Here''s How to Make It Exactly-Once in Go'
slug: 2026-12-09-kafka-exactly-once-go
author: 'Ali Moradi'
date: '2026-12-09T09:00:00+08:00'
source_url: 'https://medium.com/@ali127dev/your-kafka-consumer-will-charge-the-customer-twice-heres-how-to-make-it-exactly-once-in-go-923a248bfae0'
status: processed
image: covers/2026-12-09-kafka-exactly-once-go.svg
excerpt: >-
  每个 broker 都承诺 at-least-once 投递——崩溃后它分不清「处理前挂了」和「处理后没提交 offset」，所以两种情况都重投；「先查再处理」的已处理表有两个洞（并发竞态+进程与记忆不原子）；Transactional Inbox 把「我处理过这条消息」的记录与业务变更放进同一个事务（SELECT FOR UPDATE 行锁让并发副本排队），崩溃点无论在哪都安全；xinbox 库补齐生产细节（lease 防慢处理器双跑、SKIP LOCKED 横向扩展、指数退避+抖动、可查询死信、Prometheus/OTel）；诚实边界：事务外 writeup 只保证内存中的处理，外部 API 调用要传 m.ID 当幂等键让对方去重。
---

<!-- REWRITE_START -->

# 你的 Kafka 消费者会让客户被扣两次款。这是在 Go 里做到恰好一次的方法

> 原文：[Your Kafka Consumer Will Charge the Customer Twice. Here's How to Make It Exactly-Once in Go](https://medium.com/@ali127dev/your-kafka-consumer-will-charge-the-customer-twice-heres-how-to-make-it-exactly-once-in-go-923a248bfae0) — Ali Moradi

---

这是一个看起来完全没问题的 Kafka 消费者：

```go
func handle(ctx context.Context, msg *sarama.ConsumerMessage) error {
    var evt OrderPaid
    if err := json.Unmarshal(msg.Value, &evt); err != nil {
        return err
    }
    _, err := db.ExecContext(ctx,
        `UPDATE accounts SET balance = balance - $1 WHERE id = $2`, evt.Amount, evt.AccountID)
    return err
}
```

读一条消息、更新数据库、提交 offset。每篇教程都长这样。

现在想象：消费者更新了余额，然后 pod 在 offset 提交之前重启了。Kafka 完全不知道这条消息已经被处理过，于是把它交给下一个消费者——**余额被扣了两次**。

这不是 Kafka 的 bug，也不罕见。这就是每个消息 broker 的设计方式。本文要讲清楚：为什么重复不可避免、为什么常见的「先查一下见没见过」修法依然是坏的、以及 Transactional Inbox 模式如何把它正确修掉。示例用我为此写的开源 Go 库 [xinbox](https://github.com/Ali127Dev/xinbox)。

## 为什么重复是有保证的

broker 无法知道你的副作用是否在崩溃前发生，所以它只能再投一次。

Kafka、RabbitMQ、NATS、SQS、Redis Streams 和 Pub/Sub 都承诺 **at-least-once 投递**——「每条消息你都会收到，可能不止一次」。它们不得不这样工作，因为崩溃之后，broker 分不清这两种情况：

1. 消费者在**处理之前**死了；
2. 消费者在**处理之后、确认之前**死了。

情况 1 里 broker 必须重投，否则消息就丢了。既然分不清 1 和 2，那就两种都重投。日常运维里的很多事件同样触发它：

- Kafka **rebalance** 会重放自上次提交 offset 以来的所有消息；
- SQS 的 **visibility timeout** 在你的 handler 还在跑时就到期，第二个消费者同时拿到同一条消息；
- 生产者重试一次**其实成功了**的发布，消息于是存在两份。（每个 outbox 都一样，包括我自己的 xoutbox。）

所以真正的问题从来不是「我怎么避免重复」，而是**「我怎么让处理一条重复消息变得无害」**。

## 差点就对的修法

大多数团队的直觉方案：维护一张已处理消息 ID 的表。

```go
if alreadyProcessed(msg.ID) {
    return nil
}
process(msg)
markProcessed(msg.ID)
```

它有两个洞：

- **有竞态**。同一消息的两个副本同时到达（SQS visibility timeout 的问候）——两个都通过了 `alreadyProcessed` 检查，两个都被处理。
- **不原子**。如果进程在 `process` 与 `markProcessed` 之间崩溃，活儿干完了但没记住，重投会再跑一遍。我们回到了原点。

**检查和动作必须一起发生，并发副本必须互相等待。**

## 正解：在同一个事务里记忆并行动

「我处理过消息 X」这条记录，与处理 X 产生的效果，要么一起提交，要么一起不提交。

Transactional Inbox 模式把「我见过这条吗」的记录，挪进了与业务变更**同一个数据库事务**：

```sql
BEGIN;
  -- 锁住这条消息的行；并发副本在这里等待
  SELECT status FROM inbox WHERE id = 'evt-42' FOR UPDATE;
  -- 如果已处理：停止，它是重复的
  UPDATE accounts SET balance = balance - 100 WHERE id = 7;
  UPDATE inbox SET status = 'processed' WHERE id = 'evt-42';
COMMIT;
```

于是每一种失败情形都安全了：

- **提交前崩溃**：两个变更一起回滚，重投会把消息处理一次；
- **提交后崩溃**：重投发现 `processed`，跳过；
- **两个副本同时到**：第二个在行锁上阻塞，拿到锁后看到 `processed`，跳过。

窗口不存在了。这就是 xinbox 做的事，外加它周围的一整套生产细节。

## xinbox 实战

你写的 handler 会收到一个事务，所有数据库写入都走它：

```go
mux := xinbox.NewMux()
mux.Register("order.paid", xinbox.JSON(
    func(ctx context.Context, tx xinbox.Tx, evt OrderPaid, m xinbox.Message) error {
        _, err := tx.ExecContext(ctx,
            `UPDATE accounts SET balance = balance - $1 WHERE id = $2`, evt.Amount, evt.AccountID)
        return err
    }))
```

`tx` 就是普通的 `*sql.Tx`，sqlc 生成的代码也能用。返回 `nil` 就提交；返回错误就整体回滚、稍后重试。

然后接一个 broker。xinbox 提供两种处理方式：

**1. 持久化 inbox（默认选择）**。消费者把每条消息存进 inbox 表并立刻 ack broker——重复在插入时就被丢弃。后台 worker 再处理存下的消息，带重试、退避、死信队列和按键排序：

```go
store := postgres.New(db)
_ = store.Migrate(ctx)
worker := xinbox.NewWorker(store, mux, xinbox.WithCleanup(time.Minute, 14*24*time.Hour))
go worker.Run(ctx)
group, _ := sarama.NewConsumerGroup(brokers, "billing", kafka.NewSaramaConfig())
enqueue := xinbox.NewEnqueuer(store, db, xinbox.WithNotify(worker.Notify))
consumer := kafka.New(group, []string{"orders"}, enqueue, kafka.Config{})
log.Fatal(consumer.Run(ctx))
```

**失败的 handler 永远不会卡住你的 Kafka 分区**——重试发生在 inbox 里，而不是 broker 上。

**2. Inline**。小而快的 handler 可以跳过队列直接在消费者里处理，仍与去重记录在同一个事务里：

```go
p := xinbox.NewProcessor(store, mux)
consumer := nats.New(jsConsumer, p, nats.Config{})
```

即便在这里，失败也会计数：一条总是失败的「毒消息」在尝试次数到限后进死信，而不是被无限重投。

同一套代码支持 Kafka、NATS JetStream、RabbitMQ、Redis Streams、Amazon SQS（含 SNS）和 Google Cloud Pub/Sub，数据库支持 PostgreSQL、MySQL 或 SQLite。

## 什么让它达到生产级

点子一张餐巾纸写得下，大规模安全地跑它就多得多了。xinbox 处理了这些容易漏掉的点：

- **慢 handler 永远不会被跑两次**。跑超过租约时长的 handler 一直锁着自己的行，别的 worker 抢不走消息、不会重启它；
- **横向扩展**。worker 随便开多少个，它们用 `FOR UPDATE SKIP LOCKED` 和租约认领消息，崩掉的 worker 的消息会被别人接手；
- **按需重试**。默认指数退避加抖动；坏 payload 返回 `xinbox.Permanent(err)` 立即进死信；下游 API 要求等一会儿就 `xinbox.RetryAfter(err, 30*time.Second)`；
- **排序**。同 key 的消息按序处理，`WithOrdering()` 让它在重试和多个 worker 之间也严格成立；
- **可查询的死信队列**。死消息留在表里带着最后一次错误；修好 bug 后 `store.Requeue(ctx)` 重放它们；
- **每次调用都有超时**，handler 里的 panic 会被 recover——一条坏消息拖不垮整个 worker；
- **可观测性**。Prometheus 指标、延续生产者链路的 OpenTelemetry span、结构化 slog 日志、Kubernetes 健康检查；
- **真实测试过**。超过 200 个测试跑在 race detector 下；一致性套件对着真实的 PostgreSQL、MySQL、SQLite 跑，消费者对着真实的 Kafka、NATS、RabbitMQ、Redis 和 SQS（ElasticMQ）测。

一句诚实的话：**exactly-once 只覆盖你通过 `tx` 做的写入**。调支付提供商或邮件 API 的 HTTP 调用没法加入你的数据库事务。对这些，xinbox 给你一个稳定的 `m.ID`——把它作为幂等键传给外部 API（Stripe 和多数邮件服务商都接受），让它们在自己那边去重。

## Outbox + Inbox：服务之间的恰好一次

xoutbox 保证出门的东西不丢，xinbox 保证进门的东西不跑两遍。

在早前一篇关于**双写 bug 与 Transactional Outbox 模式**的文章里我说过：outbox 和 inbox 是同一个想法的两半——

- 生产者侧，xoutbox 确保每个已提交的变更都产生事件。它是 at-least-once 的，所以可能发布两次；
- 消费者侧，xinbox 确保每个事件只被处理一次，哪怕它到达两次。

它们被设计成配合使用：xoutbox 把事件 ID 放进 `outbox-id` header，每个 xinbox 消费者自动读取它。于是即便 xoutbox 用两个不同的 Kafka offset 把同一事件发布了两次，xinbox 看到的是同一个 ID、只处理一次。**这就给了你从一个服务的数据库到另一个服务的数据库之间事实上的恰好一次处理，全程没有分布式事务。**

## 同一个 bug 也在你的 HTTP API 里

重复不只来自 broker。手机 app 发 `POST /payments`，网络把响应丢了，app 重试——第一个请求其实成功了。没有防护，客户被扣两次款。

标准修法是 **Idempotency-Key** header（一份 IETF 草案，Stripe 等在用）：客户端随请求带一个唯一 key，服务端为这个 key 记住响应。xinbox 内置了 HTTP 中间件：

```go
keeper := idempotency.New(postgres.NewIdempotencyStore(db))
protect := idempotency.Middleware(keeper,
    idempotency.WithScope(func(r *http.Request) string { return auth.UserID(r) }),
)
mux.Handle("POST /payments", protect(paymentsHandler))
```

它的行为表：

| 场景 | 结果 |
|---|---|
| 首次带 key 的请求 | 跑 handler 并存下响应 |
| 相同 key 相同请求，稍后再来 | 返回存下的响应，带 `Idempotent-Replayed: true` |
| 第一个还在跑时同 key 到达 | 409 Conflict |
| 相同 key 不同 body | 422 Unprocessable Content |
| handler 以 5xx 失败 | 不存响应，客户端可以安全重试 |

长请求靠**锁心跳**保持保护；key 按用户分区，一个用户没法重放另一个用户的响应；客户端在支付还在跑时断线，结果依然会被存下——重试拿到的是重放而不是第二次扣款。对 gRPC、后台任务或 CLI，`keeper.Do(ctx, key, fingerprint, fn)` 提供同样的保护，不依赖 HTTP。

## 上手

```
go get github.com/Ali127Dev/xinbox
```

推荐的采用路径：

1. **选定稳定的消息 ID**。如果你用 xoutbox 发布，已经有了；
2. 把消费者的数据库写挪进 xinbox handler，走 `tx`；
3. 从持久化 inbox（Enqueuer + Worker）起步——这是最安全的默认；
4. **保留期设得比任何可能的重放都长**（比如 14 天），让老副本也还能被认出来；
5. 给所有「创建东西或动钱」的端点加 Idempotency-Key 中间件。

测试用 memstore 全内存跑，不需要数据库。

## 收尾

At-least-once 投递不是你能配置掉的 bug——它是每个 broker 给你的交易条款。唯一真正的修法是让你的处理幂等，而最可靠的幂等手法，就是**把「我处理过这条消息」与处理本身记进同一个事务**。

xinbox 替你做了这件事，并处理好了那些难受的生产细节：并发副本的行锁、崩溃 worker 的租约、重试、死信、排序，以及你的 HTTP API 的同款保护。

（Ali Moradi——Go 服务可靠性短系列的第三篇：xerr 管安全错误处理，xoutbox 管可靠事件发布，xinbox 管恰好一次消费。）

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Your Kafka Consumer Will Charge the Customer Twice》的发芽报告

## 材料核心

Ali Moradi（8 min，xinbox 开源 Go 库作者）：从「每篇教程都长那样」的消费者代码切入——余额更新后、offset 提交前 pod 重启 → 余额扣两次。重复的根源：所有主流 broker（Kafka/RabbitMQ/NATS/SQS/Redis Streams/Pub/Sub）都承诺 at-least-once，因为崩溃后 broker 分不清「处理前死」与「处理后未确认死」，两种都重投；rebalance、SQS visibility timeout、生产者重试同样制造副本。直觉修法（已处理 ID 表）两洞：并发竞态（两副本同时过检查）+ 不原子（process 与 markProcessed 之间崩溃）。正解 Transactional Inbox：「我处理过 X」与 X 的效果同一事务提交——SELECT FOR UPDATE 行锁让并发副本排队，三种失败情形（提交前崩/提交后崩/同时到达）全部安全。xinbox 两种模式：持久化 inbox（默认：插入去重+后台 worker+重试退避死信+按键排序，失败不卡分区）与 inline（同事务内联处理）。生产细节：慢 handler 租约锁防双跑、FOR UPDATE SKIP LOCKED 横向扩展、Permanent/RetryAfter 重试语义、严格排序、可查询死信+Requeue、超时+panic recover、Prometheus/OTel/slog/健康检查、200+ 测试过 race detector、对真实五类 broker 与三库做一致性套件。诚实边界：exactly-once 只覆盖事务内写入，外部 API 用 m.ID 当幂等键。Outbox+inbox 合体：outbox-id header 自动传递，服务间事实恰好一次、无分布式事务。HTTP 侧 Idempotency-Key 中间件（IETF 草案/Stripe 同款）：首跑存储、重放带 Idempotent-Replayed、并发 409、不同 body 422、5xx 不存可安全重试、锁心跳+按用户 scope。五步采用路径+memstore 内存测试。

## 发芽 01：重复不可消灭，只能无害化——问题的正确重构

### 种子

「所以真正的问题从来不是『我怎么避免重复』，而是『我怎么让处理一条重复消息变得无害』。」以及「At-least-once 投递不是你能配置掉的 bug——它是每个 broker 给你的交易条款。」

### 故事

这篇文章最有价值的一步不是给出解法，而是重构问题。面对重复消息，工程师的第一直觉是「消灭它」：加去重表、加唯一约束、调 broker 配置。但作者论证了消灭在原理上不可能——broker 的信息边界决定了它永远无法区分「没做」和「做了没说」，所以它只能选择「宁可多做」。既然重复是交易条款的一部分，工程目标就从「阻止重复到达」变成「重复到达也无害」。这个重构把战场从不可控的 broker 侧搬回了完全可控的消费者侧。与 12-08 trust agent 译文的「把决定从模型手里拿走」同一条元原则：**不要试图让不可控的组件变得可靠，要让可靠的部分吞下不可控组件的全部失误模式。**

### Aha 瞬间

**「避免重复」是错误的问题，「容忍重复」才是正确的问题——当你无法控制一个组件的输出时，你的系统必须把它的每一种失误模式都当作合法输入来设计。**

## 发芽 02：检查与行动的原子性——「记性」和「手脚」必须长在同一笔交易里

### 种子

「它有两个洞：有竞态——两个副本同时通过 alreadyProcessed 检查；不原子——如果进程在 process 与 markProcessed 之间崩溃，活儿干完了但没记住……检查和动作必须一起发生，并发副本必须互相等待。」

### 故事

直觉修法（先查已处理表、再处理、再标记）的失败值得细读，因为它是一个通用的失败模板：**把「判断」和「后果」放进两个不可分割的步骤，中间就有宇宙射线**。两个洞对应两类威胁——并发（同一时刻两个判断都通过）与崩溃（判断的后果已发生、判断的记录未落盘）。Transactional Inbox 的修法不是更好的检查，而是取消「检查」这个独立步骤：把记录本身作为业务变更的一部分放进同一事务，用数据库的原子性同时解决两类威胁。SELECT FOR UPDATE 的行锁则负责第三件事——让并发副本互相等待，把「同时」变成「先后」。这与 11-27 译文的「hook 才是强制」同谱系：**凡是「检查后再做」的守则，只要检查与做不在同一个原子单元里，就只是建议，不是保证。**

### Aha 瞬间

**任何「先检查 X 再做 Y」的守则，其可靠性上限是 X 与 Y 之间的间隙——把记录和后果放进同一个事务，不是更小心地检查，而是让「检查」这个概念消失。**

## 发芽 03：幂等是分层的——诚实边界的价值

### 种子

「一句诚实的话：exactly-once 只覆盖你通过 tx 做的写入。调支付提供商或邮件 API 的 HTTP 调用没法加入你的数据库事务。对这些，xinbox 给你一个稳定的 m.ID——把它作为幂等键传给外部 API，让它们在自己那边去重。」

### 故事

这篇文章最容易被略过、却最能体现工程判断的，是那句「诚实的话」：Transactional Inbox 的恰好一次保证有一条清晰边界——数据库事务的边界。事务外的世界（支付 API、邮件 API）不归它管，作者没有假装管得了，而是把责任转交给协议层的另一个机制：把消息 ID 作为幂等键传出去，让外部服务在自己的存储里去重。「恰好一次」因此不是单一机制达成的，而是**分层幂等的组合效果**：本库管事务内，Idempotency-Key 管事务外，outbox-id header 管服务间。承认每一层的边界、并指明边界处的交接协议，比宣称一个万能解更接近真实的生产系统——与 12-08 TabDiff 译文的「复现者勘定适用边界」同一种诚实。

### Aha 瞬间

**「恰好一次」从来不是一个机制，是一串机制的接力——每一层恰好一次都有自己的管辖边界，系统的总保证等于各层边界处交接协议的可靠性；说清楚「我不管什么」和说清楚「我管什么」同样重要。**

<!-- SPROUT_END -->
