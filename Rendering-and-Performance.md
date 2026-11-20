# 渲染与性能

<p align="center"><a href="Rendering-and-Performance.en.md">English</a> · <a href="Rendering-and-Performance.md">中文</a></p>

## GPU 蒙皮

骨骼数上限 256。引擎按能力选择路径：

- Compute SSBO 蒙皮
- 骨骼矩阵 TBO
- 统一缓冲 / 顶点属性回退
- CPU 蒙皮回退

顶点与索引保留在常驻缓冲中，主画面与阴影复用同一份已完成的姿态，不重复 CPU 蒙皮。

## 实例批处理

`GpuInstanceBatcher` 把同模型的多实例合并提交：

- 支持 `GL43.glMultiDrawElementsIndirect` 的 Multi-Draw Indirect 路径
- 不支持时退回 `glDrawElementsInstancedBaseVertexBaseInstance`
- 每种材质变体独立分组

## 剔除

| 类型 | 实现 |
| --- | --- |
| 视锥剔除 | `FrustumCuller`，NeoForge 上使用 Sodium 的 `SimpleFrustum` |
| 遮挡剔除 | Hi-Z 金字塔（`HiZPyramid`），计算着色器生成每实例可见性 |
| 距离 / 预算 | 批处理策略按模型尺寸与距离决定跳过或降级 |

Hi-Z 路径不做 CPU 回读，也不改写间接绘制命令，只输出可见性掩码。

## 策略可配

`GpuBatchPolicy` 决定批处理的启用条件与预算，可按模型尺寸、实例数和距离分别调整。大型模型有独立的强制渲染阈值，避免被距离剔除误删。

## 能力探测

`GLCapabilityDetector` 在启动时探测 OpenGL 能力，不可用的路径直接关闭，不让用户在运行时遇到 GL 错误。

## 性能 HUD

调试面板显示 draw call、三角形数、蒙皮路径与批处理统计，可用于判断某次改动是否真的降低了开销。

![性能图表](https://raw.githubusercontent.com/MineRealms/AssimpLoader/multiversion/docs/benchmarks/charts/02_gpu_and_calls.png)
