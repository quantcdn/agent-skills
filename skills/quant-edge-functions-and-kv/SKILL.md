---
name: quant-edge-functions-and-kv
description: Use when writing, deploying or debugging Quant edge functions on QuantCDN or QuantGov - request functions, auth functions (auth middleware), content filters, inline (`{{QUANT_FN:uuid}}`) and scheduled functions - or when a function uses a KV store (secrets, `increment`, ledgers). Covers the body contract (`event.request`, `event.geo`, `quant-client-ip`, returning a `Response`), auth functions returning 201 to continue, `quant/edge-functions.json` and `quant/edge-rules.json` (UUID identity, `function_ref`), deploying with `quantcdn/deploy-action` (`functions`, `rules`, `api-token`), KV store IDs and linking, `kvStore.open` handles, `for await` paging (`maxPages`), `KVError` codes, limits and `verifyChain`, and function logs (`console.log`). Also use when an auth path returns 503, an auth rule lets everyone through, a function sees the wrong path, a KV call says "Access to KV store ... is not allowed", a KV loop throws `LIMIT_EXCEEDED`, a page is empty with `hasMore: true`, or an inline token is not replaced.
---

# Edge functions and KV on Quant

Edge functions run your JavaScript on Quant's edge for each matching request. KV stores keep
data that functions read and write. For the platform overview, load `quant-platform`. For the
rules that run functions, see `quant-rules-and-routing`. For the `quant functions` and
`quant rules` commands, see `quant-cli`.

## Applies to

Both platforms: QuantCDN (`https://dashboard.quantcdn.io`) and QuantGov (`https://dash.quantgov.cloud`).
Functions and KV behave the same on both. Checked 2026-11-07 against `@quantcdn/quant-cli` 7.0.2,
`quantcdn/deploy-action` v7.1.2, the edge runtime (including the `kvStore` declarations) and the
public docs.

| | Public | Gov |
|---|---|---|
| Dashboard (Compute section) | `https://dashboard.quantcdn.io` | `https://dash.quantgov.cloud` |
| Content API (function uploads, `endpoint`) | `https://api.quantcdn.io/v1` | `https://api.quantgov.cloud/v1` |
| Platform API (rules, KV, `api-base-url`) | `https://dashboard.quantcdn.io/api/v2` | `https://dash.quantgov.cloud/api/v2` |

Ask for the dashboard URL if you do not know the platform.

## Function types

| Type (manifest `type`) | Runs when | Must return | Dashboard |
|---|---|---|---|
| `function` (`edge` is the same) | A function rule matches, or an inline token, or a schedule | A `Response` | Compute, Functions |
| `auth` | An auth rule matches | `Response` with status **201** to continue; any other response goes to the visitor | Compute, Auth Middleware |
| `filter` | A content filter rule matches; transforms the final response | A `contentFilter` class (below) | Compute, Content filters |

- **Inline** and **scheduled** are ways to run a `function`-type function, not separate types.
- Auth and filter functions run only through a rule.

## The function body

A function file is the **body of an async function**, not a module. Quant provides `event` and
`kvStore`. Use top-level `await` and `return`. Do not write `export default`, `addEventListener`
or a `fetch(request, env)` handler: they do not run.

```js
// quant/edge-functions/whoami.js
const KV = `${event.quantOrg}-${event.quantProject}-stats`; // store ID, see "KV stores"
const ip = event.request.headers.get('quant-client-ip');     // true client IP
const path = new URL(event.request.url).pathname;           // the path the visitor asked for
const visits = await kvStore.increment(KV, 'visits:whoami');

return new Response(JSON.stringify({
  ip,
  country: event.geo.country_code,
  path,
  visits,
}), {
  status: 200,
  headers: { 'Content-Type': 'application/json', 'Cache-Control': 'private, no-store' },
});
```

