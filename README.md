# LumeLite 合并桌面套件

把 Lume Desktop 本体与自研的 Windows 原生外壳（LumeLite）整合成单一入口的桌面美化方案，附带 Dock、启动台、顶栏插件与最小化动画。

> 上游：Lume Desktop 1.1.5（源码提交 `69e0f845e961e98418aa1ef852da5c18a49bacb7`）
> 许可：**AGPL-3.0**（见 `LICENSE`）
> 平台：Windows 10 1809+ / Windows 11，x64
> 状态：个人改造版，非上游官方发布

## 目录结构

```
bin/                      预编译二进制（可直接运行）
  LumeLite.exe            统一入口：桌面层、Dock、启动台、托盘菜单
  LumeShell.exe           桌面外壳主进程（WebView2 渲染层）
  LumeIconHost.exe        桌面图标宿主
  LumeMinimizeHost32/64   最小化动画宿主（按目标进程位数选择）
  LumeMinimizeHook32/64   最小化动画注入模块
  LumeGlass.dll           玻璃材质渲染
  WebView2Loader.dll      WebView2 运行时加载器
  lume-mpv-stream.dll     视频/动态壁纸解码
  *.NOTICE / *.SOURCES    第三方组件声明（必须随二进制一并分发）

src/native-rebuild/       Lume 客户端源码（C++/CMake + WebView2 前端）
src/lume-shell/           LumeLite 自研外壳源码（Windows 原生）
docs/UPSTREAM-README.md   上游原始说明
BUILDING.md               构建方法
THIRD-PARTY.md            第三方组件与许可清单
SOURCE-REVISION.txt       源码版本与提交信息
CHANGES.md                本改造版相对上游的改动
ASSETS-POLICY.md          资源许可政策（字体与皮肤）
```

## 运行

1. 解压 `bin/` 到固定位置，不要放在临时目录；
2. 双击 `LumeLite.exe`；
3. 首次运行在 `%LOCALAPPDATA%\LumeLite` 生成 `shell.json`、`dock-preferences.json`；
4. 需要时在托盘菜单开关 Dock、启动台、壁纸模块。

依赖：Microsoft Edge WebView2 Runtime（Windows 10/11 一般预装）。实测双进程常驻约 300–400 MB。

## 构建

见 `BUILDING.md`。源码需要 Visual Studio 2022（MSVC v143）、CMake 3.24+ 与 Ninja，前端资源由仓库内 `ui/` 直接加载，无需额外 npm 安装。

## 已知问题

- Dock 窗口在部分缩放环境下冻结在屏幕下沿外（矩形底边超出工作区），表现为不绘制、鼠标滑入不上浮、点击无响应；
- 桌面图标可见性依赖 `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\HideIcons`，重启外壳后可能被重新置 1。

## 许可

本项目整体按 **GNU Affero General Public License v3.0** 发布，全文见 `LICENSE`。

- `src/native-rebuild/` 及其编译产物源自 Lume Desktop，版权归上游作者所有；
- `src/lume-shell/` 为本改造版新增的外壳代码，同样以 AGPL-3.0 授权；
- 仓库内所有修改均已在 `CHANGES.md` 中列明；
- 第三方组件的许可与来源见 `THIRD-PARTY.md` 及 `bin/` 下的 NOTICE 文件；
- 字体与皮肤资源的处理见 `ASSETS-POLICY.md`。

再分发二进制时，必须同时提供本仓库的完整对应源码（含全部修改），并保留上述许可与声明文件。

## 免责

非官方项目，与 Lume Desktop 及 Seelen UI 的开发者无隶属关系。仅供个人学习研究，不提供任何担保，使用风险自负。上游项目名称与商标归各自权利人所有。
