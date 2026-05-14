# OpenListStrm (OSR)

基于 [RuoYi](https://gitee.com/y_project/RuoYi) 框架二次开发的云盘管理系统，集成 [OpenList](https://github.com/xhofe/openlist) API 与 STRM 文件流媒体处理。

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Spring Boot 4.0.6 + Java 25 + Shiro (Jakarta) + MyBatis/MyBatis-Plus |
| 前端 | Vue 3 + Element Plus + Pinia + Vite |
| 数据库 | MySQL 8.0 |
| 部署 | Docker Compose（双镜像：backend + frontend） |

## 快速开始

- [简介](./01简介) — 项目介绍与核心功能概览
- [安装指南](./02安装指南) — Docker Compose 一键部署
- [功能介绍](./03功能介绍) — 全部功能详解
- [使用指南](./04使用指南) — 配置与操作说明
- [常见问题](./05常见问题) — 故障排查

## 默认登录

| 项目 | 值 |
|------|------|
| 地址 | `http://your-ip:80`（前端）或 `http://your-ip:6895`（后端管理页） |
| 账号 | `admin` |
| 密码 | `openliststrm666` |

## 相关链接

- [GitHub 仓库](https://github.com/907739769/OpenList-strm-RuoYi)
- [博客教程](https://blog.jackding.cn/archives/quan-zi-dong-hua-guan-ying-ping-tai-wang-pan-ban)
