# 本改造版改动清单

相对上游 Lume Desktop 1.1.5（提交 `69e0f845e961e98418aa1ef852da5c18a49bacb7`）的全部已知改动。以源码为准。

## 2026-12-06

### 1. Win 键行为改为唤起系统开始菜单

- 文件：`src/lume-shell/apps/lite/main.cpp`
- 原行为：单键 `Win` 抬起时调用 `ToggleLaunchpad()` 打开启动台。
- 现行为：新增 `OpenStartMenu()`，通过 `SendInput` 发送 `Ctrl+Esc`，唤起 Windows 原生开始菜单。
- 组合键（`Win+E`、`Win+D` 等）保持原有透传逻辑，未改动。

### 2. Dock 支持文件夹入口

- 文件：`src/native-rebuild/platform/windows/dock/dock_session.cpp`、`dock_sources.cpp`
- `dock-preferences.json` 的 `added` 字段现在接受任意文件夹路径，作为启动台中的文件夹入口展示。
- 启动台条目来源仍为桌面扫描 + `added` 列表，`removed` 用于排除。

### 3. 电源菜单精简

- 文件：Seelen 主题 `dock-clear/styles/power-menu.scss`（运行期资源，不随本仓库源码提供）
- 移除「休眠 / 挂起」两项，布局改为 2×2 网格。

### 4. 顶栏插件整合

- 文件：`src/lume-shell/apps/lite/top_bar.cpp`、`plugin_panels.cpp`、`seelen_popup.cpp`
- 以自研 C++ 实现顶栏与弹出面板，仅借鉴 Seelen UI 的交互形态，未复制其源代码。

## 2026-12-07（发布准备）

### 5. 移除不可再分发的字体

- 删除 `ui/assets/fonts/` 下的 `Futurist Fixed-width.ttf`、`Anurati.otf`、`GeosansLight.ttf`、`Ruthligos.ttf`。
- 保留 SIL OFL 1.1 授权的 `Allura.otf`、`Quicksand.otf`。
- 缺失字体由 `ui/clock.css` 的 font-family 回退链处理，时钟可正常显示，仅字形变化。
- 详见 `ASSETS-POLICY.md`。

### 6. 不再随仓库分发上游安装包

- 上游的 `LumeSetup-*.exe`、`wallpaper-runtime/mpv.exe` 等安装包不入库，`.gitignore` 已排除。
