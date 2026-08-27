# 术语表

按主题归类的 betterMiniMap 术语。每条说明它在本模组语境下的准确含义。

## 项目形态

### 独立形态 / 聚合形态
本模组的两种运行方式。独立形态下模组自建 betterMiniMap 设置分类并启用 GitHub 更新检查；聚合形态（并入 Neon）下由 Neon 总设置页接管设置、更新检查停用。行为差异见[架构总览](architecture.md)。

### bekBundled
主类 `BetterMiniMapMod` 上的静态布尔标记，表示"当前运行在 Neon 聚合环境中"。聚合器在装载时把它置为 `true`；所有自建设置分类与更新检查代码都以 `if(!bekBundled)` 守卫。

### bekBuildSettings
主类提供的静态设置构建入口（接收 `SettingsMenuDialog.SettingsTable`），独立形态作为自建设置分类的内容回调，聚合形态被 Neon 直接调用，两种形态复用同一份设置布局。

## 小地图领域

### 叠加层（overlay）
内部类 `HudMinimapOverlay`：挂在原版 HUD 小地图 `Table` 上的透明 `Element`（元素名 `betterminimap-overlay`），每帧把世界坐标实体绘制到小地图区域上。`touchable` 已禁用，不拦截原有输入。

### 主开关（`mmplus-enabled`）
"小地图：启用叠加层"设置，整个模组的总闸，默认关闭。关闭时叠加层不绘制、可见缓存不更新。

### 视野矩形（viewRect）
以相机为中心、边长约 `16 格 × minimap zoom` 的世界坐标正方形，clamp 到地图边界。叠加层只绘制该范围内的实体，并与小地图实际显示区域做映射。

### 单位聚合（UnitCluster）
把间距小于阈值的同类型、同队伍单位合并成一个图标的机制。簇记录加权质心与方向向量和；图标随数量增大（`1 + 0.22×√(count−1)`，封顶 2.8 倍）。聚合在小地图像素距离上定义，随缩放换算成世界距离。

### 聚合间隔（`mmplus-unitClusterPx`）
聚合阈值，单位是小地图像素（2–80，默认 12）。同一阈值在小地图放大时对应更小的世界距离，因此缩放会改变聚合的松紧。

### 朝向旋转
单位图标按自身朝向旋转绘制（`rotation − 90°` 对齐图标坐标系）。聚合簇的朝向取成员方向向量的合成角，退化时用最后一个成员的朝向。

### 敌我过滤
"敌方单位 / 友方单位 / 敌方建筑 / 友方建筑"四个开关。敌我按队伍是否等于玩家队伍判断；友方簇/标记用灰色，敌方用队伍本色。

### 建筑底色遮罩（`mmplus-buildings-tint` / `mmplus-iconBgAlpha`）
建筑图标下铺设的一层队伍色/灰色底块（1.08 倍图标尺寸），用于在图标本身颜色接近时区分敌我；透明度独立可调，默认 35%。

### 过滤白名单
存于 `Core.settings` 的 JSON 列表（键 `mmplus-units` / `mmplus-blocks`）。单位默认全选，建筑默认为空（即建筑标记默认不显示）。渲染时以"内容 id → boolean"的数组缓存查询，避免热路径上的集合查找。

### `uiIcon`
Mindustry 内容对象自带的 UI 图标纹理。本模组的单位/建筑图标都直接取自它，不自带贴图资源。

## 构建与发布

### D8 / classes.dex
D8 是把 Java 字节码转成安卓 `classes.dex` 的工具；安卓端加载 Java 模组必须含 dex。本模组构建时对 d8 输入 jar 执行 `--min-api 14 --release --lib android.jar`，产物由 `jarMerged` 合入最终 jar。

### 合并产物（jarMerged / zipMerged）
同时含 classes、资源、`classes.dex` 与 `mod.json` 的桌面+安卓合一产物，是唯一可直接安装/发布的形态。`jar` / `jarDesktop` / `jarAndroid` 产物均不含 `mod.json`，只是中间产物。

### 更新检查（GithubUpdateCheck）
独立形态下每 6 小时向 GitHub Releases API 查询最新版本（失败回退 raw `mod.json`），按数字段比较版本号，支持忽略指定版本与弹窗/ toast 两种提示方式。聚合形态下整体停用。
