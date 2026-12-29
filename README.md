# Kettu Themes

为 [Kettu](https://www.kettu.sh/) 桌面端制作的主题合集。每款主题都有独立的文件夹，可以单独安装。

## 雾岛 · Zeron Islands

[Kettu 主题商店](https://www.kettu.sh/zh-CN/marketplace/@jaeger/zeron-islands) · [下载主题包 v1.1.0](https://github.com/jae-jae/kettu-themes/releases/download/zeron-islands-v1.1.0/Zeron-Islands-1.1.0.zip) · [版本说明](https://github.com/jae-jae/kettu-themes/releases/tag/zeron-islands-v1.1.0) · [查看主题文件](./zeron-islands/) · [安装方法](#安装方法)

<img align="right" src="./zeron-islands/assets/app-icon.png" width="96" height="96" alt="雾岛 · 月影应用图标">

灵感来自 [Zeron](https://zeron.sh/) 的磨砂窗口和岛屿式分栏。项目列表、会话和右侧面板各自落在一张圆角卡片上，卡片之间留出 5 px 空隙。输入框用更亮的一层底色，紫色用来标记链接、焦点和运行状态。

在支持原生磨砂的窗口中，标题栏和分栏间隙直接透出桌面色彩。日间和夜间的卡片底色都使用 60% 不透明度，叠加 20 px 背景模糊。Bot 多会话标签栏与正文共用同一张卡片。开启系统的「减少透明度」后，卡片自动切换为实色。

<details>
<summary>展开动图 · 拖动窗口，看磨砂玻璃如何透出壁纸颜色</summary>

留意窗口左上角。窗外的蓝紫色带边缘清晰，经过标题栏和侧栏时，轮廓逐渐变柔，文字依然清楚。

![窗口移动时，固定壁纸的色带透过标题栏和侧栏形成柔和的模糊光影](./screenshots/zeron-islands-glass.webp)

</details>

### 日间模式

柔雾白卡片搭配石墨色正文。打开右侧的「变更」面板，可以一边读回复，一边核对代码。

![雾岛日间模式，左侧为项目列表，中间为会话，右侧为代码变更](./screenshots/zeron-islands-light.png)

### 夜间模式

深灰面板搭配淡紫色强调色。相同的三栏布局，便于对照代码高亮和增删行的颜色。

![雾岛夜间模式，同一会话和代码变更的深色效果](./screenshots/zeron-islands-dark.png)

静态图与动图使用主题的实际配色和 CSS，在模拟界面中用背景模糊演示 macOS 窗口材质。壁纸仅用于展示，项目、会话和代码均为虚构示例。实际透色会随桌面背景、系统透明度设置和 Kettu 版本变化。预览图标来自 [Lucide](https://lucide.dev/)（[许可声明](./screenshots/LUCIDE-LICENSE.txt)）。

### 安装方法

1. 下载上方的主题 ZIP 文件，或从仓库中取出完整的 `zeron-islands` 文件夹。
2. 打开 Kettu，在「市场 → 添加 → 文件夹或文件」中选择 ZIP 或主题文件夹，按提示安装。
3. 在「设置 → 外观」中选择 **雾岛 · Zeron Islands**（英文界面为 **Zeron Islands**），颜色模式可选「跟随系统」「浅色」或「深色」。

想恢复默认外观时，在同一处切回 **Kettu** 即可。

### 自定义

- [月影应用图标](./zeron-islands/assets/app-icon.png) 是为雾岛设计的 512 × 512 透明 PNG。要在 macOS 的 Dock 中使用它，请在 Kettu 的主题详情页允许使用主题提供的应用图标。此选项默认关闭，菜单栏图标保持不变。
- [theme.json](./zeron-islands/theme.json) 定义日间与夜间配色、窗口材质、面板圆角和间距。
- [theme.css](./zeron-islands/theme.css) 负责磨砂层、侧栏底板、分栏对齐和选中状态。
- [assets/](./zeron-islands/assets/) 包含市场列表使用的浅色和深色封面，由 `theme.json` 中的 `previews` 指定。

主题采用 Kettu 主题格式 v2，本版在 macOS 上使用 Kettu 0.1.112 测试。手动安装或打包时，请保留 `theme.json`、`theme.css` 和 `assets/` 的相对位置。更多设置见 [Kettu 主题文档](https://www.kettu.sh/docs/themes/)。
