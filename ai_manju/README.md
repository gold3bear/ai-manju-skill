# AI漫剧制作工作流

这是一个面向 AI 漫剧 / AI 短剧制作的 skill。

它不是用来讲泛泛理论的，而是把一条教程视频里的制作方法，整理成可直接执行的工作流：

- 先拆剧本
- 再审剧本
- 再定角色
- 再审角色
- 再定场景
- 再审场景
- 再做关键帧
- 再生成动态视频
- 再做成片审计
- 最后做剪辑、调色、运镜、返工和归档

如果你在做 AI 漫剧、AI 短片、角色一致性、关键帧控制、多主体镜头、提示词工程，这个 skill 就能直接用。

---

## 能做什么

- 把题材整理成可拍摄的脚本
- 审脚本里的剧情漂移和多章节连续性
- 生成角色卡
- 审角色的一致性和版本
- 生成场景卡
- 审场景的一致性和版本
- 生成关键帧提示词
- 处理双人或多人画面
- 生成运镜、动态和视频控制建议
- 提供色调、氛围和剪辑建议
- 输出排错和返工顺序
- 做最终资产和交付检查

---

## 目录结构

```text
colleagues/ai_manju/
├── SKILL.md              # skill 入口
├── work.md               # 工作流与方法论
├── persona.md            # 输出风格与行为方式
├── meta.json             # 元信息
└── knowledge/
    ├── index.md          # 知识索引
    ├── script_workflow.md
    ├── script_audit_checklist.md
    ├── character_consistency.md
    ├── keyframe_control.md
    ├── keyframes_and_motion.md
    ├── jemeng_platform_preview.md
    ├── multi_subject_and_scene_editing.md
    ├── script_quality_and_revision.md
    ├── character_generation_workflow.md
    ├── keyframe_generation_and_video.md
    ├── prompt_visual_structure.md
    ├── prompt_system.md
    ├── editing_color_camera.md
    ├── troubleshooting.md
    ├── seedance2_audio_video_consistency.md
    ├── seedance2_prompt_templates.md
    ├── seedance2_camera_motion_templates.md
    ├── seedance2_production_sop.md
    ├── seedance2_vs_veo31.md
    ├── seedance2_vs_veo31_prompt_compare.md
    ├── seedance2_vs_veo31_selection_guide.md
    ├── seedance2_product_tutorial_guide.md
    ├── seedance2_official_guide.md
    ├── source_note.md    # 来源说明
    ├── prompt_templates.md
    ├── cheatsheet.md
    ├── demo.md
```

新增的 auditor skill：

- `ai_manju_script_auditor`
- `ai_manju_character_auditor`
- `ai_manju_scene_auditor`
- `ai_manju_seedance_auditor`
- `ai_manju_editing_auditor`
- `ai_manju_asset_auditor`

---

## 快速开始

在 Claude Code / 兼容环境里调用这个 skill 后，按下面顺序做：

1. 先给题材、时长、平台、画风、角色数量
2. 让 skill 输出脚本
3. 再要角色卡
4. 再要关键帧提示词
5. 最后补动态、运镜、调色和返工建议

如果你不想从头描述，也可以直接用 `knowledge/demo.md` 里的最小示例测试。

---

## 适合什么输入

- 一个题材或一句故事
- 一段 AI 漫剧制作需求
- 一组人物和场景设定
- 一条 YouTube 教程视频内容
- 一个已经做出来但不稳定的镜头

---

## 最重要的原则

- 先写可执行脚本，再做图和视频
- 角色一致性优先于炫技
- 关键帧是锚点
- 提示词要分层写
- 动态先稳主体
- 运镜必须写清楚怎么动
- 多主体必须有主次
- 色调必须先定基调
