# Seedance 2.0 vs Veo 3.1 提示词对照

这份文档专门回答：同样想做视频，Seedance 2.0 和 Veo 3.1 的提示词应该怎么写。

## 先看结论

- **Seedance 2.0** 更适合把“音画、参考、叙事、多主体”一起写进提示词
- **Veo 3.1** 更适合把“短 clip、镜头动作、参考资产、首尾帧”写得更清楚

## Seedance 2.0 提示词重点

Seedance 2.0 官方支持文本、图片、音频、视频四种输入，并强调音视频联合生成和多模态参考。([官方主页](https://seed.bytedance.com/en/seedance2_0), [官方发布](https://seed.bytedance.com/en/blog/seedance-2-0-official-launch))

### 建议优先写

1. 主体
2. 动作
3. 场景
4. 镜头
5. 光线
6. 音频
7. 一致性
8. 负面约束

### 示例结构

```text
一位[角色]在[场景]中进行[动作]，
镜头采用[景别/视角/运镜]，
画面风格为[风格]，光线为[光线]，
音频包含[对白/环境音/BGM]，
保持[角色外观/服装/气质]一致，
避免[串脸/多余人物/动作冲突]。
```

### 适合写的内容

- 对白和环境音
- 多镜头叙事
- 多主体关系
- 角色一致性
- 场景与情绪联动

## Veo 3.1 提示词重点

Veo 3.1 官方文档明确支持 text to video、image to video、prompt rewriting、first and last frames；并且 prompt language 是 English。([Vertex AI 文档](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-1-generate))

### 建议优先写

1. 场景
2. 主体
3. 动作
4. 镜头变化
5. 画面节奏
6. 参考资产
7. 首尾帧关系
8. 延长逻辑

### 示例结构

```text
A [subject] in [scene],
camera slowly [move direction],
keep the subject consistent,
use [lighting/style],
generate a short cinematic clip with clear motion.
```

### 适合写的内容

- 短 clip
- 首尾帧
- 参考图驱动
- 竖屏内容
- 短镜头延长

## 写法差异

### Seedance 2.0

- 可以直接强调音频和画面的联动
- 可以把故事逻辑和镜头逻辑写得更完整
- 更适合中文工作流里的“导演式”表达

### Veo 3.1

- 更适合用英语写短句
- 更适合拆成短镜头提示
- 更适合把镜头运动和参考资产说清楚

## 常见错误

### Seedance 2.0 常见错误

- 只写风格，不写动作
- 只写场景，不写音频
- 一次塞太多动作导致主体不稳

### Veo 3.1 常见错误

- 提示词太长，信息层级乱
- 不写首尾帧关系
- 参考资产不明确

## 结论

- Seedance 2.0 的提示词要更像“音画一体的制作说明”
- Veo 3.1 的提示词要更像“短视频镜头说明”
- 前者重叙事和音频，后者重短 clip 和参考控制
