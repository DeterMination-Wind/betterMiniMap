# 架构总览

改 `src/` 下的任何代码前先读本文。它解释 betterMiniMap 的组织方式：功能如何被装载、小地图叠加层如何渲染、独立运行与并入 Neon 两种形态如何共存。

## 总体原则

- **只改呈现**：模组不修改单位/建筑的游戏逻辑，不写存档，所有工作都是在原版 HUD 小地图上叠一层本地绘制。
- **纯客户端**：不要求服务器安装，服务器视角不感知模组存在。
- **不拦输入**：叠加层元素 `touchable = Touchable.disabled`，小地图原有的点击/拖拽不受影响。
- **主开关默认关**：`mmplus-enabled`（小地图：启用叠加层）默认 `false`。

## 入口与生命周期

入口类是 `betterminimap.BetterMiniMapMod`（`mod.json` 的 `main`，`hidden: true`、`java: true`、`minGameVersion: 154`）。它很薄，真正的功能都在 `betterminimap.features.BetterMiniMapFeature`（全静态结构）：

1. **init()**：`BetterMiniMapMod.init()` 调用 `BetterMiniMapFeature.init()`。后者做一次性初始化：移除 HUD 中可能残留的旧叠加层元素，然后挂三个事件：
   - `ClientLoadEvent`：`ensureDefaultFilterLists()`（首次运行时把全部单位类型写入单位过滤列表，建筑列表留空）、`refreshSettings()`、重建单位/建筑过滤缓存、`ensureOverlayAttached()`。
   - `WorldLoadEvent`：清空可见单位/建筑/聚合缓存，递增 `visibleRevision`，使聚合缓存失效。
   - `Trigger.update`：节流轮询（`arc.util.Interval`，5 个槽位）——每 0.5s 重新读一次设置，每 1.0s 检查一次叠加层是否还挂在原版小地图上。
2. **设置分类注册**（仅独立形态）：`ClientLoadEvent` 中以 `settingsAdded` 防重复后，`ui.settings.addCategory("@settings.betterminimap", Icon.map, BetterMiniMapMod::bekBuildSettings)` 注册独立设置页；`bekBundled` 为 `true` 时跳过。
3. **更新检查**（仅独立形态）：`GithubUpdateCheck.applyDefaults()` + `checkOnce()`，同样包在 `!bekBundled` 守卫里。

## 渲染核心：HudMinimapOverlay

叠加层是一个内部类 `BetterMiniMapFeature.HudMinimapOverlay extends Element`：

- **挂载**：`ensureOverlayAttached()` 找到 `ui.hudGroup` 中名为 `minimap` 的原版小地图 `Table`（前提：原版"显示小地图"设置开启、且该 Table 有子元素），把叠加层作为其子元素加入，`name = "betterminimap-overlay"`，每帧 `act()` 里跟随第一个子元素的边界。
- **绘制守卫**（`draw()` 开头逐一检查，任一不满足直接返回）：主开关开启、HUD 可见、完整小地图对话框（minimapFragment）**未**打开——打开时叠加层有意隐藏、原版 minimap region 存在、处于对局中且世界未在生成、相机存在。
- **坐标换算**：`computeViewRect()` 以相机位置为中心取 `16 格 × minimap zoom` 的正方形（clamp 到地图边界），得到世界坐标系的视野矩形；叠加层宽度/视野宽度得到 `minimapScale`（像素/世界单位），其倒数 `invScale` 用于把图标尺寸换算回世界单位；再用 `arc.math.Mat` 组合平移/缩放矩阵把绘制坐标系切到世界坐标，画完恢复。
- **节流**：可见实体缓存每 0.25s 重建一次（`rebuildVisibleCache`），不是每帧遍历 `Groups`。

## 数据流与聚合算法

```text
Groups.unit / Groups.build
   │  过滤：类型/方块白名单（按 id 的 boolean 缓存）、敌我开关、viewRect 裁剪
   ▼
visibleUnits / visibleBuildings   （Seq 缓存，附 visibleRevision 修订号）
   │  单位：buildUnitClusters() —— 仅当修订号或聚合世界距离变化时重算
   ▼
visibleUnitClusters → drawUnitCluster()     visibleBuildings → 直接绘制
```

**单位聚合**（内部类 `UnitCluster`）：

- 同类型、同队伍的单位，落点间距 ≤ `unitClusterPx / minimapScale`（把像素阈值换算成世界距离）即合并进最近的簇。
- 簇记录数量的加权质心、旋转方向向量之和（长度近零时退回最后一路径向的 `rotation`）。
- 图标尺寸 `unitSizePx × invScale × sizeMul`，其中 `sizeMul = clamp(1 + 0.22×√(count−1), 1, 2.8)`——数量越多图标越大，封顶约 2.8 倍。
- 颜色：友方簇灰色，敌方簇用队伍色；图标下画半透明底圆，外圈画黑色细描边圆。

