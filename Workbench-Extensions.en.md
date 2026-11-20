# Workbench Extensions

<p align="center"><a href="Workbench-Extensions.md">中文</a> · <a href="Workbench-Extensions.en.md">English</a></p>

Other mods can plug their own configuration panels into AssimpLoader's shared workbench, reusing the same preview viewport, inspector, undo history and save / export flow.

## Registration

Implement `WorkbenchExtensions.Extension` and call `WorkbenchExtensions.register(extension)` during client initialisation.

- `id()` must be a stable `[a-z0-9_.-]` identifier, at most 64 characters; registering a second implementation with the same id is an error.
- `supports(context)` decides whether the extension is active for the current project. Check the project's own `extensions.<id>` marker rather than merely whether bones are present.

## Interface

| Interface | Responsibility |
| --- | --- |
| `canImport()`, `initialize(context)` | offer an explicit import type; finish preprocessing asynchronously and do not report success before it completes |
| `panels(context)` | register your own panels, building controls through the shared inspector |
| `ownsRootTransform()` and the root transform getter / setter | let Tree, the gizmo and preview-edit consumers share one root transform instead of stacking two |
| `prepareAsync(context)` | read, validate and capture external files asynchronously before Save / Apply / Export takes a snapshot |
| `prepare(context)` | write derived results into the unified document on the client thread; keep it short |
| `saved(savedContext)` | handle the snapshot that was actually written after a successful save |
| `handlesApplication()`, `apply(context)` | take over your own application method |
| `packageFiles(context)` | return additional file snapshots for the shared ZIP export |
| `exportOptions(context)` | declare the selectable data groups in the export dialog |
| `exportDocument(context, selected)` | change only the output document, never the current draft |
| `packageFiles(context, selected)` | provide ZIP additional files for the selected groups |
| `context.choose(...)` | ask the workbench to show the extension's option dialog and return the choice asynchronously |

Only one extension should own the root transform; the shared UI picks the first available `ownsRootTransform()`. `handlesApplication()` only suppresses the generic source-level Apply — the shared UI still calls `apply` on every available extension. Extensions should operate inside their own namespace and not take over another consumer's configuration.

## Async work

Panel actions enter the busy state through `Context.runTask` and get consistent error reporting:

```java
inspector.action("Reload sources", () ->
        context.runTask("Reloading sources", () -> reloadSourcesAsync(context)));
```

`runTask` does not move the method body to a background thread — disk reads and re-preprocessing still have to be scheduled onto your own bounded queue. Mutating `context.session()`, refreshing the UI and touching render objects must happen back on the client thread. Failures should complete the Future exceptionally; do not pass stale data off as a fresh snapshot.

## Instance overrides and sockets

When a consumer renders its own character or entity, it should use a stable instance owner rather than substituting a shared `AssimpScene`:

```java
try (var scope = WorkbenchRuntime.instance(owner, scene, document, textureSource)) {
    var attachment = WorkbenchRuntime.socket(scene, poseSnapshot, "right_item");
    // render this owner's model here and consume the attachment
}
```

`owner` is the instance's independent state object, `document` is the accepted instance override, and `textureSource` is the model file path used to resolve relative textures (not a texture directory; pass `null` to keep the scene's own source). Everything that depends on the override — model, materials, pose, socket queries — must stay inside the scope; call `WorkbenchRuntime.release(owner, scene)` when the instance unloads.

`socket(...)` returns the model-space attachment matrix with node edits applied, or `null` when the socket or node does not exist. What to attach, how to submit rendering, and the root and world transforms are the consumer's decision, and each is applied exactly once.

## ZIP directory entries and embedded textures

When exporting a whole author directory, also provide directory snapshot markers — entries ending in `/` with a `new byte[0]` value, such as `extensions/example/behavior/`. They first exclude the old contents of that directory on project disk and then add this run's files, so deleted scripts cannot re-enter the ZIP. Markers are not written into the ZIP and do not appear in the manifest.

The workbench normalises embedded texture names in scene material configuration to `*N` (N is the source model's texture index). The images remain inside the original FBX and similar source files; do not treat `*0` as a file path, and do not let a consumer apply it to a different model.
