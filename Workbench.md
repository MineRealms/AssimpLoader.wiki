# 游戏内工作台

<p align="center"><a href="Workbench.en.md">English</a> · <a href="Workbench.md">中文</a></p>

`/lookdev` 打开的是原生 Minecraft Screen 界面，不依赖 ModernUI。工作台把 FBX 等资产变成可编辑项目：调整配置、预览动画、保存后再次打开。它不回写源 FBX 的网格、UV、蒙皮权重或关键帧。

## 打开与导入

1. 进入世界，执行 `/lookdev`，顶部切到 **Edit**。
2. 点击导入图标，在系统原生文件选择框中选择模型或工作台 ZIP。
3. 等待导入完成，左侧 **Files** 列出项目与已加载模型，右侧进入 **Tree**。
4. 调整尺寸、材质与动画，**Save** 保存；需要在运行模型上生效时再 **Apply**。

文件浏览按钮都走系统选择框（Windows 对话框、macOS 选择器、Linux 桌面选择器），不需要手输路径，也不要求控制台。取消选择会保留当前项目。

## 视口操作

| 操作 | 作用 |
| --- | --- |
| 空白处左键拖动 | 环绕相机 |
| 右键 / 中键 / Shift+拖动 | 平移 |
| 滚轮 | 推近拉远 |
| `Shift+滚轮` | 垂直调整取景 |
| `F` | 按整个模型重新取景 |
| Gizmo 图标 | 切换移动 / 旋转 / 缩放 |
| `Ctrl+Z` / `Ctrl+Y` | 撤销 / 重做 |
| `Ctrl+S` | 保存 |

通用 **Edit** 是独立的预览视口，不是世界画面的叠加编辑器。动画时钟独立于真实实体，预览动作不会让玩家真的下蹲或跳跃，暂停预览也不暂停服务器。

## 标签页

| 标签 | 内容 |
| --- | --- |
| **Files** | 已保存项目与当前已加载模型 |
| **Tree** | 模型根变换与节点层级 |
| **Mats** | 材质，选中材质的网格会高亮 |
| **Slots** | 通用挂点 |

项目启用扩展后还会出现 **[模组名] 面板名**，例如 RigWorks 的 Rig、Actions、Equipment、Behavior。选中后仍共用同一个 Inspector、预览视口与撤销历史。

## 变换

**Tree → Model transform** 调整整件资产：位置以米记录（1 米约 1 格），旋转是 XYZ 欧拉角（度），缩放可分轴。**Target height (blocks)** 按包围盒计算等比缩放。

节点 TRS 是叠加在导入或动画局部变换上的偏移。**Visible** 控制该节点及其子层级。

## 材质

支持基础色 RGBA、Metallic、Roughness、HDR emission、Alpha cutoff、透明模式与双面开关。

| 模式 | 行为 |
| --- | --- |
| `OPAQUE` | 不透明，忽略基础色透明度 |
| `SOURCE` | 新导入默认，沿用源材质透明分组与纹理 Alpha |
| `MASK` | 按 Alpha cutoff 裁切 |
| `BLEND` | 半透明混合 |

贴图槽可填 `albedo`、`normal`、`specular`、`roughness`、`metallic`、`occlusion`、`emissive`。预览器使用固定光照与简化 PBR，实际阴影、环境反射与玻璃效果要在目标世界的光影路径中检查。

## 动画

底部按钮切换已有 Clip、播放 / 暂停、Loop 与 Speed。工作台在 CPU 采样骨骼动画，顶点蒙皮在 GPU 预览着色器中执行。无动画的模型同样可以预览和编辑。

## 挂点

**Slots → + New socket** 创建挂点，**Bone** 填节点名称或结构路径，再用 TRS 或 Gizmo 调整局部偏移。挂点只是数据，不会自动挂物品，需要消费者读取。

## 保存与导出

| 动作 | 行为 |
| --- | --- |
| **Save** | 原子写入项目 |
| **Apply** | 交给本地运行时或模块扩展，不代表服务器接受 |
| **Export** | 打包成可再次导入的 ZIP |
| **Revert saved** | 回到最后一次成功保存的文档 |

导出位置是项目根目录的 `exports/<项目目录名>.zip`，含 `manifest.json`（记录每个文件的字节数与 SHA-256）。导入会拒绝损坏、遗漏、重复或越界路径的包。

工作台项目不是 Minecraft 资源包，不会自动生成 `pack.mcmeta` 或 `model.json`。

## 项目位置

```text
config/assimploader/workbench/
  <模型名-哈希-项目后缀>/
    project.workbench.json
    assets/
    extensions/
```

JVM 参数 `-Dassimploader.workbenchDirectory=<目录>` 可覆盖默认根目录。
