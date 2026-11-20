# IK 与物理

<p align="center"><a href="IK-and-Physics.en.md">English</a> · <a href="IK-and-Physics.md">中文</a></p>

## IK

引擎内置四类反向运动学工具，都在 `animation/ik` 下：

| 工具 | 用途 |
| --- | --- |
| `LookAtModifier` | 头部或任意节点朝向目标点，可限制最大角度 |
| `FootPlacementModifier` | 三段链（大腿 / 小腿 / 脚）贴地，可设置落地容差 |
| `ChainIkModifier` | 任意骨骼链，带迭代次数与容差 |
| `GroundBodyModifier` | 身体整体的地面贴合 |

`IKPresets` 提供常用预设，实例定义中通过 `lookAt`、`ik`、`footPlacement`、`groundBody` 四个键配置。IK 链长度上限 256。

## Spring Bone

`SpringBoneModifier` 提供模型空间的次级运动，参数包括：

- `stiffness` / `damping`
- `gravity`
- `radius`（碰撞半径）
- `fixedStep` / `maxSubsteps`
- `teleportDistance`（超过该距离直接重置，避免瞬移穿模）

碰撞体可以是球或胶囊，挂在任意节点上，因此头发、尾巴、衣摆都能各自配置。

实例定义示例：

```json
{
  "version": 1,
  "model": "demo:models/character.fbx",
  "springs": {
    "hair": { "node": "Hair", "tail": [0, -0.2, 0], "stiffness": 0.05, "damping": 0.02, "gravity": [0, -0.02, 0], "radius": 0.05 }
  },
  "colliders": {
    "chest": { "type": "capsule", "node": "Spine", "start": [0, 0, 0], "end": [0, 0.3, 0], "radius": 0.12 }
  }
}
```

## Bullet 物理

角色物理基于 Bullet，定义在单独的 `physics.json` 资源中（示例见 RigWorks 的 `assets/rigworks/models/character/block_player/physics.json`）：

- 形状：`BOX`、`CAPSULE`
- 模式：`STATIC`、`KINEMATIC`、`DYNAMIC`
- 关节带角度上下限与弹簧参数
- 可开启世界碰撞与布娃娃

布娃娃在角色死亡或脚本要求时启用，恢复后交还给动画。`RigWorks` 把这套物理绑定到玩家角色，并提供 KubeJS 的 `frame.ragdoll()`。

## 碰撞体

Spring Bone 的碰撞体用于次级运动，模型的四级碰撞另见 [碰撞](Collision.md)。
