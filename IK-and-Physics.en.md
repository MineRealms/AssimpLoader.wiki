# IK and Physics

<p align="center"><a href="IK-and-Physics.md">中文</a> · <a href="IK-and-Physics.en.md">English</a></p>

## IK

The engine ships four inverse-kinematics tools, all under `animation/ik`:

| Tool | Purpose |
| --- | --- |
| `LookAtModifier` | aims a head or any node at a target point, with an optional max angle |
| `FootPlacementModifier` | three-bone chain (thigh / shin / foot) planted on the ground, with a landing tolerance |
| `ChainIkModifier` | any bone chain, with iteration count and tolerance |
| `GroundBodyModifier` | keeps the body as a whole grounded |

`IKPresets` supplies common presets. Instances configure them through four keys: `lookAt`, `ik`, `footPlacement` and `groundBody`. IK chains are capped at 256 bones.

## Spring Bone

`SpringBoneModifier` provides model-space secondary motion with parameters for:

- `stiffness` / `damping`
- `gravity`
- `radius` (collision radius)
- `fixedStep` / `maxSubsteps`
- `teleportDistance` (reset beyond this distance to avoid teleport clipping)

Colliders can be spheres or capsules attached to any node, so hair, tails and cloth hems can each be configured separately.

Instance definition example:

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

## Bullet physics

Character physics is Bullet-based and lives in a separate `physics.json` resource (see RigWorks' `assets/rigworks/models/character/block_player/physics.json` for a working example):

- shapes: `BOX`, `CAPSULE`
- modes: `STATIC`, `KINEMATIC`, `DYNAMIC`
- joints with angular limits and spring parameters
- optional world collision and ragdoll

Ragdoll engages on character death or on script request and hands control back to animation afterwards. `RigWorks` binds this physics to the player character and exposes `frame.ragdoll()` through KubeJS.

## Colliders

Spring Bone colliders drive secondary motion only. The model's four-level collision is covered in [Collision](Collision.en.md).
