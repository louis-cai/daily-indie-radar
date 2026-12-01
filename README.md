# Indie Radar | 出海与独立开发每日情报

[![Telegram](https://img.shields.io/badge/Telegram-@IndieRadarPro-blue?logo=telegram)](https://t.me/IndieRadarPro) [![Website](https://img.shields.io/badge/Website-radar.everythingisok.top-indigo)](https://radar.everythingisok.top) ![Auto Update](https://img.shields.io/badge/Daily_Update-Automated-green)

> 专为全球出海开发者、独立黑客（Indie Hackers）与技术创业者打造的 90% 降噪情报站。每日自动监控全球主流社区（Product Hunt、Reddit、V2EX、GitHub、Hacker News 等），严格经过多维价值与商业可行性评分漏斗，仅沉淀并同步评分 >= 70 分的硬核优质项目、开源基建与变现复盘。

---

## 今日精选 (Today's Top Signals) · 2026-12-01

### 1. [Dictate 开源：iPhone 端全本地的听写键盘，语音转文字并自动清理口头语](https://github.com/satviksinha/dictate)

- **原标题 / Original**: Show HN: Dictate, an iPhone dictation keyboard that cleans up text on-device
- **评分 / Signal Score**: ⭐ `76.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#移动端` `#AI工具` `#开源/仓库` `#独立开发` `#Hacker News` `#GitHub`
- **💡 核心概要 / What It Is**: 一个开源 iPhone 听写键盘，语音说完后自动去掉 um、uh 等口头语，修正标点并排版列表，输入到任意应用。
- **💰 商业模式与变现 / Business Logic**: 定位为云听写应用（如 Wispr Flow）的隐私替代方案，语音转写和文本清理全部在手机本地完成，不上传服务器。
- **🎯 推荐与借鉴 / Takeaway**: 作者开源了一个全本地运行的 iPhone 听写键盘，正文详细给出架构取舍、iOS 限制和实测数据，工程参考价值较高。

### 2. [gogo-baton v0.1.0 上线：防 Claude Code 冷缓存重写烧钱的接力小工具](https://www.v2ex.com/t/1261306#reply0)

- **原标题 / Original**: 写了个 Claude Code 的小工具 gogo-baton，防离开几分钟回来冷缓存烧钱
- **评分 / Signal Score**: ⭐ `74.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#CLI` `#自动化` `#非AI/通用工具` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: 一个基于 Claude Code 原生 Hooks 的小工具 gogo-baton，解决按量 API 模式下离开几分钟后 prompt cache 过期、一句话触发十几万 token 冷重写的问题。
- **🎯 推荐与借鉴 / Takeaway**: 针对 Claude Code 按量 API 冷缓存重写烧钱的痛点，给出可落地的缓存接力方案与费用拦截思路。

### 3. [RemoHop 开源：一个 Go 程序包揽远程桌面、终端、文件与 VPN，可自建服务器免账号](https://www.v2ex.com/t/1261344#reply0)

- **原标题 / Original**: RemoHop：开源的点对点远程控制工具，远程桌面 / 终端 / 文件 / VPN 一个 Go 程序全包，可自建服务器，不需要账号
- **评分 / Signal Score**: ⭐ `73.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#桌面端` `#移动端` `#非AI/通用工具` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: RemoHop 是一个开源（AGPL-3.0）的点对点远程控制工具，一个静态链接的 Go 程序 remohop 同时充当命令行客户端、被控机守护进程、汇合服务器、浏览器网关和 MCP 服务器，覆盖远程桌面、交互式 shell、文件同步、端口转发和会话内 VPN。
- **🎯 推荐与借鉴 / Takeaway**: 单二进制 Go 程序把远程桌面、终端、文件和 VPN 打包，自建服务器免账号，工程整合思路值得借鉴。

### 4. [File Browser 归档后由开源分支 File Browser Quantum 接棒并发布 2.0 稳定版](https://www.appinn.com/file-browser-quantum/)

- **原标题 / Original**: 15 岁开发，3.58 万 Star，开源文件管理器 File Browser 的告别与新生：File Browser Quantum
- **评分 / Signal Score**: ⭐ `73.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#独立开发` `#GitHub`
- **💡 核心概要 / What It Is**: 获得 3.58 万 Star 的开源网页文件管理器 File Browser 已于 2026 年 8 月 31 日归档，其社区分支 File Browser Quantum 发布 2.0 稳定版继续维护。

### 5. [CleanBit 1.0.1 上架 Mac App Store：开发者Mac磁盘清理，删前讲清每项影响](https://www.v2ex.com/t/1261303#reply0)

- **原标题 / Original**: 写了个 Mac App Store 沙盒磁盘清理工具 CleanBit：删之前说清每项影响（附终身码）
- **评分 / Signal Score**: ⭐ `71.0` / 100 | **分类**: 🚀 新出海产品 / Products
- **标签 / Tags**: `#新出海产品` `#桌面端` `#独立开发` `#非AI/通用工具` `#V2EX`
- **💡 核心概要 / What It Is**: 一款原生 SwiftUI 开发的 Mac 沙盒磁盘清理工具 CleanBit，上架 Mac App Store，扫描、分析和前 2 次清理免费。
- **💰 商业模式与变现 / Business Logic**: 针对市面清理器只给大总数和一键清理、删了什么全靠盲猜的痛点，把结果分成建议清理、需要确认（默认移废纸篓可放回）、仅展示三档，逐项标明删除影响，并在删前做路径与文件身份校验。

### 6. [nnStream v0.2.3 发布：开源 Windows 到 Mac 局域网串流，支持 4K 120Hz HDR](https://www.v2ex.com/t/1261141#reply0)

- **原标题 / Original**: nnStream v0.2.3：一款开源 Windows -> Mac 局域网串流应用（免配置虚拟屏 / 原生鼠标手感 / 4K 120Hz HDR）
- **评分 / Signal Score**: ⭐ `71.0` / 100 | **分类**: 🚀 新出海产品 / Products
- **标签 / Tags**: `#新出海产品` `#开源/仓库` `#桌面端` `#非AI/通用工具` `#V2EX` `#GitHub`
- **💡 核心概要 / What It Is**: 开发者 nachr 发布 nnStream v0.2.3，一款开源的 Windows 到 Mac 局域网串流应用，Windows 端推流、macOS 端接收。针对无头虚拟屏配置繁琐、鼠标手感和高码率画质不稳等问题，把虚拟屏、多主机管理、Wake-on-LAN 远程开关机做成开箱可用。
- **🎯 推荐与借鉴 / Takeaway**: 作者把无头虚拟屏、低延迟串流和鼠标手感一并补齐，自建桌面串流工具的工程取舍可作参考。

### 7. [Yesman v1.1.0 上架：免装电脑端的 iOS 远控 Mac 工具，30 秒直连系统原生屏幕共享](https://www.v2ex.com/t/1261111#reply0)

- **原标题 / Original**: 把自研 Mac 受控端砍了：写了个免装电脑端、30 秒直连系统原生「屏幕共享」的 iOS 远控 Yesman（支持虚拟高分屏 / 半透明全键盘 / 画中画盯 AI）
- **评分 / Signal Score**: ⭐ `71.0` / 100 | **分类**: 🚀 新出海产品 / Products
- **标签 / Tags**: `#新出海产品` `#独立开发` `#移动端` `#AI工具` `#非AI/通用工具` `#V2EX`
- **💡 核心概要 / What It Is**: iOS 远控应用 Yesman，v1.1.0 砍掉自研 Mac 受控端，直连 macOS 自带的屏幕共享功能，手机 30 秒连上 Mac，主打远程盯终端和 AI Agent 长任务。
- **🎯 推荐与借鉴 / Takeaway**: 作者讲清了为何放弃自研电脑端、改用 macOS 原生屏幕共享的技术取舍，对做远控类小工具的开发者有工程借鉴。

### 8. [FujiKit 开源：Fujifilm X 系列协议规范、Swift SDK 与 macOS CLI](https://github.com/maam00/fujikit)

- **原标题 / Original**: FujiKit – Open-source Fujifilm X-series protocol spec, Swift SDK, and CLI
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#非AI/通用工具` `#GitHub` `#Hacker News`
- **💡 核心概要 / What It Is**: FujiKit 是一套开源的 Fujifilm X 系列相机工具，包含 Swift SDK、macOS CLI（fuji）和完整的 USB/蓝牙/Wi-Fi 私有协议规范。

### 9. [usb2shell（CVE-2026-98232）：插一个 USB 设备即可在 Linux 上拿到 root](https://usb2shell.com/)

- **原标题 / Original**: Usb2shell: Root on Linux from a USB Plug-In
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 📖 实操复盘与指南 / Case Study
- **标签 / Tags**: `#安全/对齐` `#非AI/通用工具` `#开源/仓库` `#GitHub`
- **💡 核心概要 / What It Is**: Drivesec 披露的 Linux 内核 SCSI/CDL 漏洞 CVE-2026-98232，攻击者插入特制 USB 设备即可在自动扫描阶段泄露内核栈并实现 root 命令执行。

### 10. [modelprice 更新：账单体检与调价追踪，覆盖今日生效的 Gemini 涨价 100%](https://www.v2ex.com/t/1261213#reply0)

- **原标题 / Original**: LLM 比价站更新：账单体检 + 调价追踪（今天生效的 Gemini 涨价 100% 也在里面）
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 🚀 新出海产品 / Products
- **标签 / Tags**: `#产品更新` `#AI工具` `#独立开发`
- **💡 核心概要 / What It Is**: modelprice，一个用 WebDev Arena 分数作能力底线、帮开发者找门槛内最便宜 LLM API 的比价站，本次更新了三个功能。
- **🎯 推荐与借鉴 / Takeaway**: 作者围绕多订阅比价的真实痛点做了账单体检与调价追踪，可参考其把价格数据结构化并自动判定性价比的思路。

---

## 历史归档 (Historical Archives)

- [📅 2026-12-01 情报精选 (10 篇)](archives/2026-12-01.md)
- [📅 2026-11-30 情报精选 (12 篇)](archives/2026-11-30.md)
- [📅 2026-11-29 情报精选 (15 篇)](archives/2026-11-29.md)
- [📅 2026-11-28 情报精选 (11 篇)](archives/2026-11-28.md)
- [📅 2026-11-27 情报精选 (13 篇)](archives/2026-11-27.md)
- [📅 2026-11-26 情报精选 (12 篇)](archives/2026-11-26.md)
- [📅 2026-11-25 情报精选 (10 篇)](archives/2026-11-25.md)
- [📅 2026-11-24 情报精选 (14 篇)](archives/2026-11-24.md)
- [📅 2026-11-23 情报精选 (14 篇)](archives/2026-11-23.md)
- [📅 2026-11-22 情报精选 (10 篇)](archives/2026-11-22.md)
- [📅 2026-11-21 情报精选 (8 篇)](archives/2026-11-21.md)
- [📅 2026-11-20 情报精选 (11 篇)](archives/2026-11-20.md)
- [📅 2026-11-19 情报精选 (9 篇)](archives/2026-11-19.md)
- [📅 2026-11-18 情报精选 (6 篇)](archives/2026-11-18.md)
- [📅 2026-11-17 情报精选 (13 篇)](archives/2026-11-17.md)
- [📅 2026-11-16 情报精选 (10 篇)](archives/2026-11-16.md)
- [📅 2026-11-14 情报精选 (10 篇)](archives/2026-11-14.md)
- [📅 2026-11-13 情报精选 (12 篇)](archives/2026-11-13.md)
- [📅 2026-11-12 情报精选 (5 篇)](archives/2026-11-12.md)
- [📅 2026-11-11 情报精选 (7 篇)](archives/2026-11-11.md)
- [📅 2026-11-10 情报精选 (5 篇)](archives/2026-11-10.md)
- [📅 2026-11-09 情报精选 (12 篇)](archives/2026-11-09.md)
- [📅 2026-11-08 情报精选 (5 篇)](archives/2026-11-08.md)
- [📅 2026-11-07 情报精选 (8 篇)](archives/2026-11-07.md)
- [📅 2026-11-06 情报精选 (8 篇)](archives/2026-11-06.md)
- [📅 2026-11-05 情报精选 (12 篇)](archives/2026-11-05.md)
- [📅 2026-11-04 情报精选 (8 篇)](archives/2026-11-04.md)
- [📅 2026-11-03 情报精选 (10 篇)](archives/2026-11-03.md)
- [📅 2026-11-02 情报精选 (8 篇)](archives/2026-11-02.md)
- [📅 2026-11-01 情报精选 (4 篇)](archives/2026-11-01.md)
- [📅 2026-10-31 情报精选 (8 篇)](archives/2026-10-31.md)
- [📅 2026-10-30 情报精选 (17 篇)](archives/2026-10-30.md)
- [📅 2026-10-29 情报精选 (15 篇)](archives/2026-10-29.md)
- [📅 2026-10-28 情报精选 (14 篇)](archives/2026-10-28.md)
- [📅 2026-10-27 情报精选 (10 篇)](archives/2026-10-27.md)
- [📅 2026-10-26 情报精选 (15 篇)](archives/2026-10-26.md)
- [📅 2026-10-25 情报精选 (4 篇)](archives/2026-10-25.md)
- [📅 2026-10-24 情报精选 (9 篇)](archives/2026-10-24.md)
- [📅 2026-10-23 情报精选 (10 篇)](archives/2026-10-23.md)
- [📅 2026-10-22 情报精选 (17 篇)](archives/2026-10-22.md)
- [📅 2026-10-21 情报精选 (19 篇)](archives/2026-10-21.md)
- [📅 2026-10-20 情报精选 (9 篇)](archives/2026-10-20.md)
- [📅 2026-10-19 情报精选 (12 篇)](archives/2026-10-19.md)
- [📅 2026-10-18 情报精选 (7 篇)](archives/2026-10-18.md)
- [📅 2026-10-17 情报精选 (5 篇)](archives/2026-10-17.md)
- [📅 2026-10-16 情报精选 (12 篇)](archives/2026-10-16.md)
- [📅 2026-10-15 情报精选 (14 篇)](archives/2026-10-15.md)
- [📅 2026-10-14 情报精选 (9 篇)](archives/2026-10-14.md)
- [📅 2026-10-13 情报精选 (8 篇)](archives/2026-10-13.md)
- [📅 2026-10-12 情报精选 (14 篇)](archives/2026-10-12.md)
- [📅 2026-10-11 情报精选 (13 篇)](archives/2026-10-11.md)
- [📅 2026-10-10 情报精选 (2 篇)](archives/2026-10-10.md)
- [📅 2026-10-09 情报精选 (4 篇)](archives/2026-10-09.md)
- [📅 2026-10-08 情报精选 (3 篇)](archives/2026-10-08.md)
- [📅 2026-10-02 情报精选 (4 篇)](archives/2026-10-02.md)

---

### 📡 关注我们 / Stay Connected

- 🌐 **在线情报站**：[radar.everythingisok.top](https://radar.everythingisok.top)
- 💬 **Telegram 频道**：[@IndieRadarPro](https://t.me/IndieRadarPro)
- ⭐ **欢迎 Star 支持**，让更多独立开发者与出海同路人看到本仓库！
