# 安装指南

### 使用Docker安装

创建一个docker-compose.yml文件，使用`docker-compose up -d`命令启动即可。安装完成访问http://192.x.x.x:6895/  默认账号密码admin/openliststrm666

```
version : '3'
services:
  osr_db:
    container_name: osr_db
    restart: on-failure:3
    image: mysql:5.7
    volumes:
      - ./mysql:/var/lib/mysql
    command: [
          'mysqld',
          '--innodb-buffer-pool-size=256M',
          '--character-set-server=utf8mb4',
          '--collation-server=utf8mb4_unicode_ci',
          '--default-time-zone=+8:00',
          '--lower-case-table-names=1',
          '--innodb-flush-log-at-trx-commit=2'
        ]
    environment:
      MYSQL_DATABASE: osr
      MYSQL_ROOT_PASSWORD: Ty#s9U1@L
  osr-server:
    container_name: osr-server
    restart: on-failure:3
    image: jacksaoding/openlist-strm-ruoyi:latest
    ports:
      - "6895:6895"
    volumes:
      - ./data:/data
    environment:
      DB_PASSWORD: Ty#s9U1@L
    depends_on:
      - osr_db
    links:
      - osr_db
```

### 页面配置

#### 1.关键参数配置

登录到OSR管理页面，首先可以在页面右上角修改默认密码。然后在左侧菜单栏的`系统管理-参数管理`菜单中，配置openlist的访问地址和api访问token参数，其他参数可不配置，如果配置了tg机器人参数，需要重启服务生效。其他参数都是实时生效。
![](https://github.com/user-attachments/assets/4ce3623e-fcd8-47ae-98c7-82fb92cafd90)

#### 2.任务配置

在管理页面的`OpenListStrm`菜单中，有`同步任务配置`和`strm任务配置`，分别配置相关的任务即可，任务有启用的停用状态，停用之后`定时任务`就不会执行这个任务。页面可以手动立即执行单个或多个任务
![](https://github.com/user-attachments/assets/ac16de9d-eab0-4bae-a40c-449078336770)
![](https://github.com/user-attachments/assets/e210e93a-fc34-4e9d-a935-3526ecc6daa3)


#### 3.定时任务

在管理页面的`系统监控-定时任务`菜单中，有两个定时任务，一个是复制定时任务，一个是strm定时任务，执行的是前面配置的任务。可以在更多操作中手动执行任务，也可以设置`执行表达式`来自动执行任务，任务状态改为启用就会按照`执行表达式`来定时运行任务了。注意不能调整`调用目标字符串`字段。
![](https://github.com/user-attachments/assets/bfd00aaa-883d-42b4-82af-a8b1ca9f43af)




