# Indie Radar | 出海与独立开发每日情报

[![Telegram](https://img.shields.io/badge/Telegram-@IndieRadarPro-blue?logo=telegram)](https://t.me/IndieRadarPro) [![Website](https://img.shields.io/badge/Website-radar.everythingisok.top-indigo)](https://radar.everythingisok.top) ![Auto Update](https://img.shields.io/badge/Daily_Update-Automated-green)

> 专为全球出海开发者、独立黑客（Indie Hackers）与技术创业者打造的 90% 降噪情报站。每日自动监控全球主流社区（Product Hunt、Reddit、V2EX、GitHub、Hacker News 等），严格经过多维价值与商业可行性评分漏斗，仅沉淀并同步评分 >= 70 分的硬核优质项目、开源基建与变现复盘。

---

## 今日精选 (Today's Top Signals) · 2026-11-30

### 1. [Slipwing 开源：Windows 后台运行 Claude Code / Codex 操控软件与网页，不抢鼠标](https://www.v2ex.com/t/1260955#reply0)

- **原标题 / Original**: 做了个 Windows 小工具：我在前台打游戏，Claude Code / Codex 在后台替我点软件和网页（开源）
- **评分 / Signal Score**: ⭐ `76.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#AI工具` `#开源/仓库` `#独立开发` `#自动化` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: 一个开源的 Windows 小工具，让 Claude Code / Codex 等编码 agent 在后台操控软件和网页，前台不占用你的鼠标和窗口。
- **🎯 推荐与借鉴 / Takeaway**: 作者针对 Windows 上 agent 操控抢鼠标的真实痛点做了开源改造，附测试数据和安装方式，工程思路可直接借鉴。

### 2. [nvdriver 开源：净室实现的 no_std Rust NVIDIA Linux 内核驱动，解锁 V100 显存频率](https://github.com/QuixiAI/nvdriver)

- **原标题 / Original**: Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs
- **评分 / Signal Score**: ⭐ `74.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#非AI/通用工具` `#GitHub` `#Hacker News`
- **💡 核心概要 / What It Is**: nvdriver（nvidia_rs.ko）是净室实现的开源 no_std Rust Linux 内核驱动，可替换 NVIDIA 闭源驱动，直接跑未修改的 CUDA、PyTorch、llama.cpp 与 nvidia-smi。

### 3. [PicFlow 开源：用 Go 写的原生桌面图床工具，免登录支持 20+ 图床](https://www.v2ex.com/t/1260820#reply0)

- **原标题 / Original**: 受不了图床工具启动报错、强制登录和丑 UI，自己用 Go 写了个原生图床工具 PicFlow（开源跨平台）
- **评分 / Signal Score**: ⭐ `74.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#非AI/通用工具` `#桌面端` `#开源/仓库` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: PicFlow 是作者用 Go + MyGo 开发的开源原生桌面图床客户端，MIT 协议发布。【商业/痛点逻辑】因 PicList 启动报错、PicGo 强制登录、UI 和内存占用不理想，作者自建免登录、密钥本地安全存储的工具，支持 Cloudflare R2、AWS S3、Imgur、GitHub、WebDAV 等 20+ 图床，可配第二目标同步备份。
- **🎯 推荐与借鉴 / Takeaway**: 作者从桌面图床工具的启动报错和强制登录痛点出发，展示用 Go 做轻量原生客户端的工程选择。

### 4. [pg_prism 开源：给 PostgreSQL 加 DuckDB 列式镜像，ClickBench 中位耗时从 372 秒降到 3.45 秒](https://www.v2ex.com/t/1260905#reply0)

- **原标题 / Original**: 做了个 Postgresql 插件，完美的解决了集成 duckdb 做 OLAP 加速的痛点
- **评分 / Signal Score**: ⭐ `73.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#SaaS` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: pg_prism 是一个 PostgreSQL 插件，为现有业务表建立本地 DuckDB 列式镜像，报表连接打开开关后仍用原表名和 SQL 查询。【商业/痛点逻辑】数据在后台从 WAL 持续同步，业务提交不用等 DuckDB，也不必另部署分析库；作者认为这解决了 pg_duckdb、pg_mooncake 等方案不能原生增删改或依赖外部数据湖的问题。
- **🎯 推荐与借鉴 / Takeaway**: 作者用 WAL 同步加 DuckDB 列式镜像的做法，为 PG 分析查询提速提供了一条可复用的工程路径。

### 5. [warpsocks 开源：5 MB 容器将 Cloudflare WARP 变为 SOCKS5 代理](https://www.v2ex.com/t/1260854#reply1)

- **原标题 / Original**: warpsocks 在微型容器中将 Cloudflare WARP 用作 SOCKS5 代理
- **评分 / Signal Score**: ⭐ `73.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#Cloudflare` `#GitHub`
- **💡 核心概要 / What It Is**: 一个轻量容器项目，把 Cloudflare WARP 封装为支持 TCP 和 UDP 的 SOCKS5 代理。
- **💰 商业模式与变现 / Business Logic**: 解决纯 IPv4 主机获取 IPv6 出口以及官方客户端资源占用高、速度受限的痛点。
- **🎯 推荐与借鉴 / Takeaway**: 作者开源了把 Cloudflare WARP 封装为 SOCKS5 代理的微型容器方案，对需要海外网络出口的开发者有直接工程借鉴价值。

### 6. [Lokey 纯离线 iOS 中文输入法上架：26 键、9 键与双拼免费，Pro 一次性买断](https://www.v2ex.com/t/1260856#reply1)

- **原标题 / Original**: 做了个纯离线不联网的 iOS 中文输入法 Lokey，支持 26 键/9 键/双拼/滑行，抽 10 个 Pro 码
- **评分 / Signal Score**: ⭐ `72.0` / 100 | **分类**: 🚀 新出海产品 / Products
- **标签 / Tags**: `#新出海产品` `#移动端` `#非AI/通用工具` `#独立开发` `#V2EX`
- **💡 核心概要 / What It Is**: 开发者 lengond 上架纯离线 iOS 中文输入法 Lokey 1.0.1，主 App 与键盘扩展未引入 Network、CFNetwork、WebKit 等网络框架，二进制里 socket、connect、URLSession 符号为 0。
- **🎯 推荐与借鉴 / Takeaway**: 从 iOS 中文输入法的隐私顾虑切入，作者公开零联网审计清单与词库迁移方案，工程验证思路值得借鉴。

### 7. [PaperLens v0.5.19 开源：本地 OCR 桌面工具，逐段核验并导出校对文字](https://www.v2ex.com/t/1260950#reply0)

- **原标题 / Original**: 做了一个本地 OCR 桌面工具 PaperLens：识别 PDF / 图片，逐段核验，导出校对后的文字
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#桌面端` `#独立开发` `#V2EX` `#GitHub`
- **💡 核心概要 / What It Is**: PaperLens v0.5.19 开源发布，是一款在 macOS Apple Silicon 与 Windows x64 本地运行的 OCR 桌面工具，支持 PDF、扫描件、PNG、JPG 和 WebP。
- **🎯 推荐与借鉴 / Takeaway**: 针对 OCR 结果无从判断对错的痛点，作者用双模型逐段核验加人工校对，并坦白了首次准备的磁盘与签名门槛。

### 8. [FluxDown 浏览器扩展配置指南：拦截下载、嗅探视频，在网盘与 B 站页面加直链下载按钮](https://www.v2ex.com/t/1260902#reply0)

- **原标题 / Original**: FluxDown 浏览器扩展配置指南：拦截下载、嗅探视频，用插件在网盘 / B 站页面加「直链下载」按钮
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 📖 实操复盘与指南 / Case Study
- **标签 / Tags**: `#实操指南` `#开源/仓库` `#Chrome插件` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: 开源（AGPL-3.0）下载器 FluxDown 的浏览器扩展配置教程，客户端用 Rust 引擎，支持 HTTP 多线程、BT/磁力、HLS/DASH、FTP、eD2K，覆盖 Win/Mac/Linux、NAS Web 版和 Android/iOS。
- **🎯 推荐与借鉴 / Takeaway**: 开发者亲自整理扩展配置细节，覆盖下载拦截、视频嗅探和网盘直链脚本的开启与安全设计，可作落地参考。

### 9. [硅基搭子总结开源：本地扫描多 Agent 日志生成年度 AI 使用报告](https://www.v2ex.com/t/1260859#reply0)

- **原标题 / Original**: 搓了个本地跨多 Agent 的统计分析工具，原本只是自己跑跑，结果功能越搓越多。大家可以玩一玩，感觉非常适合年度总结和分享社媒，纯开源纯本地运行。
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#AI工具` `#独立开发` `#GitHub` `#V2EX`
- **💡 核心概要 / What It Is**: 一个开源本地 Skill 项目，扫描 Claude Code、Codex、Cursor、Gemini CLI 等本机 Agent 工具的历史日志，生成年度使用统计报告。
- **🎯 推荐与借鉴 / Takeaway**: 作者把本地 Agent 日志做成年度统计与分享工具，工程与隐私处理思路可借鉴，也提示了 AI 使用画像的隐私边界。

---

## 历史归档 (Historical Archives)

- [📅 2026-11-30 情报精选 (9 篇)](archives/2026-11-30.md)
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
