# Rendering and Performance

<p align="center"><a href="Rendering-and-Performance.md">中文</a> · <a href="Rendering-and-Performance.en.md">English</a></p>

## GPU skinning

Up to 256 bones. The engine picks a path by capability:

- compute SSBO skinning
- bone matrix TBO
- uniform buffer / vertex attribute fallback
- CPU skinning fallback

Vertices and indices stay in persistent buffers, and the main view and shadows share the same finished pose — no repeated CPU skinning.

## Instance batching

`GpuInstanceBatcher` batches many instances of the same model into one submission:

- Multi-Draw Indirect path when `GL43.glMultiDrawElementsIndirect` is available
- falls back to `glDrawElementsInstancedBaseVertexBaseInstance` when it is not
- each material variant is grouped independently

## Culling

| Type | Implementation |
| --- | --- |
| frustum culling | `FrustumCuller`, using Sodium's `SimpleFrustum` on NeoForge |
| occlusion culling | Hi-Z pyramid (`HiZPyramid`), a compute shader writes per-instance visibility |
| distance / budget | batching policy decides to skip or downgrade by model size and distance |

The Hi-Z path does no CPU readback and does not rewrite indirect draw commands; it only produces a visibility mask.

## Configurable policy

`GpuBatchPolicy` decides when batching engages and what budget it gets, tunable separately by model size, instance count and distance. Large models have their own force-render threshold so distance culling cannot accidentally drop them.

## Capability detection

`GLCapabilityDetector` probes OpenGL capabilities at startup and disables unsupported paths outright, rather than letting players hit GL errors at runtime.

## Performance HUD

The debug panel shows draw calls, triangle count, skinning path and batching statistics — useful for confirming that a change actually reduced cost.

![Performance chart](https://raw.githubusercontent.com/MineRealms/AssimpLoader/multiversion/docs/benchmarks/charts/02_gpu_and_calls.png)
