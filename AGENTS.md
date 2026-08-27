# AGENTS.md - betterMiniMap 模组说明

## 文件结构（当前仓库）
```text
betterMiniMap/
|-- .github/
|   \-- workflows/
|       \-- release.yml
|-- src/
|   \-- main/
|       |-- java/
|       |   \-- betterminimap/
|       |       |-- BetterMiniMapMod.java
|       |       |-- GithubUpdateCheck.java
|       |       \-- features/
|       |           \-- BetterMiniMapFeature.java
|       \-- resources/
|           \-- bundles/
|-- .gitignore
|-- AGENTS.md
|-- build.gradle
|-- CHANGELOG.md
|-- dist/
|-- gradle/
|-- gradlew
|-- gradlew.bat
|-- LICENSE
|-- mod.json
|-- README.md
|-- README_EN.md
\-- settings.gradle
```

## 维护约束
- 保持 Java 8 兼容（如本项目包含 Java 源码）。
- 变更优先聚焦性能与可读性，不做无关重构。
- 用户可见文案优先走 bundle/资源文件，不硬编码。

命令操作请使用 PowerShell 7（`pwsh`）。

## 文档索引
- `docs/README.md`：文档导航（读者入口表、文档地图）。
- `docs/architecture.md`：架构总览（入口与生命周期、HudMinimapOverlay 渲染管线、单位聚合、双形态）。
- `docs/development.md`：开发指南（环境、gradle 命令、代码约定、调试建议）。
- `docs/release.md`：版本与发布（版本号两处来源、产物链、CI、Release 资产安全）。
- `docs/testing.md`：测试指南（无自动化测试，按功能手测清单）。
- `docs/glossary.md`：术语表。
改 `src/` 代码前先读 `docs/architecture.md`；文档与实现不同步时，先核对代码再更新文档。

## 与 Neon 聚合的关系
- 本仓库是 Neon 聚合模组的子模组（Neon 侧模块 id `bmm`）。主类已自带聚合钩子：`public static boolean bekBundled` 与 `public void bekBuildSettings(SettingsTable)`；Neon 的 `tools/submods.json` 对本仓库 `injectBekHooks: false`，即同步时直接拷贝源码、不注入钩子——修改 `BetterMiniMapMod.java` 时不得破坏这两个契约成员。
- `bekBundled == true`（Neon 聚合态）时：不得调用 `ui.settings.addCategory(...)`（设置由 Neon 总设置页经 `bekBuildSettings` 接管），不得运行 `GithubUpdateCheck`，设置页中不出现两个更新检查开关。
- 独立形态行为（自建设置分类、更新检查）必须始终保留，两种形态都要能正常工作。

## 验证与提交
- 提交前至少跑 `.\gradlew.bat clean deploy` 确认可构建；无自动化测试，行为改动按 `docs/testing.md` 的手测清单验证。
- 版本号改动需同步 `mod.json` 与 `build.gradle` 两处（当前无自动同步，详见 `docs/release.md`）。
- 提交信息沿用现有风格：`betterMiniMap: ...` 或常规前缀（`docs:`、`build:`、`perf:` 等）。
- 只 `git add` 本次任务相关文件，禁止 `git add -A` / `git add .`。
