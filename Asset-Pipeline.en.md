# Asset Pipeline

<p align="center"><a href="Asset-Pipeline.md">中文</a> · <a href="Asset-Pipeline.en.md">English</a></p>

## What to deliver

Deliver **Blender-exported binary FBX with correctly wired, embedded PNG textures**, or a self-contained GLB. A model that displays is not proof that PBR data is connected — check base colour, normal, roughness and metallic separately.

Blender FBX auto-conversion depends on scene metadata (`SourceAsset_Format` containing `fbx`, `SourceAsset_Generator` containing `blender`) and on these authoring requirements:

- complete unit metadata, roughly 1 metre per block
- only the final model, required empties and the armature
- normal baking and export use the same triangulation
- authored normals and smooth / hard edges are preserved
- every texture that takes part in rendering shares UV0
- no vertex has more than four bone influences, and they are normalised

FBX from Maya, 3ds Max and other sources does not guess the PBR meaning of legacy specular values. Re-check the export in Blender, or deliver GLB / pre-packed LabPBR instead.

## Recommended export settings

```python
bpy.ops.export_scene.fbx(
    filepath=output_fbx,
    use_selection=True,
    object_types={'MESH', 'EMPTY'},
    axis_forward='-Z',
    axis_up='Y',
    apply_unit_scale=True,
    apply_scale_options='FBX_SCALE_NONE',
    bake_space_transform=False,
    use_mesh_modifiers=True,
    mesh_smooth_type='FACE',
    use_triangles=True,
    add_leaf_bones=False,
    bake_anim=False,
    path_mode='COPY',
    embed_textures=True,
)
```

These are static-asset settings. Rigged animation needs `ARMATURE` in the selection and the clips you intend to ship, so do not carry over `bake_anim=False`. Packing resources in `.blend` is not the same as the FBX embedding images — confirm the FBX carries image data.

## Resource layout

Assets live under `assets/<namespace>/models/...` in a resource pack or mod, with textures referenced by relative path. Keep resource locations lowercase ASCII, underscores and `/`.

Geometry JSON:

```json
{
  "loader": "assimploader:assimp",
  "model": "demo:models/portal/model.fbx",
  "mode": "static"
}
```

## DCC exporters

The repository ships export scripts for Blender / Maya / 3ds Max that produce FBX, images and an initial configuration:

- local path: `AssimpLoader/tools/dcc/`
- documentation: [Exporting from the three packages](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/DCC_EXPORTERS.md)

Exporters only produce baseline delivery data; the PBR recognition conventions are covered in [PBR and Shaders](PBR-and-Shaders.en.md).

## Agent automation

When you want an agent to tidy and import assets inside the modelling package:

- [Agent workflow](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/AGENT_ASSET_WORKFLOW.md)
- [Reusable skill](https://github.com/MineRealms/AssimpLoader/blob/multiversion/skills/assimploader-asset-pipeline/SKILL.md)

## Art delivery checklist

- editable source file (such as `.blend`), with image provenance and licences retained
- runtime `.fbx` or `.glb`, with external images and glTF side files such as `.bin` present
- part and material names; units, overall dimensions, facing, root origin and individual pivot coordinates
- state plainly whether ordinary PBR or pre-packed LabPBR is used, and note normal orientation, colour space and channels
- for animated assets: clip names, bind pose and control nodes
- at least one neutral preview, plus a PBR on / off comparison in-world

## Reference

- [PBR asset integration spec](https://github.com/MineRealms/AssimpLoader/blob/multiversion/docs/guides/PBR_ASSET_SPEC.md)
- [In-game Workbench](Workbench.en.md)
- [Model Import](Model-Import.en.md)
