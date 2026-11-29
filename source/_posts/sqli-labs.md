---
title: sqli-labs
top_img: false
date: 2026-11-29 11:58:33
description:
categories: [靶场搭建, sqli-labs]
tags:
---

#### 1,先确认docker可用

```bash
sudo systemctl start docker
```

![image-20261129120230185](image-20261129120230185.png)

#### 2,拉取镜像

```bash
sudo docker pull acgpiano/sqli-labs
```

![image-20261129120458207](image-20261129120458207.png)

#### 3,启动容器，80端口若被apache占用，就映射到8080端口

```bash
sodo docker run -dt --name sqli-labs -p 8080:80 acgpiano/sqli-labs
```

![image-20261129120811744](image-20261129120811744.png)

#### 4,查看docker状态

```bash
sudo docker ps
```

![image-20261129120926196](image-20261129120926196.png)

**http://127.0.0.1:8080**

![image-20261129121111459](image-20261129121111459.png)

### docker 常用命令

```bash
sudo docker start sqli-labs
sudo docker stop sqli-labs
sudo docker rm -f sqli-labs
```

