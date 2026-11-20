# 快速开始

<p align="center"><a href="Getting-Started.en.md">English</a> · <a href="Getting-Started.md">中文</a></p>

## 环境

| 加载器 | Minecraft | Java |
| --- | --- | --- |
| Forge 47.x | 1.20.1 | 17 |
| NeoForge 21.1.x | 1.21.1 | 21 |

## 安装

产物是包含 Assimp 绑定与六平台原生库的完整 JAR：

```text
versions/1.20.1-forge/build/libs/assimploader-1.20.1-1.0.0-forge.jar
versions/1.21.1-neoforge/build/libs/assimploader-1.21.1-1.0.0-neoforge.jar
```

普通薄 JAR 无法替代，因为它不含原生库。

## 构建

```powershell
.\gradlew.bat buildAndCollect --console=plain
```

两个节点的发布包会汇总到 `build/distributions`。

## 在世界内打开工作台

进入世界后按 `L`，或执行 `/lookdev`。顶部第一行选择模组分区，AssimpLoader 提供 **Models**、**Edit**、**Debug** 三页。

在 **Edit** 中点击导入图标，用系统原生文件选择框选中 FBX / GLB 或工作台 ZIP。导入完成后进入 **Tree** 调整尺寸、材质与动画，**Save** 保存为可再次打开的项目。

工作台修改的是配置与项目文件，不会改写源 FBX 的网格、UV、蒙皮权重或关键帧。详见 [游戏内工作台](Workbench.md)。

## 接入第一个模型

把模型放进资源包或配置的外部目录，再用几何 JSON 引用：

```json
{
  "loader": "assimploader:assimp",
  "model": "your_namespace:models/block/your_model.glb",
  "mode": "dynamic"
}
```

固定展示用 `"mode": "static"`；需要独立旋转或动画的部件用 `"dynamic"`。几何 JSON 仍需被方块 blockstate 或物品模型引用，复制一个 FBX 不会自动注册任何方块。

## 重载与光影

资源包里的模型、贴图与配置改动用 `F3+T` 重载；外部覆盖目录用 `/assimploader reload`。Java 代码改动需要重启客户端。

PBR 效果需要一个支持 LabPBR 材质模式的光影包，见 [PBR 与光影](PBR-and-Shaders.md)。

## 下一步

- 角色换模：[RigWorks](https://github.com/MineRealms/RigWorks)
- 美术交付细节：[资产管线](Asset-Pipeline.md)
- 脚本化动画：[脚本](Scripting.md)