| Value | Meaning |
|---|---|
| `event.request` | The visitor's request (`Request`): `method`, `headers.get()`, `url`, `json()`, `text()`. Its `url` keeps the requested path |
| `event.url` | A `URL` with the public host name. It can differ from the URL the browser sent; for the URL the visitor requested, use `event.request.url` |
| `event.geo` | `country_code`, `country_name`, `city`, `region`, `continent`, `latitude`, `longitude`, `postal_code`, `as_name`, `as_number`, `proxy_type`, `utc_offset` and more |
| `quant-client-ip` header | The visitor's IP address, set by Quant. Do not read `X-Forwarded-For` |
| `event.quantOrg`, `event.quantProject` | The organization and project machine names |
| `fetch`, `Request`, `Response`, `Headers`, `URL`, `crypto.subtle`, `TextEncoder` | Web APIs. Return `fetch(...)` directly to stream an origin response without buffering |

Response handling:

- If the function sets no `Cache-Control`, Quant sends `Cache-Control: private, max-age=0`. Set a
  cache header yourself only when the output is the same for every visitor.
- Headers that the function sets replace the same headers from rules (a few Quant headers,
  such as `age`, are protected).
- An uncaught exception fails the request with a server error. Catch errors and return your own
  `Response` with a clear status.

## Logs from a function

`console.log`, `console.info`, `console.warn`, `console.error`, `console.debug` and `quantLog()`
write events to the project. Read them in the dashboard under **Compute, Edge function logs**, or
with the API below. Scheduled runs log the same way.

```js
console.log('cart', { items: 3 });       // message: cart {"items":3}, level log
console.error('origin failed', status);  // level error
quantLog({ user: id, action: 'login' }); // type function, the object is the message
```

- An event has a time, a type (`console` or `function`), a level (console only), the function
  UUID and the message. Quant sets the organization, project and function. A function cannot
  write events into another project.
- Per run: at most 100 console lines, then one `warn` event that says how many lines were
  dropped. A message longer than 8,192 characters is cut and marked `truncated`.
- Events show up within about 10 minutes and are kept for 31 days.
- The same page and API also show WAF hits (`waf-hit`) and static failover events
  (`static-failover`).
- Anyone with read access to the project can read these events. Do not log secrets, tokens or
  personal data.

```bash
curl -s -H "Authorization: Bearer $QUANT_API_TOKEN" \
  "https://dashboard.quantcdn.io/api/v2/organizations/<org>/projects/<project>/edge-events?type=console,function&level=error&limit=100"
```

| Query parameter | Meaning |
|---|---|
| `type` | Comma-separated: `console`, `function`, `waf-hit`, `static-failover` |
| `function` | Only events from this function UUID |
| `level` | Console events at this level: `log`, `info`, `warn`, `error`, `debug` |
| `search` | Case-insensitive text in the message (up to 200 characters) |
| `startTime`, `endTime` | ISO 8601 or Unix epoch milliseconds |
| `limit` | Events per page, 1 to 10000 (default 100) |
| `nextToken` | The `nextToken` from the previous response, unchanged |

The response is `{ "events": [...], "count": N, "nextToken": "..." }`. Each event has
`timestamp`, `type`, `level`, `function_uuid`, `message` and `truncated`; WAF events add `host`,
`path`, `client_ip`, `rule_id` and `waf_mode`. Repeat the call with `nextToken` until it is `null`.
The token needs the `projects:read` scope. On QuantGov use `https://dash.quantgov.cloud`.

## Auth functions

```js
const STORE_ID = `${event.quantOrg}-${event.quantProject}-sessions`;
const token = event.request.headers.get('Cookie')?.match(/session=([^;]+)/)?.[1];
const ok = token && await kvStore.get(STORE_ID, `session:${token}`);
if (!ok) {
  return new Response(null, { status: 302, headers: { Location: '/login' } });
}
return new Response(null, { status: 201 }); // 201 = continue to the next rule
```

- **201 continues** to the next rule. Every other status, **including 200**, is sent to the
  visitor and the request stops. A function that returns 200 on success shows its own body
  instead of the page.
