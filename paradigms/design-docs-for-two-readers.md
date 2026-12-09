# AI 写的设计文档：一份给自己，一份给评审

越来越多的设计方案由 AI 起草，而且常常在作者不熟悉的领域。这类文档章节齐全、术语准确，作者却经常读不懂，评审时也说不出取舍的依据。本文写给用 AI 写设计文档的工程师。读完后，你可以判断要不要采用「自用版加评审版」的做法，并知道它在什么条件下适用。对应的 skill 是 [design-doc](../skills/design-doc/SKILL.md)。

## 1. 「读不懂」其实是两个问题

| 问题 | 表现 | 换种写法能不能解决 |
| --- | --- | --- |
| 写法 | 套话、排比、术语堆砌、篇幅很长、没有图 | 能。去 AI 腔的工具主要处理这一层 |
| 理解 | 文档跳过了你不懂的概念；「备选方案」一节其实没人比较过；读完你判断不了方案对不对 | 不能。要靠补课和检验 |

第二个问题在陌生领域最严重。举一个虚构的例子：你第一次给推理服务加前缀缓存，让 AI 写设计。稿子里有一句「用前缀树索引按块缓存的 KV，引用计数为 0 的块按 LRU 淘汰」。做过推理引擎的人读到这句就够了，评审时只会问块多大、显存给缓存留多少、为什么不用 LFU。第一次接触的人读这句，中间隔着好几级没讲的概念：为什么相同前缀的计算结果能复用，为什么要按块管理，为什么需要引用计数。这几级不补上，你只能照单全收。

## 2. 做法：同一个设计，两份文档

| | 自用版 | 评审版 |
| --- | --- | --- |
| 读者 | 作者本人 | 熟悉这个领域的评审者 |
| 读完要能做什么 | 解释方案，预测它在新条件下的行为，为每个决定辩护 | 做出决定 |
| 从哪里讲起 | 作者第一个不熟的概念 | 评审者需要的背景，不讲基础 |
| 怎样检验 | 作者答对换了条件的预测题 | 新读者能找到要决定的事、推荐方案和每个备选方案的放弃原因 |

两份文档的事实、编号和决定状态保持一致，区别只在起点、详略和读完要做的事。流程如下：

```text
先读项目材料
  → 按概念标熟悉度（熟 / 半熟 / 生）
  → 有「生」的概念时，扫一遍盲区
  → 一次问一个问题，记下每个决定的来源
  → 写自用版
  → 作者自测：答错哪一级就补哪一级
  → 写评审版
  → 两份各做一次独立读者测试，再去掉 AI 腔
```

有三处和常见的「让 AI 写份设计文档」不同：

1. **熟悉度按概念标，不按领域标。** 同一个设计里，你可能熟悉服务调度，却不熟悉显存管理。只分「熟悉领域」和「陌生领域」两档，就得给整篇文档选一个档位。按概念标之后，自用版从你第一个不熟的概念讲起，你已经会的不讲。全部都熟时，自用版只剩一张决定表。
2. **决定要标来源。** 每个决定都标明是你定的、AI 提议后你确认的，还是 AI 默认、你还没确认的。最后一类最危险，因为它们常常混在流畅的文字里，看起来像是已经定下的事。自用版要把它们讲清楚，评审版要把它们列为待定。
3. **先过自测，再写评审版。** 评审时被追问的是取舍。如果评审版和自用版由 AI 同时生成，你能读懂自用版，不代表你能为评审版里的取舍辩护。

## 3. 依据

