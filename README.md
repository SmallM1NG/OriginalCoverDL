<p align="center">
  <img width="72%" src="Plugin/preview.jpg" alt="OriginalCoverDL 封面">
</p>

<p align="center"><b>OriginalCoverDL</b></p>
<p align="center">
	<a href="https://github.com/SmallM1NG/OriginalCoverDL/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/SmallM1NG/OriginalCoverDL?color=brightgreen&label=Latest&style=for-the-badge"></a>
	<img alt="JavaScript ES2020" src="https://img.shields.io/badge/JavaScript-ES2020-F7DF1E.svg?logo=javascript&logoColor=white&style=for-the-badge">
	<img alt="Windows x86 / x64" src="https://img.shields.io/badge/Windows-x86%20%2F%20x64-0078D6.svg?logo=windows&logoColor=white&style=for-the-badge">
	<a href="https://github.com/SmallM1NG/OriginalCoverDL#license"><img alt="License" src="https://img.shields.io/github/license/SmallM1NG/OriginalCoverDL?color=red&label=License&style=for-the-badge"></a>
	<a href="https://github.com/SmallM1NG/OriginalCoverDL/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/SmallM1NG/OriginalCoverDL?style=for-the-badge"></a>
</p>

<p align="center"><a href="#项目介绍">项目介绍</a> · <a href="#功能展示">功能展示</a> · <a href="#如何安装">如何安装</a> · <a href="#如何使用">如何使用</a> · <a href="#其他内容">其他内容</a> · <a href="Docs/md/CHANGELOG.md">更改日志</a></p>

---

<a id="项目介绍"></a>
## 项目介绍 ℹ️

OriginalCoverDL 是一款网易云插件 (基于BetterNCM)，可以调整网易云音乐下载歌曲时嵌入的封面尺寸。

提供三种模式：原图 / 自定义 / 网易云默认，允许用户选择下载更高质量的封面。

并且修复了网易云 2.x 版本下载播客曲目时使用错误封面源的问题。

> 本项目以 [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) 开源, 使用, 修改或分发时请遵守该协议.

> 插件仅作用于普通歌曲和播客，不对任何视频类内容生效。  
> 插件不会改变播放页封面尺寸，仅对下载的曲目生效。

<a id="功能展示"></a>
## 功能展示 ✨

默认情况下，网易云音乐按 **640 px × 系统显示缩放比例** 决定下载歌曲时嵌入的封面尺寸。

以 [《Bet You Didn't Need》](https://music.163.com/song?id=2734210695) 为例，这首歌的原始封面为 **1500 × 1500 px**。当 Windows 显示缩放为 100% 时，下载后嵌入的封面只有 640 × 640 px；调至 125% 时，封面则变为 800 × 800 px。

插件可以让你直接下载原尺寸的封面，也可以按照自定义尺寸规则调整。

![从左到右按相同比例展示：100% 缩放下的 640 px 封面、125% 缩放下的 800 px 封面和 1500 px 原图](Docs/imgs/cover-comparison.webp)

<p align="center">从左到右：<a href="Docs/imgs/cover-640.jpg">640 px（100%）</a> · <a href="Docs/imgs/cover-800.jpg">800 px（125%）</a> · <a href="Docs/imgs/cover-1500.jpg">1500 px（原图）</a></p>

---

<a id="如何安装"></a>
## 如何安装 📥

> [!WARNING]
> 仅在 **2.10.13.202675** 和 **3.1.45.205680** 上测试过，但理应支持 **2.10.x** 和 **3.1.x** 的全部子版本。

1. 直接在 BetterNCM 插件商店内搜索 `OriginalCoverDL` 并下载安装。
2. 手动下载[最新发行包](https://github.com/SmallM1NG/OriginalCoverDL/releases/latest)，将 `.plugin` 文件放入 BetterNCM 数据目录下的 `plugins` 文件夹。

---

<a id="如何使用"></a>
## 如何使用 ▶️

默认使用「原图」模式，直接获取原始尺寸的封面，不指定压缩质量。

「网易云默认」模式直接使用客户端生成的封面地址。开启「强制使用 JPEG」后，插件仍保留客户端指定的尺寸和质量。

「自定义」模式下可以设置两项数值：

- **自定义尺寸**：1–9999 的整数，默认 1000 px。
- **封面质量**：1–100 的整数，默认 100。

按回车或点击其他位置时保存。清空输入框会恢复该项的默认值；如果填写的不是整数或超出范围，则保留上次保存的值。切换到「原图」或「网易云默认」时，插件会保留这两项设置，但不会应用它们。

网易云客户端在音频标签（Tag）中始终将封面标记为 JPEG，但云端默认返回的图片可能是 PNG 等其他格式。开启「强制使用 JPEG」后，云端会先将封面转为 JPEG 再返回，使图片的实际格式与 Tag 中的标记一致。此功能用于修复部分软件的解析问题。

该选项默认关闭，三种模式均可使用。转换格式可能降低画质。已下载的曲目需要重新下载才能应用此设置。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Docs/imgs/settings.png">
    <img width="540" src="Docs/imgs/settings-light.png" alt="OriginalCoverDL 自定义封面设置及普通曲目和播客的日志示例">
  </picture>
  <br>
  v0.1.1 设置预览：<a href="Docs/imgs/settings.png">深色</a> · <a href="Docs/imgs/settings-light.png">浅色</a>
</p>

---

<a id="其他内容"></a>
## 其他内容 📚

<p align="center"><a href="Docs/md/CHANGELOG.md">更改日志</a></p>

---

### BUG 汇报 😨

请在 [GitHub Issues](https://github.com/SmallM1NG/OriginalCoverDL/issues) 描述问题和复现步骤，并提供网易云客户端、BetterNCM 和插件版本，如有更多辅助信息也请一并提供。

---

### 鸣谢 🙌

为此项目测试的朋友们

---

### LINK 🔗

<p align="center">
  <a href="https://space.bilibili.com/475951038">BILIBILI</a>
  ·
  <a href="https://github.com/std-microblock/chromatic">BetterNCM</a>
  ·
  <a href="https://github.com/BetterNCM/BetterNCM-Plugins">BetterNCM 插件商店</a>
</p>

---

### 捐赠 🧋

<p align="center">
  🥰请我喝奶茶喵 谢谢你喵🥰
</p>

<p align="center">
  <a href="https://ko-fi.com/P0Z2287YCM"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="ko-fi"></a>
</p>

<p align="center">
  <img width="420" src="https://raw.githubusercontent.com/SmallM1NG/SMTC-Plugin-for-VirtualDJ/HEAD/Docs/imgs/alipay_wechat.jpg" alt="请我喝奶茶">
</p>
