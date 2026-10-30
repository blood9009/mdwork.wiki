# MDWork Wiki

MDWork 是一款面向技术写作和架构文档的 Markdown 编辑器，提供桌面版与 VS Code 预览扩展。本 Wiki 汇总安装方法、完整用户手册、图表语法教程和可直接复制的示例。

## 快速导航

- [中文用户手册](User-Guide-zh-CN)：安装、编辑、多标签、分栏、大文件、图片、PDF 导出和快捷键。
- [English User Guide](User-Guide-en-US): setup, editing, workspace layout, resources, PDF export, and shortcuts.
- [Mermaid 图表教程](Mermaid-Guide-zh-CN)：Mermaid 全量内置图型、思维导图方向、指令简化和静态安全规则。
- [Mermaid 示例库](Mermaid-Gallery)：48 个经过真实浏览器 SVG/PDF 渲染验证的案例。
- [固定分层架构图](Layers-Architecture)：`layers` 自定义语法、分组、跨列与双向关系。

## 下载 MDWork 1.0.0.2

所有二进制附件统一位于 [GitHub Release 1.0.0.2](https://github.com/blood9009/MDWork/releases/tag/1.0.0.2)。

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| macOS Universal | [DMG](https://github.com/blood9009/MDWork/releases/download/1.0.0.2/MDWork-1.0.0.2-macos-universal.dmg) | Apple Silicon 与 Intel |
| macOS arm64 | [DMG](https://github.com/blood9009/MDWork/releases/download/1.0.0.2/MDWork-1.0.0.2-macos-arm64.dmg) | 仅 Apple Silicon |
| Windows x64 | [便携 ZIP](https://github.com/blood9009/MDWork/releases/download/1.0.0.2/MDWork-1.0.0.2-win.zip) | 解压后运行 `MDWork.exe` |
| VS Code | [VSIX](https://github.com/blood9009/MDWork/releases/download/1.0.0.2/MDWork-vscode-1.0.0.2.vsix) | 使用“从 VSIX 安装” |
| 全部平台 | [SHA-256 校验文件](https://github.com/blood9009/MDWork/releases/download/1.0.0.2/SHA256SUMS.txt) | 安装前核对附件 |

macOS 应用使用 Apple Development 身份签名，但未经过 Apple 公证；Windows 包未配置代码签名。请只使用 Release 页面附件，并在安装前核对 SHA-256。

## 推荐阅读顺序

1. 按[中文用户手册](User-Guide-zh-CN)完成安装并打开一个 Markdown 文件。
2. 在 [Mermaid 图表教程](Mermaid-Guide-zh-CN)中选择所需图型，复制最小示例到 MDWork。
3. 需要现成案例时打开 [Mermaid 示例库](Mermaid-Gallery)。
4. 需要固定列和跨列关系时阅读[固定分层架构图](Layers-Architecture)。

> `layers`、`mindmap LR` 和 `mindmap TD` 是 MDWork 的受控扩展语法，应在 MDWork 桌面版或 VS Code 扩展中渲染。GitHub Wiki 原生预览可能只显示这些自定义代码块的源码。

## 安全边界

MDWork 只生成静态安全预览：Mermaid 使用严格模式并禁用 JavaScript 回调、点击交互和 HTML 标签，SVG 还会经过独立清理。教程中的图表用于文档展示，不提供交互脚本执行能力。
