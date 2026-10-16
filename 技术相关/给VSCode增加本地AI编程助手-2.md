---
title: 给VSCode增加本地AI编程助手-2
date: 2026-07-13 17:13:47 +0800
author: wildcat
tags:
  - VSCode
  - kilo
  - ornith
---
Kilo Code始于Roo Code的分支，而Roo Code本身是Cline的分支。2026年中，Kilo Code 做了一次从零重写（ground-up rebuild），核心换成了 OpenCode。vscode中也有kilo code插件，可以方便的配置上本地模型，实现本地的AI编程助手。

vsix安装包方式安装完插件后，在设置里面选供应商：自定义供应商。
![](给VSCode增加本地AI编程助手-2.md_Attachments/kilo配置2.jpg)


然后把自己的模型地址输进去；这里我用了llama.cpp起了ornith-1.0-35b这个模型，据说是agent编程比较好。
![](给VSCode增加本地AI编程助手-2.md_Attachments/kilo配置1.jpg)

设置完，就可以在kilo里面选择我们自己的模型了，在最下面，把其他都折叠了吧，本地没网都用不了的。
![](给VSCode增加本地AI编程助手-2.md_Attachments/kilo配置3.jpg)

试用了一会，ornith自带了一些skills，至少是比continue要强一些。

为了省的每个人都去设置一遍，可以采用复制配置文件的办法，在kilo的界面上先按设置，然后在全局配置里，把模型设置贴进去。

![](给VSCode增加本地AI编程助手-2.md_Attachments/Pasted%20image%2020260904145103.png)