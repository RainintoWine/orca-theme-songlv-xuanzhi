# 宋律 · 宣纸（浅色）for ORCA

把 DSH 主题 [RainintoWine/dsh-theme-xuanzhi](https://github.com/RainintoWine/dsh-theme-xuanzhi)
的**浅色配方**移植为 ORCA 原生主题插件：只使用 ORCA 的公开主题 token、`tokenColors` 与
原生 Appearance 设置，不注入 CSS、不改 ORCA 安装文件、不改终端主题。

## 已移植

- 宣纸暖白表面：`#F7F5EF` / `#FFFEFB` / `#F0EDE4` / `#E7E3D8`
- 玄墨文字：`#26221C`，松烟次级文字：`#5C554A`
- 汝窑天青功能色：`#3A7284`；朱砂错误色：`#B23A2E`；赭石强调：`#8A4B33`
- 侧栏、工作区侧栏、标签、弹层、聊天、行内代码、代码块、diff、git 装饰等 ORCA 公开 token
- 编辑器语法色与 Markdown 作用域（`tokenColors`）：标题三档、粗体、斜体、引用、删除线、链接等

## 刻意不移植

- DSH 的 `wtg9ga_*`、`wnFoaW_*`、`GAkraW_*` 等宿主选择器与侧栏行高/间距微调
- 900px 聊天正文宽度（改用 ORCA 原生聊天宽度设置近似）
- 引用块左边框、代码块标题栏、表格表头等需要注入 CSS 的细节
- `.sg-icon-*` 图标套件（DSH 宿主自身不引用）

## 安装与切换

在 **Settings → Plugins** 搜索 `songlv-xuanzhi`，或通过 CLI 安装：

```powershell
orca plugin install RainintoWine/orca-theme-songlv-xuanzhi
```

这是纯数据主题插件，安装和启用不需要代码审批。之后在 **Settings → Appearance** 选择
`宋律 · 宣纸（浅色）`，或在 **Plugins → 已安装** 里点该主题卡片的「使用」。停用或
`orca plugin uninstall RainintoWine.songlv-xuanzhi` 即可回退到 ORCA 原有主题，不留下应用文件改动。

## 可选的原生 Appearance 设置

以下设置没有自动改动，按需在 ORCA 原生界面手动调整，原值可随时改回：

- **Chat UI → Font family**：推荐 `Noto Serif SC`（需本机自行安装 `NotoSerifSC-VF.ttf`）。只影响聊天
  正文、活动和输入框，最接近 DSH「正文改宋体」的范围；不建议改全局 **App font family**，
  那会把侧栏、按钮等整个界面字体一起换掉。
- **聊天宽度**：ORCA 原生的 `comfortable` 或 `wide`，用于近似 DSH 的 900px 正文宽度
- **聊天行高 / 字号**：按阅读习惯调整；代码字体保持 ORCA 默认
- **终端主题**：不修改，继续使用你原来的 ORCA 终端配色

当前主题启用时，ORCA 的全局字体、终端字体与终端主题均保持原值。

## 改动点与方案

本插件将 `RainintoWine/dsh-theme-xuanzhi` 的浅色配方移植到 ORCA 原生主题体系：

- **大致方案**：仅使用 ORCA 公开的主题 token 与编辑器 `tokenColors` 实现，纯数据无代码执行、不注入 CSS、不修改安装文件。
- **核心改动**：完整映射宣纸暖白、玄墨/松烟文字、汝窑天青、朱砂、赭石及 Markdown 语法作用域；在 ORCA 共享 token 约束下，将引用竖线（`--border`）与引用文字（`--muted-foreground`）适配为 DSH 靛蓝 `#2F4B92`；刻意跳过需要注入 CSS 的 DSH 宿主选择器与图标套件。
- **完整映射表**：见 [docs/mapping.md](docs/mapping.md)。

## 许可与致谢

本移植沿用 **MIT License**，完整许可及署名见 [LICENSE](LICENSE)：

- 特别感谢上游作者 **[@yefengliu1](https://github.com/yefengliu1)** 及上游项目 [`yefengliu1/dsh-theme-songgrid`](https://github.com/yefengliu1/dsh-theme-songgrid) 提供的宋律配色与视觉灵感。
- 本主题基于 [`RainintoWine/dsh-theme-xuanzhi`](https://github.com/RainintoWine/dsh-theme-xuanzhi) 浅色配方移植。

本插件仅借鉴配色与语义配方，不包含任何上游 CSS 注入代码。
