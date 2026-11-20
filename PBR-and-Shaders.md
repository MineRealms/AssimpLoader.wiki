# PBR 与光影

<p align="center"><a href="PBR-and-Shaders.en.md">English</a> · <a href="PBR-and-Shaders.md">中文</a></p>

## 材质工作流

| 输入 | 读取内容 |
| --- | --- |
| Blender FBX | 底色、切线法线、粗糙度、金属度与支持的数值参数 |
| glTF / GLB | metallic-roughness 工作流、G/B 通道、normal scale、AO strength、emissive factor |
| 预打包 LabPBR | 按底色原始文件名查找 `_n` / `_s`，各通道独立优先于自动转换 |
| 普通 OBJ / Phong FBX | 底色与明确法线；不把 Phong specular 自动解释为 LabPBR |

缺少 Oculus 时仍保留底色显示，不要求玩家安装 Oculus 才能加载模型。

## Blender FBX 自动转换

自动粗糙度 / 金属度转换依赖 Assimp 场景元数据：`SourceAsset_Format` 含 `fbx`，且 `SourceAsset_Generator` 含 `blender`。只改文件扩展名或自写 JSON 不会启用。

- 底色用 sRGB，粗糙度 / 金属度 / 法线用 Non-Color
- 法线图通过 Normal Map 节点连接，输入为 OpenGL Y+
- 导出时 `Path Mode: Copy`，单文件交付启用 `Embed Textures`

## 预打包 LabPBR

`_n` / `_s` 会跳过自动转换，必须已按 LabPBR 打包。普通 OpenGL 法线不要改名为 `_n`。

| 图片 | LabPBR 1.3 通道 |
| --- | --- |
| `body.png` | RGB 底色，A 透明度 |
| `body_n.png` | RG 法线 XY（DirectX Y-），B AO，A 高度 |
| `body_s.png` | R 感知光滑度，G F0 / 金属代码，B 孔隙度 / SSS，A 发光 |

`_s` 不是普通灰度 specular 图。自动转换把粗糙度转为 `1 - roughness`，`_s.A = 255` 是「不发光」哨兵。

## 贴图限制

- 单张每边不超过 4096，像素总量不超过 16M
- 同一材质的图片建议相同尺寸与长宽比
- 只使用 UV0；其他 UV 集不会参与采样
- 顶点色不能替代底色贴图

## 光影设置

PBR 效果需要支持 LabPBR 材质模式的光影包。以 Complementary Unbound 为例，需要在光影选项中选择对应模式（如 `RP_MODE=3`）；`RP_MODE=1` 是光影内置材质，不能证明资产自身的 PBR 贴图正在被采样。

![PBR 传送门](https://raw.githubusercontent.com/MineRealms/AssimpLoader/multiversion/docs/images/pbr/portal-on-20261113.png)

## 已知限制

- 玻璃表现为 Alpha 混合与 PBR 高光，不导入 Transmission、IOR、厚度或真实折射
- 自动转换把彩色 / HDR 发光近似为调制底色的标量
- 不做各向异性、清漆、绒布、孔隙度几何位移的转换
- 没有高度输入时使用默认高度

多层透明面交叠仍受透明排序限制，薄片材质建议检查双面与背面。

## 常见问题

| 现象 | 优先检查 |
| --- | --- |
| 有底色但没有法线起伏 | Normal Map 是否连接、UV0、贴图是否嵌入、普通法线是否误叫 `_n` |
| 金属像塑料、粗糙度无差别 | 是否可识别的 Blender FBX / GLB、材质连接、光影是否选了 LabPBR 模式 |
| 法线凹凸反向 | 输入是否 OpenGL Y+、是否手动与自动重复翻绿、预打包是否已是 Y- |
| 玻璃不透明或消失 | FBX 材质 Alpha、是否低于光影裁切阈值、背面与交叠透明面 |
| Blender 正常但游戏内黑紫 | 实际图片文件、相对路径与嵌入数据，检查 `logs/latest.log` |
