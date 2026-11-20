# 资产管线

<p align="center"><a href="Asset-Pipeline.en.md">English</a> · <a href="Asset-Pipeline.md">中文</a></p>

## 交付方式

优先交付 **Blender 导出的二进制 FBX + 正确连接并嵌入的 PNG 贴图**，或自包含 GLB。模型能显示不代表 PBR 数据已接入，底色、法线、粗糙度、金属度要分别检查。

Blender FBX 的自动转换依赖场景元数据（`SourceAsset_Format` 含 `fbx`、`SourceAsset_Generator` 含 `blender`），并保留以下制作要求：

- 单位元数据完整，1 米约对应 1 格
- 只保留最终模型、必要空物体与骨架
- 法线烘焙与导出使用一致的三角形划分
- 保留作者法线与平滑 / 硬边
- 所有参与渲染的贴图共用 UV0
- 每顶点骨骼影响不超过 4 个并归一化

Maya、3ds Max 等其他来源的 FBX 不自动猜测旧式高光值的 PBR 含义，建议在 Blender 中重新检查导出，或改交 GLB / 预打包 LabPBR。

## 推荐导出参数

```python
bpy.ops.export_scene.fbx(
    filepath=output_fbx,
    use_selection=True,
    object_types={'MESH', 'EMPTY'},
    axis_forward='-Z',
    axis_up='Y',
    apply_unit_scale=True,
    apply_scale_options='FBX_SCALE_NONE',
    bake_space_transform=False,
    use_mesh_modifiers=True,
    mesh_smooth_type='FACE',
    use_triangles=True,
    add_leaf_bones=False,
    bake_anim=False,
    path_mode='COPY',
    embed_textures=True,
)
```

这是静态资产参数。骨骼动画需要包含 `ARMATURE` 并导出所需片段，不要沿用 `bake_anim=False`。在 `.blend` 中 Pack Resources 不等于 FBX 已嵌入图片，必须确认 FBX 自带图片数据。

## 资源目录

资产放在资源包或模组的 `assets/<namespace>/models/...`，贴图用相对路径。资源位置建议全小写 ASCII、下划线与 `/`。

几何 JSON：

```json
{
  "loader": "assimploader:assimp",
  "model": "demo:models/portal/model.fbx",
  "mode": "static"
}
```

## DCC 导出工具

仓库提供 Blender / Maya / 3ds Max 的导出脚本，生成 FBX、图片与初始配置：

- 本地路径：`AssimpLoader/tools/dcc/`
- 说明：[三种软件导出](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/DCC_EXPORTERS.md)

导出器只生成基础交付数据，PBR 识别约定以 [PBR 与光影](PBR-and-Shaders.md) 为准。

## Agent 自动化

需要让 Agent 在建模软件里整理并导入资产时：

- [Agent 工作流](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/AGENT_ASSET_WORKFLOW.md)
- [可复用 Skill](https://github.com/MineRealms/AssimpLoader/blob/multiversion/skills/assimploader-asset-pipeline/SKILL.md)

## 美术交付清单

- 可编辑源文件（如 `.blend`），保留图片来源与许可
- 运行时 `.fbx` 或 `.glb`，外部图片与 glTF 的 `.bin` 等侧文件齐全
- 部件与材质名称，单位、整体尺寸、朝向、根原点与独立枢轴坐标
- 明确说明使用普通 PBR 还是预打包 LabPBR，注明法线方向、颜色空间与通道
- 有动画时附片段名称、绑定姿态与控制节点
- 至少一张中性预览，以及世界内 PBR 开 / 关对照

## 参考

- [PBR 资产接入规范](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/PBR_ASSET_SPEC.md)
- [模型工作台](Workbench.md)
- [模型导入](Model-Import.md)
