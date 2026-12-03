# 重点参考

检查和转正时先看这里列的项目，再按方向补检索。每条写借鉴什么、不借鉴什么。增删条目时写上日期。

| 项目 | 是什么 | 借鉴 | 不借鉴 |
|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | 一整套开发流程 skill（TDD、排查、完成前验证、写 skill） | `skills/writing-skills`：description 只写触发条件、不写流程；先看 agent 不带 skill 时怎么错，再写 skill，写完验证它改正了；把 agent 违规时的借口原话列出来逐条反驳。`references/discovery.md` 和 `references/anthropic-best-practices.md` 是写 skill 的细则 | 强制 TDD、每个改动都开子 agent 压测：代价太大 |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 一个 CLAUDE.md，四条行为准则 | 短：四节讲完；每条有可检验的说法（"每一行改动都能追溯到用户的要求"）；末尾写"准则起作用的表现" | 内容只在出现对应问题时收，见下面"候选" |
| [BayramAnnakov/claude-reflect](https://github.com/BayramAnnakov/claude-reflect) | 用 hook 捕获用户的纠正，审核后写进 CLAUDE.md | 纠正靠 hook 发现，不靠 AI 自觉；先进队列，人审核后才写；定期去重 | 自动写入 CLAUDE.md、给每条打置信度分 |
| [ciembor/agent-rules-books](https://github.com/ciembor/agent-rules-books) | 把编程书提炼成 agent 规则 | 同一套规则分 full、mini、nano 三档，常驻用短的，需要时读长的；对应本仓库 `rules.md` 摘要加 `rules/`、skill 正文 | 按书收规则：本仓库只收出过问题的 |
| [Claude Code memory 文档](https://code.claude.com/docs/en/memory) | 官方的指令文件写法 | 单文件 200 行内；多步流程放 skill；指令只是上下文，不能有例外的用 hook；`/doctor prompt-audit` 查冲突 | |

## 候选

参考项目里有、本仓库还没收的约束。在别的项目里出现对应问题时，按 conventions-record 记成草稿，出处写那次问题，参考写这里的来源。

- 先说清假设，有几种理解时列出来问，不悄悄选一种（Karpathy 准则 1）
- 只写解决问题需要的代码，不加没要求的抽象、配置项和不可能发生的错误处理（Karpathy 准则 2）
- 多步任务先列计划，每步写怎么验证（Karpathy 准则 4）

## 更新记录

- 2026-12-03 建立，收上面五项。检索渠道：GitHub `search/repositories`（6 次后限流，"self-improving""spec driven"方向没搜）；platform.claude.com 地区不可用，Anthropic skill 最佳实践读的是 superpowers 仓库里的副本
