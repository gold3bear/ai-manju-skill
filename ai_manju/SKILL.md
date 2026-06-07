---
name: ai_manju
description: Use when orchestrating AI short-drama work across script, character, scene, Seedance, editing, and asset auditor subskills, or when a general AI漫剧 workflow is needed.
user-invocable: true
---

# AI漫剧总入口

这个 skill 现在是总入口，不再承载所有细节。按流程拆分后的子 skill 才是主工作区。

## 优先使用的子 skill

- [Script Skill](../ai_manju_script/SKILL.md)
- [Script Auditor](../ai_manju_script_auditor/SKILL.md)
- [Character Skill](../ai_manju_character/SKILL.md)
- [Character Auditor](../ai_manju_character_auditor/SKILL.md)
- [Scene Skill](../ai_manju_scene/SKILL.md)
- [Scene Auditor](../ai_manju_scene_auditor/SKILL.md)
- [Seedance Skill](../ai_manju_seedance/SKILL.md)
- [Seedance Auditor](../ai_manju_seedance_auditor/SKILL.md)
- [Editing Skill](../ai_manju_editing/SKILL.md)
- [Editing Auditor](../ai_manju_editing_auditor/SKILL.md)
- [Asset Auditor](../ai_manju_asset_auditor/SKILL.md)

## 什么时候用这个总入口

- 你还不确定应该用哪一个子 skill
- 你要做跨阶段的整体协调
- 你需要从题材一路走到成片，但还没有拆清楚阶段

## 总体顺序

1. 先写脚本
2. 先审脚本
3. 再定角色
4. 再审角色
5. 再定场景
6. 再审场景
7. 如果是长文本、多章节或自动生成剧情，先做脚本连续性审计
8. 再做 Seedance 或其他生成设置
9. 再审 Seedance 结果
10. 再进入视频、剪辑、调色和排错
11. 再审成片
12. 最后做资产归档

## 通用入口

- [知识索引](knowledge/index.md)
- [AI 短剧 / 漫剧流程图](knowledge/ai_drama_flowchart.md)
- [AI 短剧 / 漫剧 Skill 拆分方案](knowledge/ai_drama_skill_split_plan.md)
- [AI 短剧 / 漫剧 Skill 职责矩阵](knowledge/ai_drama_skill_matrix.md)
- [视频来源说明](knowledge/source_note.md)
- [产品使用教程与操作指南](knowledge/seedance2_product_tutorial_guide.md)
