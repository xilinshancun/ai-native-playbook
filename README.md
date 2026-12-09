# AI Native Playbook

和 AI agent 一起做工程的 skill、方法和工具。这里收录的内容都在作者自己的日常工作中用过。

*Skills, practices and tools for engineering with AI agents. Content is written in Chinese.*

## Skills

| skill | 什么时候用 |
| --- | --- |
| [design-doc](skills/design-doc/SKILL.md) | 让 AI 写设计方案，尤其是自己第一次接触的领域。按你对每个概念的熟悉程度，产出你自己能读懂、能辩护的自用版，以及给评审者做决定的评审版 |
| [technical-writing](skills/technical-writing/SKILL.md) | 写作、改写或评审面向读者的文档：README、指南、需求与设计、技术讲解、调研、复盘 |
| [performance-optimization](skills/performance-optimization/SKILL.md) | 降低延迟、提高吞吐、节省资源，同时结果不能变；也用于定位瓶颈和核验别人声称的加速 |

`design-doc` 规定设计文档的流程和两份产物，句子和例子的写法交给 `technical-writing`。两个一起装效果最好，单独装也能用。

## 方法

| 文章 | 讲什么 |
| --- | --- |
| [AI 写的设计文档：一份给自己，一份给评审](paradigms/design-docs-for-two-readers.md) | 为什么 AI 写的设计稿常常读不懂，为什么要分成两份，有哪些研究和开源做法可以参考，局限在哪里 |

## 独立仓库

有自己的构建、测试或发布流程的工具，单独放在一个仓库里，在这里登记。

| 仓库 | 是什么 | 状态 |
| --- | --- | --- |
| [work-assistant](https://github.com/xilinshancun/work-assistant) | 本地优先的开发者工作助理：把 Codex / Claude Code 的任务、证据、更正和日报记录下来，可选投递到飞书 | Alpha |
| [paseo-codex-remote-bridge](https://github.com/xilinshancun/paseo-codex-remote-bridge) | 让 Mac 上的 Paseo 使用 SSH 开发机上的 Codex 或 Claude Code 账号，项目文件和命令留在 Mac | 可用 |
| [malleaf](https://github.com/xilinshancun/malleaf) | 基于 Paseo 的本地 agent 应用，目标是通过对话定制软件本身 | 开发中，尚无发布 |
| [paseo-plugin-account-switcher](https://github.com/xilinshancun/paseo-plugin-account-switcher) | 在 Paseo 里使用多个 Claude 和 Codex 订阅账号。fork 自 [dutchakdev](https://github.com/dutchakdev/paseo-plugin-account-switcher)，改动在 `feat/continuous-failover` 分支 | 跟随上游 |

## 安装

**Claude Code**：把本仓库添加为插件市场，然后安装。三个 skill 会一起装上，调用时带 `ai-native-playbook:` 前缀。

```text
/plugin marketplace add xilinshancun/ai-native-playbook
/plugin install ai-native-playbook@ai-native-playbook
```

插件跟随本仓库的提交更新。更新时运行 `/plugin marketplace update ai-native-playbook`，也可以在 `/plugin` 的 Marketplaces 页面为它打开自动更新。

**Codex 和其他 agent**：用 [skills](https://github.com/vercel-labs/skills) 命令行安装，可以只装其中一个。`-g` 表示装到用户目录，所有项目都能用。

```sh
npx skills add xilinshancun/ai-native-playbook --skill design-doc -g
```

**手动**：克隆仓库，把需要的目录链接到 agent 的 skill 目录。以后 `git pull` 就能更新。如果目标位置已经有同名 skill，先比对内容再替换。

```sh
git clone https://github.com/xilinshancun/ai-native-playbook.git

# Claude Code
mkdir -p ~/.claude/skills
ln -s "$PWD/ai-native-playbook/skills/design-doc" ~/.claude/skills/design-doc

# Codex
mkdir -p ~/.agents/skills
ln -s "$PWD/ai-native-playbook/skills/design-doc" ~/.agents/skills/design-doc
```

## 目录

```text
skills/        可以直接安装的 skill，每个一个目录，入口是 SKILL.md
paradigms/     方法文章：做法、依据和局限
.claude-plugin/  Claude Code 插件市场的清单
```

新内容按这个规则放：以文本形式复制或安装的东西（skill、提示词、模板、方法）放在本仓库；有自己构建、测试和发布流程的工具，单独建仓库，在上面的表里登记一行。

## 来历与许可

`technical-writing` 和 `performance-optimization` 原先放在 [work-assistant](https://github.com/xilinshancun/work-assistant) 仓库，迁到这里时保留了提交历史。两个目录里各有一份原仓库的 MIT 许可（Copyright (c) 2026 Work Assistant contributors），单独安装其中一个时也会带上。

各 skill 借鉴的外部做法：[design-doc](skills/design-doc/references/sources.md)（第三方许可见 [NOTICE.md](skills/design-doc/NOTICE.md)）、[performance-optimization](skills/performance-optimization/references/sources.md)、[technical-writing](skills/technical-writing/SKILL.md)（在开头说明）。

本仓库其余内容使用 [MIT 许可](LICENSE)。
