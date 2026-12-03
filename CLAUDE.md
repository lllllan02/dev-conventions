# dev-conventions：给 AI 的工作约定

<!--
本文件的写法参考（2026-12-03 检索）：
- Claude Code 文档 Memory：https://code.claude.com/docs/en/memory （具体可验证、单文件 200 行内、定期清理冲突、/doctor prompt-audit）
- Claude Code 文档 Best practices：https://code.claude.com/docs/en/best-practices （只写 AI 从代码里看不出的、纠正过两次的；不靠 IMPORTANT 强调；不能有例外的用 hook；流程放 skill）
- Claude Code 文档 Skills：https://code.claude.com/docs/en/skills （平时只加载 description，用到才读正文；disable-model-invocation 只能手动触发；目录可以是软链接）
- 记录格式参考 ADR（Michael Nygard，https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions ）和 SRE 书的复盘模板（https://github.com/dastergon/postmortem-templates/blob/master/templates/postmortem-template-srebook.md ）
- skill 写法参考 obra/superpowers 的 writing-skills（description 只写触发条件、先看到出错再写、列借口），其他重点参考见 references.md
HTML 注释不会进 AI 的上下文，只给维护的人看。
-->

这个仓库是用户自己的通用 AI 开发规范，会持续迭代。用户在对话里口述，你负责维护文件。

仓库里有两类约束，不要混在一起：

- **所有项目的开发约束**：`rules.md`、`rules/` 和 `skills/`。在任何项目里写代码、验证、排查时照做。
- **本仓库的维护约束**：本文件和 `.claude/skills/`。只管怎么维护上面那些约束。

## 文件

| 文件 | 何时进你的上下文 | 用途 | 你怎么改 |
|---|---|---|---|
| `~/.claude/CLAUDE.md` 的"通用开发规则"一节 | 任何项目的每次会话 | Claude Code 的入口：引入 `rules.md` | 只在用户确认后改 |
| `~/.codex/AGENTS.md` | Codex 的每次会话 | Codex 的入口：指向 `rules.md` 的软链接 | 不单独改，改 `rules.md` |
| `rules.md` | 任何项目的每次会话 | 常驻规则：草稿全文，正式规则的摘要 | 记录时可加草稿；转正、改写、删除要用户确认 |
| `rules/Rxx.md` | 不自动加载，按 `rules.md` 的链接去读 | 常驻规则里需要例子和边界说明的完整内容 | 转正时写；改动要用户确认 |
| `skills.md` | 不自动加载 | skill 索引：按正式、草稿分节列出每个 skill，状态以它为准 | 加删 skill、转正时同步改 |
| `skills/<name>/SKILL.md` | description 每次会话都在；正文在用到时加载 | 所有项目用的按需流程。经 `~/.claude/skills/`（Claude Code）和 `~/.agents/skills/`（Codex）下的软链接生效 | 转正或改形式时写；改动要用户确认 |
| `.claude/skills/<name>/SKILL.md` | 只在本仓库里，用户输入 `/name` 时加载 | 本仓库的维护流程：检查、转正 | 按用户的要求改 |
| `references.md` | 不自动加载，检查、转正时读 | 重点参考的外部项目：借鉴什么、不借鉴什么，以及还没收的候选约束 | 检索到值得长期跟的项目时加；增删写日期 |
| `records/Rxx.md` | 不自动加载，记录、检查、转正时读 | 每条约束的理由、参考、取舍和记录，删除后也保留 | 理由、参考、取舍可以更新；记录只追加 |
| 本文件 | 在本仓库里时自动加载 | 收录范围、形式怎么选、怎么写、淘汰 | 按用户的要求改 |
| `README.md` | 不加载 | 给人看的说明 | 按用户的要求改，不写对 AI 的指令 |

- 记录的流程在 `skills/conventions-record/SKILL.md`，任何项目都会用到，所以放在全局 skill 里，不写在本文件。
- 只保留在发挥作用的文档。不写工具科普，需要时链接官方文档。
- 同一件事只写在一处。增删文件或改变文件的用途时，同步改本表和 `README.md` 的"各文件怎么发挥作用"。
- 新增或改名 `skills/` 下的 skill，同步 `~/.claude/skills/` 和 `~/.agents/skills/` 下的软链接。改了文件的路径或用途，grep 一遍 `~/.claude`，看入口和全局 hook 有没有引用旧路径。

## 收录范围

只收换一台机器、换一个项目照样成立的开发约束。

- 收：改代码、验证、排查、哪些操作要先问用户。
- 不收：本机路径、服务名、端口，个人的日志和提交习惯，某个仓库或技术栈的规矩，具体项目的检查命令。这些留在 `~/.claude/CLAUDE.md` 或对应仓库的指令文件里。规则可以写"项目写了就按项目的来"，再给出项目没写时的通用做法。
- 来自个性化经历的，抽出通用部分再收，出处仍写那次经历。
- 只收文字。hook、pre-commit、CI 和项目命令绑在一起，由各项目维护。
- 不写 AI 自己就知道的东西，比如时间用 `date` 取、版本用 `--version` 查。只写它会做错、做漏的。
- 规则和记录里不写本机绝对路径、账号和内部信息。

