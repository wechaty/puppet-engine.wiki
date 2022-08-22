## 0x0 为什么需要下载dll ？

由于本项目只作为一个引擎系统，不对wx进行任何的直接交互，所有的实际交互都是通过第三方的hook去实现，所以项目运行前，你需要先下载一个dll文件
和dll注入器，用注入器启动微信后，方可使用本项目

## 0x1 目前支持的有哪些hook方式

由于考虑到数据安全问题，所以本项目封装适配的第三发hook都是开源的项目，而且作者都是积极活跃更新的。

### 1、windows PC微信HookHttpApi（已完成）

免费开源的微信HOOK和框架，提供HTTPAPI接口和封装好的框架，微信版本为3.6.0.18，内置HTTPAPI，方便您使用自己喜欢的编程语言快速开发。 支持文本代码，多人艾特，emoji表情，微信表情等，全面解决收发消息、昵称内的emoji表情等特殊字符显示问题。

- 微信版本号：3.6.0.18
- 仓库地址：[DaenWxHook](https://gitee.com/daenmax/pc-wechat-hook-http-api/tree/master/DaenWxHook)
- 快捷下载：[本项目releases](https://github.com/leochen-g/puppet-engine/releases/tag/lastest)

使用方式：下载dll文件和注入器 -> 按照说明把对应dll放入到对应位置 -> 启动注入器 -> 启动wechaty-puppet-engine

具体配置参见仓库说明，只需要关注 DaenWxHook dll注入方式

### 2、可爱猫 （适配中..）

可爱猫 扩展性强，协议稳定、更强大的直连应用机制，并坚持免费，愿更多的朋友体验到机器人带来的无穷乐趣与精彩。

可爱猫 是一个轻巧、免费、高效的机器人核心，功能需要安装“应用”实现。

- 微信版本号3.4
- 全家桶下载：[iHttp最新版下载](https://www.ikam.cn/thread-39.htm)
- 仓库地址： [可爱猫.http-sdk](https://gitee.com/ikam/http-sdk)

使用方式：下载可爱猫 -> 安装ihttp插件 -> 启动微信 -> 启动wechaty-puppet-engine

启动过程出现问题请自主参考各论坛或交流群，无需在本项目提非wechaty相关问题

## 0x2 免责申明

不得使用本 Engine 从事任何违法违规的活动，一经发现，立即终止合作。所从事违法违规行为与 Engine 无关。所有第三方dll均与本项目无关，请知晓。

