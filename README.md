# 🧰 Agent Skills 目录

![技能总数 1](https://img.shields.io/static/v1?label=%E6%8A%80%E8%83%BD%E6%80%BB%E6%95%B0&message=1&color=386bb3) ![技能格式 SKILL.md](https://img.shields.io/static/v1?label=%E6%8A%80%E8%83%BD%E6%A0%BC%E5%BC%8F&message=SKILL.md&color=347a63)

[cutepikachu-cn](https://github.com/cutepikachu-cn) 的个人 Skill 收藏，供各类 AI Agent 使用。如果你的 Agent 支持加载 Skill，可以按它的方式载入对应目录；也可以直接把 `SKILL.md` 的内容发给 Agent，再用条目中的示例开始对话。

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
