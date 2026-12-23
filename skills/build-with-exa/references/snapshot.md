# Exa Snapshot Reference

Historical page versions via `snapshotAsOf` on `POST /contents` and `POST /search`.

## Canonical Docs Links

- Base docs URL: `https://exa.ai/docs`
- Exa Snapshot: `/search/snapshot`
- Contents reference: `/reference/get-contents`
- Search reference: `/reference/search`

## Contents

- Overview
- Contents as of a date
- Search as of a date
- How snapshots work
- Snapshot vs freshness
- Critical pitfalls

## Overview

Exa Snapshot keeps stored versions of the pages Exa has crawled. Sending `snapshotAsOf` as an ISO 8601 date (`YYYY-MM-DD`) pins a request to that date. Exa returns the newest version of each page stored by then and never fetches the live page.

Use Snapshot when the task needs page content as it was, not as it is:

- backtesting agents against what the web said at the time
- evals pinned to a fixed date
- comparing earlier versions of docs, pricing pages, policies, or filings

"Snapshot" in Exa's product vocabulary always means this historical retrieval. A plain `/contents` call returns the current page; it is not a snapshot.

## Contents as of a Date

`snapshotAsOf` is a top-level field on `/contents`, next to `urls` and the content fields.

```json
POST https://api.exa.ai/contents
{
  "urls": ["https://www.python.org/downloads/source/"],
  "snapshotAsOf": "2026-06-01",
  "text": true
}
```

```python
from exa_py import Exa

exa = Exa(api_key="YOUR_EXA_API_KEY")
result = exa.get_contents(
    ["https://www.python.org/downloads/source/"],
    snapshot_as_of="2026-06-01",
    text=True,
)
```

```typescript
import Exa from "exa-js";

const exa = new Exa();
const result = await exa.getContents(["https://www.python.org/downloads/source/"], {
  snapshotAsOf: "2026-06-01",
  text: true,
});
```

URLs with no version stored by the cutoff are omitted from `results` and reported in `statuses` with `"status": "error"` and `"tag": "CONTENT_NOT_CACHED"`. Served versions carry `"source": "cached"`.

## Search as of a Date

On `/search`, `snapshotAsOf` goes inside `contents`, like every other content option.

```json
POST https://api.exa.ai/search
{
  "query": "latest stable Python release notes",
  "numResults": 3,
  "contents": {
    "snapshotAsOf": "2026-07-01",
    "highlights": true
  }
}
```

```python
result = exa.search(
    "latest stable Python release notes",
    num_results=3,
    contents={"snapshot_as_of": "2026-07-01", "highlights": True},
)
```

Search returns only pages with a version stored by the `snapshotAsOf` date and serves the newest eligible version.

## How Snapshots Work

| Field | Where | Meaning |
| --- | --- | --- |
| `snapshotAsOf` | `/contents` top level; `/search` inside `contents` | ISO 8601 date (`YYYY-MM-DD`), read as the start of that day in UTC. Exa returns the newest version stored by then. |

For both endpoints:

- Returned page content comes from that stored version.
- Title, author, publication date, text, highlights, and summaries are generated only from that version.
- Pages without an eligible version stored by the cutoff are omitted.

## Snapshot vs Freshness

`snapshotAsOf` and `maxAgeHours` answer opposite questions and are never sent together.

| Need | Field |
| --- | --- |
| The page as it was on a past date | `snapshotAsOf` |
| The page as it is now, at most N hours old | `maxAgeHours` (see `references/contents.md`) |
| Results published within a date range | `startPublishedDate` / `endPublishedDate` (see `references/search.md`) |

Neither `maxAgeHours: 0` (force a live crawl) nor a published-date filter returns an earlier version of a page.

On `/search`, `snapshotAsOf` makes the request ignore `startPublishedDate` and `endPublishedDate` and adds an `IGNORED_FIELD` warning to the response.

## Critical Pitfalls

1. Do not answer "snapshot" with a plain `/contents` request or with `maxAgeHours`; only `snapshotAsOf` returns a stored past version.
2. On `/contents` the field is top level; on `/search` it is nested inside `contents`.
3. Do not combine `snapshotAsOf` with `maxAgeHours`, `livecrawl`, `livecrawlTimeout`, or `subpages`; the request is rejected with `INVALID_REQUEST`. On `/search`, use `auto` (the default type) or `lite` with `snapshotAsOf`. `deep` and `deep-reasoning` are not supported.
4. Expect omissions: pages without a stored version before the cutoff are dropped (`CONTENT_NOT_CACHED` on `/contents`), so check `statuses` and result counts.
5. Do not rely on resending the same URLs and `snapshotAsOf` for identical inputs. Results, their order and highlights can change between requests, so save the original response.
