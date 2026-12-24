---
author: dramiai 团队
pubDatetime: 2026-12-24T10:00:00+08:00
title: "How API relay pricing works: what you actually pay for, and what to check first"
featured: false
draft: false
tags:
  - English
description: "Relays resell model access by the token. How input, cached input and output pricing stack up, pay-as-you-go vs subscriptions, and the checks to run before you top up."
---

An API relay is a middleman: it holds accounts with model providers and resells access to you through one key and one endpoint. That convenience is what you pay for, so the pricing question is not "is there a markup" but "is the markup visible, and does the math match your usage".

Disclosure up front: remux (drami.ai) is our own relay, so treat this as a vendor explaining the category, and apply the same checks to us.

## The three prices on every model

Almost every relay lists three per-token prices per model:

- **Input**: what you send — your prompt, the conversation history, any documents you paste in.
- **Cached input**: repeated input the provider can reuse, billed at a discount. Long system prompts and multi-turn chats benefit most.
- **Output**: what the model generates. Output is usually the most expensive tier, which is why long answers cost more than long questions.

A cheap headline price often hides an expensive output tier. Compare all three numbers, weighted by how you actually use the model: chat-heavy use is output-heavy, document analysis is input-heavy. If you read Chinese, our [model pricing breakdown](/posts/model-pricing/) walks through the arithmetic.

## Pay-as-you-go vs subscription

Relays sell access two ways. Pay-as-you-go deducts from a balance per token; subscriptions give a monthly quota, sometimes with rate limits inside. Pay-as-you-go suits irregular use and trying a service out — our own setup, for example, gives $1 of trial credit at signup and then charges by usage. Subscriptions only win if you reliably burn through the quota every month; unused quota is money left on the table.

Either way, check three rules before paying: does balance expire, is there a minimum top-up, and what happens when quota runs out mid-request — a clean error or a silent downgrade to a cheaper model?

## Checks to run before you top up

1. **Public price list.** Models and per-token prices should be visible before signup. If pricing only appears after you pay, walk away.
2. **Model list you can verify.** The relay should name exact models, not vague labels. After signup, pull the model list from the API and compare it with the public page — [curl first](/posts/en-curl-first/) shows how to test an endpoint in seconds.
3. **Error transparency.** Send a request with a fake key. A well-run relay returns a clear `invalid api key`; a sloppy one returns a generic 500. How to read the common codes is covered in [reading API errors](/posts/en-reading-errors/).
4. **Small first top-up.** Whatever the checks say, start with the smallest amount and watch a week of billing against your own usage logs.

## Red flags

Prices far below the provider's own list with no explanation, "unlimited" plans with unpublished rate limits, and balances that expire quickly are the classic traps. A relay has real costs; if the math cannot work for them, it will stop working for you, usually without notice.

## Bottom line

Read all three price tiers, match the billing model to your usage pattern, verify the model list and error behavior with your own test calls, and start small. Pricing you can audit is the whole point of using a relay.
