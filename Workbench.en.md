# In-game Workbench

<p align="center"><a href="Workbench.md">中文</a> · <a href="Workbench.en.md">English</a></p>

`/lookdev` opens a native Minecraft screen, not a ModernUI dependency. The workbench turns FBX and similar assets into editable projects: adjust configuration, preview animation, save, and reopen later. It never rewrites meshes, UVs, skin weights or keyframes in the source FBX.

## Opening and importing

1. Enter a world, run `/lookdev`, and switch to **Edit** at the top.
2. Click the import icon and pick a model or a workbench ZIP through the native OS file picker.
3. Wait for import to finish. **Files** on the left lists projects and loaded models; the right side enters **Tree**.
4. Adjust scale, materials and animation, then **Save**. Use **Apply** when the result needs to take effect on a running model.

File browsing uses the system picker (Windows dialog, macOS chooser, Linux desktop chooser) — no typing paths and no console required. Cancelling a selection keeps the current project.

## Viewport controls

| Input | Action |
| --- | --- |
| left-drag on empty space | orbit camera |
| right / middle button, or Shift+drag | pan |
| scroll | dolly in and out |
| `Shift+scroll` | adjust framing vertically |
| `F` | reframe the whole model |
| gizmo icon | switch move / rotate / scale |
| `Ctrl+Z` / `Ctrl+Y` | undo / redo |
| `Ctrl+S` | save |

The general **Edit** tab is a standalone preview viewport, not an overlay editor on the world. The animation clock is independent of the real entity: previewing an animation does not actually crouch or jump the player, and pausing the preview does not pause the server.

## Tabs

| Tab | Contents |
| --- | --- |
| **Files** | saved projects and currently loaded models |
| **Tree** | model root transform and node hierarchy |
| **Mats** | materials; meshes using the selected material are highlighted |
| **Slots** | generic attachment sockets |

Once a project enables extensions, extra tabs appear named **[mod name] panel**, such as RigWorks' Rig, Actions, Equipment and Behavior. They share the same inspector, preview viewport and undo history.

## Transforms

**Tree → Model transform** adjusts the whole asset: position is recorded in metres (roughly 1 metre per block), rotation is an XYZ Euler angle in degrees, and scale can be per-axis. **Target height (blocks)** computes a uniform scale from the bounding box.

Node TRS is an offset layered on the imported or animated local transform. **Visible** toggles the node and its children.

## Materials

Supported: base colour RGBA, metallic, roughness, HDR emission, alpha cutoff, transparency mode and a double-sided toggle.

| Mode | Behaviour |
| --- | --- |
| `OPAQUE` | opaque; base colour alpha is ignored |
| `SOURCE` | default for new imports; follows the source material's transparency grouping and texture alpha |
| `MASK` | clipped by the alpha cutoff |
| `BLEND` | blended translucency |

Texture slots accept `albedo`, `normal`, `specular`, `roughness`, `metallic`, `occlusion` and `emissive`. The previewer uses fixed lighting and simplified PBR; real shadows, environment reflections and glass effects have to be checked in the target world's shader path.

## Animation

Buttons along the bottom switch clips, toggle play / pause, and control loop and speed. The workbench samples skeletal animation on the CPU while vertex skinning runs in the GPU preview shader. Models without animation can be previewed and edited too.

## Sockets

**Slots → + New socket** creates an attachment socket. **Bone** takes a node name or structural path, then adjust the local offset with TRS or the gizmo. Sockets are data only — they do not attach items by themselves; a consumer has to read them.

## Save and export

| Action | Behaviour |
| --- | --- |
| **Save** | atomic write of the project |
| **Apply** | hands off to the local runtime or a mod extension; not an acknowledgement from the server |
| **Export** | packages a re-importable ZIP |
| **Revert saved** | returns to the last successfully saved document |

Export lands in `exports/<project-directory-name>.zip` under the project root, containing `manifest.json` with the byte size and SHA-256 of every file. Import rejects packages that are corrupt, incomplete, duplicated or escaping their root.

Workbench projects are not Minecraft resource packs; they do not generate `pack.mcmeta` or `model.json`.

## Project location

```text
config/assimploader/workbench/
  <model-name-hash-project-suffix>/
    project.workbench.json
    assets/
    extensions/
```

The JVM argument `-Dassimploader.workbenchDirectory=<directory>` overrides the default root.
