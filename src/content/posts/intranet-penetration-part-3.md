---
title: 内网渗透（中下）
published: 2026-12-24
description: 记录继续扫描内网网段，利用 1143 端口弱口令漏洞进入学管机并寻找目标文件的过程。
image: "./intranet-penetration-part-3/image-1.png"
tags: [学习, 网络安全, 内网渗透, 靶机]
category: 学习记录
draft: false
slug: intranet-penetration-part-3
series: 内网渗透
seriesOrder: 3
---

（这里后我就省略了隧道代理，因为我可以直接连，不算真正的内网环境，哈哈小偷懒一下）

一样，先查看ip，查看存活主机，然后扫描端口，再dirsearch扫描，首先发现是192.168.59.20，然后开放端口，依旧是22和80

![1798179399502](./intranet-penetration-part-3/image-1.png)

![1798179597159](./intranet-penetration-part-3/image-2.png)

先看看80长什么样子，也就是我没权限访问这个，那就再dirsearch一下，也没什么东西，那就是可能要先弄另外一台

![1798179754511](./intranet-penetration-part-3/image-3.png)

![1798180197290](./intranet-penetration-part-3/image-4.png)

再次扫描，发现了新开的这一台机子和它的端口，这里着重注意看那个红色的，发现了漏洞（这也太爽了吧）：1143端口具有弱口令登入漏洞！！！舒骚

![1798184584887](./intranet-penetration-part-3/image-5.png)

![1798185033582](./intranet-penetration-part-3/image-6.png)

那就利用这个漏洞先登入一下吧，让ai帮我做一个payload，发现我还有挺高的权限的，那就很方便了

![1798196511008](./intranet-penetration-part-3/image-7.png)

探寻了一下文件，发现了这里，因为最后一台机器叫做学管机，那这个学生管理.txt应该就是我们所要的，那这台也就打下来了，感觉这一台是最简单的了

![1798197136020](./intranet-penetration-part-3/image-8.png)

这台应该是没flag，没扫出来

![1798197451043](./intranet-penetration-part-3/image-9.png)
