# 🧰 Agent Skills 目录

![技能总数 3](https://img.shields.io/static/v1?label=%E6%8A%80%E8%83%BD%E6%80%BB%E6%95%B0&message=3&color=386bb3) ![技能格式 SKILL.md](https://img.shields.io/static/v1?label=%E6%8A%80%E8%83%BD%E6%A0%BC%E5%BC%8F&message=SKILL.md&color=347a63)

[cutepikachu-cn](https://github.com/cutepikachu-cn) 的个人 Skill 收藏，供各类 AI Agent 使用。如果你的 Agent 支持加载 Skill，可以按它的方式载入对应目录；也可以把 `SKILL.md` 和它引用的本地文件一起发给 Agent，再用条目中的示例开始对话。

## 🧭 技能目录

### 💬 [grill-me](skills/grill-me/SKILL.md) · 方案推敲

Agent 会先用手头的资料和工具查证事实，再把可以独立决定的问题放在同一轮，每题给出建议和理由。你的回答会决定下一轮要问什么。访谈结束时，它会整理已达成的共识，等你确认后才进入实施。

> 💡 **什么时候用到**
>
> 准备开发一个新功能，目标已经有了，但首版范围、关键取舍或验收条件还没定下来。

**💬 对话示例**

```text
请按 grill-me 的方式访谈我。我想把 GitHub Stars 整理成一个自己真会用的目录。请帮我想清楚该按什么方式查找项目，以及首版要收录哪些信息。
```

**📚 参考来源**

`grill-me` 参考了 Matt Pocock 的 `grilling` 技能，沿用按决策依赖分轮提问的方式。本仓库版本补充了两条访谈约定：每个建议都要说明理由，遇到含糊或不完整的回答时先澄清，再把对应决策记为已确定。[查看原版 grilling 技能](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md)

### 📝 [contentional-commit](skills/contentional-commit/SKILL.md) · 起草 Git 提交信息

Agent 通过 `git status` 和 `git diff` 只读查看改动，按 Conventional Commits 格式起草简体中文提交信息。工作区包含多个 Git 仓库时，每个有改动的仓库各给出一段可复制的提交信息，标明对应仓库，由你决定何时提交。

> 💡 **什么时候用到**
>
> 同时改了前端和后端两个仓库，准备分别提交，想让每条提交信息准确概括对应仓库的改动。

**💬 对话示例**

```text
请用 contentional-commit 查看当前工作区的改动，给每个有改动的仓库各写一条简体中文提交信息。
```

**📚 参考来源**

`contentional-commit` 参考了 `github/awesome-copilot` 的 `conventional-commit`。[2025 年版提示词](https://github.com/github/awesome-copilot/blob/3ef71171515a0f9a826d4677fbecf6810642f54a/instructions/conventional-commit.prompt.md) · [现行 Skill](https://github.com/github/awesome-copilot/blob/main/skills/conventional-commit/SKILL.md)

[本地编写规范](skills/contentional-commit/references/conventional-commits.md) 原文摘自 [Conventional Commits](https://www.conventionalcommits.org/en/)，包含概述、示例和完整的规范条款。

### 🌿 [conventional-branch](skills/conventional-branch/SKILL.md) · 命名和创建 Git 分支

Agent 根据改动用途选择分支前缀，检查分支名是否符合命名规则。例如，给登录页添加验证码可以用 `feature/add-login-captcha`。需要创建分支时，Agent 会识别并更新基准分支，再创建并切换到新分支。

> 💡 **什么时候用到**
>
> 准备修复一个问题，想把工单号和修复内容写进分支名，并从最新的主分支开始开发。

**💬 对话示例**

```text
请用 conventional-branch 为工单 #123 创建一个分支，用来修复登录页在手机上横向溢出的问题。
```

**📚 参考来源**

`conventional-branch` 参考了 [Conventional Branch 1.1.0](https://conventionalbranch.org) 和[规范仓库](https://github.com/conventional-branch/conventional-branch)。本仓库版本仅保留按改动用途划分的前缀及其别名。
