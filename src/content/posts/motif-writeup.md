---
title: Motif靶机
published: 2026-12-27
description: 记录 Motif 靶机的渗透过程：端口扫描、发现 Strapi 服务，并通过 ORM 注入与密码重置获取管理员权限和 userflag。
image: "./motif-writeup/image-1.png"
tags: [学习, 网络安全, 靶机]
category: 学习记录
draft: false
slug: motif-writeup
---

（第一版出了点小问题内容丢失了，气死了，第二版偏简陋一点）

先把靶机的ip扫出来，看端口，小连招来一套

![1798265259709](./motif-writeup/image-1.png)

![1798265441165](./motif-writeup/image-2.png)

80端口点开来看下先

![1798265772161](./motif-writeup/image-3.png)

dirsearch扫了也没什么思路，索性去hacktricks搜了下这个，发现真有[ORM 注入 - HackTricks](https://hacktricks.wiki/zh/pentesting-web/orm-injection.html?highlight=Strapi#strapi-content-api-%E7%9A%84-where-%E5%8F%82%E6%95%B0%E6%B3%A8%E5%85%A5nodejs)

但其实我觉得这个只能看一半，因为扫出来的都是admin登入，我估计是利用那个重置密码，但这个也给我提供了一个很好的思路那个api/articles这个后缀（我没扫出来的）就是这半部分

![1798305637886](./motif-writeup/image-4.png)

然后根据strapi的漏洞感觉这个很可能

![1798306124247](./motif-writeup/image-5.png)

那就先去把管理员账号试出来

![1798353216140](./motif-writeup/image-6.png)

现在就重置密码

![屏幕截图 2026-12-27 124343](./motif-writeup/image-7.png)

拿到令牌后重置密码后登入

![1798355313488](./motif-writeup/image-8.png)

![屏幕截图 2026-12-27 125404](./motif-writeup/image-9.png)

![屏幕截图 2026-12-27 130536](./motif-writeup/image-10.png)

最后根据这个漏洞得出userflag

![1798355461695](./motif-writeup/image-11.png)

![1798357647938](./motif-writeup/image-12.png)
