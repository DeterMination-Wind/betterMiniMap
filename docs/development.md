# 开发指南

环境、日常构建命令、代码约定与调试建议。仓库级硬性约束在根目录 [AGENTS.md](../AGENTS.md)，两者冲突时以 AGENTS.md 为准。实现细节见[架构总览](architecture.md)。

## 环境

- **JDK**：产物字节码目标是 Java 8（`build.gradle` 中 `sourceCompatibility = 1.8`，JDK 9+ 时 `options.release.set(8)`）。CI 用 Temurin 17 运行 Gradle，本地建议同样使用 JDK 17 及以上，但写的代码必须保持 Java 8 语法兼容。
- **安卓 dex 需要 D8**：按以下顺序自动探测——`D8_PATH` 环境变量 → `ANDROID_SDK_ROOT` / `ANDROID_HOME` 下的 `build-tools`（取版本号最新的目录）→ 工作区根的 `commandlinetools-win-*` 目录（仅 Windows）。都没有时 `dexAndroid` 会直接失败。
- **依赖**：编译期仅 `compileOnly "com.github.Anuken.MindustryJitpack:core:<mindustryVersion>"`（默认 `v154.2`，可用 `-PmindustryVersion=...` 覆盖）；`resolutionStrategy` 会把 Mindustry 传递引用的 Arc 版本统一到同一 JitPack tag。编译依赖不进产物，运行时全部使用游戏自带的 Mindustry/Arc。
- Windows 下命令请用 PowerShell 7（`pwsh`）。

## 常用命令

```powershell
# 完整合并产物（桌面+安卓，含 classes.dex 与 mod.json），日常验证首选
.\gradlew.bat clean deploy

# 只编译检查
.\gradlew.bat compileJava

# 中间产物（不含 mod.json，不能直接装游戏，仅供分发备用）
.\gradlew.bat jar          # build/libs/betterMiniMap.zip
.\gradlew.bat jarDesktop   # build/libs/betterMiniMap.jar
.\gradlew.bat jarAndroid   # betterMiniMap-android.jar（资源 + classes.dex）

# 只出安卓 dex
.\gradlew.bat dexAndroid
```

`deploy` = `jarMerged` + `zipMerged`，任务链与产物去向见 [release.md](release.md)。

## 代码风格要点

- **入口薄、功能厚**：`BetterMiniMapMod` 只做生命周期接线；全部功能逻辑集中在 `BetterMiniMapFeature` 的静态字段/方法里，新增能力优先放在该类（或其内部类），不另起平行体系。
- **设置键前缀**：所有 `Core.settings` 键统一 `mmplus-` 前缀；新增设置用 `checkPref` / `sliderPref` 注册进 `buildSettings(...)`，并在 `refreshSettings()` 里同步到静态字段。
- **文案走 bundle**：用户可见字符串写入 `bundle.properties`、`bundle_zh_CN.properties`、`bundle_zh_TW.properties` 三份（保持同步），不硬编码。
- **双形态守卫**：`ui.settings.addCategory(...)` 与 `GithubUpdateCheck` 相关代码必须包在 `if(!bekBundled)` 中；`buildSettings` 里的更新检查开关同样守卫。不要破坏 `bekBundled` / `bekBuildSettings` 契约成员（见[架构总览](architecture.md)双形态一节）。
- **性能节流不可回退**：可见缓存 0.25s 重建、聚合缓存按 `visibleRevision` + 聚合距离复用、设置 0.5s 轮询——这些是刻意设计，改动前先想清楚热路径成本。

## 调试建议

- 叠加层不出现时按序排查：主开关 `mmplus-enabled` 是否开启 → 原版"显示小地图"HUD 设置是否开启 → 是否处于对局且世界生成完毕 →（完整小地图对话框打开时叠加层有意隐藏，不是 bug）。
- 建筑图标不显示通常是预期行为：建筑过滤列表默认为空，先在"小地图：选择建筑…"勾选。
- 渲染错位/比例异常时重点检查 `computeViewRect()` 与 `HudMinimapOverlay.draw()` 里的矩阵组合顺序（平移→缩放→再平移）。
- 先在独立形态冒烟（设置 → betterMiniMap 分类），再放进 Neon 验证聚合路径：设置出现在 Neon 总设置页、无独立分类、无更新检查项。
- 更新检查不工作：确认非 headless；它每 6 小时才查一次，测试时可清掉 `mmplus-updatecheck-lastAt`；GitHub 请求失败会静默回退到 raw `mod.json`，再失败则无感。

## 测试

本仓库没有自动化测试，验证以手测为主，清单见[测试指南](testing.md)。发版前至少跑一次 `.\gradlew.bat clean deploy` 确认可构建。
