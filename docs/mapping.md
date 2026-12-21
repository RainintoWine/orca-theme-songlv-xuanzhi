# DSH 宋律·宣纸 → ORCA 主题映射

来源：`RainintoWine/dsh-theme-xuanzhi` v2.1.0（浅色部分）。
实现方式：ORCA 原生主题插件（`orca-plugin.json` + 主题 JSON），不注入 CSS。

## 核心映射

| DSH 浅色配方 | ORCA token | 值 |
| --- | --- | --- |
| `bg-base` | `--background` | `#f7f5ef` |
| `bg-layer-1` | `--editor-surface` / `--card` / `--tab-active` | `#fffefb` |
| `bg-layer-2` | `--secondary` / `--muted` / `--tab-bar` | `#f0ede4` |
| `bg-layer-3` | `--accent` / `--sidebar-accent` / `--worktree-sidebar-active` | `#e7e3d8` |
| `bg-overlay` | `--floating-border` | `#ddd8cb` |
| `label-primary` | `--foreground` 及各前景 token | `#26221c` |
| `label-secondary` | `--chat-muted-foreground` | `#5c554a` |
| `label-tertiary` | `--git-decoration-ignored` 等派生位 | `#736e60` |
| `brand-primary` | `--primary` / `--ring` / `--sidebar-primary` / `--chart-1` | `#3a7284` |
| `state-business-primary` / `link` | `--text-link` / `--chart-5` | `#2f4b92` |
| `state-success-primary` | `--chart-2` / `--diff-added` / `--git-decoration-added` | `#1f7a5a` |
| `state-warn-primary` | `--chart-3` / `--git-decoration-modified` | `#9a7300` |
| `state-error-primary` | `--chart-4` / `--diff-removed` / `--git-decoration-deleted` | `#b23a2e` |
| `border-l2` | `--sidebar-border` / `--worktree-sidebar-border` | `rgba(38, 34, 28, 0.12)` |
| `specific-sidebar-fill` | `--sidebar` / `--worktree-sidebar` | `#f4f1ea` |
| `specific-bubble` | `--chat-user-message` | `#e4e9dd` |
| `specific-bubble-highlight` | `--chat-selection` / `--editor-selection` | `#d9e8ec` |
| DSH 粗体赭石（TUNE_CSS） | `--chat-bold-foreground` | `#8a4b33` |
| DSH 行内代码黛青灰（TUNE_CSS） | `--chat-inline-code` | `#e2e7e8` |
| DSH 代码框月白·中（TUNE_CSS） | `--chat-code-block` | `#f2f7f7` |

### ORCA 共享 token 适配

- DSH 引用块左边框原配方使用窑铜 `#9A6B50`；ORCA 的引用竖线读取 `--border`，当前按用户选择采用 DSH 靛蓝 `#2F4B92`，调为 `rgba(47, 75, 146, 0.45)`。
- ORCA 的引用文字读取 `--muted-foreground`，当前按用户选择同步设为靛蓝 `#2F4B92`；所有读取该共享 token 的次要文字都会同步变化。
- 这是共享 token 适配，不使用 CSS 注入；除引用竖线外，所有读取 `--border` 的界面边框也会获得轻微的靛蓝色。
- DSH 的靛蓝 `#2F4B92` 原用于链接与业务状态，汝窑天青 `#3A7284` 用于主品牌功能色。

## 编辑器语法与 Markdown

`tokenColors` 使用 DSH 配方里的赭石、朱砂、天青、青绿、靛蓝与标题三档色：

- 注释：`#736e60`（斜体）
- 关键字：`#8a4b33`
- 字符串：`#1f7a5a`
- 数字/常量：`#8a6700`
- 函数：`#2f4b92`
- 类型/标签：`#3a7284`
- Markdown 标题：`#2a2620` / `#3a4a40` / `#516056`
- 粗体：`#8a4b33`；斜体：`#a05a38`；引用：`#516056`
- 删除线：`#b23a2e`；链接：`#2f4b92`

## 不迁移的 DSH 专属部分

- `wtg9ga_*`、`wnFoaW_*`、`GAkraW_*`、`[class*="_markdown"]` 等 DSH DOM 选择器
- 侧栏行高 / 间距 / 底栏压缩
- 900px 聊天正文宽度（ORCA 用原生的 `comfortable` / `wide` 近似）
- 引用块左边框、代码块标题栏固定底色、表头底色
- `.sg-icon-*` 46 个图标工具类

以上内容要还原就必须注入 CSS，与“轻量、不入侵”约束冲突，因此不纳入本插件。
