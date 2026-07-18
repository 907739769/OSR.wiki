# OpenListStrm (OSR)

基于 [RuoYi](https://gitee.com/y_project/RuoYi) 框架二次开发的云盘管理系统，集成 [OpenList](https://github.com/xhofe/openlist) API 与 STRM 文件流媒体处理。

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Spring Boot 4.0.6 + Java 25 + Shiro (Jakarta) + MyBatis-Plus |
| 前端 | Vue 3 + Element Plus + Pinia + Vite + PWA |
| 数据库 | MySQL 8.0 |
| 部署 | Docker Compose（MySQL + Spring Boot + Nginx） |

## 核心功能

- 🎬 **STRM 文件生成** — 定时/手动/Telegram Bot 触发，递归扫描网盘生成 STRM 流媒体文件
- 📂 **文件夹同步** — 本地 ↔ 云盘双向同步，支持增量/全量同步
- 🤖 **Telegram Bot 控制** — 通过 Telegram Bot 执行操作并接收通知
- 🔗 **第三方回调自动化** — 接收 qBittorrent 等下载完成回调，自动触发同步→复制→STRM 工作流
- 🔄 **影视文件重命名** — 基于 TMDb 元数据自动识别并重命名电影/剧集
- 📊 **任务管理与监控** — 实时日志（WebSocket）、数据看板、任务记录
- 🔐 **系统管理** — 用户/角色/菜单管理，JWT 认证，定时任务

## 快速开始

- [简介](./01简介) — 项目介绍与核心功能概览
- [安装指南](./02安装指南) — Docker Compose 一键部署
- [功能介绍](./03功能介绍) — 全部功能详解
- [使用指南](./04使用指南) — 配置与操作说明
- [常见问题](./05常见问题) — 故障排查

## 默认登录

| 项目 | 值 |
|------|------|
| 地址 | `http://your-ip:80`（前端） |
| 账号 | `admin` |
| 密码 | `openliststrm666` |

## 相关链接

- [GitHub 仓库](https://github.com/907739769/OpenList-strm-RuoYi)
- [博客教程](https://blog.jackding.cn/archives/quan-zi-dong-hua-guan-ying-ping-tai-wang-pan-ban)
