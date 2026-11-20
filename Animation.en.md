# Animation

<p align="center"><a href="Animation.md">中文</a> · <a href="Animation.en.md">English</a></p>

## How it fits together

```text
FBX clip
  ↓
AnimationState      one per instance
  ↓
AnimationPlayer     keyframe sampling and playback
  ↓
PoseSnapshot        a finished pose
  ↓
GPU skinning / physics / rendering
```

Every block or item keeps its own animation state; the shared scene cache is never mutated.

## State machine

Register states with `addState(name, clip, looping, speed, blendSeconds)` and define transition durations with `addTransition(from, to, seconds)`.

`transitionTo(state, blendTime)` starts a crossfading switch; `getBlendFactor()` returns the blend weight from 0 (old state) to 1 (new state). Switching again mid-transition keeps the currently displayed pose and continues from the middle of the blend instead of snapping back to the first frame.

## Layers and masks

`AnimationBlender` provides linear blending, additive layers and body-part layers (upper / lower body). Each layer has its own weight and can be restricted by a bone mask, so an imported clip can drive only the upper body while vanilla leg movement is preserved.

## Morph targets

Morph weights are set per mesh and can be captured along with clips. The workbench records morph data; the actual geometry displacement happens in the GPU preview and world render paths.

## Procedural poses

Beyond clips, procedural corrections can be layered on:

- LookAt head tracking
- foot planting
- chain IK
- Spring Bone secondary motion

See [IK and Physics](IK-and-Physics.en.md).

## Update cadence

The animation clock is advanced by the engine, normally once per tick (20 TPS). `partialTick` is the interpolation position within the current tick, not a frame time — accumulating `0.05 * partialTick` every frame makes animation speed depend on framerate.

## Effects

Instance definitions support `trails` (attachment ribbon trails), `particles` (bone particle emitters), `materials` (UV scrolling and colour pulsing) and `performance` update-interval control.

## Scripting

Animation states, weights, targets and pose corrections can be handed to scripts through KubeJS; scripts state intent and never solve per-vertex. See [Scripting](Scripting.en.md).

## Debugging

```java
DebugManager.setEnabled(DebugCategory.ANIMATION, true);
DebugManager.setEnabled(DebugCategory.RENDER, true);
```

The workbench footer shows the triangle count and diagnostic count; hover to inspect the first few diagnostics.
