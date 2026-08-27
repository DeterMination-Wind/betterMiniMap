# betterMiniMap 文档

betterMiniMap 的分类文档。文档以中文为主，功能名与设置项保留英文本名（`mmplus-*`），便于与代码和设置界面对照。

## 从哪里开始

| 你是 | 从这里开始 |
| --- | --- |
| 玩家 | [项目主页](../README.md)（安装说明）与[术语表](glossary.md) |
| 想了解小地图叠加层怎么实现的人 | [架构总览](architecture.md) |
| 想改代码 | [开发指南](development.md) 与[架构总览](architecture.md) |
| 验证改动 | [测试指南](testing.md) |
| 准备发版 | [版本与发布](release.md) |
| 遇到不认识的词 | [术语表](glossary.md) |

## 文档地图

```text
docs/
|-- README.md        本页：文档导航
|-- architecture.md  架构总览：入口、生命周期、渲染管线、聚合算法、双形态
|-- development.md   开发指南：环境、构建命令、代码约定、调试建议
|-- release.md       版本与发布：版本号体系、产物链、CI、资产安全
|-- testing.md       测试指南：手测清单（按功能）
`-- glossary.md      术语表
```

## 相关文件

- [README.md](../README.md) / [README_EN.md](../README_EN.md)：项目主页（中/英）。
- [CHANGELOG.md](../CHANGELOG.md)：版本历史。
- [AGENTS.md](../AGENTS.md)：仓库维护约束（Java 8 兼容、bundle 文案、Neon 聚合契约）。
- `mod.json`：模组描述文件（入口、版本、`minGameVersion`）。

## 维护约定

- 设置项一律写内部键名（如 `mmplus-enabled`）并给出中文含义；文案以 `src/main/resources/bundles/` 下的 bundle 文件为源头。
- 架构文档描述"怎么实现"，必须与 `src/` 真实代码同步；改代码先核对文档。
- 本模组有"独立运行 / 并入 Neon"两种形态，涉及差异的行为必须写明是哪种形态下的表现。
