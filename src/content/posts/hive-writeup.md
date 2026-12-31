---
title: Hive靶机
published: 2026-12-31
description: 记录 Hive 靶机的渗透过程：通过 Nmap 发现 MQTT 服务，订阅获取配置与密钥包，并最终取得 userflag 和 rootflag。
image: "./hive-writeup/image-1.png"
tags: [学习, 网络安全, 靶机]
category: 学习记录
draft: false
slug: hive-writeup
---

Hive

先把端口弄出来

![1798633872328](./hive-writeup/image-1.png)

看一下mqtt是什么

![1798633953919](./hive-writeup/image-2.png)

那这个靶机也就迎刃而解了[1883 - MQTT 渗透测试（Mosquitto） - HackTricks](https://hacktricks.wiki/zh/network-services-pentesting/1883-pentesting-mqtt-mosquitto.html?highlight=mqtt#1883---pentesting-mqtt-mosquitto)

跟着它来操作，连接然后订阅，将订阅内容拉下来

![1798636358113](./hive-writeup/image-3.png)

到最后

发现解压要密码

![1798639532773](./hive-writeup/image-4.png)

![1798639758483](./hive-writeup/image-5.png)

![1798641044751](./hive-writeup/image-6.png)

密码复用ssh成功连上

![1798641096975](./hive-writeup/image-7.png)

得到flag

对于rootflag，要去找root密码，再次订阅发现key，重复操作，并且在上一步得知是6位密码，所以解出key密码

![1798646416133](./hive-writeup/image-8.png)

![1798646498199](./hive-writeup/image-9.png)

![1798646390928](./hive-writeup/image-10.png)

用这口令即可解得密钥，掌握了密钥后，就可以随便签名，那我写入自己公钥即可

![屏幕截图 2026-12-31 004610](./hive-writeup/image-11.png)

![1798649040343](./hive-writeup/image-12.png)
