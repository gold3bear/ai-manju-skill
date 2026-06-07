# AI 短剧 / 漫剧 Skill 拆分方案

这个拆分方案的目标是把一个过大的总 skill 拆成按流程分工的小 skill，降低上下文负担，也让每个 skill 更好维护。

## 推荐拆分

每个主 skill 后面都配一个对应的 auditor，用来做阶段验收和漂移检查。

### 1. Script Skill

负责把故事变成可执行脚本。

**输入**

- 故事灵感
- 大纲
- 分集需求

**输出**

- 故事骨架
- 场景表
- 镜头表
- 台词 / 旁白 / 动态描述

### 2. Character Skill

负责角色设定和一致性资产。

**输入**

- 角色设定
- 参考图
- 剧本中的人物需求

**输出**

- 角色卡
- 主体库
- 正脸 / 侧脸 / 全身参考
- 禁止变化项

### 3. Scene Skill

负责场景设定和空间一致性资产。

**输入**

- 场景需求
- 剧本中的地点、时间、氛围需求
- 参考场景图

**输出**

- 场景卡
- 场景库
- 场景参考图
- 场景关键词

**参考**

- [场景一致性](scene_consistency.md)

### 4. Seedance Skill

负责 Seedance 2.0 的提示词、产品操作、运镜、音频和对比选型。

**输入**

- 分镜图
- 参考图
- 音频参考
- 输出目标

**输出**

- 提示词
- 运镜提示词
- 产品操作建议
- 长视频分段方案

### 5. Editing Skill

负责视频拼接、调色、包装、导出和排错。

**输入**

- 分镜视频
- 音频
- 字幕
- 成片要求

**输出**

- 剪辑建议
- 调色建议
- 转场方案
- 排错清单

## 审计扩展

### 6. Asset Management / Asset Auditor

如果项目大，还可以再加一个资产与交付审计 skill。

**负责**

- 版本管理
- 命名规范
- 资产统一
- 导出前检查

**参考**

- [生成结果质量检查清单](qa_checklist.md)

### 7. Script Auditor

如果是多章长文本、多集剧本或自动生成剧情，还可以再加一个脚本连续性审计 skill。

**负责**

- 长文本连续性
- 多章节剧情漂移检查
- 主角是否换人
- 是否凭空新增人物和事件
- 章节间因果和状态对齐

**参考**

- [脚本审计清单](script_audit_checklist.md)

## 拆分原则

- 一个 skill 只负责一个阶段的核心问题
- 子 skill 之间只传递必要信息
- 不要把所有教程内容都塞进一个 SKILL.md
- 详情放到 knowledge 文档里，SKILL.md 只保留入口和流程

## 推荐调用顺序

1. 先用 Script Skill 生成脚本
2. 再用 Script Auditor 查剧情是否漂移
3. 再用 Character Skill 固定角色
4. 再用 Character Auditor 查角色是否稳定
5. 再用 Scene Skill 固定场景
6. 再用 Scene Auditor 查场景是否稳定
7. 再用 Seedance Skill 生成和控制镜头
8. 再用 Seedance Auditor 查 prompt 和生成结果
9. 再用 Editing Skill 完成收尾
10. 再用 Editing Auditor 查成片质量
11. 最后用 Asset Auditor 验收和归档

## 边界说明

- Script Auditor 负责“剧情有没有跑偏、人物有没有被换掉、事件有没有被编造”
- Character Auditor 负责“人物是否稳定、资产是否统一”
- Scene Auditor 负责“空间是否稳定、场景是否统一”
- Seedance Auditor 负责“prompt、模型和生成结果是否匹配”
- Editing Auditor 负责“已经生成出来的片段怎么剪、怎么调、怎么收尾”
- Asset Auditor 负责“成片和资产是否正确、统一、可交付”