**建筑标记**：

- 直接画 `block.uiIcon`，尺寸 = `max(tilesize, block.size × tilesize) × buildingScale`，坐标对齐半格（`tilesize / 2`）。
- `mmplus-buildings-tint` 开启时，图标下先铺 1.08 倍的队伍色/灰色底块（透明度 `mmplus-iconBgAlpha`）。
- **默认不显示任何建筑**：建筑过滤列表默认为空，需在"小地图：选择建筑…"里勾选后才出现（单位列表则默认全选）。

## 过滤系统

- 白名单以 JSON 序列化存进 `Core.settings`（键 `mmplus-units` / `mmplus-blocks`），由 `mmplus-filter-init` 保证只初始化一次默认值。
- 白名单变化时重建 `unitEnabledById` / `blockEnabledById`（按内容 id 的 `boolean[]`），渲染热路径只查数组。
- 两个选择对话框（单位/建筑）支持按本地化名或内部名模糊搜索，以及全选 / 清空 / 反选。

## 设置系统

- 所有设置键统一 `mmplus-` 前缀，经 `SettingsTable.checkPref / sliderPref` 注册；`BetterMiniMapFeature.refreshSettings()` 每 0.5s 把 `Core.settings` 的值同步进静态字段，改设置无需重载。
- 单位图标尺寸新键 `mmplus-unitScale`（百分比），旧键 `mmplus-unitSize`（像素）保留为回退：存在新键时忽略旧键。
- 用户可见文案全部来自 `src/main/resources/bundles/` 下的 `bundle.properties` / `bundle_zh_CN.properties` / `bundle_zh_TW.properties`，不硬编码。

## 双形态：独立运行 / 并入 Neon

主类提供 Neon 聚合契约成员（钩子由本仓库自带，Neon 的 `tools/submods.json` 对本仓库 `injectBekHooks: false`）：

```java
public static boolean bekBundled = false;
public static void bekBuildSettings(SettingsMenuDialog.SettingsTable table)
```

| 行为 | 独立运行（`bekBundled = false`） | 并入 Neon（聚合器置 `true`） |
| --- | --- | --- |
| 设置入口 | 自建 `ui.settings.addCategory(...)`（betterMiniMap 分类） | 由 Neon 总设置页调用 `bekBuildSettings(...)` 汇入分组 |
| 更新检查 | `GithubUpdateCheck` 启用，设置页多两个更新开关 | 完全停用（守卫在 `!bekBundled`） |
| 设置键 | 同一套 `mmplus-*` 键，两种形态共享存档值 |

Neon 侧对应关系（供交叉排查）：模块 id 为 `bmm`，`BekToolsMod` 直接 `new BetterMiniMapMod()` 并经 `markBundled` 置 `bekBundled = true`，设置分组走 `BetterMiniMapMod::bekBuildSettings`，Overlay 管理器条目监视 `mmplus-enabled` 作为开关状态。

## 更新检查（独立形态）

`GithubUpdateCheck`：距上次检查 6 小时以上时请求 `api.github.com` 的 `releases/latest`，失败或解析不出 tag 时回退到 `raw.githubusercontent.com` 上 main 分支的 `mod.json`；版本号按数字段比较；可"忽略此版本"；默认弹窗（Open Releases / Ignore），也可改为仅 toast。仅原版（非 headless）客户端生效。

## 目录速查

```text
src/main/java/betterminimap/
|-- BetterMiniMapMod.java          入口：init、设置分类注册、bekBundled 双形态守卫
|-- GithubUpdateCheck.java         独立形态的 GitHub 更新检查
`-- features/
    `-- BetterMiniMapFeature.java  核心：叠加层挂载、过滤、聚合、绘制、设置页
        （内部类 HudMinimapOverlay / UnitCluster）
src/main/resources/bundles/        bundle*.properties 用户可见文案
```

## 设计约束（务必保持）

- 不引入新的编译期依赖；对 Mindustry/Arc 仅 `compileOnly`（见 [development.md](development.md)）。
- 渲染热路径的节流（0.25s 可见缓存、聚合缓存按修订号复用）是有意的性能设计，不要改回每帧重算。
- 保持 Java 8 字节码兼容（安卓端加载的前提）。
- 双形态守卫不得移除：聚合态下绝不能出现自建设置分类或更新检查。
