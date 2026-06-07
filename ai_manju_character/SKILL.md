---
name: ai_manju_character
description: Use when designing characters, maintaining character consistency, or building reusable character assets for AI short dramas.
user-invocable: true
---

# Character Skill

用在“角色设定 -> 角色卡 -> 角色资产 -> 一致性锁定”这一步。

## 什么时候用

- 你要定主角长相、服装、气质
- 你要建主体库
- 你要锁定人物一致性
- 你要稳定首帧、关键帧和角色图

## 输出目标

- 角色卡
- 正脸 / 侧脸 / 全身参考
- 禁止变化项
- 角色一致性检查清单

## 先看这些

- [人物一致性](../ai_manju/knowledge/character_consistency.md)
- [主角人物形象生成与人物生成](../ai_manju/knowledge/character_generation_workflow.md)
- [关键帧控制](../ai_manju/knowledge/keyframe_control.md)

## 默认流程

1. 先写角色卡
2. 再生成或整理角色参考图
3. 再固定发型、服装、配色、脸型
4. 再把角色作为后续镜头的标准资产

## 规则

- 先锁主体，再锁姿势和风格
- 一次不要同时改太多变量
- 角色一致性优先于单张图的惊艳程度
