# PastePro v1.0.4

最近使用置顶与辅助功能授权补粘：从历史里选第 N 条粘贴后，该条立即升到最新位置；未授权时允许权限后自动完成这次粘贴，无需重选。macOS 原生版 **1.0.4 (build 7)** 与 Electron 跨平台版 **0.1.1** 同步更新，本版本首次同时发布 macOS / Windows / Linux 三平台安装包。
一款常驻菜单栏的 macOS 剪贴板管理器，交互参考 Paste，**完全免费、无订阅、无内购、无账号**。

> 所有数据只留在本机，无网络请求、无遥测。

**📦 下载**：[PastePro-1.0.4.dmg](https://github.com/sunyazhou13/MTPastePro-Releases/releases/latest/download/PastePro-1.0.4.dmg)

## ✨ 本次更新（相对 1.0.3 / Electron 0.1.0）

- **最近使用置顶（LRU/MRU）**：在历史面板里选第 N 条粘贴后，显式刷新该条的使用时间，下次唤出面板它已在历史第一位；不再因为「抑制剪贴板回采」而一直停在原来的位置。图钉板仍保持置顶分组，板内手动排序 `pin_order` 不被改写。
- **授权后自动补粘**：macOS 辅助功能未授权时，内容会先写回剪贴板并置顶，同时弹出引导。点击「打开系统设置」允许权限后，PastePro 自动轮询授权状态并补发这次 ⌘V，不必重新选一遍；新粘贴请求会覆盖旧等待，3 分钟超时或退出 App 自动取消。
- **双端同步**：原生 Swift 版与 Electron 跨平台版（macOS / Windows / Linux）行为一致；Electron 版在 macOS 上用 `systemPreferences.isTrustedAccessibilityClient(false)` 探测授权状态，Win/Linux 沿用既有注入链路。
- **1.0.3 及之前的优化全部保留**：悬停阴影三选一、三层梯度光晕、16 档光照渐变、唤起面板零滚动、卡片流翻页不整屏跳、删除原地补位与「记住上次操作的位置」开关。

> 两条产品线版本号互相独立：原生版 **1.0.4**，Electron 版 **0.1.1**。本次所有 7 个安装包统一挂在 `v1.0.4` Release 下。

## ✨ 功能

### 核心
- 菜单栏常驻（无 Dock 图标），0.3s 轮询监听剪贴板，自动收录 **文本 / 富文本 / 链接 / 图片 / 文件 / 颜色** 六类内容。
- SHA256 内容去重（相同内容只刷新时间），历史容量上限默认 500 条，仅裁剪未固定项。
- 底部通栏面板：搜索、卡片流、来源 App 图标、内容主色头带、毛玻璃背景、点击面板外收起。
- 选中即写回系统剪贴板并自动模拟 ⌘V 粘贴（需辅助功能权限，首次会引导，授权后自动补粘）。
- 单实例保护、回收站与删除撤销、历史容量可在设置里调整。

### 键盘与导航
- 面板打开即聚焦卡片，← → ↑ ↓ / 鼠标滚轮 / 触控板横滑均「一格一张」翻卡，选中态高亮并自动居中。
- **长按 ⌫ / ⌦ 连续删除**：按住不松即从当前卡片逐张往下删，不用一下一下敲。
- ⌘1–⌘9 快贴、↵ 粘贴、⌘A 多选、空格 Quick Look 预览、esc 收起。

### 图钉板（Pinboard）
- 多板新建 / 重命名 / 删除 / 7 色标记 / 板内排序 / 固定与取消，chip 带条目计数。
- 顶栏三段式布局，板切换带交叉淡化；旧版 `pinned` 数据自动迁入「收藏」板。

### 快捷键与设置
- 默认 **⇧⌘V** 唤起面板，若被其他 App（如 Paste）占用会检测冲突并依次回退 ⌥⌘V / ⌃⌘V / ⌃⌥⌘V，可在设置页自定义。
- 设置页五个 Tab：通用 / 快捷键 / 规则 / 按键说明 / 外观（含「记住上次操作的位置」开关）；冲突检测覆盖系统符号热键与常见第三方工具。

## 🔐 隐私与数据
- 原生版剪贴板历史数据库使用 **SQLCipher 加密**（WCDB.swift ORM 存储），设置走 MMKV。
- 一次性完成旧明文库 → 加密库迁移，任何一步失败自动回退明文，**不会损坏历史**。
- 原生版数据目录：`~/Library/Application Support/Paste Pro/`；图片按文件引用不入库。
- Electron 版采用 JSON 本地存储，数据目录按平台落在用户可写目录（macOS `~/Library/Application Support/PastePro` 等）。
- 全程无网络请求、无遥测，不开启 App Sandbox（辅助功能授权与沙盒互斥）。

## 📦 安装
1. 下载 `PastePro-1.0.4.dmg`，打开后把 `PastePro.app` 拖进「应用程序」。
2. 首次使用时，在「系统设置 → 隐私与安全性 → 辅助功能」中勾选 PastePro；若尚未授权就选了历史项，允许权限后会自动补做这次粘贴。
3. 要求 **macOS 14.0 (Sonoma) 或更高**，Apple Silicon / Intel 通用（Universal 2）。

> ⚠️ **关于签名**：本版本为 ad-hoc 签名，**未使用 Developer ID 签名、未经 Apple 公证**。
> Gatekeeper 会提示「Apple 无法验证」或「已损坏，无法打开」。任选一种方式处理：
> - 终端执行 `xattr -cr /Applications/PastePro.app` 后重新打开；
> - 或「系统设置 → 隐私与安全性」里点「仍要打开」。
>
> 这是分发方式限制，不是文件损坏。重新覆盖安装后若辅助功能授权失效，重新勾选一次即可。

## 🖥 Windows / Linux（Electron 跨平台版 0.1.1）

> ⚠️ **这是另一条产品线，不是同一个版本号。** 下面的安装包来自独立的 Electron 跨平台项目
> （`MTPasteProUniform`），版本 **0.1.1**；上面的 macOS 原生版是 **1.0.4**。Electron 版采用
> Electron + JSON 本地存储，目标是三平台 UI / 交互一致，**尚不包含**原生版的 SQLCipher 加密、
> WCDB / MMKV 存储、图钉板等能力，属于实验性版本，功能仍在迭代。macOS 用户请用上面的
> `PastePro-1.0.4.dmg`。

| 平台 | 文件 | 大小 |
|:---|:---|:---|
| Windows x64 | [NSIS 安装版 `.exe`](https://github.com/sunyazhou13/MTPastePro-Releases/releases/download/v1.0.4/PastePro-0.1.1-win-x64-setup.exe) | 124.7 MB |
| Windows x64 | [免安装绿色版 `.zip`](https://github.com/sunyazhou13/MTPastePro-Releases/releases/download/v1.0.4/PastePro-0.1.1-win-x64.zip) | 157.1 MB |
| Linux x86_64 | [AppImage](https://github.com/sunyazhou13/MTPastePro-Releases/releases/download/v1.0.4/PastePro-0.1.1-linux-x86_64.AppImage)（`chmod +x` 后直接运行） | 129.6 MB |
| Linux x86_64 | [Debian / Ubuntu `.deb`](https://github.com/sunyazhou13/MTPastePro-Releases/releases/download/v1.0.4/PastePro-0.1.1-linux-amd64.deb) | 104.7 MB |
| Linux arm64 | [AppImage](https://github.com/sunyazhou13/MTPastePro-Releases/releases/download/v1.0.4/PastePro-0.1.1-linux-arm64.AppImage) | 130.9 MB |
| Linux arm64 | [`.deb`](https://github.com/sunyazhou13/MTPastePro-Releases/releases/download/v1.0.4/PastePro-0.1.1-linux-arm64.deb)（RK3576 / Debian 13 开发板已实测） | 123.3 MB |

**Linux 使用提示**：「选中即粘贴」会按 `xdotool` → 内置 `x11-inject.py`（python3 + libXtst，零安装）→
`wtype` → `ydotool` 依次探测；X11 下剪贴板写入还有内置 `clip-set.py` 兜底，解决 Chromium 失焦后
拒发剪贴板的问题。**纯 Wayland 会话下 XTEST 不生效**，需 `wtype` / `ydotool`；这些工具全不可用时
仍可复制内容后手动粘贴。deb 安装时会自动修 `chrome-sandbox` 的 setuid 权限。

## ⌨️ 快捷键速查

| 动作 | 快捷键 |
|---|---|
| 唤起 / 收起面板 | ⇧⌘V（占用时自动回退） |
| 快贴第 1–9 条 | ⌘1 – ⌘9 |
| 粘贴选中项 | ↵ |
| 翻卡 | ← → ↑ ↓ / 滚轮 / 触控板横滑 |
| 连续删除 | 长按 ⌫ 或 ⌦ |
| 多选 / 全选 | ⌘A |
| 搜索 | 面板内直接敲字 |
| Quick Look | 空格 |
| 关闭面板 | esc |

## 🧪 质量
- 原生版测试代码为 `PasteProUITests`（XCTest Unit Test），覆盖纯逻辑断言 + SQLCipher 加密迁移 + 回收站端到端（真实读写 DB）。
- Electron 版自测覆盖平台适配、快捷键、来源 App 信息与最近使用置顶（`test/*-selftest.js`），打包前自动运行。
- 发布前验证：原生 `./build.sh --dmg` 与 Electron `./build.sh mac|win|linux|linux-arm64` 全部通过，`codesign --verify --deep --strict` 通过。

## ⚠️ 已知限制
- 剪贴板变更采用轮询（0.3s），非事件驱动，极端情况下有极短延迟。
- 自动粘贴依赖辅助功能权限；部分全屏/安全输入框可能拒绝模拟 ⌘V。
- 尚未实现：条目编辑与大图预览窗口、Paste Stack 粘贴栈、隐私忽略规则配置页（列入后续版本）。
- 明确不做：iCloud 同步、小组件、共享图钉板、智能建议，以及任何付费 / 许可 / 试用模块。

## 📋 系统要求与校验

| 项 | 值 |
|:---|:---|
| 原生版版本 | 1.0.4 (build 7) |
| 系统 / 架构 | macOS 14.0+，Universal 2（arm64 + x86_64） |
| 原生安装包 | `PastePro-1.0.4.dmg`（8,301,568 B ≈ 7.9 MB） |
| 原生版 SHA-256 | `31da79a60a5559fb601276f4f70121161f12c241c8e0d714fc570ad9cff0c114` |

**全部资产 SHA-256**

```
31da79a60a5559fb601276f4f70121161f12c241c8e0d714fc570ad9cff0c114  PastePro-1.0.4.dmg
8fd0dd6e27b16f2fa811d394450e25de78a413cd61fc03fd52df6865b593accf  PastePro-0.1.1-win-x64-setup.exe
284b2300f8ea8b2899990af5358c29ed82103685947aca75301fe6affd7e8d77  PastePro-0.1.1-win-x64.zip
5a505c0146855b1a74a53f96fd7194bb69359560896bd54e4068bb521b825e41  PastePro-0.1.1-linux-x86_64.AppImage
1be006fa7245b41f519e4704ca88dddc8bd6760267246e51f5d6f0be5ed5b40e  PastePro-0.1.1-linux-amd64.deb
a96a5001fab01d58840495818882384d11a91642fe0a86a693b19e747be90cfc  PastePro-0.1.1-linux-arm64.AppImage
86bbe86f76c3794829aef7f242df6ae6bd0e0f9733017ecccb40ff1e1f1b26a5  PastePro-0.1.1-linux-arm64.deb
```

---

源码仓库暂不公开，本仓库仅用于分发构建产物。问题反馈欢迎开 Issue。
