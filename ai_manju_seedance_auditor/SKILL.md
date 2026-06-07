---
name: ai_manju_seedance_auditor
description: Use when auditing Seedance prompts, motion instructions, model choice, and generated audio/video outputs.
user-invocable: true
---

# Seedance Auditor

用在 Seedance 生成前后的审计与校验。

## 什么时候用

- 你要检查 prompt 是否适合当前模型
- 你要检查运镜是否写清楚
- 你要检查音画是否对齐
- 你要检查长视频分段是否合理
- 你要检查生成结果是否符合预期

## 输出目标

- Prompt 审计结论
- 模型选择建议
- 运镜修正建议
- 音画一致性检查

## 先看这些

- [Seedance 2.0 官方能力与使用指南](../ai_manju/knowledge/seedance2_official_guide.md)
- [Seedance 2.0 产品使用教程与操作指南](../ai_manju/knowledge/seedance2_product_tutorial_guide.md)
- [Seedance 2.0 提示词模板](../ai_manju/knowledge/seedance2_prompt_templates.md)
- [Seedance 2.0 运镜提示词模板](../ai_manju/knowledge/seedance2_camera_motion_templates.md)
- [Seedance 2.0 长视频制作 SOP](../ai_manju/knowledge/seedance2_production_sop.md)
- [Seedance 2.0 音视频一致性](../ai_manju/knowledge/seedance2_audio_video_consistency.md)
- [生成结果质量检查清单](../ai_manju/knowledge/qa_checklist.md)

## 重点检查项

- 模型选择是否匹配任务
- prompt 是否把主体、场景、动作、运镜写清楚
- 是否需要分段生成
- 音频和画面是否同一逻辑
- 结果是否有明显漂移

## 规则

- 先审 prompt，再看生成
- 先审模型，再审参数
- 生成不稳定时，先改输入，不要先硬调后期

## 最小 Demo

- [demo.md](demo.md)
