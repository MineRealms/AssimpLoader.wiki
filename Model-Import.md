# 模型导入

<p align="center"><a href="Model-Import.en.md">English</a> · <a href="Model-Import.md">中文</a></p>

## 支持的来源

| 来源 | 处理方式 |
| --- | --- |
| Blender FBX | 读取材质槽并转换为 LabPBR，支持嵌入贴图 |
| glTF / GLB | 读取标准 metallic-roughness 材质与因子，GLB 可自包含 |
| 其他来源 FBX | 读取底色与明确法线；不猜测旧式高光值的 PBR 含义 |
| 预打包 LabPBR | 读取底色旁的 `_n` / `_s` 伴随图 |
| 程序材质 / 完整节点图 | 不执行 DCC 材质程序，需先烘焙成贴图 |

## STATIC 与 DYNAMIC

- `STATIC`：预变换顶点，可能按材质合并网格。适合固定展示。
- `DYNAMIC`：保留节点树、蒙皮与动画。适合需要独立旋转或骨骼动画的部件。

导入本身不会让关节自动转动，仍需模组为实例提供控制或动画状态。

## 贴图

贴图可以来自 FBX / GLB 内嵌图片、资源包，或配置的模型目录。文件系统侧的图片必须位于模型所在目录及其子目录内，不支持绝对路径、`../` 越界或符号链接逃逸。

项目中贴图通常相对模型目录书写。例如模型在 `assets/model.fbx`，图片在 `assets/textures/metal.png`，引用写 `textures/metal.png`。

## 节点与枢轴

需要独立旋转的部件要保留独立节点、局部枢轴与父子关系。静态摆件建议把根原点放在底面中央。

工作台编辑的是叠加在导入变换之上的偏移，不是重新建模。需要节点或骨骼级的修改时，重新导入源文件更可靠。

## 几何 JSON

```json
{
  "loader": "assimploader:assimp",
  "model": "demo:models/portal/model.fbx",
  "mode": "static"
}
```

有动画的模型必须使用 `"mode": "dynamic"`。

## 大型模型

超大模型的包围盒、强制渲染与剔除策略可以按配置调整，见[大型模型](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/LARGE_MODELS.md)。

## 检查清单

导出前确认：

- 单位尺寸正确（1 米约对应 1 格），不要额外乘 100 或旋转 90°
- 只保留最终模型、必要空物体与骨架，删掉测试副本与摄影棚地板
- 所有参与渲染的贴图共用 UV0
- 每顶点骨骼影响不超过 4 个并归一化
- 图片已保存到实际文件并连接到可导出的材质插槽
