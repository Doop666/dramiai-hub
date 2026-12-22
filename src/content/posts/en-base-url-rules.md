---
author: dramiai team
pubDatetime: 2026-12-22T11:20:00+08:00
title: "Base URL rules in English: when /v1 belongs and when it breaks"
featured: false
draft: false
tags:
  - English
  - base url
description: "OpenAI-compatible endpoints include /v1 in the base URL; Anthropic-compatible ones do not. Measured responses for each mistake."
---

Most "my key does not work" reports turn out to be base URL mistakes, and the `/v1` suffix is the usual suspect: present where it should be absent, or missing where it is required.

The rule comes from how each protocol assembles paths. OpenAI-compatible clients append `/chat/completions` and `/models`, so the base URL ends at the version segment: `https://api.drami.ai/v1`. Anthropic-compatible clients append `/v1/messages` themselves, so the base URL is only the host: `https://api.drami.ai`. Both are remux endpoints on drami.ai; other compatible providers follow the same pattern.

## What each mistake returns

Measured on 2026-12-17 with a deliberately invalid key, which keeps routing failures and auth failures distinguishable.

Missing `/v1` on the OpenAI side: `GET https://api.drami.ai/models` returns 404 with the hint `This host serves the API under /v1.`

Doubled `/v1`: `GET https://api.drami.ai/v1/v1/models` returns an empty 404, typical when a full endpoint path was pasted into the base URL field.

Correct URL with a bad key: 401 with `invalid api key`, on both protocols.

So 404 means fix the URL, 401 means fix the key. Before configuring any tool, run the [curl-first check](/posts/en-curl-first/); for the full status map, see [reading error responses](/posts/en-reading-errors/).
