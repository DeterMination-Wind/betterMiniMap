# 版本与发布

betterMiniMap 的版本号体系、构建产物链和 CI 的分工。原则：**版本号与构建都在本地/CI 构建中完成，CI 只在 tag 推送后把构建好的 `dist/` 产物发成 GitHub Release**。

## 版本号体系

| 位置 | 当前值 | 用途 |
| --- | --- | --- |
| `mod.json` 的 `version` | `1.1.3` | 游戏内模组版本；`GithubUpdateCheck` 从 `meta.version` 读取并与 GitHub 最新版比较 |
| `build.gradle` 的 `version` | `1.1.2` | 仅决定复制到 `../构建/betterMiniMap/` 的产物文件名（`betterMiniMap-<version>.jar` 等） |
| git tag | `v1.0.0` … `v1.1.3` | 触发 CI 发版，格式固定 `vX.Y.Z` |

- 两处版本号**没有自动同步机制**，目前也不一致（1.1.3 vs 1.1.2）；发版时需手动把 `mod.json` 与 `build.gradle` 改成一致的新版本，再打 `v<版本>` tag。
- 更新检查比较的是 tag / `mod.json` 中数字段归一化后的结果（`v1.1.3` → `1.1.3` → `[1,1,3]`），历史 tag 兼容。

## 构建产物链

`deploy` = `jarMerged` + `zipMerged`，背后的任务链：

```text
classes ──► d8InputJar ──► dexAndroid ──► jarMerged ──► zipMerged ──► dist/ + ../构建/betterMiniMap/
             (classes+资源,  (d8 --min-api 14  (classes+资源+      (同内容 zip)
              无副作用)       --release --lib   classes.dex+
                              android.jar)      mod.json)
```

| 任务 | 产物 | 可安装性 |
| --- | --- | --- |
| `jar` | `build/libs/betterMiniMap.zip` → 复制为 `../构建/betterMiniMap/betterMiniMap-<version>.zip` | 中间产物，**不含 `mod.json`**，不能直接安装 |
| `jarDesktop` | `betterMiniMap.jar` → `../构建/betterMiniMap/betterMiniMap-<version>.jar` | 同上，桌面中间产物 |
| `d8InputJar` / `dexAndroid` | `build/d8-input/`、`build/d8/classes.dex` | 构建中间步骤；D8 探测顺序见 [development.md](development.md) |
| `jarAndroid` | `betterMiniMap-android.jar` → `../构建/betterMiniMap/betterMiniMap-<version>-android.jar` | 资源 + `classes.dex`，**不含 `mod.json`**，中间产物 |
| `jarMerged` | `build/libs/betterMiniMap.jar` → 复制到 `dist/betterMiniMap.jar` 与 `../构建/betterMiniMap/betterMiniMap-<version>.jar` | **唯一可安装 jar**：classes + 资源 + `classes.dex` + `mod.json`（仓库存在 `mod.hjson` 时会一并打包，当前没有） |
| `zipMerged` | 同内容 zip → `dist/betterMiniMap.zip` 与 `../构建/betterMiniMap/betterMiniMap-<version>.zip` | **唯一可安装 zip** |

产物复制约定：

- `dist/` 下文件**不带版本号**（CI 直接取 `dist/*.jar`、`dist/*.zip` 上传 Release）。
- `../构建/betterMiniMap/` 下文件**带 `build.gradle` 版本号**，作为本地工作区的版本留档。

## 发布前本地必做步骤

1. 同步版本号：`mod.json` 与 `build.gradle` 改成一致的新版本。
2. 本地完整构建：`.\gradlew.bat clean deploy`（需要 D8 可用，环境要求见 [development.md](development.md)）。
3. 按手测清单（[testing.md](testing.md)）验证 `dist/betterMiniMap.jar`。
4. 提交版本号改动后打 tag：`v<版本>`（如 `v1.1.4`）并推送。

## CI（`.github/workflows/release.yml`）

触发：推送 `v*` tag 或手动 dispatch。流程：

1. ubuntu + Temurin 17 + Gradle + Android SDK（`build-tools;34.0.0`、`platforms;android-34`）。
2. `rm -rf dist` 后执行 `clean --no-daemon deploy`，重新生成干净的 `dist/`。
3. 仅 tag 触发时，用 `softprops/action-gh-release` 上传 `dist/*.jar` 与 `dist/*.zip` 并自动生成 release notes。

## Release 资产安全规则

Mindustry 游戏内安装器会取 Release API 返回的**第一个 `.jar`**，且不按操作系统挑资产。因此：

- 一个 Release 必须有且只有一个 `.jar` 资产，即 `dist/` 里的合并包 `betterMiniMap.jar`（含 `mod.json` + 桌面主类 + `classes.dex`）。
- 严禁把 `jarDesktop` 的 `betterMiniMap.jar`、`jarAndroid` 的 `betterMiniMap-*-android.jar` 等**不含 `mod.json` 或仅单平台**的中间产物传上 Release。
- 发布后用 API 复查：
  ```bash
  gh release view <tag> --json assets
  ```
  发现多余 `.jar` 立即删除。
