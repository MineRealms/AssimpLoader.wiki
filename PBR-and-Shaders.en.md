# PBR and Shaders

<p align="center"><a href="PBR-and-Shaders.md">中文</a> · <a href="PBR-and-Shaders.en.md">English</a></p>

## Material workflows

| Input | What is read |
| --- | --- |
| Blender FBX | base colour, tangent-space normals, roughness, metallic and supported numeric parameters |
| glTF / GLB | metallic-roughness workflow, G/B channels, normal scale, AO strength, emissive factor |
| Pre-packed LabPBR | looks for `_n` / `_s` next to the base colour's original filename; each channel takes priority over automatic conversion |
| Plain OBJ / Phong FBX | base colour and explicit normals; Phong specular is not interpreted as LabPBR |

Base colour stays visible without Oculus installed — players are not required to install Oculus just to load a model.

## Blender FBX auto-conversion

Automatic roughness / metallic conversion depends on Assimp scene metadata: `SourceAsset_Format` contains `fbx` and `SourceAsset_Generator` contains `blender`. Renaming the file extension or hand-writing JSON does not enable it.

- base colour in sRGB; roughness / metallic / normal in Non-Color
- the normal map is wired through a Normal Map node, input OpenGL Y+
- export with `Path Mode: Copy`, and enable `Embed Textures` for single-file delivery

## Pre-packed LabPBR

`_n` / `_s` skip auto-conversion, so they must already be packed as LabPBR. Do not rename an ordinary OpenGL normal map to `_n`.

| Image | LabPBR 1.3 channels |
| --- | --- |
| `body.png` | RGB base colour, A alpha |
| `body_n.png` | RG normal XY (DirectX Y-), B AO, A height |
| `body_s.png` | R perceived smoothness, G F0 / metallic code, B porosity / SSS, A emission |

`_s` is not an ordinary greyscale specular map. Auto-conversion turns roughness into `1 - roughness`, and `_s.A = 255` is the "no emission" sentinel.

## Texture limits

- 4096 per side maximum, 16M pixels total
- images in the same material should share dimensions and aspect ratio
- only UV0 is used; other UV sets never take part in sampling
- vertex colours cannot replace a base colour texture

## Shader settings

PBR results need a shader pack that supports the LabPBR material mode. With Complementary Unbound, for example, select the matching mode in the shader options (such as `RP_MODE=3`); `RP_MODE=1` is the pack's built-in material and proves nothing about whether your asset's own PBR textures are being sampled.

![PBR portal](https://raw.githubusercontent.com/MineRealms/AssimpLoader/multiversion/docs/images/pbr/portal-on-20261113.png)

## Known limits

- glass is represented as alpha blending plus PBR highlights; Transmission, IOR, thickness and true refraction are not imported
- auto-conversion approximates coloured / HDR emission as a scalar modulating base colour
- anisotropy, clearcoat, sheen and porosity-driven geometry displacement are not converted
- a default height is used when no height input exists

Overlapping transparent surfaces are still subject to transparency sorting; thin materials deserve a check of double-sided and back-face settings.

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| base colour but no normal relief | Normal Map node wired, UV0, texture embedded, ordinary normal wrongly named `_n` |
| metal looks like plastic, roughness has no effect | recognisable Blender FBX / GLB, material wiring, shader set to LabPBR mode |
| normal bumps inverted | input OpenGL Y+, double green-channel flip, pre-packed already Y- |
| glass opaque or missing | FBX material alpha, below shader cutoff, back faces and overlapping transparent faces |
| fine in Blender but black/purple in game | actual image files, relative paths and embedded data; check `logs/latest.log` |
