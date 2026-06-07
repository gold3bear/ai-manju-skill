---
name: ai_manju_editing_auditor
description: Use when auditing edited sequences, transitions, color, audio balance, export readiness, and post-production consistency.
user-invocable: true
---

# Editing Auditor

用在成片层面的剪辑审计与返工判断。

## 什么时候用

- 你已经有分镜视频或成片片段
- 你要检查剪辑、转场、变速、倒放
- 你要检查调色、字幕、封面、声音统一
- 你要判断成片是否可以导出

## 输出目标

- 成片检查结论
- 转场 / 节奏 / 调色问题列表
- 返工建议

## 先看这些

- [剪辑、色调与运镜](../ai_manju/knowledge/editing_color_camera.md)
- [关键帧图片生成与视频动态生成](../ai_manju/knowledge/keyframe_generation_and_video.md)
- [常见翻车与修正](../ai_manju/knowledge/troubleshooting.md)
- [生成结果质量检查清单](../ai_manju/knowledge/qa_checklist.md)

## 重点检查项

- 片段是否能顺滑衔接
- 转场是否合理
- 调色是否统一
- 声音是否统一
- 导出规格是否正确

## 规则

- 成片问题先看上游结构，再看后期处理
- 不要用剪辑掩盖人物、场景或剧情问题
- 如果主问题在角色或场景，先回对应 auditor

## 最小 Demo

- [demo.md](demo.md)
