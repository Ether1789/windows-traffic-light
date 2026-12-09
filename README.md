# Windows Traffic Lights

macOS-style "traffic light" window controls for **Zen Browser on Windows**.

[English](#english) · [中文](#中文)

![Screenshot](screenshot.png)

---

## English

### Features

- Red / yellow / green dots (12px, 8px apart), in the macOS order: close → minimize → zoom
- Hover anywhere on the group and **all three** symbols (× − ⤢) appear, like on macOS
- Dots turn gray when the window is inactive, and get their color back on hover
- Pressed dot darkens slightly
- One continuous hover area, so the symbols don't flicker when the pointer moves across the dots
- Only active on Windows: macOS and Linux are left untouched

### Install

**With [Sine](https://github.com/CosmoCreeper/Sine) (recommended)**

Zen's official mod store no longer takes new mods, so this mod is distributed through Sine, a community mod manager.

1. Install Sine from its [releases page](https://github.com/CosmoCreeper/Sine/releases).
2. In Sine's settings in Zen, add this repository: `Ether1789/windows-traffic-lights`
   (or search for **Windows Traffic Lights** if it's listed in the Sine store).

**Manually**

1. Open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support`, find **Profile Folder**, and click **Open Folder**.
3. Create a folder named `chrome` there (if it doesn't exist).
4. Copy `chrome.css` into it and rename it to `userChrome.css`
   (or, if you already have a `userChrome.css`, add `@import "chrome.css";` at its top).
5. Restart Zen.

### Options

When installed with Sine, these appear as settings. For a manual install, create them in `about:config` (all are off by default).

| Preference | Type | What it does |
|---|---|---|
| `mod.wintrafficlights.hide_symbols` | Boolean | Never show symbols on hover |
| `mod.wintrafficlights.no_inactive_gray` | Boolean | Keep colors when the window is inactive |
| `mod.wintrafficlights.size` | String | Dot size, e.g. `12px` (Sine install only) |

### Buttons on the left, like macOS

This mod doesn't move the buttons itself. Zen has its own setting for that, which handles all of its layouts:
open `about:config` and set `zen.view.experimental-force-window-controls-left` to `true`.

### Known issues

- On Windows 11, hovering the maximize (green) button can open the Snap Layouts flyout. Windows takes over the hover there, which CSS can't change.
- Zen's internal class names may change between versions. If something breaks after an update, please open an issue with your Zen version.

### License

[MIT](LICENSE). Not affiliated with Apple or Mozilla.

---

## 中文

### 功能

- 红黄绿三个圆点（直径 12px，间距 8px），顺序和 macOS 一样：关闭 → 最小化 → 缩放
- 光标移到按钮组任意位置，**三个**符号（× − ⤢）会一起出现，和 macOS 一致
- 窗口失焦时圆点变灰，光标移上去恢复彩色
- 按下时该圆点略微变暗
- 判定区连续无缝隙，光标划过时符号不会闪烁
- 只在 Windows 上生效，不影响 macOS 和 Linux

### 安装

**通过 [Sine](https://github.com/CosmoCreeper/Sine)（推荐）**

Zen 官方的 mod 商店已经不再接收新 mod，所以这个 mod 通过社区 mod 管理器 Sine 分发。

1. 从 Sine 的 [发布页](https://github.com/CosmoCreeper/Sine/releases) 下载并安装。
2. 在 Zen 设置里的 Sine 页面添加这个仓库：`Ether1789/windows-traffic-lights`
   （如果已经上架 Sine 商店，也可以直接搜索 **Windows Traffic Lights**）。

**手动安装**

1. 打开 `about:config`，把 `toolkit.legacyUserProfileCustomizations.stylesheets` 设为 `true`。
2. 打开 `about:support`，找到「配置文件夹」，点「打开文件夹」。
3. 在里面新建 `chrome` 文件夹（已有就跳过）。
4. 把 `chrome.css` 复制进去并改名为 `userChrome.css`
   （如果已经有 `userChrome.css`，就在它开头加一行 `@import "chrome.css";`）。
5. 重启 Zen。

### 选项

通过 Sine 安装时，这些会出现在设置里。手动安装的话，在 `about:config` 里新建即可（默认都是关闭）。

| 首选项 | 类型 | 作用 |
|---|---|---|
| `mod.wintrafficlights.hide_symbols` | 布尔 | 悬停时不显示符号 |
| `mod.wintrafficlights.no_inactive_gray` | 布尔 | 窗口失焦时保持彩色 |
| `mod.wintrafficlights.size` | 字符串 | 圆点大小，如 `12px`（仅 Sine 安装） |

### 像 macOS 一样放在左边

这个 mod 本身不移动按钮位置。Zen 自带这个设置，而且能适配它的各种布局：
打开 `about:config`，把 `zen.view.experimental-force-window-controls-left` 设为 `true`。

### 已知问题

- 在 Windows 11 上，光标停在最大化（绿色）按钮上可能会弹出贴靠布局菜单。这里的悬停由系统接管，CSS 无法改变。
- Zen 的内部类名可能随版本变化。如果更新后出了问题，请开 issue 并注明 Zen 版本。

### 许可

[MIT](LICENSE)。与 Apple 和 Mozilla 无关。
