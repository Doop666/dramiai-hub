---
author: dramiai 团队
pubDatetime: 2026-12-22T09:40:00+08:00
title: "API 404 多半是地址拼错：Base URL 三段拆开查"
featured: false
draft: false
tags:
  - 报错自查
  - "404"
  - base url
description: "404 时 Key 通常没问题，错在地址。域名、版本、路径三段逐段核对，附真实请求记录。"
---

报 404 先别换 Key。404 的意思是：**你敲的这个地址不存在。** 把 Base URL 拆成三段看，错误基本就藏在拼法里。

```
https://api.drami.ai /v1 /chat/completions
└──── 域名 ────┘ └版本┘ └── 接口路径 ──┘
```

域名决定去哪家，版本段决定走哪代接口，路径由工具按协议自己拼。用户要填的只有前两段，填多了、填少了都 404。下面是 2026 年 12 月 17 日对 remux 接口的实测。

## 少了版本段

OpenAI 协议请求 `https://api.drami.ai/models`（没带 `/v1`），返回 404 并附一句提示：`This host serves the API under /v1.` 看到这句，把地址补成 `https://api.drami.ai/v1` 即可。Anthropic 协议是例外，地址只填 `https://api.drami.ai`，版本段由工具拼，两种填法别混，原理见[两种协议的地址规则](/posts/base-url-v1-rules/)。

## 版本段写了两遍

请求 `https://api.drami.ai/v1/v1/models`，404 空响应。常见原因是把完整接口地址填进 Base URL，工具又拼一遍路径。记住：Base URL 只填到版本段为止。

## 路径或模型名不存在

请求一个不存在的路径同样是 404 空响应。还有一种藏在模型名里：名字拼错、大小写不对、用了别家的命名，都会 404。模型名从控制台列表整段复制，不要凭印象手打。

## 和其他状态码分开

Key 不对是 [401](/posts/error-401-key-check/)，没权限是 [403](/posts/error-403-permission/)，太快或没余额是 [429](/posts/error-429-rate-or-balance/)。看到 404，只查地址和模型名，换 Key 解决不了门牌号错误。
