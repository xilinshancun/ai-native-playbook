# 依据与借鉴

每条来源注明支持正文哪一句，以及可信度：论文、官方文档、公司自报或公开讨论。2026-12-09 核对。

## 为什么要分两份、为什么要自测

| 来源 | 支持的内容 | 可信度 |
| --- | --- | --- |
| Kalyuga, [Expertise Reversal Effect and Its Implications for Learner-Tailored Instruction](https://doi.org/10.1007/s10648-007-9054-3)（Educational Psychology Review, 2007）；Kalyuga, Ayres, Chandler, Sweller, Expertise reversal effect（Educational Psychologist, 2003） | 对新手有效的分步讲解，对熟手会变成额外负担。同一份讲解难以同时适合两类读者，所以分自用版和评审版，全「熟」时不写讲解 | 综述与论文 |
| Palta 等, [Speaking the Right Language](https://arxiv.org/abs/2502.18685)（arXiv 2502.18685, 2025） | 分析约 25,000 段 Bing Copilot 对话：回答水平低于用户水平的对话，预测满意度较低，任务越复杂越明显。用户水平和满意度都是模型标注的，结果是相关关系。据此评审版不教基础概念 | 预印本，相关性结果 |
| Park, Tark, Gong, [ExPerT](https://arxiv.org/abs/2607.01242)（ACL 2026） | 第一组 40 人、1,270 个问题，按用户逐题自报的水平调整回答，满意度从 3.71 升到 4.36（§5.1）；第二组 16 人回访，用 ExPerT 推断的水平时从 3.586 升到 3.975，按自报水平为 4.010（§5.2）。§5.1 的提升显著；§5.2 中推断与自报两组之间差异不显著。「水平随问题变化」来自参与者自报和定性观察。据此熟悉度按概念由用户自己标 | 会议论文 |
| Shen, Tamkin, [How AI Impacts Skill Formation](https://arxiv.org/abs/2601.20245)；Anthropic, [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills)（2026-01-29） | 52 名没用过 Trio 的工程师随机分组。博客文章给出百分比：用 AI 的组测验平均 50%，手写组 67%；全部交给 AI 的人低于 40%，只问概念问题的人 65%，先生成代码再追问原理的人 86%，后几组每组 2 到 7 人，只能说明相关。论文 arXiv v3 用原始分报告：两组均值差 4.15 分（满分 27，d = 0.738，p = 0.01）。据此自用版要靠预测题检验，不能只靠阅读 | 随机对照实验，公司自报 |
| Chromik 等, [I Think I Get Your Point, AI! The Illusion of Explanatory Depth in Explainable AI](https://doi.org/10.1145/3397481.3450644)（IUI 2021） | 没有技术背景的用户看了模型的局部解释（SHAP）后，会高估自己对模型整体行为的理解。研究对象不是设计文档；「读起来懂了不算通过，要换条件预测」是本 skill 据此做的设计选择 | 会议论文 |
| Tavantzis 等, [Cognitive Debt in the GenAI Era](https://arxiv.org/abs/2610.37888)（arXiv 2610.37888, 2026） | 综述 76 个实践者来源：开发者不理解就接受 AI 方案时，认知债会在能跑的代码后面积累。列出的应对包括记录设计理由和合入前的理解检查。所以要有决定表和自测关卡 | 灰色文献综述，预印本 |
| luminousmen, [Stop Feeding Me AI Slop](https://luminousmen.com/post/stop-feeding-me-ai-slop/)（2026-03-16） | AI 写的「备选方案」一节常常没人真正比较过。所以评审版要求每个备选方案都有落在本项目约束上的放弃原因 | 公开讨论 |
| wasteman, [I'm Not Reading Your AI-Generated Design Doc](https://substack.wasteman.codes/p/im-not-reading-your-ai-generated)（2026-09-08） | 设计文档要写清目的和读者，列出希望讨论的具体问题和希望谁来评审。所以评审版开头先写请评审者决定的事 | 公开讨论 |
| rust-lang, [RFC 模板](https://github.com/rust-lang/rfcs/blob/master/0000-template.md) | 同一提案同时写 Guide-level explanation（像教另一个 Rust 程序员那样讲）和 Reference-level explanation（写清实现方式和边界情况）。一个设计面向两类读者，已有先例 | 社区规范 |
| W3C TAG, [Writing Effective Explainers](https://www.w3.org/TR/explainer-explainer) | explainer 与 spec 分开写：explainer 先写，用来讲清动机和备选方案，形成共识后再写 spec | 标准组织文档 |

## 借鉴的开源 skill

本 skill 借鉴了下列开源 skill 的做法。主线第 3 步是对 `blindspot` 相应段落的改编，原作许可见 [NOTICE.md](../NOTICE.md)；其余只借鉴做法，没有复制文字。

| skill | 借鉴的做法 | 本 skill 的位置 |
| --- | --- | --- |
| [vinta/hal-9000 `blindspot`](https://github.com/vinta/hal-9000/blob/1ad106cee5d96cb1b8c35731455db48d2a5da693/skills/blindspot/SKILL.md)（MIT） | 用户说「没用过」「第一次做」时扫描盲区；按目的、形态、机制排序；事前验尸问题；控制在一页 | 主线第 3 步（改编） |
| [dzhng/skills `explore-unknowns`](https://github.com/dzhng/skills/blob/main/skills/plan/explore-unknowns/SKILL.md) | 区分已知与未知；合入前确认理解 | 主线第 3 步、第 6 步 |
| [tw93/Waza `learn`](https://github.com/tw93/Waza/blob/main/skills/learn/SKILL.md) | 支持用户思考而不是代替思考；动手前先让用户校对核心术语 | 主线第 2 步 |
| [mattpocock/skills `teach`](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) | 区分当下记得和长期记住，用回忆练习防止误以为自己懂了；不信任模型的参数记忆 | 预测题、主线第 1 步 |
| mattpocock/skills [`grilling`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) 与 [`grill-with-docs`](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md) | 每个问题附推荐答案；事实自己查，决定交给用户；边讨论边记录决策 | 主线第 1、4 步、决定表 |
| [obra/superpowers `brainstorming`](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) | 先读项目再提问；一次只问一个问题；给 2 到 3 个方案并推荐；写完后让新的 subagent 检查 | 主线第 1、4、8 步 |
| [anthropics/skills `doc-coauthoring`](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) | 用没有上下文的新会话做读者测试 | 交付前检查 |
| [blader/humanizer](https://github.com/blader/humanizer)、[op7418/Humanizer-zh](https://github.com/op7418/humanizer-zh) | 依据维基百科 Signs of AI writing 检查 AI 写作痕迹 | AI 腔清单 |
