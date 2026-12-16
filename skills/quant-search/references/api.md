# Search API reference

Three separate APIs. Use the one that matches the product (see `SKILL.md`).

## 1. Keyword search records (content API)

Base: `https://api.quantcdn.io/v1` (QuantCDN), `https://api.quantgov.cloud/v1` (QuantGov).
Auth: three headers on every call, with the **project** token (not a dashboard token):

| Header | Value |
|---|---|
| `Quant-Customer` | organisation (customer) ID |
| `Quant-Project` | project ID |
| `Quant-Token` | project token |

| Call | Purpose |
|---|---|
| `GET /search` | Index status: size and configuration. (`quant search status` prints `index.entries`.) |
| `POST /search` | Create or update records. Body: JSON array. `title`, `url`, `content` required. Optional `summary`, `image`, `categories` (array or object of arrays), `tags` |
| `POST /search/facet` | Make attributes filterable. Body: `["categories","tags"]` |
| `DELETE /search` with header `Quant-Url: /about-us` | Remove one record |
| `DELETE /search/all` | Remove every record |

```bash
curl -X POST "$ENDPOINT/search" -H "Quant-Customer: $CUSTOMER" -H "Quant-Project: $PROJECT" \
  -H "Quant-Token: $TOKEN" -d @search-records.json
```

Notes:

- The public API page lists `summary` as required; the CLI, the dashboard docs and the content
  schema require only `title`, `url`, `content`. Send `summary` anyway: it is the snippet in results.
- `content` may contain HTML; tags are stripped.
- A record update re-indexes even when the page body is unchanged.
- Errors: 400 invalid record, 401 bad token, 429 rate limited. The page `api/search` lists the shapes.
- `search_record` in a content push (`POST /v1`) takes `title`, `summary`, `content`, `image`,
  `categories` (object: taxonomy name to array of terms). All keys are optional; extractors fill gaps.
- There is no documented query endpoint for keyword search.
- Search pages built in the dashboard: filter clauses are `field:value`. "Sort Order" (Search, Edit)
  takes a field and a direction (ascending or descending) per rule, applied after text relevance.
- Search pages created in the Drupal module do not appear in the dashboard, and the reverse.

## 2. AI Search management API (dashboard API)

Base: `{dashboard}/api/v3/organisations/{organisation}/projects/{project}/ai-search`
(note the spelling `organisations`). Auth: `Authorization: Bearer <dashboard API token>`; the token
belongs to one platform. Dashboard hosts: `https://dashboard.quantcdn.io`, `https://dash.quantgov.cloud`.

| Call | Purpose |
|---|---|
| `GET /ai-search` | Status: enabled, `siteId`, `pageCount`, `baseUrl`, `status` |
| `POST /ai-search/enable` | Enable. Optional body `baseUrl` (default: the project domain), `crawlerConfig`. 400 if the project has no domain and no `baseUrl`; 409 if already enabled |
| `POST /ai-search/disable` | Disable. **Deletes the index** |
| `GET`, `PUT /ai-search/settings` | Public access (`enabled`, `allowedDomains`, `searchEnabled`, `chatEnabled`, `anonymousSessions`, `sessionTTLMinutes`) and `rateLimits` (`searchPerMinute`, `chatPerMinute`, `perIpPerMinute`). Body keys `publicAccess`, `rateLimits`, `queryTextRetention` (`default`, `store`, `hash`, `none`). `GET` also returns `queryAnalyticsRetentionDays` (90 or 365), read-only |
| `GET /ai-search/pages` | List indexed pages. Query: `limit` (max 200), `cursor` (from the previous response), `search` (URL filter) |
| `POST /ai-search/pages` | Ingest pages. Body `{"pages":[{"url","title","content", "summary","tags","topics","contentType","fetchedAt","preProcessed"}]}`; `url`, `title`, `content` required (content up to 500 KB per page); at most 50 pages per call; optional `jobId` |
| `DELETE /ai-search/pages` | Body `{"urls":[...]}` and/or `{"patterns":[...]}` |
| `DELETE /ai-search/index` | Purge the whole index |
| `POST /ai-search/search` | Semantic search. Body `query` (required), `limit` (max 50), `minScore` |
| `POST /ai-search/chat` | Answer with sources. Body `message` (required), `sessionId`, `contextUrl`, `maxContextChunks` (max 20) |
| `GET /ai-search/usage?range=30d` | Usage. `range` is `<n>d`, from `1d` up to the site's analytics retention; longer returns 400 |
| `GET /ai-search/top-queries?range=30d&limit=` | Popular queries (limit max 100). Same `range` limit |
| `GET /ai-search/analytics/queries` | Export query analytics: raw rows by time, or counts by query for one month; JSON or CSV. See "Query analytics" below |
| `GET`, `POST /ai-search/crawls` | List ingest jobs (`limit` max 50); start a crawl with `{"crawler_uuid": "<uuid>"}` (409 if that crawler is already running) |
| `GET /ai-search/crawls/{jobId}` and `/pages` | Job status and per-page results (`limit`, `statusCode`, `processingStatus`) |

