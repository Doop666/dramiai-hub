---
author: dramiai 团队
pubDatetime: 2026-12-22T10:20:00+08:00
title: "Base URL 带不带 /v1，取决于协议：填反的后果实测"
featured: false
draft: false
tags:
  - 接入指南
  - base url
description: "OpenAI 兼容地址带 /v1，Anthropic 兼容不带。原因在路径拼接方式，填反分别返回什么有实测记录。"
---

接入时问得最多的问题就是 Base URL 到底带不带 `/v1`。答案不看服务商，看协议，因为两种协议拼路径的方式不同。

- **OpenAI 兼容**：工具在地址后拼 `/chat/completions`、`/models`，所以地址要带到版本段，形如 `https://api.drami.ai/v1`
- **Anthropic 兼容**：工具自己拼 `/v1/messages`，地址只填域名，形如 `https://api.drami.ai`

remux 两种协议都支持，上面就是它在 drami.ai 的两个地址。换别家兼容服务，规则相同，只是域名不同。

## 填反会看到什么

以下是 2026 年 12 月 17 日用假 Key 实测的结果，假 Key 的好处是能把地址错误和身份错误分开看。

OpenAI 协议少了 `/v1`，请求 `https://api.drami.ai/models` 返回 404，附言 `This host serves the API under /v1.`，等于服务器亲口告诉你版本段在哪。

`/v1` 写两遍，请求 `https://api.drami.ai/v1/v1/models` 返回 404 空响应，多半是把完整路径填进了地址栏。

地址正确、Key 是假的，返回 401 和 `invalid api key`。Anthropic 接口同样如此。也就是说 **404 查地址，401 查 Key**，先分层再动手，细节见 [404 排查](/posts/error-404-base-url/)和 [401 排查](/posts/error-401-key-check/)。

## 填之前三秒自查

工具里选的协议和地址对得上吗？地址后面有没有多拼路径？Key 和地址是不是同一家？三问过完，再按[先测通再填工具](/posts/curl-test-first/)的方法验证一次，基本不会卡在接入这一步。
