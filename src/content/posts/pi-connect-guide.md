---
author: dramiai 团队
pubDatetime: 2026-12-22T10:40:00+08:00
title: "Pi 接入模型服务：拿 Key、填地址、拉列表验证三步走完"
featured: false
draft: false
tags:
  - 接入指南
  - pi
description: "Pi 本身不带模型，要接外部服务。两种协议地址怎么填、填完怎么验证、报错对照表，一篇走完。"
---

Pi 是个空壳工具，模型要靠外部服务接进来。接入只需填两样：Base URL 是服务地址，Key 是你的钥匙。下面以 remux 为例，换其他兼容服务步骤相同。

## 第一步：创建并保存 Key

去服务商控制台新建一把 Key，整段复制保存。Key 往往只在创建时完整显示一次；不要截图外发，复制时注意别带首尾空格，这是接入报错的头号来源。

## 第二步：按协议填地址

| 协议 | Base URL |
|---|---|
| OpenAI 兼容 | `https://api.drami.ai/v1` |
| Anthropic 兼容 | `https://api.drami.ai` |

Pi 里选哪种协议，就填对应一行。为什么一个带 `/v1` 一个不带，见[地址规则](/posts/base-url-v1-rules/)。混填的典型后果是 404 附带一句 `This host serves the API under /v1.`，看到就知道少了版本段。

## 第三步：拉模型列表验证

填完保存，让 Pi 拉取模型列表。能列出模型名，说明地址和 Key 都对上了；从列表里选模型，不要手打名字，手打错一个字符就可能 404。发一句话能正常回复，接入完成。

## 报错对照

| 现象 | 先查什么 |
|---|---|
| 401 `invalid api key` | 重新整段复制 Key；确认 Key 与地址同源，见 [401 排查](/posts/error-401-key-check/) |
| 404 附版本提示 | OpenAI 协议补上 `/v1` |
| 404 空响应 | 地址只填到版本段，检查 `/v1/v1`，见 [404 排查](/posts/error-404-base-url/) |
| 429 | 先停十几秒单发一次，还报查余额，见 [429 排查](/posts/error-429-rate-or-balance/) |

更稳的顺序是先用一条命令测通服务再填 Pi，出问题能立刻分清是哪一层，方法在[先测通再填工具](/posts/curl-test-first/)。模型选哪档划算，看[按用途选模型](/posts/choose-model/)。
