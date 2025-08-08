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




