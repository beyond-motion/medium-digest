---
title: 'Vancouver Kept Its Clocks. Bookings Stored in UTC Moved an Hour'
slug: 2026-12-21-vancouver-utc-bookings
author: 'Gabriel Anhaia'
date: '2026-12-21T09:00:00+08:00'
source_url: 'https://medium.com/@anhaia.gabriel/vancouver-kept-its-clocks-bookings-stored-in-utc-moved-an-hour-7b901302f97a'
status: processed
image: covers/2026-12-21-vancouver-utc-bookings.svg
excerpt: >-
  温哥华废除了夏令时，「永远存 UTC」的预约立刻全错一小时：18:00Z 二月写作时是上午十点、十一月后读出来是十一点。修法是把承诺放回领域——存本地钟面时间+时区键、UTC 瞬时通过端口派生为可失效缓存；配 fold 往返探测、伪造时区规则的测试、启动时区断言与旧规则数据回填食谱。
---

<!-- REWRITE_START -->

# 温哥华把钟留下了，存成 UTC 的预约却挪了一小时

> 原文：[Vancouver Kept Its Clocks. Bookings Stored in UTC Moved an Hour](https://medium.com/@anhaia.gabriel/vancouver-kept-its-clocks-bookings-stored-in-utc-moved-an-hour-7b901302f97a) — Gabriel Anhaia

---

## 事故：二月存的钟面时间，十一月读错一小时

二月，一位患者在温哥华的诊所预约了 12 月 15 日 10:00。你的服务按每场代码评审教的做了：换算成 UTC，存下 `2026-12-15T18:00:00Z`。十个月过去没人碰过这行数据——诊所打开日历，患者登记的却是 11:00。

背景：3 月 2 日不列颠哥伦比亚省宣布 3 月 8 日的换钟是最后一次；11 月 1 日本该把钟拨回一小时，省内大部分地区停在 UTC-7。IANA 时区库在 4 月 22 日的 2026b 版收录；阿尔伯塔在 2026c 定格 UTC-6，曼尼托巴在 2026e 定格 UTC-5。于是 18:00 UTC——写下它时表示上午十点——**现在表示十一点**。患者会在十点到场；当初答应的就是十点。

## 瞬时是一个结论

「永远存 UTC」对**已发生的事**是好建议：支付清算、用户登录、容器崩溃——每个都是时间线上的一个点，新规则挪不动它。但预约是**对墙上时钟将显示什么的承诺**。要把承诺变成瞬时，你需要某地未来某日的规则，而你手里只有今天对这些规则的猜测——PostgreSQL 文档直言：对未来时间，「假定某时区最新的已知规则将无限远地延续下去」。

只存瞬时，等于留下了结论、扔掉了前提。PostgreSQL 的 `timestamp with time zone` 也救不了你——尽管名字如此，它按 UTC 存储，原始时区按手册原话「不被保留、事后不可取回」。这些观点都不新：Jon Skeet 2019 年《Storing UTC is not a silver bullet》就主张保留本地时间与时区 ID 作为源数据、UTC 视为派生值；日历格式 RFC 5545 更早就提供了「本地时间+时区引用」的形式；10 月 10 日还有一篇文章用温尼伯的 10:00 会议迟到一小时讲过同一件事。**缺的从来不是论证，而是代码里安放这个区分的位置。**

## 把承诺放进领域层

预约是一个值对象，持有当初对患者说过的钟面时间；一个端口回答一个问题：**按你现在掌握的规则，这个时区里的这个钟面时间读作哪些瞬时？**

```python
# appointment.py
from dataclasses import dataclass
from datetime import datetime
from typing import Protocol

class ZoneRules(Protocol):
    def instants(self, wall: datetime, zone: str) -> list[datetime]:
        """UTC instants that read as `wall` in `zone`, sorted."""

class NoSuchLocalTime(Exception):
    pass

@dataclass(frozen=True)
class Appointment:
    wall: datetime
    zone: str
    def __post_init__(self) -> None:
        if self.wall.tzinfo is not None:
            raise ValueError("wall time must be naive")
    def starts_at(self, rules: ZoneRules) -> datetime:
        found = rules.instants(self.wall, self.zone)
        if not found:
            raise NoSuchLocalTime(f"{self.wall} {self.zone}")
        return found[0]
```

端口返回**列表**，因为本地时间不总映射到唯一瞬时：钟表前拨会产生一个根本不发生的时间（空列表）；后拨会让一个时间发生两次（两个条目）。这些是**地方的事实**，归适配器；怎么处置是**业务决策**，归 `starts_at`——这个实现拒绝缺失的时间、重复时取第一个。

注意 `Appointment` 不 import 什么：没有 zoneinfo，任何地方都不存偏移量。Python 里通常算坏味道的 naive datetime，这一次是**诚实类型**——它只说「十点」，别无承诺。

## 知道 zoneinfo 的适配器

真实实现问 Python 的 zoneinfo 索要钟面时间的两种读法，只保留能经 UTC 往返回来的那些：

```python
# zone_adapter.py
from datetime import UTC, datetime
from zoneinfo import ZoneInfo

class SystemZoneRules:
    def instants(self, wall: datetime, zone: str) -> list[datetime]:
        tz = ZoneInfo(zone)
        found = set()
        for fold in (0, 1):
            local = wall.replace(tzinfo=tz, fold=fold)
            utc = local.astimezone(UTC)
            back = utc.astimezone(tz).replace(tzinfo=None)
            if back == wall:
                found.add(utc)
        return sorted(found)
```

[fold 属性（PEP 495）](https://peps.python.org/pep-0495/)选择过渡前或过渡后的偏移。平常日子两个 fold 给出同一瞬时，集合坍缩成一个；重复的小时里你得到两个；跳过的小时里两种读法都回不来，于是得到零。温哥华 2026 年 11 月 1 日的 01:30 是个漂亮的探针：旧规则下 `instants` 返回两条，新规则下一条。

## 一个「法律中途变了」的测试

这类 bug 只在「写入与读取之间规则变了」时出现——用真实时区数据排不出这种日程，也不必排。端口后面，一个省政府就是一个属性：

```python
# test_appointment.py
class FakeZoneRules:
    def __init__(self, hours: int) -> None:
        self.set_offset(hours)
    def set_offset(self, hours: int) -> None:
        self.tz = timezone(timedelta(hours=hours))
    def instants(self, wall, zone):
        return [wall.replace(tzinfo=self.tz).astimezone(UTC)]

def test_booking_stays_at_ten_when_the_rules_change():
    rules = FakeZoneRules(hours=-8)
    ten = datetime(2026, 12, 15, 10, 0)
    visit = Appointment(ten, "America/Vancouver")
    frozen = visit.starts_at(rules)
    rules.set_offset(-7)
    fresh = visit.starts_at(rules)
    assert frozen == datetime(2026, 12, 15, 18, tzinfo=UTC)
    assert fresh == datetime(2026, 12, 15, 17, tzinfo=UTC)
    assert fresh.astimezone(rules.tz).hour == 10
    assert frozen.astimezone(rules.tz).hour == 11
```

把最后两个 assert 并排读：**派生的瞬时仍读作十点；二月冻结的那个读作十一点**。假件用纯固定偏移，测试在任何机器上都因同一原因通过或失败，与机器带的时区库副本无关。返回空列表或双瞬时的假件，同样便宜地测出你的策略。

## 边缘案例：pip 升级了，什么也没变

正确的领域代码仍需要正确的规则，Python 在这里有个陷阱：`ZoneInfo(key)` 先搜系统目录，失败才找 PyPI 的 tzdata 包——**你可以装上最新 tzdata，却一直读着基础镜像里的陈旧副本**。上述 10 月 10 日的文章实测：Debian 13 的 `python:latest` 镜像仍带系统 tzdata 2026c，温尼伯照样差一小时；而 PyPI 的 2026.5（含 2026e）早一周就发布了。**只作为 fallback 的包，在系统文件存在时帮不上忙。**

不列颠哥伦比亚省政府 9 月 23 日为换钟开的一个公开 issue 展示了同型问题：一个后端镜像系统 tzdata 是 2025b、Python fallback 钉在 2025.2，整个 12 月都在按 UTC-8 换算。该服务经命名时区换算、无硬编码偏移，所以要改的是**数据**；团队六天后合入修复：两份副本同时更新，并且**镜像构建时温哥华不在 UTC-7 就让构建失败**。

第二个陷阱是时间本身：ZoneInfo 缓存实例，PEP 615 规定运行中更新数据不得改变既有对象或使缓存失效——这是刻意的（偏移在脚下变掉的 datetime 会破坏相等性与哈希）。最安全的读法：**tzdata 更新后，重启每一个进程。**

所以别断言包版本——`tzdata.IANA_VERSION` 只告诉你 fallback 包里有什么，不告诉你 ZoneInfo 实际加载了什么。要一个你知道答案的问题：

```python
# startup.py
import zoneinfo
from datetime import datetime, timedelta

WINTER_2026 = {
    "America/Vancouver": -7,
    "America/Edmonton": -6,
    "America/Winnipeg": -5,
}

def check_zone_rules() -> None:
    for key, hours in WINTER_2026.items():
        tz = zoneinfo.ZoneInfo(key)
        noon = datetime(2026, 12, 15, 12, tzinfo=tz)
        offset = noon.utcoffset()
        if offset != timedelta(hours=hours):
            raise RuntimeError(
                f"stale rules: {key} is {offset}, "
                f"search path {zoneinfo.TZPATH}"
            )
```

在启动时调用，或在 CI 里**在你发布的镜像内部**跑。省政府那个 issue 写明了位置为什么重要：「CI 是在 GitHub runner 上跑 pytest，不在镜像里」。检查失败就基于当前系统数据重建镜像，或设 `PYTHONTZPATH=""` 让 Python 忽略系统副本、只读你钉住的包。这个检查只覆盖你写下来的变更——每当你服务的时区变了，就往里加一行；它也只覆盖 Python——PostgreSQL 和浏览器按它们自己的规则换算，同一个 issue 里 Postgres 17 镜像是对的、后端镜像却是陈旧的。

## 这个设计的代价

数据库里仍需要一个瞬时：提醒、重叠检查、「下一个是谁」查询要一个可排序列。所以存三样东西：钟面时间、时区键、派生的带索引 `starts_at_utc`。**前两个是真相；第三个是缓存，失效责任在你。**给用户展示你存的钟面时间；排序和发提醒用瞬时。如果任何界面、邮件或日历导出把 `starts_at_utc` 换算回本地时间，那个小时取决于那个进程/浏览器/数据库的规则——患者又会被登记成 11:00。

规则变化后，得有东西巡检未到来的行并重算：

```python
# refresh.py
from appointment import NoSuchLocalTime

def refresh(upcoming, rules):
    moved, broken = [], []
    for booking_id, appointment, stored in upcoming:
        try:
            fresh = appointment.starts_at(rules)
        except NoSuchLocalTime:
            broken.append(booking_id)
            continue
        if fresh != stored:
            moved.append((booking_id, fresh))
    return moved, broken
```

只在所有地方的启动检查都通过之后跑它——**一个还跑在旧规则上的 worker 会把旧瞬时写回去**。重算后预计还会撞上其他承诺：昨天不重叠的两个预约，今天可能就重叠了（各自锚在不同时区）。策略也要写下来：去年接受的预约可能落进新规则删除的小时——这就是 `broken` 存在的意义，且要有人读它；发生两次的时间取第一个与 RFC 5545 一致；缺失的时间 RFC 会采用缺口前的偏移，拒绝比用户的日历应用更严格——选一个，写下来。跨时区的通话必须有人拥有时钟——「10:00 本地」对温哥华顾问和多伦多客户是两个不同的承诺，必须定一个锚。而真正是瞬时的事物（token 过期）留在 UTC。

## 存量的行

最难的代价是历史数据，新模型独自付不起。单看一行 12 月 15 日的 18:00Z，无上下文：旧规则写的，有人被答应过十点；新规则写的，答应的是十一点。**行自己说不清是哪种，因为前提没了。**能说清的是**每个写入者拿到新规则的日期**。取该日期前写的温哥华预约：旧规则预期的冬季从 2026 年 11 月 1 日 09:00 UTC 起、到 2027 年 3 月 14 日 10:00 UTC 止，窗口内的开始时间可以这样还原钟面：

```python
# backfill.py: Vancouver rows written under the old rules
from datetime import UTC, datetime, timedelta, timezone

OLD_WINTER = timezone(timedelta(hours=-8))
START = datetime(2026, 11, 1, 9, tzinfo=UTC)
END = datetime(2027, 3, 14, 10, tzinfo=UTC)

def promised_wall(starts_at: datetime) -> datetime:
    if not START <= starts_at < END:
        raise ValueError("outside the old winter")
    return starts_at.astimezone(OLD_WINTER).replace(tzinfo=None)
```

结果连同时区键一起存下、其余派生——但在核对过几行真实发出的确认邮件之前，保留原始列。这个函数对「本意是瞬时」或「锚定别的时区」的行是错的。旧规则下埃德蒙顿冬季偏移 -7、温尼伯 -6，各有各的 UTC 边界；之后的每个冬季同法炮制，其间温哥华的夏季两套规则一致。如果你不知道每个写入者何时更新——**先查确认邮件再猜，那里可能是十点这个承诺唯一幸存的地方。**

## 想走远一点

作者围绕这类边界写了《Hexagonal Architecture in Python》：同一个 async FastAPI + SQLAlchemy 2 服务按六边形/整洁/洋葱/分层/垂直切片五种方式实现并测量。服务做的就是订房——业务承诺与存它的那列之间的缝隙，你不会陌生。

<!-- REWRITE_END -->

<!-- SPROUT_START -->

# 《Vancouver Kept Its Clocks》的发芽报告

## 材料核心

Gabriel Anhaia（10 min）：BC 省废除夏令时（IANA 2026b）让「永远存 UTC」的预约系统全错一小时的完整工程处置。核心区分：**瞬时是结论（已发生的事，新规则挪不动），预约是承诺（对墙上时钟的约定，需要未来日期的规则）**——只存瞬时=留结论扔前提（PostgreSQL timestamptz 不保留原始时区；Jon Skeet 2019 与 RFC 5545 先例）。设计：Appointment 值对象（naive wall+zone，「诚实的类型」）+ZoneRules 端口返回瞬时列表（空=跳过的小时、双=重复的小时——地方事实归适配器、处置归业务）+fold 往返探测+伪造时区规则的测试（法律中途变化可测）。运维三坑：系统 tzdata 优先于 PyPI fallback（BC 政府 issue 实锤镜像 2025b）、启动断言已知偏移（须在镜像内跑，PYTHONTZPATH）、tzdata 更新后重启进程（PEP 615 缓存语义）。代价账本：存三样（wall/zone 是真相、starts_at_utc 是自担失效的缓存）、规则变更后 refresh 重算（moved/broken）、存量行靠写入者更新日期+旧冬季窗口回填（确认邮件是最后的真相来源）。

## 发芽 01：瞬时是结论、承诺是前提——「存 UTC」教条的适用边界

### 种子

「Store only the instant and you keep the conclusion while throwing away the premises.」以及「An appointment is a promise about what a clock on a wall will say.」

### 故事

「永远存 UTC」是工程师最自信的教条之一，而这篇找到了它的精确适用边界：**对已发生的事件（支付、登录、崩溃），UTC 是完备的——事件已经定格，规则再变也只影响它的展示；对未来的约定（预约、提醒、截止日期），UTC 是有损压缩——钟面时间与「读作该钟面的规则」共同构成语义，扔掉前提等于改变承诺**。温哥华案例的残忍之处在于：数据一个字节没变、代码一个字节没变，世界变了，用户看到的内容就变了。修复不是「存更多东西」的蛮力，而是把领域语义放进类型系统：naive datetime 这个「Python 坏味道」恰恰是最诚实的类型——它只承诺「十点」这个钟面事实；UTC 瞬时降格为派生缓存，失效责任归你。这与 12-19 cdcore 译文「配对比较数分歧」、11-19 kamzik 译文的方法论警觉同源：**分清哪些量是「世界的结论」、哪些量是「对世界的承诺」，教条（存 UTC/报分数）各自只在一边成立**。

### Aha 瞬间

**「永远存 UTC」对过去成立、对未来失效——预约这类承诺的语义=钟面时间×时区规则，只存结论扔掉前提的数据模型，会在世界改变规则的那一天，无声地篡改所有历史承诺。**

## 发芽 02：把省政府装进一个属性——端口如何让不可调度的测试变成可调度的

### 种子

「You can't schedule that with real time zone data, and you shouldn't have to. Behind a port, a provincial government fits in one attribute.」以及 FakeZoneRules 的 set_offset(-7) 在测试中途改变「法律」。

### 故事

这类 bug 的测试困境是时间性的：规则在写入与读取之间变化，而真实时区库不会按你的排期变。六边形架构的端口在这里展示了它的真实威力——**ZoneRules 端口把「一个省政府」压缩成一个可注入的属性**：FakeZoneRules 用固定偏移实现，测试中途 `set_offset(-7)`，同一行数据先后派生，两个 assert 并排钉死「冻结的读 11:00、新派的读 10:00」——法律中途变化从不可调度变成一行代码。假件用纯固定偏移还附带一个工程红利：测试在任何机器、任何 tzdata 版本上都因同一原因通过或失败，**测试与环境的 tzdata 解耦**。fold 往返探测（空/一/二个瞬时）则把「钟表前拨/后拨」的地方事实留在适配器——与 12-19 faire 译文「把确定性规则从概率模型里拆出来」同构：**领域逻辑依赖的「外部事实源」被隔离成端口后，最难的测试场景就退化成改一个字段**。

### Aha 瞬间

**六边形端口的真实回报不是可替换性而是可测试性：把「政府改法律」这种不可调度的外部事件压缩成一个可注入的属性，最吓人的时序 bug 就变成测试里的一行 set_offset——外部事实源隔离得越干净，测试就越接近确定性。**

## 发芽 03：cache 与 truth 的分界——「前两个是真相，第三个是缓存，失效责任在你」

### 种子

「The first two are the truth. The third is a cache, and you own its invalidation.」以及「A single worker on old rules will write the old instant back.」

### 故事

这篇文章的运维半场是一份「派生数据治理」的完整账本：数据库存三样（wall/zone/starts_at_utc），作者明确命名各自的本体论地位——真相/真相/缓存。缓存不是可以随便扔的实现细节，而是**失效责任被显式认领的派生物**：规则变更后 refresh 重算、启动检查先于重算（一个旧规则的 worker 会把旧瞬时写回去——**分布式系统里新旧规则共存窗口的竞态被一句话点破**）、broken 列表必须有人读（新规则删除的小时里躺着的旧承诺需要人裁决）。存量回填食谱则展示了前提丢失后的考古学：行的内容说不清自己是承诺还是瞬时，唯一幸存的线索是「写入者拿到新规则的日期」+确认邮件——**当数据的前提不可恢复时，恢复路径只能绕道系统外的记录**。这与 12-21 sixtyharness 译文「确定性工作给机器」的分层精神一致：真相与缓存的分界线画清楚之后，每条数据该由谁失效、失效顺序如何，都变成可执行的工程问题而非玄学。

### Aha 瞬间

**每个派生字段都应该被明确命名本体论地位——真相或缓存：命名成缓存的字段自动带出失效责任、新旧规则共存竞态与「先检查后重算」的顺序约束；而不命名，缓存就会在某天被当成真相写回去。**

<!-- SPROUT_END -->
