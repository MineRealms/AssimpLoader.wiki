# Getting Started

<p align="center"><a href="Getting-Started.md">中文</a> · <a href="Getting-Started.en.md">English</a></p>

## Requirements

| Loader | Minecraft | Java |
| --- | --- | --- |
| Forge 47.x | 1.20.1 | 17 |
| NeoForge 21.1.x | 1.21.1 | 21 |

## Installing

The release artifact is a fat JAR containing the Assimp bindings and native libraries for six platforms:

```text
versions/1.20.1-forge/build/libs/assimploader-1.20.1-1.0.0-forge.jar
versions/1.21.1-neoforge/build/libs/assimploader-1.21.1-1.0.0-neoforge.jar
```

A thin JAR is not a substitute — it ships no native libraries.

## Building

```powershell
.\gradlew.bat buildAndCollect --console=plain
```

Release packages from both nodes are collected into `build/distributions`.

## Opening the workbench in-world

Press `L` after entering a world, or run `/lookdev`. The first row of tabs selects a mod section; AssimpLoader provides **Models**, **Edit** and **Debug**.

In **Edit**, click the import icon and pick an FBX / GLB or a workbench ZIP through the native OS file picker. Once import finishes, switch to **Tree** to adjust scale, materials and animation, then **Save** to keep the project openable later.

The workbench edits configuration and project files. It never rewrites meshes, UVs, skin weights or keyframes in the source FBX. See [In-game Workbench](Workbench.en.md).

## Wiring up a first model

Drop the model into a resource pack or the configured external directory, then reference it with a geometry JSON:

```json
{
  "loader": "assimploader:assimp",
  "model": "your_namespace:models/block/your_model.glb",
  "mode": "dynamic"
}
```

Use `"mode": "static"` for fixed display pieces; use `"dynamic"` for parts that need independent rotation or animation. The geometry JSON still has to be referenced by a blockstate or item model — copying an FBX in registers no block by itself.

## Reloading and shaders

`F3+T` reloads models, textures and configuration from resource packs; `/assimploader reload` reloads external override directories. Java code changes need a client restart.

PBR results need a shader pack that supports the LabPBR material mode — see [PBR and Shaders](PBR-and-Shaders.en.md).

## Next steps

- Player character models: [RigWorks](https://github.com/MineRealms/RigWorks)
- Art delivery details: [Asset Pipeline](Asset-Pipeline.en.md)
- Scripted animation: [Scripting](Scripting.en.md)
