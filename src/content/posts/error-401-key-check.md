---
author: dramiai 团队
pubDatetime: 2026-12-22T09:00:00+08:00
title: "API 401 怎么办？先分清是 Key 抄错、失效，还是串了服务商"
featured: false
draft: false
tags:
  - 报错自查
  - "401"
description: "401 的本质是身份没通过。按复制、状态、归属三步排查，比反复重试快得多。"
---

工具一报 401，很多人第一反应是换模型或重启。其实 401 只说一件事：**服务器不承认你出示的这把 Key。** 模型还没轮到登场，问题出在身份这一层。

2026 年 12 月 17 日我们拿一把故意写错的 Key 测 remux 接口，OpenAI 协议和 Anthropic 协议返回的都是同一句：

```json
{"error":{"message":"invalid api key","type":"invalid_api_key","code":401}}
```

看到这句，就按下面三步走，不要跳步。

## 第一步：从源头重新复制

不要对着旧 Key 逐字检查，眼睛最容易放过首尾空格和形近字符。回控制台整段复制，粘贴覆盖；如果 Key 写在环境变量里，改完要新开终端，旧窗口读的还是旧值。

## 第二步：确认这把 Key 还有效

去控制台看状态：是否过期、被删除或被禁用。刚创建的 Key 有时要等几分钟才生效。状态不对就直接新建一把，删掉旧的，别在失效的钥匙上耗时间。顺带提醒：Key 不要截图外发，泄露后先删再建新的。

## 第三步：地址和 Key 必须同源

在 A 家创建的 Key，配 B 家的 Base URL，必然 401。换服务商时地址和 Key 要成对换。以 remux 为例，OpenAI 协议地址是 `https://api.drami.ai/v1`，Anthropic 协议是 `https://api.drami.ai`，Key 就得来自 drami.ai 控制台。

## 容易混淆的两种情况

模型名写错通常不是 401，而是 [404 地址类问题](/posts/error-404-base-url/)；余额用完多数报 [429](/posts/error-429-rate-or-balance/)。状态码先分层，再动手，能少走很多弯路。接入前想一次测通，看[先测通再填工具](/posts/curl-test-first/)。
