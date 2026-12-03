---
name: conventions-review
description: 用户说"检查一下规范""整理草稿"时用。
disable-model-invocation: true
---

# 检查规范

先出清单，按用户的决定改。

1. 跑 `/doctor prompt-audit`，路径传 `rules.md`、`rules/`、`skills/` 下的文件和 `CLAUDE.md`，找冲突、过时和指向不存在文件的内容。这一步只能由用户在会话里输入；不能运行时在清单里提醒用户。
2. 合并说同一件事的草稿，记录合到较小的编号下，另一个编号记一条`删除`。
3. 个性化的草稿改写成通用的；抽不出通用部分的，建议移出本仓库。
4. 补能查到的"待补"。
5. 按 `CLAUDE.md` 的"形式怎么选"，列出形式不对的：常驻规则里写成了步骤的，建议改成 skill；skill 里只有一两句的，建议回到 `rules.md`；AI 本来就会做对的，建议删除。
6. 列出转正候选：两次以上`出现`的，或有`用户要求`记录的。rule 和 skill 的草稿都算，skill 看 `skills.md` 的"草稿"一节。
7. 列出改写候选：`不适用`记录比`出现`多的草稿。
8. 列出淘汰候选：两个月没有新记录的草稿；转正后同类问题又出现两次以上的正式规则。
9. `rules.md` 超过 30 行，或 skill 超过 10 个时，提出合并或删减。
10. 核对 `~/.claude/skills/` 和 `~/.agents/skills/` 下的软链接都和 `skills/` 下的目录一一对应，`~/.codex/AGENTS.md` 指向 `rules.md`；`skills.md` 列出的和 `skills/`、`.claude/skills/` 下的目录一一对应；每个 skill 在 `skills.md` 的分节、description 末尾和正文第一段写的状态一致。
11. 核对每个 skill 的 description 只写触发条件、没写流程摘要。
12. 看 `references.md` 的"候选"：本仓库记录里出现了对应问题的，列为新草稿候选。
13. 合并、改写草稿、补"待补"可以直接做；转正、改形式、淘汰、改正式规则等用户逐条确认。改形式的，在 `records/Rxx.md` 追加一条`改形式`记录。
