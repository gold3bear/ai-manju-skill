---
name: ai_manju_scene_auditor
description: Use when auditing scene assets, spatial consistency, and environment stability across AI short-drama frames or clips.
user-invocable: true
---

# Scene Auditor

用在场景资产的检查与空间一致性审计。

## 什么时候用

- 你要确认场景卡是否可复用
- 你要检查空间有没有跳场、跳时间、跳氛围
- 你要检查同一地点是否前后一致
- 你要检查场景命名、版本、参考图是否统一

## 输出目标

- 场景一致性结论
- 漂移点列表
- 场景修正建议

## 先看这些

- [场景一致性](../ai_manju/knowledge/scene_consistency.md)
- [多主体处理与多画面剪辑](../ai_manju/knowledge/multi_subject_and_scene_editing.md)
- [生成结果质量检查清单](../ai_manju/knowledge/qa_checklist.md)

## 重点检查项

- 地点是否一致
- 时间和天气是否一致
- 空间关系是否合理
- 场景风格是否统一
- 参考场景图是否被正确使用

## 规则

- 场景错了，先回场景层修，不要用剪辑硬遮
- 同一场景尽量只保留一个主版本
- 场景命名要和剧本保持一致

## 最小 Demo

- [demo.md](demo.md)
