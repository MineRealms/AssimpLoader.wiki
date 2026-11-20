# 工作台扩展

<p align="center"><a href="Workbench-Extensions.en.md">English</a> · <a href="Workbench-Extensions.md">中文</a></p>

其他模组可以把自己的配置面板接入 AssimpLoader 的共享工作台，复用同一个预览视口、Inspector、撤销历史与保存 / 导出流程。

## 接入

实现 `WorkbenchExtensions.Extension`，在客户端初始化时调用 `WorkbenchExtensions.register(extension)`。

- `id()` 必须是稳定的 `[a-z0-9_.-]` 标识，最长 64 字符；重复注册不同实现会报错。
- `supports(context)` 决定当前项目是否启用该扩展，建议检查项目自己的 `extensions.<id>` 标记，而不是只检查有没有骨骼。

## 接口

| 接口 | 扩展的职责 |
| --- | --- |
| `canImport()`、`initialize(context)` | 提供显式导入类型；异步完成预处理，完成前不宣告导入成功 |
| `panels(context)` | 注册自己的面板，通过共享 Inspector 构建控件 |
| `ownsRootTransform()` 与根变换 getter / setter | 让 Tree、Gizmo 与预览编辑消费者的根变换，避免叠加两份根变换 |
| `prepareAsync(context)` | 在 Save / Apply / Export 取快照前异步读取、校验并捕获外部文件 |
| `prepare(context)` | 在客户端线程把派生结果写入统一文档，保持短小 |
| `saved(savedContext)` | 正式保存成功后处理已落盘的那份快照 |
| `handlesApplication()`、`apply(context)` | 接管自己的应用方式 |
| `packageFiles(context)` | 返回附加文件快照，交给公共 ZIP 导出 |
| `exportOptions(context)` | 声明导出对话框中的可勾选数据组 |
| `exportDocument(context, selected)` | 只改变输出文档，不改写当前草稿 |
| `packageFiles(context, selected)` | 按勾选组提供 ZIP 附加文件 |
| `context.choose(...)` | 请求工作台显示扩展选项对话框，异步返回选择 |

一个项目只应有一个根变换拥有者，公共界面选择首个可用的 `ownsRootTransform()`。`handlesApplication()` 只抑制通用来源级 Apply，公共界面仍会调用各可用扩展的 `apply`。扩展应在自己的命名空间内工作，不接管其他消费者的配置。

## 异步任务

面板操作通过 `Context.runTask` 进入忙碌状态并得到统一的错误提示：

```java
inspector.action("Reload sources", () ->
        context.runTask("Reloading sources", () -> reloadSourcesAsync(context)));
```

`runTask` 不会把方法体移到后台线程，磁盘读取与重预处理仍需扩展安排到自己的有界队列。修改 `context.session()`、刷新界面与操作渲染对象必须回到客户端线程。失败应让 Future 异常完成，不要把旧数据伪装成新快照。

## 实例覆盖与挂点

消费者渲染自己的角色或实体时，应使用稳定的实例拥有者，不能以共享 `AssimpScene` 代替：

```java
try (var scope = WorkbenchRuntime.instance(owner, scene, document, textureSource)) {
    var attachment = WorkbenchRuntime.socket(scene, poseSnapshot, "right_item");
    // 在这里渲染该 owner 的模型并消费 attachment
}
```

`owner` 是实例的独立状态对象，`document` 是已接受的实例覆盖，`textureSource` 是解析相对贴图的模型文件路径（不是贴图目录，传 `null` 沿用场景来源）。所有依赖该覆盖的模型、材质、姿态与挂点查询都要放在作用域内；实例卸载时调用 `WorkbenchRuntime.release(owner, scene)`。

`socket(...)` 返回叠加节点编辑后的模型空间挂点矩阵，没有该挂点或节点时返回 `null`。挂什么、如何提交渲染、根变换与世界变换都由消费者决定，并且只应用一次。

## ZIP 附加目录与内嵌贴图

导出整个作者目录时，需要同时提供以 `/` 结尾、值为 `new byte[0]` 的目录快照标记（例如 `extensions/example/behavior/`）。它会先排除项目磁盘里该目录的旧内容再加入本次文件，避免已删除的脚本重新进入 ZIP。标记不写入 ZIP，也不进入清单。

工作台把场景材质配置中的内嵌贴图名称正规化为 `*N`（N 为源模型纹理索引）。图片仍保留在原 FBX 等源文件中，不要把 `*0` 当文件路径，也不要让消费者把它错误地用于另一份模型。
