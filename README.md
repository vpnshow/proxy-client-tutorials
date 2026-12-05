<a id="proxy-client-tutorials"></a>

# 翻墙软件与科学上网客户端教程：Windows、Android、macOS、iOS、Linux

[Eoht 原文](https://eoht.net/serve/antiwall/summary)

本页按设备系统整理常被统称为“翻墙软件”“梯子软件”或“VPN 客户端”的代理工具，并链接到 Clash、v2rayN、Shadowrocket 等客户端的下载、机场订阅导入、节点切换和规则配置教程。这类客户端本身通常不提供线路；使用机场服务时仍需导入订阅或手动添加代理节点，并确认客户端支持相应的订阅格式与协议。它们与一键登录的商业 VPN 并不完全相同。

已有机场套餐时，登录服务商的用户中心，复制与所选客户端格式匹配的**订阅地址**。还没有订阅地址时，可先[比较机场套餐与价格](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)，或通过[机场卡片汇总](https://eoht.net/serve/airport/cards)筛选流量与通用订阅支持；下单前再到[机场优惠码汇总](https://eoht.net/serve/airport/coupons)核对折扣条件。购买后按设备选择下方客户端完成导入。

<a id="choose-client-by-profile"></a>

## 先核对订阅格式与接管方式

| 客户端类型 | 订阅/配置要点 | 使用前检查 |
| --- | --- | --- |
| Clash Verge Rev、Clash Party、FlClash、Clash Mi、CMFA | 使用对应版本支持的 Clash/Mihomo YAML | 系统代理、TUN 或手机 VPN 是否启用；规则由实际配置决定 |
| v2rayN | 选择 v2rayN 支持的订阅/节点 URI | 下载正确系统与架构的包；本站步骤为 Windows 示例 |
| NekoBox for Android | 多格式订阅主要解析节点，不迁入原订阅的分流规则 | 原项目已归档，历史版本见原项目 Releases；部分协议需插件 |
| Surfboard | 使用其支持的 Surge 风格配置 | 不直接导入 Clash YAML；核对字段兼容性 |
| Shadowrocket | 节点订阅与规则配置分别管理 | 付费与系统要求见 App Store；VPN 连接后检查请求 |
| Quantumult X | 节点资源、策略组与分流资源分别配置 | 付费与设备条件见 App Store；使用兼容格式 |
| Loon | 导入 Loon 完整配置，或将节点订阅加入现有配置 | 选择策略组中的节点，再查看请求命中的规则 |
| Surge | 使用 Surge 完整配置，或在策略组中引用 Surge 格式的外部节点列表 | iPhone、iPad 开启 VPN，Mac 可选择系统代理或增强模式 |
| Stash | 使用兼容的 Stash/Clash YAML 配置，或通过远程代理集单独更新节点 | 确认策略组引用了节点，并检查目标请求使用的策略 |
| Egern | YAML 模板提供结构，外部策略接入节点订阅 | 免费下载/内购条件见 App Store；检查外部策略和规则 |

下面各篇给出原项目或开发者下载入口。截图是既有界面示例，本次未在所有平台逐版本安装测试；下载时以发行页或 App Store 的兼容要求为准。延迟测试、VPN 图标和“已连接”均不能单独证明目标服务可用，还应检查真实请求与命中规则。

<a id="windows-proxy-clients"></a>

## Windows 客户端

| 客户端 | 说明 | 教程 |
| --- | --- | --- |
| <img src="https://i.eoht.net/logo/clash-verge-rev.webp" alt="" width="24" height="24"> Clash Verge Rev | Clash Verge Rev 基于 Mihomo 内核，代理功能强大，界面简洁易用并且支持自定义主题，是一个功能全面并且操作方便的强大客户端。 | [GitHub 教程](https://github.com/vpnshow/clash-verge-rev) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-verge-rev) |
| <img src="https://i.eoht.net/logo/v2rayn.webp" alt="" width="24" height="24"> v2rayN | 支持 Xray、sing-box 等多核心和多种代理协议；项目跨平台，本页教程以 Windows 操作为例 | [GitHub 教程](https://github.com/vpnshow/v2rayn) · [Eoht 原文](https://eoht.net/serve/antiwall/v2rayn) |
| <img src="https://i.eoht.net/logo/clash-party.webp" alt="" width="24" height="24"> clash-party | 基于Mihomo核心的新一代网络代理工具，界面简介清晰，功能强大。支持所有主要桌面操作系统，能广泛满足不同用户的需求 | [GitHub 教程](https://github.com/vpnshow/clash-party) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-party) |
| <img src="https://i.eoht.net/logo/flclash.webp" alt="" width="24" height="24"> FlClash | 基于 ClashMeta(Mihomo) 核心的网络代理工具，它的界面基于 Material You 设计，简单易用，开源且无广告。 | [GitHub 教程](https://github.com/vpnshow/flclash) · [Eoht 原文](https://eoht.net/serve/antiwall/flclash) |
| <img src="https://i.eoht.net/logo/stash.webp" alt="" width="24" height="24"> Stash（早期版） | 适用于 Windows 11 x64。可导入 YAML 配置并按规则分流。 | [GitHub 下载说明](https://github.com/vpnshow/stash#stash-download) · [Eoht 原文](https://eoht.net/serve/antiwall/stash#stash-download) |

<a id="android-proxy-clients"></a>

## Android 客户端

| 客户端 | 说明 | 教程 |
| --- | --- | --- |
| <img src="https://i.eoht.net/logo/surfboard.webp" alt="" width="24" height="24"> Surfboard | Android 代理工具，使用 Surge 风格配置；支持字段与协议以 Surfboard 文档为准。 | [GitHub 教程](https://github.com/vpnshow/surfboard) · [Eoht 原文](https://eoht.net/serve/antiwall/surfboard) |
| <img src="https://i.eoht.net/logo/clash-meta-for-android.webp" alt="" width="24" height="24"> Clash meta For Android | 基于mihomo内核开发。CMFA支持多种流行的代理协议，包括V2Ray、Trojan、Shadowsocks(R)和Socks等，可以满足不同用户在网络安全和隐私保护方面的需求。 | [GitHub 教程](https://github.com/vpnshow/clash-meta-for-android) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-meta-for-android) |
| <img src="https://i.eoht.net/logo/nekobox.webp" alt="" width="24" height="24"> NekoBox | 原项目已归档，旧版用户可查阅订阅导入、协议插件与路由设置。 | [GitHub 教程](https://github.com/vpnshow/nekobox) · [Eoht 原文](https://eoht.net/serve/antiwall/nekobox) |
| <img src="https://i.eoht.net/logo/clashmi.webp" alt="" width="24" height="24"> Clash Mi | 导入 Mihomo 配置，选择策略组节点，并在 Android 上授权 VPN 连接。 | [GitHub 教程](https://github.com/vpnshow/clash-mi) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-mi) |
| <img src="https://i.eoht.net/logo/flclash.webp" alt="" width="24" height="24"> FlClash | 基于 ClashMeta(Mihomo) 核心的网络代理工具，它的界面基于 Material You 设计，简单易用，开源且无广告。 | [GitHub 教程](https://github.com/vpnshow/flclash) · [Eoht 原文](https://eoht.net/serve/antiwall/flclash) |
| <img src="https://i.eoht.net/logo/stash.webp" alt="" width="24" height="24"> Stash（抢先体验版） | 适用于 Android 7.0 及以上，可从 Google Play 获取。 | [GitHub 下载说明](https://github.com/vpnshow/stash#stash-download) · [Eoht 原文](https://eoht.net/serve/antiwall/stash#stash-download) |

<a id="macos-proxy-clients"></a>

## macOS 客户端

安装 v2rayN 时，请从[官方发行页](https://github.com/2dust/v2rayN/releases)选择与 Mac 芯片匹配的安装包。下方 v2rayN 教程的操作截图来自 Windows。

| 客户端 | 说明 | 教程 |
| --- | --- | --- |
| <img src="https://i.eoht.net/logo/clash-verge-rev.webp" alt="" width="24" height="24"> Clash Verge Rev | Clash Verge Rev 基于 Mihomo 内核，代理功能强大，界面简洁易用并且支持自定义主题，是一个功能全面并且操作方便的强大客户端。 | [GitHub 教程](https://github.com/vpnshow/clash-verge-rev) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-verge-rev) |
| <img src="https://i.eoht.net/logo/clash-party.webp" alt="" width="24" height="24"> Clash Party | 基于Mihomo核心的新一代网络代理工具，界面简介清晰，功能强大。支持所有主要桌面操作系统，能广泛满足不同用户的需求。 | [GitHub 教程](https://github.com/vpnshow/clash-party) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-party) |
| <img src="https://i.eoht.net/logo/flclash.webp" alt="" width="24" height="24"> FlClash | 导入 Clash/Mihomo 订阅，选择节点并设置 macOS 系统代理或 TUN。 | [GitHub 教程](https://github.com/vpnshow/flclash) · [Eoht 原文](https://eoht.net/serve/antiwall/flclash) |
| <img src="https://i.eoht.net/logo/v2rayn.webp" alt="" width="24" height="24"> v2rayN | 支持 Xray、sing-box 等核心，可导入订阅或单个节点。 | [GitHub 教程](https://github.com/vpnshow/v2rayn) · [Eoht 原文](https://eoht.net/serve/antiwall/v2rayn) |
| <img src="https://i.eoht.net/logo/loon.webp" alt="" width="24" height="24"> Loon for Mac（邀请测试） | 已有 iOS 版的用户可按开发者说明获取测试码，安装 Mac 版并启用网络扩展。 | [GitHub 下载说明](https://github.com/vpnshow/loon#loon-download) · [Eoht 原文](https://eoht.net/serve/antiwall/loon#loon-download) |
| <img src="https://i.eoht.net/logo/surge.webp" alt="" width="24" height="24"> Surge Mac | 通过系统代理或增强模式接管流量，在 Dashboard 中查看请求命中的规则。 | [GitHub 教程](https://github.com/vpnshow/surge) · [Eoht 原文](https://eoht.net/serve/antiwall/surge) |
| <img src="https://i.eoht.net/logo/stash.webp" alt="" width="24" height="24"> Stash for Mac | 支持 Apple 芯片和 Intel Mac，可沿用兼容的 YAML 配置。Mac 版单独授权。 | [GitHub 下载说明](https://github.com/vpnshow/stash#stash-download) · [Eoht 原文](https://eoht.net/serve/antiwall/stash#stash-download) |

<a id="ios-proxy-clients"></a>

## iOS 客户端

iPhone 和 iPad 可按下方教程导入订阅。Apple TV 用户也可在 Loon、Surge 和 Stash 教程的下载说明中查看 tvOS 入口。

| 客户端 | 说明 | 教程 |
| --- | --- | --- |
| <img src="https://i.eoht.net/logo/clashmi.webp" alt="" width="24" height="24"> Clash Mi | 基于强大 Mihomo 核心的、易于上手的代理客户端，特别为希望快速使用机场订阅、享受智能分流和隧道代理的用户设计 | [GitHub 教程](https://github.com/vpnshow/clash-mi) · [Eoht 原文](https://eoht.net/serve/antiwall/clash-mi) |
| <img src="https://i.eoht.net/logo/Shadowrocket.webp" alt="" width="24" height="24"> Shadowrocket | Shadowrocket是ios平台上较早出现的支持SS/SSR/V2ray协议的客户端，坊间称之为“小火箭”。 | [GitHub 教程](https://github.com/vpnshow/shadowrocket) · [Eoht 原文](https://eoht.net/serve/antiwall/shadowrocket) |
| <img src="https://i.eoht.net/logo/qx.webp" alt="" width="24" height="24"> Quantumult X | Quantumult X 简称“圈X”，是一款功能强大的网络工具，目前支持的协议： SS/SSR、V2Ray、VLESS、Trojan、HTTP(S) | [GitHub 教程](https://github.com/vpnshow/quantumult-x) · [Eoht 原文](https://eoht.net/serve/antiwall/quantumult-x) |
| <img src="https://i.eoht.net/logo/egern.svg" alt="" width="24" height="24"> Egern | Egern 是一款功能丰富且强大的网络工具，专门用于代理、拦截和修改网络流量。 | [GitHub 教程](https://github.com/vpnshow/egern) · [Eoht 原文](https://eoht.net/serve/antiwall/egern) |
| <img src="https://i.eoht.net/logo/loon.webp" alt="" width="24" height="24"> Loon | 导入节点订阅或完整配置，在策略组中选择节点并检查请求记录。 | [GitHub 教程](https://github.com/vpnshow/loon) · [Eoht 原文](https://eoht.net/serve/antiwall/loon) |
| <img src="https://i.eoht.net/logo/surge.webp" alt="" width="24" height="24"> Surge iOS | 导入 Surge 配置，开启 VPN 后查看每个请求的匹配规则和出口。 | [GitHub 教程](https://github.com/vpnshow/surge) · [Eoht 原文](https://eoht.net/serve/antiwall/surge) |
| <img src="https://i.eoht.net/logo/stash.webp" alt="" width="24" height="24"> Stash | 导入 Stash 或兼容的 Clash YAML 配置，在策略组中切换节点。 | [GitHub 教程](https://github.com/vpnshow/stash) · [Eoht 原文](https://eoht.net/serve/antiwall/stash) |

<a id="linux-proxy-clients"></a>

## Linux 客户端

[v2rayN](https://github.com/2dust/v2rayN/releases)、[FlClash](https://eoht.net/serve/antiwall/flclash)、[Clash Verge Rev](https://eoht.net/serve/antiwall/clash-verge-rev)和 [Clash Party](https://eoht.net/serve/antiwall/clash-party)提供 Linux 发行入口。选择与你的发行版、CPU 架构及桌面环境匹配的包，TUN 权限与服务安装按该客户端文档处理。

Linux 应用是否遵循桌面系统代理各不相同。先确认请求进入客户端，再判断规则与节点；不要将 Windows 托盘操作、macOS 权限提示或 Android VPN 设置直接套用到 Linux。
