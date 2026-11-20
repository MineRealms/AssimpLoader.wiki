# Collision

<p align="center"><a href="Collision.md">中文</a> · <a href="Collision.en.md">English</a></p>

## Four collision modes

`ModelCollision.Mode`:

| Mode | Description |
| --- | --- |
| `BOUNDS` | axis-aligned bounding box |
| `OBB` | oriented bounding box fitted by principal component analysis |
| `MESH` | triangle mesh with BVH acceleration |
| `BONE` | bone capsules that follow the pose |

`OBB` and `MESH` each build acceleration structures for the static pose and the skinned pose, with caching and budget caps.

## Raycasts

```java
Optional<RayHit> hit = collision.raycast(pose, ray, maxDistance, ModelCollision.Mode.OBB);
```

All four modes support rays. The BVH for a skinned mesh is cached per pose snapshot, so switching poses reuses the matching structure.

## Collision proxies

`BoneCollisionProxy` maps bones to capsules and is the data source for `BONE` mode. Static and dynamic capsules are computed by `CapsuleCollider` and the pose snapshot respectively.

## Division of labour

- Collision here serves raycasts and spatial queries for the workbench, attachments and consumer logic.
- Character rigid bodies, joints and ragdolls belong to Bullet physics — see [IK and Physics](IK-and-Physics.en.md).
- The sphere / capsule colliders that come with Spring Bone are for secondary motion only.
