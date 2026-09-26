# OSR (OpenList STRM Relay)

基于 [RuoYi](https://gitee.com/y_project/RuoYi) 框架二次开发的影视 STRM 管理系统，通过集成 [OpenList](https://github.com/OpenListTeam/OpenList) API 实现云盘文件管理、STRM 文件流媒体生成、自动化上传与重命名等功能。

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Spring Boot 4.0.6 + Java 25（`--enable-preview`）+ Spring Security + JWT + MyBatis-Plus |
| 前端 | Vue 3 + Vuetify 3 + Pinia + Vite + PWA |
| 数据库 | MySQL 8.0 |
| 部署 | Docker Compose（MySQL + Spring Boot + Nginx，双镜像构建） |

## 核心功能

- 🎬 **STRM 文件生成** — 定时/手动/Telegram Bot 触发，递归扫描网盘生成 STRM 流媒体文件，支持增量扫描
- 📂 **文件夹同步** — 本地 ↔ 云盘双向同步，支持增量/全量同步
- 🤖 **Telegram Bot / 企业微信** — 执行任务、管理 PT 订阅（订阅、补搜、诊断、重试下载），通知上直接点按钮操作
- 🔔 **通知路由** — 通知类型 × 渠道 × 收件人三维可配，内置 Telegram / 企业微信 / Webhook / Bark / Gotify 五个渠道
- 🔗 **第三方回调自动化** — 接收 qBittorrent 等下载完成回调，自动触发同步→复制→STRM 工作流
- 🔄 **影视文件重命名** — 基于 TMDb 元数据自动识别并重命名电影/剧集，支持 AI 辅助识别
- 📥 **PT 订阅管理** — 指定一部剧就自动找资源、下载、入库，缺哪集补哪集；媒体服务器支持 Emby / Jellyfin / Plex（[详细教程](./06PT订阅)）
- 📅 **追剧日历 / 缺集体检 / 字幕体检 / 一键诊断** — 按播出日期铺开每一集，列出「播出多日仍未入库」的集与原因，逐集说清最近一轮搜索卡在哪条规则上
- ⭐ **热门自动订阅** — TMDb 榜单、RSSHub 豆瓣榜单、电影系列、导演/演员，自动建订阅
- 🔁 **转移做种** — 把 qB 上做够时长的种子搬到 Transmission 继续做种，源端校验通过后才删源种
- 🧠 **MCP 与 AI** — 内置 MCP 服务端，本地 AI 助理凭令牌查订阅、触发任务；自然语言建过滤规则、种子标题 AI 兜底、每周周报
- 📊 **任务管理与监控** — 实时日志与历史日志检索、首页待办、数据看板、保种与上传量看板、任务记录
- 💾 **配置备份与恢复** — 配置与 PT 订阅导出为 JSON，恢复前逐项预览、按名称合并
- 🔐 **系统管理** — 用户/角色/菜单管理，Spring Security + JWT 无状态认证，登录失败按账号/IP 双桶锁定，定时任务

## 快速开始

- [简介](./01简介) — 项目介绍与核心功能概览
- [安装指南](./02安装指南) — Docker Compose 一键部署
- [功能介绍](./03功能介绍) — 全部功能详解
- [使用指南](./04使用指南) — 配置与操作说明
- [常见问题](./05常见问题) — 故障排查
- [PT 订阅](./06PT订阅) — 订阅 → 下载 → 入库全自动追剧，从零配置到排查

## 默认登录

| 项目 | 值 |
|------|------|
| 地址 | `http://your-ip:80`（前端） |
| 账号 | `admin` |
| 密码 | `openliststrm666` |

## 相关链接

- [GitHub 仓库](https://github.com/907739769/OSR)
- [博客教程](https://blog.jackding.cn/archives/osr-shang-shou-zhi-nan-yong-yi-tao-xi-tong-ba-pt-xia-zai-wang-pan-tong-bu-strm-sheng-cheng-he-gua-xue-chong-ming-ming-chuan-qi-lai)
