---
title: 内网渗透（中上）
published: 2026-12-23
description: 记录使用 VShell 建立控制通道，并通过 fscan、SOCKS5 隧道和 ThinkPHP 命令执行漏洞拿下第二台靶机。
image: "./intranet-penetration-part-2/image-1.png"
tags: [学习, 网络安全, 内网渗透, 靶机]
category: 学习记录
draft: false
slug: intranet-penetration-part-2
series: 内网渗透
seriesOrder: 2
---

第一台靶机打完之后就是要考虑开始进攻下一台了，我的选择是利用Vshell进行下一步操作，那首先就是让我的入口机连上Vshell，在kali里打开Vshell（172.16.33.1:8082）开一个监听器，然后开一个反向客户端下载后移动位置，最后scp传入

![1797924431588](./intranet-penetration-part-2/image-1.png)

![1797924397092](./intranet-penetration-part-2/image-2.png)

![1797924368244](./intranet-penetration-part-2/image-3.png)

然后在入口机上运行一下这个客户端，就会发现成功连接上了

![1797924649300](./intranet-penetration-part-2/image-4.png)

其实也有更方便的方法，直接用它那个监听命令连接也行，那这里我就先不展示了，继续攻击下一步，在Vshell直接上传fscan（其实我觉得arp也可以，因为我可以把arp弄进去，然后nmap也可以弄进去，但这fscan可以一步解决，那就算了），在使用前fscan前，先找第二台靶机的网段，发现后直接开扫，成功发现第二台机子（192.168.58.21）

![1798026367958](./intranet-penetration-part-2/image-5.png)

![1798026624036](./intranet-penetration-part-2/image-6.png)

还是两个端口22和80，那就一样先把80打开来看看吧，还是差不多的样子，

![1798027471956](./intranet-penetration-part-2/image-7.png)

![1798027547598](./intranet-penetration-part-2/image-8.png)

其实到最后，fscan有点没用懂，等下看看视频吧，然后我就开始dirseacher方法了，首先在Vshell创建一个socks5隧道，然后使用dirsceacher查一下，查出来发现有价值的登入页面和一个index.php,简单试一下thinkphp的语句，发现具有命令执行漏洞，那这个漏洞我就可以Vshell客户端进去了，又可以控制机器了，那就先传吧

![1798172766330](./intranet-penetration-part-2/image-9.png)

![1798172750149](./intranet-penetration-part-2/image-10.png)

首先一样先创建客户端，然后传到入口机，让入口机提供网页下载服务，然后通过第二台的rce自己下载，并执行这个客户端，最后看到第二台机器上线，也就成功打下

![1798176957490](./intranet-penetration-part-2/image-11.png)

![1798177162419](./intranet-penetration-part-2/image-12.png)

![1798204715996](./intranet-penetration-part-2/image-13.png)
