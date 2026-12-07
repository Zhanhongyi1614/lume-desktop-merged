# LumeDesktop 单文件版

一个 exe，双击即用。把 LumeLite 的 Dock、启动台、顶栏、桌面图标和最小化动画合进同一个进程，不再依赖 Seelen UI，也不再启动第二个 WebView2 外壳。

## 使用

1. 双击 `LumeDesktop.exe`。
2. 首次运行会把文件释放到 `%LOCALAPPDATA%\LumeDesktop\1.0.0\`，之后直接启动，不再重复解压。
3. 退出：右键任务栏托盘里的 LumeLite 图标 → 退出 LumeLite。

再双击一次不会开第二份，程序自带单实例保护。

## 包含的内容

| 部分 | 说明 |
| --- | --- |
| Dock | 底部程序坞，图标、指示点、悬停放大 |
| 启动台 | 全屏应用网格，点 Dock 左侧九宫格唤出 |
| 顶栏 | 内存、GPU、时钟、输入法、电池 + 网络/蓝牙/媒体/虚拟桌面/托盘/OneDrive/通知/快捷设置/电源菜单 |
| 桌面图标 | 桌面文件直接排列在桌面上 |
| 最小化动画 | 窗口最小化时飞向 Dock 的动画 |

顶栏的 14 个模块都能拖动换区、隐藏或重新添加，右键顶栏空白处可以「恢复默认布局」。

## 没有包含

- 壁纸模块（沿用系统壁纸）
- 上游的 30 个平台模块和 100 个前端 JS（音乐、日历、笔记、待办、番茄钟、天气、动态岛、控制中心、截图）——这些是 Lume 桌面套件的 WebView 组件，与这套原生外壳无关
- 设置台仍然保留，托盘菜单「打开设置台」可用

## 资源占用

单进程，空载约 95 MB 工作集。原来的 LumeLite + Seelen UI 双进程方案约 200 MB 以上。

## 已知限制

- 顶栏是浮在所有窗口之上的 32 px 条，全屏视频/游戏时可能压住画面顶部，可在顶栏右键里隐藏。
- 首次运行需要 .NET Framework 4.x（Windows 10/11 自带）。
- 设置台和 OneDrive 面板依赖 WebView2 运行时，系统没装时这两处会回退到简化界面。

## 许可

外壳代码基于 Lume Desktop（AGPL-3.0）与 Seelen UI 的图标资源，分发时请随附对应源码与许可文本。内嵌资源中已剔除「禁止再分发」条款的字体（Futurist Fixed-width、Anurati、GeosansLight、Ruthligos），仅保留 SIL OFL 1.1 的 Allura 与 Quicksand。

## 卸载

删除 `%LOCALAPPDATA%\LumeDesktop` 和 `%LOCALAPPDATA%\LumeLite`（配置）即可，不写注册表、不留计划任务。