**一份文档难以同时服务两类读者。** 教育心理学里的专长逆转效应（expertise reversal effect）指出：对新手有效的分步讲解，对熟手是额外负担；熟手习惯的精简写法，新手又跟不上（[Kalyuga, 2007](https://doi.org/10.1007/s10648-007-9054-3)）。对 25,000 段 Bing Copilot 对话的分析也发现，回答水平低于用户水平时体验变差，任务越复杂越明显（[Palta 等, 2025](https://arxiv.org/abs/2502.18685)）。所以评审版不该为了照顾新手而写得冗长。

**熟悉度随问题变化。** ExPerT 针对每个提问推断用户的专业程度，再据此调整回答，满意度从 3.71 升到 4.36（5 分制，40 人，1,270 个问题；[Park 等, ACL 2026](https://arxiv.org/abs/2607.01242)）。它的出发点是同一个用户在不同问题上的水平不同，这和按概念标熟悉度是一个思路。

**读懂了不等于学会了。** Anthropic 2026 年 1 月发表了一项随机对照实验：52 名没用过 Trio 的工程师学这个异步库，用 AI 的组测验平均 50%，手写组 67%。用 AI 的人里，全部交给 AI 写代码的低于 40%，只问概念问题的 65%，先让 AI 生成代码再追问原理的 86%。后几组每组只有 2 到 7 人，作者也说明这只能说明相关（[Shen, Tamkin, 2026](https://arxiv.org/abs/2601.20245)）。另一项研究发现，用户会高估自己从 AI 解释中得到的理解（[Chromik 等, IUI 2021](https://doi.org/10.1145/3397481.3450644)）。所以自用版要用预测题检验，读起来顺畅不算数。

**不懂就接受，会积累认知债。** 一篇综述整理了 76 个实践者来源：开发者没弄懂就接受 AI 给的方案，认知债会在能跑的代码和通过的测试后面悄悄积累。文中列出的应对办法包括记录设计理由和合入前的理解检查（[Tavantzis, Storey 等, 2026](https://arxiv.org/abs/2610.37888)）。决定表和自测关卡对应的就是这两条。

**工程界早有类似的分法。** Rust 的 RFC 模板要求同一个提案写两部分：Guide-level explanation 像教另一个 Rust 程序员那样讲，Reference-level explanation 写到能照着实现（[RFC 模板](https://github.com/rust-lang/rfcs/blob/master/0000-template.md)）。W3C TAG 把 explainer 和 spec 分开：explainer 先写，用来讲清动机和备选方案，形成共识后再写 spec（[Writing Effective Explainers](https://www.w3.org/TR/explainer-explainer)）。

更完整的来源和可信度见 skill 的[依据与借鉴](../skills/design-doc/references/sources.md)。

## 4. 现有的开源 skill

截至 2026 年 12 月，我没有找到把「按熟悉度产出自用版和评审版」做成一个流程的开源方案，但每个环节都有可以借鉴的 skill：

| skill | 做什么 | 缺什么 |
| --- | --- | --- |
| [vinta/hal-9000 `blindspot`](https://github.com/vinta/hal-9000/blob/main/skills/blindspot/SKILL.md) | 用户说「没用过」「第一次做」时，列出用户还不知道要问的问题 | 只给一张问题地图，不写文档 |
| [dzhng/skills `explore-unknowns`](https://github.com/dzhng/skills/blob/main/skills/plan/explore-unknowns/SKILL.md) | 按四个象限梳理已知和未知 | 同上 |
| [tw93/Waza `learn`](https://github.com/tw93/Waza/blob/main/skills/learn/SKILL.md) | 研究陌生领域的六步流程 | 产出是文章，不是设计 |
| [mattpocock/skills `teach`](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) | 有状态的学习目录，用回忆练习巩固 | 用于学技能，没有接到设计流程 |
| [mattpocock/skills `grilling`](https://github.com/mattpocock/skills/tree/main/skills) | 逐轮追问设计决定，每题附推荐答案 | 前提是你已经答得上来 |
| [obra/superpowers `brainstorming`](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) | 一次问一个问题，比较方案，写设计，再让新 subagent 检查 | 熟悉度靠推断，不直接问；只产出一份文档 |
| [anthropics/skills `doc-coauthoring`](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) | 收集背景，逐节写，用无上下文的新会话做读者测试 | 不区分作者自用和评审 |
| [blader/humanizer](https://github.com/blader/humanizer)、[op7418/Humanizer-zh](https://github.com/op7418/humanizer-zh) | 按维基百科 Signs of AI writing 去掉 AI 写作痕迹 | 只改写法，不管理解 |

design-doc 借鉴了这些做法，各自用在哪一步见[依据与借鉴](../skills/design-doc/references/sources.md)。

## 5. 局限

- 这套组合本身没有对照研究。上面的证据分别支持其中一环，多数是相关性结果或小样本，组合起来是否有效还要靠实际使用检验。
- 自测要花时间。领域全熟时自用版只剩决定表，时间成本很小；陌生领域多花的时间，换来的是评审时能为取舍辩护。
- agent 读者测试只能说明文档里有答案，不能说明作者懂了。作者本人的自测不能省。
- 去 AI 腔只改表达。作者没弄懂的地方，换一种写法也还是没弄懂。