Settings defaults: public access off, `searchEnabled` true, `chatEnabled` true, `anonymousSessions`
true, `sessionTTLMinutes` 30 (5 to 1440), rate limits 100 searches (max 1000), 20 chat messages (max 100),
30 requests per IP (max 100) per minute. An empty
`allowedDomains` accepts any domain when public access is on.

### Query analytics

AI Search keeps a row for each search and chat. Two settings decide what is kept:

- `queryTextRetention`: `store` keeps the query text; `hash` keeps a keyed hash only, so top queries
  and exports show a label such as `Hidden query #ab12cd34` and never the text; `none` keeps no
  query rows (search and chat counts are still kept). `default` uses the organisation's default.
- `queryAnalyticsRetentionDays`: how long the rows and the usage counts are kept, 90 days. Quant can
  set 365 days for a site: ask Quant support. A change applies to rows written after it.

`GET /ai-search/analytics/queries` has two modes:

| Mode | Query | Returns |
|---|---|---|
| Raw | `from`, `to` (UTC `YYYY-MM-DD`, both included; default the last 30 days), `cursor`, `format` | One row per search or chat, oldest first: `timestamp`, `type` (`search` or `chat`), `query`, `queryHash`, `resultsCount`, `success`. At most 5,000 rows a page (fewer when rows are large). When more rows remain, JSON has `nextCursor` and CSV has the `X-Next-Cursor` header: send it as `cursor` with the same `from` and `to` |
| Counts by query | `group=query`, `month=YYYY-MM`, `format` | One entry per query for the month, by count: `query`, `queryHash`, `count`, `zeroResultCount` (searches that found nothing), `firstSeen`, `lastSeen`. At most 10,000 queries (fewer when they are long); `totalQueries` and `truncated` (JSON) or the `X-Total-Queries` header (CSV) show when some are left out |

- `format=csv` returns `text/csv`. Raw header: `timestamp,type,query,queryHash,resultsCount,success`.
  A cell that starts with `=`, `+`, `-` or `@` (also after white space), a tab, a carriage return
  or a line feed gets a leading `'`, so a spreadsheet does not run it as a formula.
- Query text longer than 4,096 characters is cut to 4,096.
- A `from` or `month` older than the site keeps returns 400 with the oldest day it keeps.
- Under `hash`, a row stored as text before the change shows `query: null`; counts by query put those
  rows in one entry with `query: null`. Under `none` the export has no rows.

Every page of a raw CSV export, in a shell loop:

```bash
BASE="https://dashboard.quantcdn.io/api/v3/organisations/$ORG/projects/$PROJECT/ai-search/analytics/queries"
Q="format=csv&from=2026-11-01&to=2026-11-30"
cursor=""; first=1
: > queries.csv
while :; do
  url="$BASE?$Q"; [ -n "$cursor" ] && url="$url&cursor=$cursor"
  if ! curl -sS --fail-with-body -D headers.txt -H "Authorization: Bearer $QUANT_API_KEY" "$url" -o page.csv; then
    cat page.csv >&2; rm -f queries.csv; exit 1   # page.csv holds the reason, e.g. a range older than the site keeps
  fi
  if [ $first = 1 ]; then cat page.csv >> queries.csv; first=0; else tail -n +2 page.csv >> queries.csv; fi
  cursor=$(grep -i '^x-next-cursor:' headers.txt | cut -d' ' -f2 | tr -d '\r')
  [ -z "$cursor" ] && break
done
```

## 3. AI Search public API (browser and server, no token)

Host: the embed host shown in the dashboard snippet. Requires public access on; the origin must be
allowed. Only these calls are documented in the dashboard:

```
GET  https://EMBED-HOST/v1/public/sites/{siteId}/search?q=your+query
POST https://EMBED-HOST/v1/public/sites/{siteId}/chat     {"message": "Your question here"}
```

Do not assume other parameters (page, filter, facet) exist for these calls.
