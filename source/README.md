# 源码分卷

对应 AGPL-3.0 的「完整对应源码」要求。GitHub 单文件上限 50 MB，所以拆成两卷：

| 文件 | 大小 | 文件数 |
| --- | --- | --- |
| `lume-desktop-source-part1.zip` | 22.0 MB | 4134 |
| `lume-desktop-source-part2.zip` | 29.7 MB | 1726 |

两卷解压到**同一目录**，合并后即完整源码树（`src/lume-shell` 自定义外壳 + `src/native-rebuild` 上游 Lume 桌面）。

## 构建

见仓库根目录 `BUILDING.md`。工具链：Visual Studio 2022/2026（MSVC 14.51）、CMake 3.25+、Ninja。

## 相对上游的修改

- `src/lume-shell/apps/lite/main.cpp`：不再启动 `seelen-ui.exe`，改在进程内创建 `lume::lite::TopBar`，退出时 `Stop()`；移除 `slu-service.exe` 清理逻辑。
- `src/lume-shell/CMakeLists.txt`：把 `top_bar.cpp`、`plugin_panels.cpp`、`seelen_popup.cpp` 链入 `LumeLite`，并补上 PDH/WLAN/蓝牙/电源/音频/显示器相关链接库。
- 打包器 `Launcher.cs`（不在源码树内，见根目录说明）：把运行时文件内嵌进单个 exe，首次运行释放到 `%LOCALAPPDATA%\LumeDesktop\1.0.0\`。

## 上游

Lume Desktop 1.1.5，提交 `69e0f845e961e98418aa1ef852da5c18a49bacb7`，许可证 AGPL-3.0。
