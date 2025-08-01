# 项目名称

欢迎使用本软件！本 Wiki 包含安装说明、功能介绍、使用指南等内容。

- [简介](./Introduction)
- [安装指南](./Installation)
- [功能介绍](./Features)
- [使用指南](./Usage)
- [常见问题](./FAQ)
- [开发者文档](./Developer-Guide)

关于OSR的功能，主要包括以下几点：
1. 上传本地文件到网盘，当然也可以网盘复制到网盘，网盘复制到本地，复制功能都是基于openlist的接口
2. 生成strm文件，也是基于openlist的接口，可以用emby等媒体库播放网盘的视频资源
3. qb下载器联动OSR自动上传网盘，上传完成之后生成strm文件。（此时如果使用了MP，可以搭配实现自动的重命名和挂削入库），作者这边就通过这些软件的有机结合实现了[自动化网盘](https://blog.jackding.cn/archives/quan-zi-dong-hua-guan-ying-ping-tai-wang-pan-ban)
4. tg机器人手动执行任务，当然这个功能不是必须的，也可以使用OSR管理页面执行任务。
5. 页面可配置多个复制任务和strm任务
6. 页面可查看任务的执行明细数据，可重试任务，可删除网盘资源