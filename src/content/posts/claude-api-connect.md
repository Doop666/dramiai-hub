---
author: dramiai 团队
pubDatetime: 2026-12-24T10:00:00+08:00
title: "Claude API 怎么接入？Anthropic 协议和 OpenAI 协议别混填"
featured: false
draft: false
tags:
  - 接入指南
description: "用 Anthropic 协议接 Claude 时地址、Key 填法和请求头都和 OpenAI 协议不同。分清两种协议，少走一半弯路。"
---

想用 Claude 的 API，第一关不是注册，是分清协议。市面上的工具分两派：一派按 OpenAI 的格式发请求，一派按 Anthropic 的格式发。格式对不上，Key 再正确也调不通，报错还经常看不出原因。

## 两种协议差在哪

差别不只是地址，整套「说话方式」都不同：

- **地址**：OpenAI 协议的 Base URL 通常带 `/v1`，Anthropic 协议不带。这一条的原理已有专文《[Base URL 带不带 /v1](/posts/base-url-v1-rules/)》，不再复述。
- **Key 的放法**：OpenAI 协议把 Key 放在 `Authorization: Bearer` 请求头里；Anthropic 协议用的是 `x-api-key` 请求头，还要带一个 `anthropic-version` 版本号。工具里选错协议类型，Key 就被塞进了错误的格子。
- **请求体**：OpenAI 格式把系统提示混在 messages 里，Anthropic 格式的 system 是单独字段。手写请求时照抄另一派的示例，必然报错。

好消息是：用现成工具的话，这些细节工具替你处理，你只需要选对协议类型、填对地址。

## 在中转站上接 Claude 的填法

以我们自己的 remux（drami.ai）为例，它同时支持两种协议，Claude 在模型列表里（全站 35 个模型，含 GPT、Claude、Gemini、Grok 与国产模型）：

- 工具要求 **Anthropic 协议**时：Base URL 填 `https://api.drami.ai`，Key 填控制台创建的 Key，模型选列表里的 Claude 型号。
- 工具只支持 **OpenAI 协议**时：Base URL 填 `https://api.drami.ai/v1`，同样一把 Key，模型照样选 Claude——中转站在中间做了格式转换，你不用管。

判断工具要哪种，看它的设置项：出现「Anthropic」「Claude 官方格式」字样的选前者；只有「OpenAI 兼容」「自定义 API 地址」的选后者。两个选项都有的，优先 Anthropic 原生格式，工具调用等细节还原得更完整。

## 接不通时按顺序查

1. **先确认协议选对**：这是 Claude 接入失败的头号原因。把工具的协议类型和地址对照上面两条检查一遍。
2. **401**：Key 本身的问题，抄错、失效或串了服务商，排查见《[API 401 怎么办](/posts/error-401-key-check/)》。
3. **403**：Key 没问题但权限不够，可能是模型不在 Key 的可用范围。
4. **404**：地址拼错或协议和地址不匹配，见《[API 404 多半是地址拼错](/posts/error-404-base-url/)》。

还有一个隐蔽坑：模型名要和服务商列表里的一字不差。自己手打的模型名哪怕只差一个后缀，服务端也认不出来，报的往往是 404 或「模型不存在」，看起来像地址问题，其实是名字问题。能拉列表就拉列表，别手打。

## 小结

接 Claude 先问工具要哪种协议：Anthropic 格式填不带 /v1 的地址，OpenAI 格式填带 /v1 的，Key 是同一把。协议、地址、模型名三样对齐，基本一次跑通。
