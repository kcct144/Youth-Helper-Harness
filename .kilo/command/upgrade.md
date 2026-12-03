---
description: 从上游同步 harness（规则/技能/命令/配置），知识库、课程与资料不动
---

加载 `.kilo/skills/upgrade/SKILL.md`，按其中流程升级本工作区：

$ARGUMENTS

要点：先 `git fetch` 看版本差 → 预览改了哪些文件 → 备份 → 合并（冲突处置见 `harness.json`）
→ 自检 → 用真实输出汇报。**知识库、课程、资料与学生偏好永不参与升级。**
