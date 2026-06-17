# ImageDiff · 图片对比工具

> A fast, private, single-file tool for comparing two images side by side with **synchronized zoom and pan**.
> 快速、私密的单文件图片对比工具，支持**缩放 / 平移同步**，左右并排逐像素对比。

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg)
![Vanilla JS](https://img.shields.io/badge/vanilla-HTML%2FCSS%2FJS-f7df1e.svg)
![100% client-side](https://img.shields.io/badge/privacy-100%25%20client--side-success.svg)

**English** | [中文](#中文)

---

## English

ImageDiff is a lightweight image comparison tool contained in a **single HTML file**. Open it in any modern browser, drop in two images, and inspect them side by side. Both panels share one zoom-and-pan transform, so wherever you move or zoom, you are always looking at the exact same region of both images — ideal for spotting visual differences, checking exports, reviewing edits, or comparing renders.

It has **no build step, no dependencies, and no server**. Everything runs locally in your browser.

### Features

- **Synchronized zoom & pan** — both images always show the same region at the same scale.
- **Resolution normalization** — the smaller image is scaled up to match the larger one, so pixels line up even when the two images differ in size.
- **Synchronized crosshair** — a mirrored crosshair across both panels for pixel-precise alignment checks.
- **Zoom to cursor**, fit-to-window, and 1:1 actual-pixel views, with pixelated rendering at high zoom so individual pixels stay crisp.
- **Drag & drop or file picker**, swap the two images, or replace either one individually.
- **Light / Dark / Follow-system** theme.
- **Bilingual UI** (中文 / English); your theme and language choices are remembered.
- **Keyboard shortcuts** for everything you do often.

### Quick start

**Option A — Download and open (simplest)**

1. Download `图片对比工具.html` (or clone this repository).
2. Double-click it to open in any modern browser.
3. Click a panel or drag an image onto it to load the original and the comparison image.

**Option B — Host on GitHub Pages**

1. Rename `图片对比工具.html` to `index.html` (an ASCII filename hosts more reliably).
2. Push to GitHub, then enable **Settings → Pages** for the branch.
3. Visit the published URL — the tool runs directly in the browser.

### Keyboard & mouse

| Action | Shortcut |
| --- | --- |
| Zoom (centered on cursor) | Mouse wheel / trackpad pinch |
| Pan | Drag |
| Zoom in / out | `+` / `-` |
| Fit to window | `F` or `0` |
| Actual pixels (100%) | `1` |
| Reset view | `R` |
| Toggle synchronized crosshair | `C` |

### How it works

Both images are placed in display boxes sized to a shared **reference size** (the larger image's resolution). The smaller image is scaled up to that size, so a given coordinate maps to the same pixel in both. A single transform (scale + translation) is then applied to both panels at once, which is what keeps the views perfectly in sync.

### Privacy

ImageDiff is designed to be completely private:

- **Your images never leave your device.** They are loaded as in-memory object URLs and rendered locally; nothing is uploaded.
- **No network requests** of any kind — no analytics, no trackers, no cookies, no external resources.
- The only stored data is **two UI preferences** (`imgcmp.theme` and `imgcmp.lang`) in your browser's `localStorage`. Clearing the site's data removes them.

Because it is fully offline, you can use it on sensitive material with confidence, even with no internet connection.

### Browser support

Works in current versions of Chrome, Edge, Firefox, and Safari. It relies on Pointer Events, `ResizeObserver`, CSS `backdrop-filter`, and `prefers-color-scheme`.

### Tech

Plain HTML, CSS, and JavaScript — no frameworks, no bundler, no dependencies. The interface icons are inline SVG; only system fonts are used.

### Contributing

Issues and pull requests are welcome. Since the whole app is one HTML file, editing is straightforward: open `图片对比工具.html`, make your change, and reload in the browser.

### License

Released under the [MIT License](LICENSE). Copyright © 2026 Daoze.

---

## 中文

[English](#english)

ImageDiff（图片对比工具）是一个仅由**单个 HTML 文件**构成的轻量图片对比工具。用任意现代浏览器打开，拖入两张图片，即可并排查看。两个面板共享同一套缩放与平移参数，因此无论你怎样移动或放大，看到的始终是两张图的**同一区域** —— 非常适合查找视觉差异、核对导出结果、审阅修改或对比渲染图。

它**无需构建、无任何依赖、无需服务器**，全部逻辑都在你的浏览器本地运行。

### 功能特性

- **缩放 / 平移同步** —— 两张图始终以相同比例显示相同区域。
- **分辨率归一化** —— 较小的图会被等比放大到与较大图一致，即使两图尺寸不同也能逐像素对齐。
- **同步十字准星** —— 在两个面板间镜像显示十字线，便于做像素级对齐检查。
- **以光标为中心缩放**、适应窗口、1:1 实际像素视图；高倍率下采用像素化渲染，单个像素清晰可见。
- **拖拽或点击选择文件**，可交换两张图，也可单独更换其中一张。
- **亮色 / 暗色 / 跟随系统** 三种主题。
- **中英双语界面**；主题与语言选择会被自动记住。
- 常用操作均提供**键盘快捷键**。

### 快速开始

**方式 A —— 下载并打开（最简单）**

1. 下载 `图片对比工具.html`（或克隆本仓库）。
2. 双击用任意现代浏览器打开。
3. 点击面板或将图片拖入，分别载入原图与对比图。

**方式 B —— 部署到 GitHub Pages**

1. 将 `图片对比工具.html` 重命名为 `index.html`（英文文件名托管更稳定）。
2. 推送到 GitHub，在 **Settings → Pages** 中为对应分支启用 Pages。
3. 访问生成的网址即可直接在浏览器中使用。

### 键盘与鼠标

| 操作 | 快捷方式 |
| --- | --- |
| 缩放（以光标为中心） | 鼠标滚轮 / 触控板捏合 |
| 平移 | 拖拽 |
| 放大 / 缩小 | `+` / `-` |
| 适应窗口 | `F` 或 `0` |
| 实际像素（100%） | `1` |
| 重置视图 | `R` |
| 开关同步十字准星 | `C` |

### 工作原理

两张图都被放入按**参考尺寸**（较大图的分辨率）设定的显示框中，较小的图会被放大到该尺寸，从而使同一坐标在两图中对应同一像素。随后对两个面板同时施加同一套变换（缩放 + 平移），这正是视图始终保持同步的原因。

### 隐私说明

ImageDiff 在设计上完全注重隐私：

- **你的图片不会离开本机。** 图片以内存中的对象 URL 形式加载并在本地渲染，不会上传到任何地方。
- **没有任何网络请求** —— 无统计分析、无追踪、无 Cookie、无外部资源。
- 唯一会保存的数据是浏览器 `localStorage` 中的**两项界面偏好**（`imgcmp.theme` 与 `imgcmp.lang`）。清除该站点数据即可删除。

由于完全离线运行，你可以放心地用它处理敏感素材，甚至在断网环境下使用。

### 浏览器支持

支持 Chrome、Edge、Firefox、Safari 的当前版本。依赖 Pointer Events、`ResizeObserver`、CSS `backdrop-filter` 与 `prefers-color-scheme`。

### 技术栈

纯 HTML、CSS 与 JavaScript —— 无框架、无打包工具、无依赖。界面图标为内联 SVG，仅使用系统字体。

### 参与贡献

欢迎提交 Issue 与 Pull Request。整个应用就是一个 HTML 文件，修改非常直接：打开 `图片对比工具.html`，改完在浏览器中刷新即可。

### 许可证

基于 [MIT 许可证](LICENSE) 发布。版权所有 © 2026 Daoze。