- On 201, the headers the function returns (except `Content-Type`) are added to the final
  response, so a refreshed `Set-Cookie` reaches the visitor. If the function sets no
  `Cache-Control`, Quant sets `private, max-age=0`.
- Chain several auth rules on the same URLs; each must return 201 for the next one to run.

**Note: an auth rule fails closed when its function is unavailable.** If the function is
missing, has no published revision (it was never published, or it was unpublished or deleted in
the dashboard or Studio), is not an auth function, or is invalid, Quant returns HTTP 503
with `Cache-Control: private, no-store` and a generic body. The request does not reach the content.

1. Deploy and publish the function **before** you attach the auth rule.
2. Give the auth rule a **lower weight** (earlier position) than every rule that serves or
   proxies the protected paths. A rule above it that ends processing means it never runs.
3. Purge the protected paths. A response already in the cache is served without running rules.
4. Test with no credentials: `curl -sI "https://www.example.com/members/x?cb=$RANDOM"` must
   return your refusal (401, 403 or 302), not 200.

## Content filters

```js
class contentFilter extends TransformStream {
  constructor(event, responseHeaders) {
    responseHeaders.set('x-filtered', '1');
    super({
      transform: (chunk, controller) => {
        const text = this.decoder.decode(chunk, { stream: true }).replaceAll('Intranet', 'Portal');
        controller.enqueue(this.encoder.encode(text));
      },
    });
    this.decoder = new TextDecoder();
    this.encoder = new TextEncoder();
  }
}
```

- Name the class `contentFilter`. The body is changed as it streams, chunk by chunk, so a
  word split across two chunks is not replaced. To match anything that can span a chunk —
  an element with its closing tag, a script block, a long attribute — buffer the body in
  `transform` and rewrite it in `flush` (below).
- Where a filter runs:

  | Response | Filter runs? |
  |---|---|
  | Static HTML pages | Yes |
  | Edge function responses (function rules) | Yes, **whatever the content type** |
  | Proxy, custom response and other rule responses | Only when `Content-Type` is `text/html` |
  | Static files (CSS, JS, images, PDFs) | No; header changes do not apply either |

- **Warning:** a filter rule with broad URLs (for example `*`) in front of a function rule that
  returns JSON or CSS rewrites that output too. Scope filter rules to the HTML paths, or check
  `responseHeaders.get('content-type')` in the constructor and pass chunks through unchanged.
- The filter rule continues to later rules. If several filter rules match, only the **last**
  one applies. One filter that does two jobs is the only way to combine them.
- **Warning: never store request data on `globalThis` in a filter.** A value written to the
  global object (or a change to a built-in such as `Array.prototype`) can still be there when
  the same filter handles a later request in the same project, from a different visitor. It is
  never visible to other projects or to other filters, edge functions or auth functions, and a
  new filter version starts clean. It can be discarded at any time, so it is not a cache.
  Declared variables (`const`, `let`, `function`) and properties of the filter instance are new
  for every request, and filters run in strict mode, so an undeclared assignment throws.
  Pass values between helpers as arguments or keep them on the instance. Edge and auth
  functions should follow the same rule: Quant does not promise a clean global scope.

### Rewriting a whole document

A per-chunk replace works on a short string that a chunk holds complete. It is not safe for
anything larger: a form, a table or a script block can start in one chunk and end several
chunks later, so the match fails, and a replacement built from a partial match corrupts the
page. Collect the text in `transform` and do the work in `flush`, which runs once after the
last chunk.

Wrap the rewrite in `try`/`catch` and enqueue the original text when it throws. A filter is a
change to a page that already renders without it: a bad regex or an unexpected document should
cost you the change, not the page.

