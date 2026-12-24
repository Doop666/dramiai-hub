---
author: dramiai 团队
pubDatetime: 2026-12-24T10:00:00+08:00
title: "drami 使用方法：注册、拿 Key、填地址，五分钟跑通第一次调用"
featured: false
draft: false
tags:
  - 接入指南
description: "drami（remux）从注册到第一次成功调用的完整步骤：拿 Key、OpenAI 与 Anthropic 两种 Base URL 怎么填、选模型、curl 验证、报错去哪查。"
---

很多人搜到 drami，第一反应是「这东西怎么用」。其实它就是一个模型 API 中转站：你注册、拿一把 Key，把地址和 Key 填进你用的工具里，就能调用 GPT、Claude、Gemini、Grok 和 DeepSeek、GLM、Kimi 等国产模型，一共 35 个，不用每个模型单独去注册账号。下面按顺序走一遍。

说明在前：remux（drami.ai）是我们自己的服务，这篇是自家产品的使用说明，步骤对任何同类中转站也大同小异。

![drami 使用方法流程图：注册、拿 Key、填 Base URL、选模型验证](/images/drami-how-to-use-flow.svg)

## 第一步：注册并拿 Key

点文末的[注册体验](https://drami.ai/r/2wxa8sw)入口注册账号，注册送 $1 体验额度，不用绑卡就能先试。登录后进控制台，找到 API Key 管理，创建一个 Key 并复制保存。Key 只在创建时完整显示一次，丢了就重新建一把，不要把 Key 发到群里或贴到公开页面——谁拿到它，谁就能花你的余额。

## 第二步：填 Base URL

drami 支持两种协议：OpenAI 兼容填 `https://api.drami.ai/v1`，Anthropic 兼容填 `https://api.drami.ai`，为什么一个带 /v1 一个不带，看《[Base URL 带不带 /v1](/posts/base-url-v1-rules/)》，这里不展开。

## 第三步：选模型

控制台的模型页能看到全部 35 个模型和各自的输入、缓存、输出价格。第一次用别纠结：日常聊天和写作选便宜档，写代码选编程向模型，长文档选上下文大的。计费是按量付费，用多少扣多少，体验额度用完再决定充不充。

## 第四步：验证一次再填工具

填进工具之前，先按《[接入工具前先 curl 一下](/posts/curl-test-first/)》的方法在终端发一个最小请求，能正常返回再往工具里填同样的地址和 Key。这一步的意义是把问题范围缩小：curl 通而工具不通，毛病在工具配置；curl 就不通，查账号和 Key。

## 报错了去哪查

第一次调用最常见的三个报错，对号入座：

- **401**：Key 抄错、失效或串了服务商，看《[API 401 怎么办](/posts/error-401-key-check/)》。
- **404**：多半是 Base URL 拼错或 /v1 填反，查地址拼写。
- **429**：限流或余额不足，两种处理方法相反，分清限流还是余额不足。

## 小结

注册拿 Key → 按协议填对 Base URL → 选模型 → curl 验证 → 填进工具。五步里最容易翻车的是第二步的 /v1，记住 OpenAI 带、Anthropic 不带，基本就顺了。
