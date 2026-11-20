# Model Import

<p align="center"><a href="Model-Import.md">中文</a> · <a href="Model-Import.en.md">English</a></p>

## Supported sources

| Source | How it is handled |
| --- | --- |
| Blender FBX | material slots are read and converted to LabPBR; embedded textures supported |
| glTF / GLB | standard metallic-roughness materials and factors; GLB can be self-contained |
| Other FBX sources | base colour and explicit normals are read; legacy specular values are not guessed |
| Pre-packed LabPBR | reads `_n` / `_s` companions next to the base colour |
| Procedural materials / full node graphs | DCC material graphs are not executed; bake to textures first |

## STATIC and DYNAMIC

- `STATIC`: vertices are pre-transformed and meshes may be merged by material. Good for fixed display pieces.
- `DYNAMIC`: the node tree, skinning and animation are preserved. Good for parts that rotate independently or carry skeletal animation.

Import alone does not make joints move — a mod still has to supply control or animation states for the instance.

## Textures

Textures may come from images embedded in the FBX / GLB, from a resource pack, or from the configured model directory. Files on the filesystem must live inside the model's directory or one of its subdirectories; absolute paths, `../` traversal and symlink escapes are not supported.

In projects, textures are normally written relative to the model directory. If the model is at `assets/model.fbx` and the image at `assets/textures/metal.png`, reference it as `textures/metal.png`.

## Nodes and pivots

Parts that rotate independently need their own node, local pivot and parent/child relationship. For static display pieces, put the root origin at the centre of the bottom face.

Workbench edits are offsets layered on top of the imported transform, not a re-model. When you need node- or bone-level changes, re-importing the source file is more reliable.

## Geometry JSON

```json
{
  "loader": "assimploader:assimp",
  "model": "demo:models/portal/model.fbx",
  "mode": "static"
}
```

Animated models must use `"mode": "dynamic"`.

## Large models

Bounding boxes, force-render and culling policy for very large models can be tuned per configuration — see [Large models](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/LARGE_MODELS.md).

## Checklist

Before exporting, confirm:

- units are correct (roughly 1 metre per block) — no extra ×100 or 90° rotation
- only the final model, required empties and the armature remain; delete test copies and studio floors
- every texture that takes part in rendering shares UV0
- no vertex has more than four bone influences, and they are normalised
- images are saved to real files and connected to exportable material slots
