# AI 短剧 / 漫剧 Skill 职责矩阵

| Skill | 对应审计 skill | 负责阶段 | 主要输入 | 主要输出 | 常见问题 |
|---|---|---|---|---|---|
| Script Skill | Script Auditor | 故事 -> 剧本 -> 镜头 | 故事灵感、大纲、分集需求 | 脚本、镜头表、台词 | 写成散文、镜头太多、目标不清 |
| Character Skill | Character Auditor | 角色设定 -> 一致性资产 | 角色描述、参考图、剧本 | 角色卡、主体库、参考图 | 脸漂移、服装变、角色不稳 |
| Scene Skill | Scene Auditor | 场景设定 -> 空间一致性资产 | 场景需求、地点、时间、氛围、参考图 | 场景卡、场景库、场景参考图 | 空间漂移、时间混乱、氛围不统一 |
| Seedance Skill | Seedance Auditor | 生成与镜头控制 | 分镜图、参考图、音频参考 | Prompt、运镜词、长视频方案 | 镜头不动、音画不同步、短片段不连贯 |
| Editing Skill | Editing Auditor | 剪辑 -> 包装 -> 导出 | 视频片段、音频、字幕 | 剪辑方案、调色建议、导出策略 | 转场乱、节奏拖、声音不统一 |
| Asset Management | Asset Auditor | 质检 -> 资产管理 -> 交付 | 图片、视频、音频、资产文件 | 验收清单、问题归因、版本记录 | 看不出错在哪、资产混乱、返工无序 |

## 一句话判断

- 要把故事变成镜头，找 Script Skill
- 要把剧情漂移查清楚，找 Script Auditor
- 要把人设变稳定，找 Character Skill
- 要把角色漂移查清楚，找 Character Auditor
- 要把场景变稳定，找 Scene Skill
- 要把场景漂移查清楚，找 Scene Auditor
- 要把画面和声音生成出来，找 Seedance Skill
- 要把生成结果审清楚，找 Seedance Auditor
- 要把片段变成成片，找 Editing Skill
- 要把成片审清楚，找 Editing Auditor
- 要检查对不对、能不能交付，找 Asset Auditor

## 交接信息最小集

每个 skill 之间交接时，只传递这些信息：

- 题材
- 时长
- 角色
- 场景
- 镜头目标
- 音频要求
- 画风要求
- 负面约束

不要把整套背景知识原样塞给下一个 skill。
