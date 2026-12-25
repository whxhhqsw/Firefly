---
title: 内网渗透（下）
published: 2026-12-25
description: 记录内网渗透系列收尾：在教师机发现任意文件包含漏洞，结合 PHP 伪协议完成最终利用并总结心得。
image: "./intranet-penetration-part-4/image-1.png"
tags: [学习, 网络安全, 内网渗透, 靶机]
category: 学习记录
draft: false
slug: intranet-penetration-part-4
series: 内网渗透
seriesOrder: 4
---

好了这一系列也就接近尾声了，在教师机里找到了关键突破点

![1798200164289](./intranet-penetration-part-4/image-1.png)

打开登入后是这样,观察url，发现这是任意文件包含漏洞，那就构造查询flag条件即可

![1798200533334](./intranet-penetration-part-4/image-2.png)

随意改造一下就可以知道这个漏洞的基本形式与特征

![1798201539678](./intranet-penetration-part-4/image-3.png)

最后结合php伪协议，构造payload，成功打下

![1798202372311](./intranet-penetration-part-4/image-4.png)

到最后想讲一讲这个一句话木马，其实很简单，就是命令执行形的一句话木马，后面的参数c后面就可以自己加windows命令

还有一个小的心得谈，这感觉算是我第一次真正打靶，去思考，虽然经常问ai，但我都会搞懂这是为什么，而不是去盲目抄袭（上下文都满过），所以这次的收获还是挺大的了吧，了解了c2用法，假内网初体验，层层递进，隧道代理等等，对于新手还是挺有收获的吧。
