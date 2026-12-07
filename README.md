# LumeDesktop — 单文件 macOS 风格桌面套件

把 Lume Desktop 的原生外壳剥离、裁剪、合并成一个可执行文件：Dock、启动台、顶栏、桌面图标、最小化动画全部跑在**同一个进程**里，不再需要 Seelen UI，也不再启动第二个 WebView2 外壳。

> 上游：Lume Desktop 1.1.5（提交 `69e0f845e961e98418aa1ef852da5c18a49bacb7`）
> 许可：**AGPL-3.0**（见 `LICENSE`）
> 平台：Windows 10 1809+ / Windows 11，x64
> 状态：个人改造版，非上游官方发布

## 快速开始

1. 下载 [`dist/LumeDesktop.exe`](dist/LumeDesktop.exe)（4.68 MB）
2. 双击运行
3. 首次启动释放运行时文件到 `%LOCALAPPDATA%\LumeDesktop\1.0.0\`，之后直接进入桌面
4. 退出：右键任务栏托盘里的 LumeLite 图标 → 退出 LumeLite

不需要安装，不写注册表，不留计划任务。重复双击不会开第二份（自带单实例保护）。

## 功能

| 模块 | 说明 |
| --- | --- |
| Dock | 底部程序坞，图标指示点、悬停放大、点击启动 |
| 启动台 | 全屏应用网格，点 Dock 左侧九宫格唤出 |
| 顶栏 | 14 个可自由增删的模块，见下 |
| 桌面图标 | 桌面文件直接排列在桌面层 |
| 最小化动画 | 窗口最小化时飞向 Dock |

顶栏模块分两类：

- **状态显示**：内存用量、GPU 用量、时钟、输入法（中/英/繁中/日/韩）、电池与电源状态
- **点击展开面板**：网络、蓝牙、媒体与音量、虚拟桌面、系统托盘、OneDrive、通知、快捷设置、电源菜单

每个模块支持拖动换区（左/中/右）、隐藏、从「添加其他模块…」重新调出，右键顶栏可「恢复默认布局」。

## 没有包含

- 壁纸模块（沿用系统壁纸）
- 上游的 30 个平台模块与约 100 个前端 JS（音乐、日历、笔记、待办、番茄钟、天气、动态岛、控制中心、截图）——这些是 Lume 桌面套件的 WebView 组件，与这套原生外壳无关，已被排除在构建之外

## 资源占用

- 单进程，空载约 **95–100 MB** 工作集
- 原来的 LumeLite + Seelen UI 双进程方案约 200 MB 以上
- 磁盘：程序本体 4.68 MB，解压后约 4.7 MB

## 仓库结构

```
dist/LumeDesktop.exe        发布用单文件程序
dist/README.md              使用说明
source/part1.zip            完整源码 第 1 卷（22.0 MB / 4134 文件）
source/part2.zip            完整源码 第 2 卷（29.7 MB / 1726 文件）
source/README.md            分卷解压与修改点说明
README.md                   本文件
LICENSE                     AGPL-3.0 全文
BUILDING.md                 构建方法
CHANGES.md                  相对上游的改动
THIRD-PARTY.md              第三方组件与许可清单
ASSETS-POLICY.md            字体与皮肤资源处理
SOURCE-REVISION.txt         上游版本与提交
```

## 源码

GitHub 单文件上限 50 MB，完整源码（108.4 MB / 5860 文件）拆成两卷。**两卷解压到同一目录**，合并后即完整源码树：

```
src/lume-shell/       自研外壳（C++/Win32，Dock、启动台、顶栏、托盘）
src/native-rebuild/   上游 Lume 客户端源码（C++/CMake + WebView2 前端）
```

构建见 [`BUILDING.md`](BUILDING.md)，工具链 Visual Studio 2022+（MSVC 14.51）、CMake 3.25+、Ninja。

## 相对上游的修改

1. `src/lume-shell/apps/lite/main.cpp`：不再启动 `seelen-ui.exe`，改为在进程内创建 `lume::lite::TopBar`；移除 `slu-service.exe` 清理逻辑。
2. `src/lume-shell/CMakeLists.txt`：把 `top_bar.cpp`、`plugin_panels.cpp`、`seelen_popup.cpp` 链入主程序，并补齐 PDH / WLAN / 蓝牙 / 电源 / 音频 / 显示器相关链接库。
3. 新增单文件启动器：把运行时文件内嵌进 exe，首次运行释放后启动主程序。
4. 剔除「禁止再分发」条款的字体（Futurist Fixed-width、Anurati、GeosansLight、Ruthligos），仅保留 SIL OFL 1.1 的 Allura 与 Quicksand。

完整清单见 `CHANGES.md`。

## 已知问题

- 顶栏是浮在所有窗口之上的 32 px 条，全屏视频/游戏时可能压住画面顶部，可在顶栏右键里隐藏；
- 设置台与 OneDrive 面板依赖 WebView2 运行时，系统未安装时这两处回退到简化界面；
- 桌面图标可见性依赖 `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\HideIcons`，重启外壳后可能被重新置 1。

## 许可

本项目整体按 **GNU Affero General Public License v3.0** 发布，全文见 `LICENSE`。

- `src/native-rebuild/` 及其编译产物源自 Lume Desktop，版权归上游作者所有；
- `src/lume-shell/` 为本改造版新增的外壳代码，同样以 AGPL-3.0 授权；
- 仓库内所有修改均已在 `CHANGES.md` 中列明；
- 第三方组件的许可与来源见 `THIRD-PARTY.md`；
- 字体与皮肤资源的处理见 `ASSETS-POLICY.md`。

再分发二进制时，必须同时提供本仓库的完整对应源码（含全部修改），并保留上述许可与声明文件。

## 免责

非官方项目，与 Lume Desktop 及 Seelen UI 的开发者无隶属关系。仅供个人学习研究，不提供任何担保，使用风险自负。上游项目名称与商标归各自权利人所有。
