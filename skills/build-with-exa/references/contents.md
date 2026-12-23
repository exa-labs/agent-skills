# Contents Endpoint Reference

Known-URL extraction surface via `POST /contents`.

## Canonical Docs Links

- Base docs URL: `https://exa.ai/docs`
- Contents reference: `/reference/get-contents`
- Contents coding-agent reference: `/contents/quickstart`
- Contents best practices: `/contents/quickstart`
- Content freshness: `/contents/quickstart#content-freshness`
- Exa Snapshot: `/search/snapshot`

## Contents

- Overview
- Request shape
- Top-level content fields
- Freshness controls
- Snapshot
- Response and statuses
- Critical pitfalls

## Overview

Use the contents endpoint when:

- you already know the URLs
- you need clean extraction without first running a search query
- freshness and crawl behavior matter enough to control directly
- you want the search endpoint and contents endpoint separated into two explicit calls

## Request Shape

```json
POST https://api.exa.ai/contents
{
  "urls": ["https://arxiv.org/abs/2307.06435"],
  "highlights": true
}
```

### Core Request Parameters

| Parameter | Type | Notes |
| --- | --- | --- |
| `urls` | string[] | Primary way to pass known URLs |
| `ids` | string[] | Backwards-compatible alias for document IDs from prior Exa calls |
| `text` | boolean or object | Top-level text extraction control |
| `highlights` | boolean or object | Top-level highlights extraction control |
| `summary` | boolean or object | Top-level summary extraction control |
| `maxAgeHours` | integer | Normative freshness control |
| `snapshotAsOf` | string (ISO 8601 date-time) | Exa Snapshot: serve the newest stored version of each page at or before this instant |
| `livecrawlTimeout` | integer | Timeout in milliseconds |
| `subpages` | integer | Crawl linked subpages |
| `subpageTarget` | string or string[] | Focus which subpages to crawl |
| `extras` | object | Extra link and image extraction |

## Top-Level Content Fields

This is the most important shape difference in the Exa platform:

- on the search endpoint, content fields are nested inside `contents`
- on the contents endpoint, `text`, `highlights`, and `summary` are top-level request fields

```python
from exa_py import Exa

exa = Exa(api_key="YOUR_EXA_API_KEY")
result = exa.get_contents(
    ["https://exa.ai/docs"],
    highlights=True
)
```

### Content Field Behavior

| Field | Best For | Notes |
| --- | --- | --- |
| `text` | Full extraction | Supports `maxCharacters`, `includeHtmlTags`, `verbosity`, `includeSections`, `excludeSections`; object options require an explicit task requirement |
| `highlights` | Token-efficient excerpts | Good default for all tasks unless otherwise specified; use bare `true` |
| `summary` | Per-page summary or structured extraction | Only when the user asks Exa to summarize or extract fields from each page |

Pick exactly one of `text`, `highlights`, or `summary`. Stacking them is unnecessary. `summary` adds a per-page LLM call, and combining `text` with `highlights` increases billing for two views of the same page.

### Structured fields from known URLs

On ZDR plans or HIPAA requests, `summary` is unavailable. Fetch `text` and extract fields in your own compliant environment.

For [HIPAA mode](https://exa.ai/docs/admin/security/hipaa), confirm your team has access. Set `"compliance": "hipaa"` at the top level of each `/contents` request and use only cached pages. Omit freshness settings or set `"maxAgeHours": -1`. In Python, use `exa.get_contents(urls, text=True, extra_body={"compliance": "hipaa"})`. The SDK does not accept `compliance` as a keyword argument.

When summaries are available, use `summary.schema` at the top level of `/contents`. Set `summary.query` to focus the excerpts on the fields you need. Give each `type` a single name. For example, use `anyOf` for a product price that can be missing:

```json
{
  "urls": ["https://example.org/product"],
  "summary": {
    "query": "What price does this page show for the product?",
    "schema": {
      "type": "object",
      "properties": { "price": { "anyOf": [{ "type": "number" }, { "type": "null" }] } },
      "required": ["price"],
      "additionalProperties": false
    }
  }
}
```

Check each URL's status. Parse only nonempty `result.summary` strings with `json.loads` in Python or `JSON.parse` in TypeScript. If the summary is missing, empty or invalid JSON, record an extraction failure for that URL and continue. A valid `{"price": null}` means the price is unknown.

If the user wants to discover other product pages instead, use `/search` with `outputSchema`.

## Freshness Controls

Use `maxAgeHours` for crawl freshness. It caps how old cached page content may be before Exa livecrawls; it does not filter by publication date:

| Value | Behavior |
| --- | --- |
| omitted | A cached copy of any age when one exists, live crawl only when there is none |
| positive integer | Cache up to that age, else live crawl. If the live crawl fails, Exa can return an older cached copy |
| `0` | Live crawl, reusing a copy fetched in the last 60 seconds |
| `-1` | Cache only |

Set `livecrawlTimeout` whenever live crawling matters so slow pages do not block the whole request longer than expected. Exa reads pages on some domains from its cache only, whatever `maxAgeHours` says, so treat only pages with `statuses[].source` set to `"crawled"` as live.

Do not send `livecrawl` and `maxAgeHours` together; prefer `maxAgeHours` in requests.

## Snapshot

Top-level `snapshotAsOf` (ISO 8601 date-time) serves the newest stored version of each page at or before that instant instead of the current page: Exa Snapshot. It is the opposite of `maxAgeHours`; never send both. Full request shapes, statuses, and limits are in `references/snapshot.md`.

## Response and Statuses

The contents endpoint can return HTTP 200 even when some requested URLs fail. Always inspect `statuses`.

```json
{
  "results": [
    {
      "url": "https://example.com",
      "text": "..."
    }
  ],
  "statuses": [
    { "id": "https://example.com", "status": "success" },
    { "id": "https://failed-url.example.com", "status": "error" }
  ]
}
```

Common status/error tags include crawl timeout, unsupported URL, source unavailable, and not found conditions. Treat `statuses` as part of normal control flow, not as a rare exception path. When a model reads the result, tell it what each failure means. `CRAWL_NOT_FOUND` means Exa could not retrieve the page at that URL, so search for another URL or source instead of retrying. `CRAWL_TIMEOUT` and `CRAWL_LIVECRAWL_TIMEOUT` mean fetching timed out, and one retry may work. `SOURCE_NOT_AVAILABLE` means the site blocked or restricted access, or the fetch was stopped, so retrying will not help. The full table is at https://exa.ai/docs/integrations/tool-calling/assistant-tools#failed-pages.

## Critical Pitfalls

1. Do not wrap `text`, `highlights`, or `summary` inside a `contents` object on `/contents`.
2. Do not assume HTTP 200 means every URL succeeded; inspect `statuses`.
3. Do not add `stream: true`; the contents endpoint does not support streaming.
4. Prefer `maxAgeHours` over older `livecrawl` strings in new examples.
5. In Python SDK calls, remember `snake_case` inside nested options such as `max_characters` and `max_age_hours`.
