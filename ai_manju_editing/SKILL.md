---
name: ai_manju_editing
description: Use when turning generated shots into finished AI short dramas through keyframe video, editing, color, camera motion, and troubleshooting.
user-invocable: true
---

# Editing Skill

用在“分镜 -> 视频 -> 剪辑 -> 调色 -> 导出 -> 排错”这一步。

## 什么时候用

- 你已经有分镜图或视频片段
- 你要做剪辑、转场、变速、倒放
- 你要处理色调、运镜和成片连贯性
- 你要修翻车点
- 你已经通过剧情连续性检查，进入成片层修正

## 先看这些

- [关键帧与动态](../ai_manju/knowledge/keyframes_and_motion.md)
- [关键帧图片生成与视频动态生成](../ai_manju/knowledge/keyframe_generation_and_video.md)
- [剪辑、色调与运镜](../ai_manju/knowledge/editing_color_camera.md)
- [常见翻车与修正](../ai_manju/knowledge/troubleshooting.md)

## 默认流程

1. 检查关键帧是否稳定
2. 生成或补齐视频动态
3. 用剪辑把片段连起来
4. 统一色调、节奏、音频
5. 最后检查翻车点

## 规则

- 先修上游，再修后期
- 不要用剪辑掩盖结构问题
- 镜头不稳先回关键帧
- 音频不稳先统一音色和响度
- 如果发现主角换人、剧情凭空新增、章节断裂，不在这里硬修，先回 Script Skill 或 Script Auditor
