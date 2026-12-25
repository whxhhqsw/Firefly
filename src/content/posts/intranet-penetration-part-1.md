---
title: 内网渗透（上）
published: 2026-12-22
description: 记录内网渗透系列第一篇：配置靶场网段、扫描信息机，并通过 Web 漏洞获得初步权限与 SSH 访问。
image: "./intranet-penetration-part-1/image-1.png"
tags: [学习, 网络安全, 内网渗透, 靶机]
category: 学习记录
draft: false
slug: intranet-penetration-part-1
series: 内网渗透
seriesOrder: 1
---

上次苏学长给了我一个他们的渗透任务，一直有事耽搁没去弄，今天索性抛下所有事情去解决一下（玩一下）这个靶机，目的是拿下3个flag，然后拿下教师机控制权

首先是配置网段，打开vm的网络编辑器

![1797735831510](./intranet-penetration-part-1/image-1.png)

添加这四个网段，kali位于NAT9，然后开始

首先我先观察了了每个机子的配置，发现信息网主机有个适配器是9，因此我打算从这里开始入手

![1797736288173](./intranet-penetration-part-1/image-2.png)

每个靶机的开始先arp-scan扫，发现信息机（00.0c）那就进行下一步扫

![1797745903074](./intranet-penetration-part-1/image-3.png)

一看，就看到ssh，和我猜想一样层层ssh链接进入，为了保险，深层扫描一下

![1797746145300](./intranet-penetration-part-1/image-4.png)

那这样就可以开始后面ssh操作了，但是想要ssh链接，就要想把公钥塞进去，所以先看看80端口吧

![1797752310257](./intranet-penetration-part-1/image-5.png)

80端口发现是一个网址，那我现在估计要塞东西进去了

经过长时间寻找，还是在老大帮助下弄到了这个

![1797759065989](./intranet-penetration-part-1/image-6.png)

在这个页面卡了很久，我一直想去把密码弄出来，最后实在扛不住，问了问ai，本来是很想靠自己的，但实在没招了，结果ai告诉我这只是测试用的...我瞬间无语了，唉，现在就是说明数据库可以连接，那就好办了，第一步先初步掌握，然后提权，最后写入，这个机子就拿下了，好的那按这个思路继续吧

![1797759046165](./intranet-penetration-part-1/image-7.png)

但是但是但是，看了老大wp之后发现，原来密码是可以知道的，有泄露（我是真没扫出来，唉）

![图片1](./intranet-penetration-part-1/image-8.png)

然后测试链接果然成功了，可以通过这条路传shell进去，拖ai帮我写了一下，然后根据老大的提示，有一个sql漏洞支持我传这个shell进去

![1797853195236](./intranet-penetration-part-1/image-9.png)

然后就写入成功，获得了初步权限了现在就是要反弹shell进去了，先让kali监听一个端口，然后继续使用参数“c”将我们的连接搞定，这里借助了一下神力，但我解释一下为什么要这样写，-s是安静模式，这可有可无吧，-S是要显示错误信息（如果有的话）-G就很重要了，它是后面参数实现的必备，有这个后面的就是url查询参数，而没有的话就是单纯一个请求体，这就相当于一个鸡蛋壳，而这个东西应该是要当鸡蛋壳里的东西的，套bash的说法是令系统用bash执行这个，然后/dev/tcp/这就很经典是bash自带的重定向功能，执行它不会打开文件，而是直接用tcp连接

![1797854575410](./intranet-penetration-part-1/image-10.png)

![1797854659804](./intranet-penetration-part-1/image-11.png)

现在也是成功连接成功一大半了 ，再用老大工具提权一下（这里解释一下为什么pwnkit可以提权，因为pkexec（一个类似sudo的提权手段）存在一个漏洞，这个漏洞让此程序越界读取和写入，触发在命令行参数为空时绕过对环境变量的过滤，然后成功执行提权），现在我的ssh公钥就进去了（要将老大的公钥改成我的）

![1797855209098](./intranet-penetration-part-1/image-12.png)

![1797855991743](./intranet-penetration-part-1/image-13.png)

成功连接，然后查看目录，发现认识一个home，进去

![1797856181996](./intranet-penetration-part-1/image-14.png)

![1797856821313](./intranet-penetration-part-1/image-15.png)

![1797857235562](./intranet-penetration-part-1/image-16.png)
