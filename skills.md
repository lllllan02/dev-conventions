# skill 索引

`skills/` 下所有 skill 的状态以本页为准，分节和 `rules.md` 一样。本页不进 AI 的上下文：AI 靠每个 skill 的 description 决定加载，状态看 description 末尾的"（草稿）""（正式）"。

- **正式**：照做，只让位于用户当次的指示和项目自己写明的做法。
- **草稿**：默认照做，让位于项目自己的规则和用户指示。

## 正式

- **R01** [dev-check](skills/dev-check/SKILL.md)：准备说"做完了"之前，按改动影响的范围决定跑哪些检查。
- **R03** [dev-debug](skills/dev-debug/SKILL.md)：排查 bug、报错、行为不符时，动手修之前先取证确认根因；改两次没好就停。
- **R07** [dev-test-baseline](skills/dev-test-baseline/SKILL.md)：项目没有检查或检查覆盖不到改动时，找已有检查、做手动验证、提议下一步要建的检查。

## 草稿

- **R06** [ui-redo](skills/ui-redo/SKILL.md)：用户要求重做界面时，先改结构和布局，再改视觉。
- **R09** [dev-research](skills/dev-research/SKILL.md)：检索调研时，先列方向，按方向换渠道搜，回复里写清覆盖范围。

## 维护流程

不对应规则编号，不分草稿和正式。

- [conventions-record](skills/conventions-record/SKILL.md)：在任何项目里往本仓库记一笔。全局可用。
- [conventions-review](.claude/skills/conventions-review/SKILL.md)：检查规范。只在本仓库，手动触发。
- [conventions-promote](.claude/skills/conventions-promote/SKILL.md)：转正。只在本仓库，手动触发。
