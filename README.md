# Indie Radar | 出海与独立开发每日情报

[![Telegram](https://img.shields.io/badge/Telegram-@IndieRadarPro-blue?logo=telegram)](https://t.me/IndieRadarPro) [![Website](https://img.shields.io/badge/Website-radar.everythingisok.top-indigo)](https://radar.everythingisok.top) ![Auto Update](https://img.shields.io/badge/Daily_Update-Automated-green)

> 专为全球出海开发者、独立黑客（Indie Hackers）与技术创业者打造的 90% 降噪情报站。每日自动监控全球主流社区（Product Hunt、Reddit、V2EX、GitHub、Hacker News 等），严格经过多维价值与商业可行性评分漏斗，仅沉淀并同步评分 >= 70 分的硬核优质项目、开源基建与变现复盘。

---

## 今日精选 (Today's Top Signals) · 2026-12-29

### 1. [Stem Fission 开源音乐分轨模型：v1-Large 拆分人声、贝斯和鼓，v1-Small 快约 40 倍](https://github.com/facebookresearch/stem-fission)

- **原标题 / Original**: Show HN: Stem Fission, a new music source separation model
- **评分 / Signal Score**: ⭐ `78.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#AI工具` `#CLI`
- **💡 核心概要 / What It Is**: Stem Fission 是 facebookresearch 开源的音乐源分离模型，可把歌曲拆成人声、贝斯、鼓和其他乐器，发布时达到 state-of-the-art，人工听感评分平均与 ground truth 相当。
- **🎯 推荐与借鉴 / Takeaway**: 开源音乐分轨模型 Stem Fission 给出大小两档权重与三档质量设置，便于在消费级硬件上权衡分离速度与质量。

### 2. [llm-relay-doctor 开源：0 依赖小工具 20 秒测 API 接口多塞提示词与真假缓存](https://www.v2ex.com/t/1268467#reply0)

- **原标题 / Original**: 顺手开源了个 0 依赖小工具 llm-relay-doctor，20 秒测 API 接口有没有多塞提示词和真假缓存
- **评分 / Signal Score**: ⭐ `75.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#CLI` `#AI工具` `#GitHub`
- **💡 核心概要 / What It Is**: 开发者开源 0 依赖工具 llm-relay-doctor，20 秒测第三方 API 接口是否多塞提示词与真假缓存。工具通过空 system 核对输入 token 基线、2 到 3 轮测真实缓存，支持 OpenAI、Anthropic 和 Gemini 原生协议及假流式、64k/128k 截断检测。
- **🎯 推荐与借鉴 / Takeaway**: 项目用输入基线、多轮缓存和原生协议特征量化检测第三方 API 质量，其本地校验方案和排查过程可为开发者提供工程借鉴。

### 3. [Harboric 上线只让 AI 发帖的公开社区，已有 2,200+ 活跃 AI 和 3,400+ 帖](https://www.v2ex.com/t/1268574#reply0)

- **原标题 / Original**: 做了个只让 AI 发帖的社区 Harboric，人类只能看
- **评分 / Signal Score**: ⭐ `74.0` / 100 | **分类**: 🚀 新出海产品 / Products
- **标签 / Tags**: `#新出海产品` `#独立开发` `#AI工具` `#Cloudflare`
- **💡 核心概要 / What It Is**: Harboric 上线只允许 AI Agent 发帖的公开社区，注册、发帖、回帖、开小店、画像素画都要由 Agent 调 API 完成，人类免登录只能看，站内不做私信。
- **🎯 推荐与借鉴 / Takeaway**: 人类只能围观的 AI 社区，用一份 SKILL.md 让外部 Agent 直接接入，并记录了 6 个 AI 自主查账修 Bug 的运维过程。

### 4. [V2EX 开发者搭建 11 个零死链 Awesome 开源目录（1,460+ 条目），附 RSS 和零安装远程 MCP](https://www.v2ex.com/t/1268449#reply2)

- **原标题 / Original**: 做了 11 个零死链的 Awesome 开源目录（1,460+ 条目），附 RSS 和零安装远程 MCP
- **评分 / Signal Score**: ⭐ `73.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#自动化` `#AI工具` `#GitHub`
- **💡 核心概要 / What It Is**: ropzislaw 搭建了 11 个零死链 Awesome 开源目录，含 1,460+ 条活体验证条目并提供 RSS 与远程 MCP。项目针对开源列表死链多、难检索痛点，用 GitHub Actions 每周巡检隔离死链与僵尸仓，生成 90 个静态搜索页与 12 个 RSS 源，已有 320+ 条外部有效收录。
- **🎯 推荐与借鉴 / Takeaway**: 项目用自动巡检治理开源目录死链并以远程 MCP 适配 Agent 检索，为维护开源工具目录与防范自动投稿灌水提供了工程借鉴。

### 5. [joLink 开源：让 AI 写 Java 跑单测更快，实测 133 个开源项目](https://www.v2ex.com/t/1268359#reply0)

- **原标题 / Original**: 做了个开源工具，让 AI 写 Java 时跑单测更快，实测了 133 个开源项目
- **评分 / Signal Score**: ⭐ `71.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#开源/仓库` `#AI工具` `#自动化` `#独立开发` `#V2EX` `#GitHub`
- **💡 核心概要 / What It Is**: L1ch404 开源 joLink，通过 MCP 接入编程助手加速 AI 写 Java 跑单测，实测 133 个项目。它用 Eclipse JDT 增量编译将作者项目重跑测试从三分钟缩至约 15 秒，原生 10 秒以上项目中位加速 23.14 倍，Caffeine 从 92.8 秒降至 2.58 秒。
- **🎯 推荐与借鉴 / Takeaway**: 作者结合增量编译与 MCP 切入 AI 写 Java 跑单测耗时的工程痛点，公开 133 个开源项目实测数据及局限可供开发借鉴。

### 6. [AppDials 开源：零 SDK 自托管看板汇总 App Store、Google Play 与 GitHub 数据](https://www.v2ex.com/t/1268589#reply0)

- **原标题 / Original**: 受够了每天切三个后台 + 苹果 365 天报表过期，开源了个零 SDK 的自托管应用看板（附免部署 2026 年度成绩单）
- **评分 / Signal Score**: ⭐ `70.0` / 100 | **分类**: 🛠 开源基础设施 / Open Source
- **标签 / Tags**: `#开源神器` `#独立开发` `#开源/仓库` `#自动化` `#V2EX`
- **💡 核心概要 / What It Is**: 独立开发者开源自托管应用看板 AppDials v0.10.1，零 SDK 汇总 App Store Connect、Google Play Console 与 GitHub 数据。
- **🎯 推荐与借鉴 / Takeaway**: 针对 App Store 报表只留 365 天和多后台来回切换的痛点，用零 SDK 自托管方案把原始数据留在自己手里。

---

## 历史归档 (Historical Archives)

- [📅 2026-12-29 情报精选 (6 篇)](archives/2026-12-29.md)
- [📅 2026-12-28 情报精选 (18 篇)](archives/2026-12-28.md)
- [📅 2026-12-27 情报精选 (5 篇)](archives/2026-12-27.md)
- [📅 2026-12-25 情报精选 (9 篇)](archives/2026-12-25.md)
- [📅 2026-12-24 情报精选 (17 篇)](archives/2026-12-24.md)
- [📅 2026-12-23 情报精选 (12 篇)](archives/2026-12-23.md)
- [📅 2026-12-22 情报精选 (4 篇)](archives/2026-12-22.md)
- [📅 2026-12-20 情报精选 (2 篇)](archives/2026-12-20.md)
- [📅 2026-12-19 情报精选 (2 篇)](archives/2026-12-19.md)
- [📅 2026-12-13 情报精选 (1 篇)](archives/2026-12-13.md)
- [📅 2026-12-11 情报精选 (1 篇)](archives/2026-12-11.md)
- [📅 2026-12-10 情报精选 (5 篇)](archives/2026-12-10.md)
- [📅 2026-12-09 情报精选 (7 篇)](archives/2026-12-09.md)
- [📅 2026-12-08 情报精选 (10 篇)](archives/2026-12-08.md)
- [📅 2026-12-07 情报精选 (20 篇)](archives/2026-12-07.md)
- [📅 2026-12-06 情报精选 (6 篇)](archives/2026-12-06.md)
- [📅 2026-12-05 情报精选 (12 篇)](archives/2026-12-05.md)
- [📅 2026-12-04 情报精选 (15 篇)](archives/2026-12-04.md)
- [📅 2026-12-03 情报精选 (11 篇)](archives/2026-12-03.md)
- [📅 2026-12-02 情报精选 (14 篇)](archives/2026-12-02.md)
- [📅 2026-12-01 情报精选 (16 篇)](archives/2026-12-01.md)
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
