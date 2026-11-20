# 动画系统

<p align="center"><a href="Animation.en.md">English</a> · <a href="Animation.md">中文</a></p>

## 组成

```text
FBX 片段
  ↓
AnimationState      每个实例独立
  ↓
AnimationPlayer     关键帧插值与播放
  ↓
PoseSnapshot        一份已完成的姿态
  ↓
GPU 蒙皮 / 物理 / 渲染
```

每个方块或物品使用独立的动画状态，不修改共享的场景缓存。

## 状态机

状态用 `addState(name, clip, looping, speed, blendSeconds)` 注册，用 `addTransition(from, to, seconds)` 定义转换时长。

`transitionTo(state, blendTime)` 触发一次带 crossfade 的切换；`getBlendFactor()` 返回 0（旧状态）到 1（新状态）的过渡权重。切换途中再次切换会保留当前已显示姿态，从混合中途继续，不会跳回起始帧。

## 分层与遮罩

`AnimationBlender` 提供线性混合、加法层与分层动画（upper / lower body）。每层有独立权重，可按骨骼遮罩限制影响范围，因此可以让导入片段只作用于上半身，同时保留原版下半身的移动。

## Morph Target

形态键权重按网格设置，可随片段一起采集。工作台会记录 Morph 信息，实际几何位移在 GPU 预览与世界渲染路径中生效。

## 程序化姿态

除片段外，还可以叠加程序化修正：

- LookAt 头部追踪
- 脚部贴地
- 链式 IK
- Spring Bone 次级运动

详见 [IK 与物理](IK-and-Physics.md)。

## 更新节奏

动画时钟由引擎统一推进，通常每 tick 一次（20 TPS）。`partialTick` 是当前 tick 内的插值位置，不是帧时间；不要每帧再累计 `0.05 * partialTick`，否则动画速度会随帧率变化。

## 特效

实例定义支持 `trails`（挂点拖尾条带）、`particles`（骨骼粒子发射器）、`materials`（UV 滚动与颜色脉冲）以及 `performance` 更新间隔控制。

## 脚本

动画状态、权重、目标与姿态修正可以通过 KubeJS 交给脚本，脚本给出意图，不逐顶点求解。详见 [脚本](Scripting.md)。

## 调试

```java
DebugManager.setEnabled(DebugCategory.ANIMATION, true);
DebugManager.setEnabled(DebugCategory.RENDER, true);
```

工作台底栏显示三角形数与诊断数，悬停可查看前若干条诊断。
