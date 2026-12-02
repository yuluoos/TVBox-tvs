# TVS — TVBox 类空壳聚合播放器（Android TV / iOS / macOS）

[![Release](https://img.shields.io/github/v/release/yuluoos/TVBox-tvs?label=release&color=blue)](https://github.com/yuluoos/TVBox-tvs/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Android%20TV%20%7C%20Android%20%7C%20iOS%20%7C%20macOS-lightgrey)](https://github.com/yuluoos/TVBox-tvs/releases/latest)
[![License](https://img.shields.io/github/license/yuluoos/TVBox-tvs?color=informational)](LICENSE)

> TVBox 类空壳聚合播放器 · Flutter 跨平台 · Android TV / 电视盒子 / iOS / iPadOS / macOS · 提供 APK / IPA / DMG 直接下载
>
> A TVBox-style shell media player built with Flutter for Android TV, iOS and macOS — no built-in content, bring your own subscription and live sources.

## 下载（最新版 1.2.10）

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Android / TV（arm64-v8a） | [GitHub 原链](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64-v8a.apk) · [GHFast（第三方加速）](https://ghfast.top/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64-v8a.apk) · [GH-Proxy（第三方加速）](https://gh-proxy.org/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64-v8a.apk) | 绝大多数手机与电视盒子 |
| Android / TV（armeabi-v7a） | [GitHub 原链](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-armeabi-v7a.apk) · [GHFast（第三方加速）](https://ghfast.top/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-armeabi-v7a.apk) · [GH-Proxy（第三方加速）](https://gh-proxy.org/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-armeabi-v7a.apk) | 按设备架构选择 |
| Android / TV（x86_64） | [GitHub 原链](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.apk) · [GHFast（第三方加速）](https://ghfast.top/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.apk) · [GH-Proxy（第三方加速）](https://gh-proxy.org/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.apk) | 按设备架构选择 |
| iOS / iPadOS | [自签名 IPA（GitHub）](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-selfsign-1.2.10.ipa) · [GHFast（第三方加速）](https://ghfast.top/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-selfsign-1.2.10.ipa) · [GH-Proxy（第三方加速）](https://gh-proxy.org/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-selfsign-1.2.10.ipa) | 需自行签名侧载（如爱思、巨魔、AltStore、自签 API） |
| macOS（Apple Silicon） | [DMG（GitHub）](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64.dmg) · [GHFast（第三方加速）](https://ghfast.top/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64.dmg) · [GH-Proxy（第三方加速）](https://gh-proxy.org/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64.dmg) | 首次打开需在「隐私与安全性」中放行 |
| macOS（Intel） | [DMG（GitHub）](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.dmg) · [GHFast（第三方加速）](https://ghfast.top/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.dmg) · [GH-Proxy（第三方加速）](https://gh-proxy.org/https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.dmg) | 首次打开需在「隐私与安全性」中放行 |

GitHub 下载慢时可尝试表中的第三方加速；速度因地区和运营商而异，失败可切换线路。下载后请核对文末 SHA-256。

> **Android 升级须知**　官方 1.2.8 起使用同一签名，可覆盖安装并保留本地数据。1.2.7 及更早官方版本的签名密钥已丢失，升级前请先保存订阅地址和需要保留的信息，再卸载旧版、安装新版。卸载会清除本机订阅配置、播放记录和设置。

### 加入 TG 群

扫码加入 TG 群，获取使用交流、问题反馈与更新通知。

<img src="docs/assets/tg-group-qr.jpeg" alt="TVS TG 群二维码" width="280">

全部版本见 [Releases 页面](https://github.com/yuluoos/TVBox-tvs/releases)；最新版 SHA-256 校验值见文末[最新版本](#最新版本)。
也可以访问下载页：**<https://yuluoos.github.io/TVBox-tvs/>**

安装与配置指南（下载页子页面）：
[iOS / iPadOS 侧载 IPA](https://yuluoos.github.io/TVBox-tvs/ios-ipa.html) ·
[电视盒子 / Android TV 装 APK](https://yuluoos.github.io/TVBox-tvs/android-tv.html) ·
[macOS 安装 DMG](https://yuluoos.github.io/TVBox-tvs/macos.html) ·
[羊壳（PeekPro）订阅导入](https://yuluoos.github.io/TVBox-tvs/peekpili.html) ·
[直播源导入（M3U / TXT / JSON）](https://yuluoos.github.io/TVBox-tvs/live.html)

---

TVS 是一款跨平台空壳聚合播放器，支持 Android 手机、Android TV / 电视盒子、iPhone、iPad 和 macOS（Apple Silicon 和 Intel）。在同一个应用中浏览站点、聚合搜索、观看点播与直播，也可以后台听剧、听音乐，或浏览源提供的云盘目录和文件。

**应用本体不内置任何内容、频道或数据源**。使用前需自行导入羊壳（PeekPro）订阅或直播源；支持通过链接或本地文件导入订阅配置。内容、可用线路及云盘功能取决于导入的源。

本仓库用于管理 TVS 的打包产物（IPA / APK / DMG），最新版本信息见文末。

有功能建议或使用中遇到问题，欢迎通过 [Issues](https://github.com/yuluoos/TVBox-tvs/issues) 反馈问题，或到 [Discussions](https://github.com/yuluoos/TVBox-tvs/discussions) 提想法与交流使用经验。

---

## 空壳设计说明

- 首次启动无任何内容，需在"订阅"页导入订阅配置；**仅支持羊壳（PeekPro）订阅**，其他格式的订阅不保证可用。
- 站点、分类、搜索结果、直播频道等全部来自用户导入的源，卸载配置即恢复空壳状态。
- 应用不提供、不推荐、不分发任何内容源，仅作为个人学习与技术研究用途。

## 功能介绍

### 订阅与源管理

- 支持通过链接或本地文件导入羊壳（PeekPro）订阅，多订阅管理与切换。
- 内嵌本地服务运行 Node.js 类型 spider 站点，支持独立悦听音频源。
- 应用前后台切换时检测并恢复本地服务。

### 点播（VOD）
- **首页**：按当前配置的站点展示分类与推荐列表。
- **聚合搜索**：跨站点并发搜索，统一展示结果。
- **详情页**：剧集解析与展示，支持多线路 / 多集数结构。
- **解析播放**：支持播放地址解析（parse 接口），自动处理嗅探与防盗链请求头。

### 播放器

- 视频播放采用 **yl_player 原生播放组件**，支持点播与直播；具体媒体格式兼容性取决于设备、平台与源。
- **片头片尾跳过**：按剧集记忆片头 / 片尾跳过秒数，本地持久化。
- **m3u8 广告过滤**：对适用的点播播放列表过滤疑似广告分片，不保证所有源均可过滤。
- **播放历史与断点续播**：自动记录观看进度，随时接续播放。
- 支持倍速、画面比例切换、亮度 / 音量手势调节和播放时屏幕常亮。
- 加载与缓冲时显示播放状态和下载速度，全屏轻点空白区域可收起控制层。

### 直播（Live）

- 支持导入直播源，自动识别 **M3U / TXT（#genre# 分组）/ JSON** 三种格式。
- 频道分组浏览、台标显示、独立直播播放器，支持多线路切换与播放模式选择。
- 支持脚本与 RTMP 直播来源；刷新失败时保留已有频道，并提供错误提示。

### 听剧模式（音频播放）

- 独立音频播放页与全局迷你播放条，可后台播放（audio_service），息屏听剧。
- 支持音频选集、播放模式切换与小说定时停止；音乐可展示匹配到的封面与歌词。

### 云盘与文件预览

- 支持浏览源提供的云盘目录、打开媒体文件。
- 支持图片、PDF 与文本文件预览，具体内容由导入的源提供。

### 本地代理服务
- 内置本地 HTTP 代理：图片防盗链代理、请求头转发、m3u8 过滤。

### TV / 遥控器适配
- 支持 D-pad 遥控器按键导航、焦点选择和播放菜单操作，适配 Android TV 与电视盒子。

### 其他
- 播放历史管理页、设置中心（含各功能项细分设置）。
- 订阅配置与播放记录保存在设备上；在线播放和内容查询需要网络连接。

## 技术栈

基于 Flutter（Dart）开发；视频播放使用 yl_player，音频播放使用 just_audio 与 audio_service，源运行依托本地 Node.js 服务，配置与记录使用 Isar 数据库和安全存储。

## 关键词 / Keywords

TVBox、tvbox 类客户端、空壳播放器、聚合播放器、电视盒子应用、Android TV 播放器、ATV apk、TV 版播放器、遥控器 D-pad 适配、羊壳、PeekPro 订阅、直播源播放器、M3U / IPTV 播放器、Flutter 播放器、yl_player、后台听剧、云盘浏览、nodejs spider 爬虫源、自签名 IPA、iOS 侧载、macOS DMG。

`tvbox` `android-tv` `iptv-player` `m3u` `flutter` `yl-player` `ipa` `apk` `dmg` `self-signed-ipa` `shell-player`

## 反馈与建议

- 报告 Bug / 提交问题：[GitHub Issues](https://github.com/yuluoos/TVBox-tvs/issues)（请附上系统版本、应用版本与复现步骤）
- 功能建议 / 使用交流：[GitHub Discussions](https://github.com/yuluoos/TVBox-tvs/discussions)

## 免责声明

本应用为空壳聚合播放器，不含任何内容与数据源。仅供个人学习、技术研究使用，请在遵守当地法律法规的前提下使用。

---

## 最新版本

### iOS（IPA）

| 版本 | 文件 | 大小 | SHA-256 | 打包日期 |
| --- | --- | --- | --- | --- |
| 1.2.10 (build 3) | [tvs-selfsign-1.2.10.ipa](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-selfsign-1.2.10.ipa) | 34 MB | `e9cff1fc812ed19fdfa08e473629d421d24d5110ccccb17f52808d0b2cd170ab` | 2026-12-02 |

- IPA 为自签名（selfsign）Release 构建
- 每个发布版本均对应一个 git tag
- 所有产物统一发布在 [GitHub Releases](https://github.com/yuluoos/TVBox-tvs/releases)，仓库内不再存放二进制文件

### Android（APK）

按 ABI 分包，请按设备架构选择；绝大多数手机与电视盒子用 **arm64-v8a**。

| 版本 | ABI | 文件 | 大小 | SHA-256 | 打包日期 |
| --- | --- | --- | --- | --- | --- |
| 1.2.10 (build 3，versionCode 2003) | arm64-v8a | [tvs-1.2.10-arm64-v8a.apk](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64-v8a.apk) | 32 MB | `c40f551348769d3aec2178221082cabea73696d686af2049c2573218481b31ce` | 2026-12-02 |
| 1.2.10 (build 3，versionCode 1003) | armeabi-v7a | [tvs-1.2.10-armeabi-v7a.apk](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-armeabi-v7a.apk) | 31 MB | `9e922bf696e0b87c867d86092afc9ce22e3f231793ab7cdb8e0f7b685cf7619b` | 2026-12-02 |
| 1.2.10 (build 3，versionCode 4003) | x86_64 | [tvs-1.2.10-x86_64.apk](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.apk) | 34 MB | `80c18b33ed0de04d2779d520fd84449dcc0ede3327886c7537b849adcc5e321d` | 2026-12-02 |

- 最低支持 Android 7.0（API 24），targetSdk 36
- APK 为 Release 构建，使用调试密钥签名，仅供侧载安装
- nodejs-mobile 上游无 32 位 x86 产物，故不提供 x86 包
- native 库采用压缩打包（`useLegacyPackaging`），安装时由系统解压，设备上会额外占用约 80 MB

### macOS（DMG）

| 版本 | 文件 | 大小 | SHA-256 | 打包日期 |
| --- | --- | --- | --- | --- |
| 1.2.10 (build 3) | [tvs-1.2.10-arm64.dmg](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-arm64.dmg) | 37 MB | `4b132c9485a197bef09619ecb58fe4130a6afda1b60eba2ca99b6648c14afda1` | 2026-12-02 |
| 1.2.10 (build 3) | [tvs-1.2.10-x86_64.dmg](https://github.com/yuluoos/TVBox-tvs/releases/download/v1.2.10/tvs-1.2.10-x86_64.dmg) | 42 MB | `094f49b637abb1411fed25981f8cf4d80dcb2d27a3be7fd6812e436bde44e92d` | 2026-12-02 |

- M 系列 Mac 下载 arm64 DMG，Intel Mac 下载 x86_64 DMG。两者均内置对应架构的 Node 运行时。
- 内置脚本运行时按 macOS 13 构建，建议使用 macOS 13 或更高版本。DMG 挂载需要 macOS 10.15 或更高版本。
- 应用为 ad-hoc 自签名，首次打开会被 Gatekeeper 拦截；请在「访达」中右键点击 → 打开，或到「系统设置 → 隐私与安全性」中允许

### 1.2.10 更新内容

- 新增 Intel Mac（x86_64）安装包。M 系列 Mac 请下载 arm64 版，两种安装包均内置对应架构的 Node 运行时。
- 点播支持蓝光和 DVD ISO 播放，可用遥控器切换音轨。改进哔哩哔哩 DASH 音视频播放和字幕加载失败提示。
- 修复电视盒子上订阅二维码访问和遥控器焦点问题，修复 Android 媒体通知图标在发布版中缺失的问题。
- 修复 iPhone 从横屏点播或直播退出后偶尔无法恢复竖屏的问题。平板全屏切换按钮移至播放器底部控制栏。
- 改进直播源错误提示、切换点播源时的连接清理，以及音频重试时的缓冲提示。
- **Android 升级须知**　官方 1.2.8 起使用同一签名，可覆盖安装并保留本地数据。1.2.7 及更早官方版本的签名密钥已丢失，升级前请先保存订阅地址和需要保留的信息，再卸载旧版、安装新版。卸载会清除本机订阅配置、播放记录和设置。
