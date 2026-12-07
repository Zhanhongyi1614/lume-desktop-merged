# 资源许可政策

本仓库涉及字体、图标、皮肤等第三方素材。为保证再分发合规，处理规则如下。

## 已保留的资源

| 资源 | 位置 | 许可 | 依据 |
| --- | --- | --- | --- |
| Allura.otf | `src/native-rebuild/ui/assets/fonts/` | SIL OFL 1.1 | 字体 name 表内嵌声明：Copyright © 2011 TypeSETit, LLC, Reserved Font Name "Allura" |
| Quicksand.otf | 同上 | SIL OFL 1.1 | 字体 name 表内嵌声明：Copyright © 2011 Andrew Paglinawan, Reserved Font Name "Quicksand" |
| Font Awesome Free 7.1.0 图标 | `ui/assets/icons/` | CC BY 4.0 | 署名见 `ui/assets/sources/` |
| 上游自有图标与界面素材 | `ui/` | AGPL-3.0 | 随 Lume 本体发布 |

## 已移除的资源（本仓库不含）

| 资源 | 原位置 | 移除原因 |
| --- | --- | --- |
| Futurist Fixed-width.ttf | `ui/assets/fonts/` | 字体 name 表内嵌声明：`Copyright (c) 1992 W.S.I. All Rights Reserved. Redistribution strictly prohibited.` —— 明确禁止再分发 |
| Anurati.otf | 同上 | 版权归 Adobe Systems Incorporated / Emmeran Richard，字体内部无开源许可文本，属个人使用授权 |
| GeosansLight.ttf | 同上 | 字体内部无 license/copyright 字段，来源与授权不可考 |
| Ruthligos.ttf | 同上 | 同上 |

上游 `THIRD-PARTY.md` 亦注明：上述字体「不在 AGPL 授权范围内，再分发前请自行确认其许可」。本仓库按最保守原则处理，不随仓库分发。

## 时钟皮肤

Welfare、Mond、Inside Dream 三种时钟皮肤的**布局参数**（坐标、字号、颜色）以 CSS/JS 形式存在于 `ui/clock.css`、`ui/clock.js`，不含原作者的图片、音乐可视化、天气、播放器等美术资源。上游来源记录见 `ui/assets/sources/`：

- Welfare 1.1 —— 作者 Morteza Nasirivand；
- Mond —— 作者 Connect-R，原皮肤 `mond.rmskin`；
- Inside Dream —— 原皮肤 `inside_dream_1_0.rmskin`。

本仓库保留这三种皮肤的纯布局实现，并在本节注明来源。原作者美术资源未包含在内。如权利人对布局实现有异议，可提交 Issue，维护者会移除对应段落。

若需完全规避该风险，可删除 `ui/clock.css` 中 `welfare`、`mond`、`inside-dream` 三个选择器区块，以及 `ui/clock.js` 中对应皮肤定义，时钟将回退到默认样式。

## 上游安装包与运行期组件

- `LumeSetup-*.exe`、`wallpaper-runtime/mpv.exe`（mpv / FFmpeg / libplacebo，GPL-2.0+/LGPL）不随本仓库分发，需从上游或官方渠道获取；
- WebView2 Runtime 由微软分发，随附 `bin/WebView2-NOTICE.txt`、`bin/WebView2-LICENSE.txt`；
- Visual C++ 运行库按其可再分发条款随程序提供。
