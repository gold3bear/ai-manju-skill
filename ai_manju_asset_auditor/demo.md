# Asset Auditor Demo

## 输入

```text
资产列表：
- character_linxia_v1.png
- character_linxia_v2.png
- scene_old_photo_studio_v1.png
- scene_old_photo_studio_v1_final.png
- scene_old_photo_studio_v1_final_copy.png

请检查命名是否统一、版本是否清楚、是否存在重复或混用风险。
```

## 期望输出

```text
1. 命名规范：通过/不通过
2. 版本关系：哪些是主版本，哪些是派生版本
3. 风险点：是否存在 final_copy 这类不清晰命名
4. 交付建议：应保留哪些文件、应重命名哪些文件
```

## 使用要点

- 保留原版
- 主版本和派生版分开
- 不要让 final、final2、final_copy 混在一起
