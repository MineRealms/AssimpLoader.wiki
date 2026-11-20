# 碰撞

<p align="center"><a href="Collision.en.md">English</a> · <a href="Collision.md">中文</a></p>

## 四级碰撞模式

`ModelCollision.Mode`：

| 模式 | 说明 |
| --- | --- |
| `BOUNDS` | 轴对齐包围盒 |
| `OBB` | 主成分分析拟合的定向包围盒 |
| `MESH` | 三角形网格，带 BVH 加速 |
| `BONE` | 骨骼胶囊体，随姿态动态变化 |

`OBB` 与 `MESH` 都会为静态姿态和蒙皮变形后的姿态分别构建加速结构，并带缓存与预算上限。

## 射线检测

```java
Optional<RayHit> hit = collision.raycast(pose, ray, maxDistance, ModelCollision.Mode.OBB);
```

四种模式都支持射线。蒙皮变形网格的 BVH 按姿态快照缓存，切换姿态后复用对应结构。

## 碰撞代理

`BoneCollisionProxy` 把骨骼映射到胶囊体，是 `BONE` 模式的数据来源。静态与动态胶囊分别由 `CapsuleCollider` 与姿态快照计算。

## 与物理的分工

- 这里的碰撞面向射线与空间查询，服务于工作台、挂点与消费者逻辑。
- 角色刚体、关节与布娃娃属于 Bullet 物理，见 [IK 与物理](IK-and-Physics.md)。
- Spring Bone 自带的球 / 胶囊碰撞体只用于次级运动。