```js
class contentFilter extends TransformStream {
  constructor(event, responseHeaders) {
    // Declared before super() so the callbacks close over them. Reading `this`
    // before super() is not allowed.
    const decoder = new TextDecoder();
    const encoder = new TextEncoder();
    const isHtml = (responseHeaders.get('content-type') || '').includes('text/html');
    let buffer = '';

    super({
      transform(chunk, controller) {
        // Anything that is not HTML streams through untouched and unbuffered.
        if (!isHtml) {
          controller.enqueue(chunk);
          return;
        }
        buffer += decoder.decode(chunk, { stream: true });
      },
      flush(controller) {
        if (!isHtml) return;
        buffer += decoder.decode();
        let out = buffer;
        try {
          out = buffer.replace(/<form\b[^>]*>[\s\S]*?<\/form\s*>/gi, '<p>Unavailable.</p>');
        } catch (e) {
          out = buffer;
        }
        controller.enqueue(encoder.encode(out));
      },
    });
  }
}
```

The cost is time to first byte: nothing reaches the visitor until the response is complete.
Weigh that against the page size you are rewriting.

## Inline functions

Put `{{QUANT_FN:<uuid>}}` in HTML. Quant replaces the token with the output of that published
`function`-type function, while the rest of the page can stay cached.

- Static content: turn on **Enable Inline Functions** on the project (dashboard, project, Edit).
- Proxied content: turn on **Allow Inline Functions** on the proxy rule. Only HTML is processed.
- The token must hold a full UUID. Other text stays in the page as it is.
- Unless the function sets `Cache-Control`, the whole page is sent with
  `Cache-Control: private, max-age=0`.

## Scheduled functions

Dashboard, Compute, Scheduled Execution: pick a `function`-type function, a schedule (preset or
six-field `cron(...)` expression) and the HTTP method, headers and body that the function
receives as `event.request`. Runs and their status codes appear in the dashboard; a "run now"
button tests the setup.

## Function identity and deploy

A function's **UUID is its identity**, scoped to the project. Keep it in the repository and never
change it: a new UUID creates a new function, and rules and inline tokens that name the old UUID
keep running the old one. Full schemas: [references/manifests.md](references/manifests.md).

In the dashboard (**Compute > Edge functions**, **Content filters** or **Auth middleware**), every
save publishes the function at once and keeps a revision. To roll back, open **View revisions** in
the row menu and click **Publish** on an older revision. **Unpublish** takes a function offline
and keeps its revisions. **Delete** removes every revision, cannot be undone, and first lists the
rules that run the function. The editor needs a screen at least 1024 pixels wide.

```bash
# Once per function: add an entry with a new UUID (uploads nothing). Commit the result.
quant functions-add quant/edge-functions.json quant/edge-functions/whoami.js \
  --description "Who am I API" --id whoami
```

`quant/edge-rules.json`:

```json
{
  "version": 1,
  "namespace": "site",
  "rules": [
    { "id": "whoami", "type": "function", "urls": ["/api/whoami"], "weight": 10, "function_ref": "whoami" }
  ]
}
```

GitHub Actions (gov values shown; public: `https://api.quantcdn.io/v1` and
`https://dashboard.quantcdn.io/api/v2`):

```yaml
- uses: quantcdn/deploy-action@07141321c35c2073abcd3973e2aed1c95f401259 # v7.1.2
  with:
    customer: ${{ vars.QUANT_CUSTOMER }}
    project: ${{ vars.QUANT_PROJECT }}
    token: ${{ secrets.QUANT_TOKEN }}             # content token: uploads only
    endpoint: https://api.quantgov.cloud/v1       # default is the public content API
    dir: dist
    functions: quant/edge-functions.json
    rules: quant/edge-rules.json
    api-token: ${{ secrets.QUANT_API_TOKEN }}     # project-scoped: projects:read, rules:read, rules:write
    api-base-url: https://dash.quantgov.cloud/api/v2
```

- The action checks rules access first (dry run), then deploys functions, then `dir`, then rules.
- `rules` needs `api-token` and `api-base-url`; the content token never works for rules.
- Functions deployed by the CLI or the action are published at once.
- Rules from the file are read-only in the dashboard. A rule changed there makes the next deploy
  fail with a drift report; `rules-force: true` overwrites it.
