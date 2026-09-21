# 鲸鱼娘桌宠 · Wiki

一个常驻桌面的 Android 悬浮角色。可以当桌宠养着——点一下她说句卖萌话，每分钟自己冒一句；也可以开启 token 查询模式，点一下就看到大模型 API 账户余额还剩多少。

支持 **DeepSeek**、**硅基流动**、**Moonshot**、**OpenRouter**、**OpenAI**，以及任意 OpenAI 兼容的自定义接口。

> 当前版本 **v1.3** ｜ 包名 `com.coco.balancebubble` ｜ 最低 Android 10（API 29）

## 快速开始

1. 到 [Releases 页面](https://github.com/kekejiang114514/token-balance-bubble/releases) 下载最新的 `balance-bubble-1.3.apk`
2. 安装并打开，在「选择服务商」里挑一家
3. 把 API Key 粘进「填 API Key」，点「测试连接」确认能读到余额
4. 点「保存并显示气泡」，授权「显示在其他应用上层」

角色就出现在屏幕上了。不想查余额的话，把「③ 模式与显示」里的 **token 查询模式** 关掉，它就只是一只桌宠。详细步骤见 [[安装]] 和 [[使用说明]]。

## 文档导航

| 页面 | 内容 |
|---|---|
| [[安装]] | 下载渠道、版本差异、安装步骤、权限说明 |
| [[使用说明]] | 两种模式、手势操作、设置界面每个选项的含义 |
| [[服务商配置]] | 六家服务商各自的接口地址与 Key 获取方式 |
| [[币种]] | 15 种货币、自动识别、人民币与日元的符号歧义 |
| [[常见问题]] | 装不上、读不到余额、气泡消失等问题的排查 |
| [[从源码构建]] | 不依赖 Android SDK 的离线构建流程 |
| [[项目结构]] | 目录说明与关键类职责 |
| [[实现细节]] | 手写 AXML 与 resources.arsc 的原理与验证方法 |
| [[版本历史]] | v1.0 → v1.3 的变更记录 |

## 这个项目是什么

它解决的问题很具体：用大模型 API 的时候，余额是个需要时不时看一眼、但又不想专门去官网登录后台查的数字。

所以这里的做法是把它做成一个常驻的悬浮角色 —— 不占状态栏、不打断其他应用，点一下就能看。对话气泡平时是收起的，点一下角色才弹出一句话，比起一个纯数字的悬浮窗更像「桌面上的小东西」。

也正因为这样，它顺便还能当桌宠用：关掉 token 查询模式，点一下角色就会随机说句卖萌话，每隔一分钟自己冒一句。

它**不是**官方产品，也不做任何代理转发：应用直接拿着你的 API Key 去访问服务商的官方接口，跟你自己用 curl 查是同一件事。

## 隐私

API Key 只保存在手机本地的 `SharedPreferences` 里，除了对应的服务商接口之外不会发往任何地方。应用没有联网上报、没有统计、没有广告 SDK。

已申请的权限只有四项，全部是悬浮窗功能的必需品：

| 权限 | 用途 |
|---|---|
| `INTERNET` | 请求服务商的余额接口 |
| `SYSTEM_ALERT_WINDOW` | 显示悬浮角色（`TYPE_APPLICATION_OVERLAY`） |
| `FOREGROUND_SERVICE` | 保持角色常驻，不被系统回收 |
| `RECEIVE_BOOT_COMPLETED` | 开机后自动恢复角色（可关闭） |

## 相关链接

- [仓库主页](https://github.com/kekejiang114514/token-balance-bubble)
- [Releases 下载](https://github.com/kekejiang114514/token-balance-bubble/releases)
- [问题反馈](https://github.com/kekejiang114514/token-balance-bubble/issues)
