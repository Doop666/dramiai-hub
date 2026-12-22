---
author: dramiai team
pubDatetime: 2026-12-22T11:40:00+08:00
title: "Curl first: test the endpoint before blaming the tool"
featured: false
draft: false
tags:
  - English
  - curl
description: "One curl request splits setup problems into provider side and tool side. What 200, 401 and 404 each prove."
---

When an AI coding tool fails to connect, its error message is usually a wrapped, shortened version of the real one. Debugging through that layer wastes time.

Split the problem instead. Test the provider directly, with no tool in between:

```bash
curl -i https://api.drami.ai/v1/models \
  -H "Authorization: Bearer <your key>"
```

This asks for the model list, costs no chat tokens, and answers the first question that matters: do this URL and this key work together?

## Reading the result

A 200 with a model list proves URL and key are fine; if the tool still fails, look at its config: wrong protocol, a hand-typed model name, or a stale environment variable in an old terminal.

A 401 with `invalid api key` means the provider does not recognize the key. Re-copy it whole from the console, check for stray spaces, and confirm it was created at the same provider the URL points to.

A 404 means the URL is assembled wrong. A missing `/v1` returns a hint sentence on this endpoint; a doubled `/v1/v1` returns an empty 404. The [base URL rules](/posts/en-base-url-rules/) note covers both.

Provider first, tool second. Ten seconds of curl beats an hour of toggling settings. For 403 and 429, see [reading error responses](/posts/en-reading-errors/).