- Without CI: `quant functions quant/edge-functions.json`, then `quant rules ...` (`quant-cli`).
- **Every deploy path uploads the file at `path` as it is.** `quant functions`, deploy-action and Studio
  publish (manifest sync) do not compile, bundle or run package scripts. If you generate function code
  (TypeScript, bundling), build it first and point `path` at the output: commit the output for Studio
  publish, or build in the same CI job before `quant functions`/deploy-action. Studio publish never
  runs your build hooks (see `quant-studio`).
  Workflow details: `quant-ci-github-actions`. Terraform and Pulumi: `quant-iac`.

## KV stores

In Quant Studio, the AI assistant can write an edge function and embed it as an Island after you approve
it on a card in the chat: see `quant-studio`. Each Studio environment is its own project, so a store must
exist on every environment.

Create a store in the dashboard (**Compute > KV stores**, **Create KV store**), the platform API, Terraform
(`quant_kv_store`) or template setup. Format 2 adds indexes, conditional writes, transactions
and ledgers. The dashboard (default) and template setup create format 2 stores. The platform API
and Terraform create format 1 unless you send `"format": 2` (Terraform `format = 2`). Upgrade a
format 1 store on the store page (**Overview** tab, **Format** card: **Check (dry run)**, then
**Upgrade to format 2**), or with the upgrade API. Ledger proofs,
verification and archive downloads are also in the API ([references/kv-api.md](references/kv-api.md#kv-v2-rest-api-format-2-stores-ledgers-upgrade-export)).

- `kvStore.open()` and every store-ID-first method take the **store ID**, not the display name.
  The dashboard shows it. Stores that the dashboard and templates create use
  `<organization>-<project>-<name>`, so `${event.quantOrg}-${event.quantProject}-<name>` builds it.
- A function can use only stores that belong to, or are **linked** to, its project. Any other
  ID throws `KVError` `FORBIDDEN`: `Access to KV store <id> is not allowed`. Link a store to another project in
  the store's row menu (**Link to project**), or with `POST {dashboard}/api/v2/organizations/{org}/projects/{project}/kv/{store_id}/link`.
- Values are JSON-encoded for you: `set` an object, `get` returns the object. A missing key
  returns `null`.
- Organisation-wide **shared stores** (ID `<organization>-int-global-<name>`) are under **Edge >
  Shared KV stores**; any project in the organisation can link one, and AI custom tools use them.
- Dashboard store actions: **Clear store** deletes keys in place (optional key prefix and
  **Older than** filter; type the store name to confirm; large clears finish in the background). A
  store with a unique or count index cannot be cleared: drop those indexes first. **Delete** needs
  an empty store. The **Export** tab writes every item to compressed JSON Lines parts that you can
  download for 7 days (each link lasts 1 hour; one export at a time; secrets show `[ENCRYPTED]`).

Bind the store once with `kvStore.open(id)` and use the handle. The older form with the store ID
as the first argument (`kvStore.get(id, key)`) still works the same.

```js
const kv = kvStore.open(`${event.quantOrg}-${event.quantProject}-app`);
await kv.set('user:1', { name: 'Ada' }, { ttl: 3600 });
const user = await kv.get('user:1');                                   // null when missing
for await (const item of kv.list({ prefix: 'user:' })) console.log(item.key);   // up to 10 pages
```

| Method (handle form) | Use |
|---|---|
| `get(key)`, `getEntry(key)`, `getMany(keys)` | Read. `get` returns the value. `getEntry` returns an entry (value, timestamps, `version`); `getMany` returns entries |
| `set(key, value, { ttl, secret, ifAbsent, ifVersion })` | Write. `ttl` 60 to 31,536,000 s. `expiration`, `expiresIn`, `maxAge` and similar names throw `VALIDATION`: use `ttl` |
| `delete(key, { ifVersion })` | Delete |
| `increment(key, amount = 1, { ttl })` | Atomic add; returns the new number |
| `list(opts)`, `search(opts)` | One page (`limit` 1 to 1000, default 25) with `cursor`, `hasMore` and `pageEnd`. Also `for await`, `.pages()` and `.items({ maxPages })` |
| `atomic()...commit({ idempotencyKey })` | 1 to 25 operations, all or none (format 2) |
| `append(collection, value, { idempotencyKey })` | Add an entry to a ledger |
| `ledgerStatus(name)`, `ledgerProof(name, key)`, `verifyChain(entries)` | Ledger checks |

- Every method throws `kvStore.KVError` with `code` and `retryable`; test with
  `e instanceof kvStore.KVError`. Exception: format 1 `get`, `set` and `delete` return `null` or
  `false` on a store failure.
- An iteration stops after 10 pages (`maxPages` 1 to 100) and throws `LIMIT_EXCEEDED` with a
  `cursor` to resume. A page can be short or empty with `hasMore: true` (4 MiB or 10,000 rows read).

Full signatures, options, limits and every error code: [references/kv-api.md](references/kv-api.md).
Ledgers: [references/kv-ledgers.md](references/kv-ledgers.md).

**Secrets.** Never put API keys in function code or in a manifest. Store them as KV secrets:
`secret: true` in `kvStore.set`, the dashboard's encrypted option, the API (`"secret": true`)
or Terraform `quant_kv_item` with `secret = true`. The function reads the plain value with
`kvStore.get`. The dashboard, the API, `list`, `search` and exports show `[ENCRYPTED]`. An API
update cannot change whether an existing key is encrypted.

**Counters.** `kvStore.increment(id, key, amount)` adds atomically and returns the new number; a
missing key starts at 0. It never loses a concurrent add. It is not exactly-once: if it times
out (the edge waits 8 seconds), the add may already have applied. Do not retry it
automatically. Use an `atomic()` transaction with an `idempotencyKey` when a double count is not
acceptable.

**Ledgers.** A ledger is an append-only, hash-chained collection of a format 2 store. Declare it
on the store's Ledgers tab; functions `append()` and read with `list()` and `getEntry()`. Entries
can never change: `set`, `delete`, `increment` and `ttl` on ledger keys fail with
`LEDGER_IMMUTABLE`. `seq` counts per shard, so only a ledger with `chains: 1` has a total order.
`append` without an `idempotencyKey` gets a generated one, named on the error; retry an unknown
outcome with it. See [references/kv-ledgers.md](references/kv-ledgers.md).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| An auth-protected path returns 503 | The auth function is missing or unpublished, or the rule names the wrong function UUID | Publish the function, or fix the rule's function UUID |
| Auth rule lets everyone through | A rule above it ends processing, or a cached page | Lower the auth rule's weight; purge; test without credentials |
| Members see "ok" or "Authenticated" instead of the page | Auth function returns 200 | Return 201 to continue |
| Function sees a different path than the visitor requested | Read from `event.url` | Use `new URL(event.request.url).pathname` |
| `SyntaxError` or the function never runs | Module syntax (`export`, `import`, `addEventListener`) | Write a function body that returns a `Response` |
| `Access to KV store <id> is not allowed` | Store name instead of ID, or store not linked to this project | Use the full ID; link the store to the project |
| `Invalid KV store identifier` | The ID has characters other than letters, digits, `-` and `_` (often a display name) | Use the store ID from the dashboard |
| `kvStore.get` returns `null` for a key that exists | Format 1 store returns `null` on a failed read; wrong store ID | Check the ID; upgrade to format 2, where failures throw `KVError` |
| `{{QUANT_FN:...}}` shows in the page | Inline functions off, or the token is not a full UUID | Enable inline functions on the project or proxy rule; use the full UUID |
| Page shows `Invalid edge function.` | The function in the token is not published | Publish the function (deploy it again) |
| Page shows `Unable to find edge function with uuid: <uuid>` | No function with that UUID in this project | Check the UUID in `quant/edge-functions.json`; deploy the function |
| Filter changes nothing on a static CSS or JS file, or on a JSON proxy response | Filters skip static files and non-HTML rule responses | Use a function rule for those types |
| JSON or CSS from a function comes back altered | A filter rule also matches the function's URL; filters run on all function output | Narrow the filter rule's URLs, or skip non-HTML in the filter |
| Second filter rule ignored | Only the last matching filter applies | Combine the filters into one |
| A replacement matched part of an element, or did not match at all | A per-chunk replace cannot see a match that spans two chunks | Buffer in `transform`, rewrite in `flush` ("Rewriting a whole document") |
| A page that renders fine without the filter fails with the filter on | The filter threw — a bad pattern, or markup it did not expect | Wrap the rewrite in `try`/`catch` and enqueue the original text on error |
| Studio publish deployed an old or unbuilt function | Studio uploads the committed file at `path`; it runs no build | Commit the built file, or build in CI and deploy with `quant functions` |
| A new function appeared after a deploy | The manifest `uuid` changed | Restore the old UUID; delete the extra function in the dashboard |
| Deploy fails: rules need `api-token` | `rules` set without the platform token | Add `api-token` and `api-base-url` (`{dashboard}/api/v2`) |
| Rules deploy refused with drift | A managed rule was edited in the dashboard | Change the file, or deploy with `rules-force: true` |
| Gov deploy uploads to the wrong place | `endpoint` not set | `endpoint: https://api.quantgov.cloud/v1` |
| Counter off by one after a retry | `increment()` retried after a timeout | Do not retry automatically; use a transaction with `idempotencyKey` |
| `VALIDATION: Unknown set option` | Misspelt condition or secret option (for example `ifAbsnt`), or an expiry name such as `expiration` (hint `use ttl (seconds)`) | Use `ttl`, `secret`, `ifAbsent` or `ifVersion` |
| `for await` loop throws `LIMIT_EXCEEDED` | More than `maxPages` pages (default 10) | Resume with `e.cursor`, raise `maxPages` (at most 100), or page across requests |
| Loop stops early: a page has no items | Code stopped at the first empty page, but `hasMore` is `true` (`pageEnd` `bytes` or `budget`) | Follow `cursor` until `hasMore` is `false`, or use `for await` |
| `e.name === 'KVError'` checks miss errors, or `instanceof Error` checks are too broad | Old error test | Use `e instanceof kvStore.KVError` and read `e.code` and `e.retryable` |
| `console.log` output is not in Edge function logs | Events take up to about 10 minutes; the time range or `type` filter excludes them | Wait, widen the time range, include `console` |
| Only the first 100 lines of a run appear, then "Console output limit reached" | More than 100 console lines in one run | Log less per run; log a summary instead of each item |
| Ledger `append` timed out; unsure if it was written | Outcome unknown (`UNAVAILABLE`) | Retry with the same `idempotencyKey` (from `e.idempotencyKey` if you sent none) |

## Further reading

- Edge functions: https://docs.quantcdn.io/compute/functions/
- Auth middleware: https://docs.quantcdn.io/compute/auth-middleware/
- Content filters: https://docs.quantcdn.io/compute/content-filters/
- Inline functions: https://docs.quantcdn.io/compute/inline-functions/
- Scheduled functions: https://docs.quantcdn.io/compute/scheduled-functions/
- KV stores: https://docs.quantcdn.io/compute/kv-stores/
- KV ledgers: https://docs.quantcdn.io/compute/kv-ledgers/
- `quant functions` and `quant rules`: https://docs.quantcdn.io/content-cli/commands/functions/
- Manifests: [references/manifests.md](references/manifests.md); KV API: [references/kv-api.md](references/kv-api.md);
  KV ledgers: [references/kv-ledgers.md](references/kv-ledgers.md)
- Related skills: `quant-platform`, `quant-cli`, `quant-rules-and-routing`, `quant-ci-github-actions`,
  `quant-templates`, `quant-iac`

<!-- checked against npm:@quantcdn/quant-cli 7.0.2 -->
<!-- checked against gh:quantcdn/deploy-action 7.1.2 -->
