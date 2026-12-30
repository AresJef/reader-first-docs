# reader-first-docs

当前版本 **v1.1.0**。这个 Skill 帮你检查或改写软件用法文档，让第一次使用的人知道该选什么、怎样确认成功、出错后怎么办。它分别检查示例能否跑出所写的结果，以及读者能否解释这个结果。

## 安装与验证

支持 GitHub 安装器的工具可以直接接收这条请求。

```text
请从 https://github.com/AresJef/reader-first-docs 安装 reader-first-docs，仓库根路径为 .，固定到 v1.1.0。
```

如果工具从 `~/.agents/skills/` 发现个人 Skill，可手动克隆。已有同名目录时先比较版本和本地改动，避免覆盖。

```sh
git clone --branch v1.1.0 --depth 1 https://github.com/AresJef/reader-first-docs.git ~/.agents/skills/reader-first-docs
```

也可将该版本的完整源码放入 `~/.agents/skills/reader-first-docs/` 或工具支持的其他 Skill 目录。确认 [SKILL.md](SKILL.md) 直接位于 `reader-first-docs/` 下，文件头的 `metadata.version` 为 `1.1.0`，且 `references/` 随包安装。[agents/openai.yaml](agents/openai.yaml) 提供可选的界面信息。

重新加载后，确认工具能列出 `reader-first-docs`，打开一个有 README 的项目，试用下方的只审查请求。你应当得到带位置的审查结论，项目文件保持不变。

## 什么任务适合用它

| 适合 reader-first-docs | 交给其他工具或流程 |
| --- | --- |
| 改写 README，教新手运行第一个命令 | 重构 AGENTS.md 或 SKILL.md 中的 AI 指令，使用 `agent-instruction-docs` |
| 给开发者指南补上 API 选择示例 | 用 ADR 记录为何选择这套架构，使用 `documentation-and-adrs` |
| 核对安装包与同版文档站写的默认值 | 实现新功能或改变默认值，走产品开发流程 |
| 写清安装失败后如何恢复 | 为产品首页撰写营销文案 |

## 选择工作范围

- **只审查**和**定方案**都只读。前者指出问题与修法，后者安排修改顺序和验收办法。
- **局部撰写或改写**跟踪指定任务、共享模板和受影响页面。
- **全项目重写或同版对账**才使用 [全项目核对流程](references/full-project-audit.md)，从首次使用、查找接口、出错恢复或升级三条路线核查遗漏。

例如，同一段快速入门可以先审查，再决定是否改写。

```text
使用 $reader-first-docs，只审查 README 的快速入门。第一次运行后，我能从哪里看出成功了？指出需要猜的地方，不改文件。
```

```text
使用 $reader-first-docs，改写快速入门，让我能根据输出判断是否成功。用目标安装包验证页面上的命令，说明哪些步骤还没验证。
```

示例优先在隔离环境运行。遇到可能破坏数据、修改系统、写入远端或产生费用的操作，会先停下确认或说明未实跑的原因。报告区分作者自查、独立复核和未验项。使用此 Skill 不授予修改产品行为或对外发布的权限。

[MIT License](LICENSE)
