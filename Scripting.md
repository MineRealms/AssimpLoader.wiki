# 脚本

<p align="center"><a href="Scripting.en.md">English</a> · <a href="Scripting.md">中文</a></p>

KubeJS 是可选依赖。模型文件与骨架配置仍放在资源包或 `.instance.json` 侧车中，脚本只下发指令；片段、IK、Spring、Morph 与渲染都在 Java / GPU 运行时完成，没有逐骨骼或逐顶点的 JS 回调。

## 客户端

`Assimp` 只在 `client_scripts` 中可用。这一版 KubeJS 在模组加载线程加载顶层脚本，所以请在顶层注册回调，在 `ClientEvents.tick` 等客户端事件里操作模型。

```javascript
ClientEvents.tick(function (event) {
  if (!event.player) return
  var model = Assimp.instance(event.player.mainHandItem, 'highbone_probe')
  if (!model) return
  // 在状态变化或交互时下发指令，不要每 tick 无条件写入
})
```

`Assimp.instance(owner, model)` 接受客户端实体、方块实体或非空 ItemStack，返回该 owner 与模型共享的实际实例句柄。模型尚未由资源 / 渲染路径导入时返回 `null`。它不会给任意实体挂渲染器，也不会把普通物品变成自定义模型物品。

其他全局：`apiVersion()`、`models()`、`statistics()`、`release(owner)`。Java Map 用 `map.get('key')` 读取，数值比较前用 `Number(...)`。

### 句柄方法

| 方法 | 行为 |
| --- | --- |
| `isValid()`、`sameInstance(other)` | 判断句柄是否失效、比较是否为同一实例 |
| `model()`、`animations()`、`states()`、`currentState()` | 读取播放元数据 |
| `state(name)` | 请求侧车中的状态，未知名称返回 false |
| `play(clip, blendSeconds)` | 混合到片段，未知片段返回 false |
| `pause()`、`resume()`、`stop()`、`resetDynamics()` | 控制当前实例 |
| `layer(id, clip, weight, additive, mask)` | 设置层，mask 是节点到权重的 JS 对象 |
| `layerWeight(id, weight)`、`removeLayer(id)` | 调整或移除层 |
| `meshes()` | 网格列表，含名称、顶点、骨骼数与形态键名 |
| `morph(meshIndex, weights)`、`resetMorphs()` | 覆盖或清除 Morph |
| `performance(options)`、`performance()` | 合并或读取性能设置 |
| `effects(enabled)`、`groundPlacement(enabled)` | 开关实例特效与落地 |
| `target(modifierId, x, y, z)` | 修改已有 IK 或 LookAt 目标 |
| `bounds()`、`node(name)`、`attachment(name)` | 读取模型空间包围盒与位置 |
| `raycast(mode, ox, oy, oz, dx, dy, dz, distance)` | 模型空间命中信息，未命中返回 null |

射线模式为 `BOUNDS`、`BONE`、`OBB`、`MESH`。超过 100,000 顶点的三角查询会被脚本拒绝。查询使用权威模拟姿态；模型空间坐标需要调用方自己按渲染变换换算。

### 性能选项

`updateIntervalTicks`、`renderInterpolation`、`ik`、`springBones`、`particles`、`trails`、`maxParticleEmissions`、`maxTrailSamples`。客户端全局预算仍是上限，全局 PERFORMANCE 模式会忽略实例的插值开关。修改性能会重置动力学与特效历史，建议在切换预设或获取实例时设置，不要每 tick 写入。

句柄只持有弱引用。资源重载、切换世界、owner 移除或 `release` 都会使其失效，需要重新 `Assimp.instance`。跨线程调用会返回可读的错误信息。

## 服务端

`AssimpServer` 只在 `server_scripts` 中可用，不含任何客户端引用。当前目标是 `assimploader:deer_showcase` 实体：

```javascript
EntityEvents.spawned('assimploader:deer_showcase', function (event) {
  AssimpServer.state(event.entity, 'auto')
  AssimpServer.groundPlacement(event.entity, true)
  AssimpServer.effects(event.entity, true)
})
```

改动通过实体已有的同步数据与 NBT 下发，客户端经 Minecraft 正常实体同步收到。调用必须在服务端线程，且实体存活。`auto` 恢复由运动驱动的状态选择。

## 示例

可运行示例见仓库 `examples/kubejs/`，不会被自动安装进现有整合包。

- `client_scripts/assimp_held_morph.js` — 处理 owner 变化、资源重载与登出，只在蹲下状态变化时改 Morph
- `server_scripts/assimp_deer.js` — 服务端实体状态