## 形式怎么选

常驻的内容每次会话都占注意力，越多越容易被忽略。新约束和转正时，从上往下找第一个符合的：

| 情况 | 形式 |
|---|---|
| AI 本来就会做对 | 不收 |
| 不能有例外，必须强制 | 建议在相关项目里做成 hook，本仓库只留记录 |
| 任何任务里都可能用到，一两句说得清 | 常驻规则，写进 `rules.md`；需要例子和边界说明的，另写 `rules/Rxx.md` |
| 一套步骤或判断表，只在特定时刻用到 | `skills/` 下的 skill。原则需要常在的，`rules.md` 再留一句 |
| 只在本仓库维护时用到 | `.claude/skills/` 下只能手动触发的 skill |

- 新约束先按上表选形式。一两句说得清的写成 `rules.md` 的草稿；本身就是一套步骤的，可以直接建草稿 skill。拿不准的先写一句话的草稿。
- 形式在检查或转正时还可以再改，改了在 `records/Rxx.md` 记一条`改形式`。
- 编号跟着约束走，换形式不换编号。skill 的标题写编号，`records/` 不变。
- `rules.md` 超过 30 行，或 skill 超过 10 个，在检查时提出合并或删减。

## 草稿和正式

rule 和 skill 都分草稿和正式，效力和 `rules.md` 开头写的一样。区别只在有没有检索过成熟做法、用户有没有确认过。

| | 草稿 | 正式 |
|---|---|---|
| rule | `rules.md` 的"草稿"里一句话 | `rules.md` 的"正式"里一两句摘要，需要时另有 `rules/Rxx.md` |
| skill | `skills/<name>/`，内容可以不完整 | `skills/<name>/`，按"怎么写"写全 |

skill 的状态以 `skills.md` 写在哪一节为准，另外在 skill 里写两处，让 AI 也能看到。转正时三处一起改：

- `skills.md`：放在"正式"或"草稿"一节，一行写编号、链接和什么时候用。
- `description` 末尾写"对应 dev-conventions 的 Rxx（草稿）"，AI 加载前就能看到效力。
- 正文第一段写明是草稿还是正式，以及让位于什么。

## 怎么写

`rules.md` 里的草稿和摘要：

- 具体到能判断有没有做到。写"说'做完了'之前跑完项目的检查命令"，不写"注意验证"。
- 一条只管一件事，写做什么，不写为什么。理由放 `records/`。
- 写原则，不枚举情况。新约束能并进已有的，就并进去。
- 不用"重要""必须""务必"或加粗来强调。反复被忽略的规则，处理方式见"淘汰"。
- 不和其他规则、`~/.claude/CLAUDE.md` 冲突。发现冲突时先在回复里告诉用户。

`rules/Rxx.md` 和 skill 的正文，按需要包含这几节：

- **规则**：编号的步骤，每步能判断有没有做到。
- **适用范围和例外**：什么时候用、什么时候让位于项目或用户。
- **分级或判断方法**：结果因情况而异的，写成表或判断顺序，不让 AI 自己拿捏。
- **例子**：典型情况各一行，至少包含一个边界情况。
- **输出**：要求在回复里写东西的，给一个样例。

记录里写过 AI 实际做错的正式 rule 和 skill，加一节**常见借口**：每行写 AI 当时凭什么那样做（从记录的"原因"里取，不编），和对应的步骤。没有这类记录的不加。

只写怎么做，不写理由和来源，那些放 `records/`。skill 的 frontmatter 写 `name` 和 `description`。description 只写什么时候用：触发的场景、症状、用户会说的话，末尾写效力。不写步骤和流程摘要，否则 AI 会照着摘要做、跳过正文。样板见 [skills/dev-debug/SKILL.md](skills/dev-debug/SKILL.md)。

## 检查和转正

流程在 `.claude/skills/conventions-review`（用户说"检查一下规范""整理草稿"时）和 `.claude/skills/conventions-promote`（转正时）。用户没输入 `/name` 时，按文字要求读对应的 SKILL.md 再做。

## 淘汰

正式规则转正后同类问题还反复出现，按顺序排查，结论给用户：

1. `rules.md` 是否太长，这条被淹没了：先精简。
2. 摘要或 skill 的 description 是否没让 AI 去读完整内容，或写得不够具体：改写。description 写了流程摘要的，删掉摘要只留触发条件。
3. 违规时 AI 的说法是否已列进"常见借口"：没有的补上。
4. 这件事是否不能有例外：建议在相关项目里做成 hook，本仓库的规则保留或删除由用户定。

删除时，从 `rules.md` 移除，删掉 `rules/Rxx.md` 或 skill 目录和它在 `~/.claude/skills/`、`~/.agents/skills/` 下的软链接；`records/Rxx.md` 保留，标题后加"（已删除）"，追加一条`删除`记录写日期和理由。编号不复用。

## 提交

只在用户说"提交"时提交，不 push。提交信息用中文。
