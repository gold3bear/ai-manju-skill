---
name: ai_manju_character_auditor
description: Use when auditing character assets, character cards, and character consistency across generated images and videos.
user-invocable: true
---

# Character Auditor

用在角色资产的检查与一致性审计。

## 什么时候用

- 你要确认角色卡是否可用
- 你要检查人物有没有变脸、变装、变气质
- 你要检查角色图是不是能复用
- 你要检查角色命名、版本、参考图是否一致

## 输出目标

- 角色一致性结论
- 漂移点列表
- 禁止变化项
- 修正建议

## 先看这些

- [人物一致性](../ai_manju/knowledge/character_consistency.md)
- [主角人物形象生成与人物生成](../ai_manju/knowledge/character_generation_workflow.md)
- [生成结果质量检查清单](../ai_manju/knowledge/qa_checklist.md)

## 重点检查项

- 脸是否稳定
- 发型、服装、配饰是否一致
- 角色身份是否明确
- 参考图是否被正确使用
- 版本命名是否一致

## 规则

- 角色错了，先回角色层修，不要硬靠后期补
- 先锁固定项，再谈风格变化
- 一套角色资产只能有一个清晰主版本

## 最小 Demo

- [demo.md](demo.md)
