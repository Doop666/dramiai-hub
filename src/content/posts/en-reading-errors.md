---
author: dramiai team
pubDatetime: 2026-12-22T12:00:00+08:00
title: "Reading API errors: 401, 403, 404, 429 without guessing"
featured: false
draft: false
tags:
  - English
  - errors
description: "Four status codes cover almost every LLM API setup failure. What each proves and which ones retrying never fixes."
---

LLM API setup failures look mysterious inside tools and mundane in raw responses. Four status codes account for nearly all of them.

## 401: key not recognized

The provider looked at your key and said no. Measured example with an invalid key: `invalid api key`. Check in order: copied whole with no stray spaces, not expired or deleted, created at the same provider as the base URL. Retrying changes nothing.

## 404: address does not exist

Routing, not auth. On OpenAI-compatible endpoints this is usually a missing or doubled `/v1`; see the [base URL rules](/posts/en-base-url-rules/). A mistyped model name also surfaces as 404 on some providers, so copy model names from the provider list.

## 403: recognized but not allowed

Your key is real, yet this call is refused: the model is not enabled, the account is restricted, or the key was created with a narrow scope. Read the error body first. A quick test: call a model you know is enabled. If that works, it is per-model permission; if it also fails, check account status. We have not reproduced 403 with a test key because it needs a real account state; this section is guidance, labeled as such.

## 429: slow down, or top up

Rate limiting and empty balance share this code on many providers. The body separates them: rate-limit wording means wait and reduce concurrency; balance or quota wording means waiting fixes nothing. On remux, treat 429 as balance first.

Status code first, body second, config third. Most debugging goes wrong by starting at step three. Start with the [curl-first check](/posts/en-curl-first/).
