---
name: quant-rules-and-routing
description: Use when writing, ordering or debugging project rules on a QuantCDN or QuantGov project - redirects, proxies to an origin, custom response headers, basic auth, custom responses, serve static content, edge function, auth and content filter rules, bot challenge, error pages and the WAF on a proxy rule. Covers how a request is matched (first match wins, which actions end processing, path-only case-insensitive URL patterns, `*`, `$*` vs `$1`, mode fields such as `country` that make a list count), proxy settings (`cache_lifetime`, `origin_timeout`, `only_proxy_404`, the Quant "502 Proxy Error" page), WAF modes, bot challenge scoping, form challenge, verified-bot policy and challenge page branding, rule schedules (`schedule`, a timed switch to the static copy), the dashboard, the rules API, `quant rules`/deploy-action and Terraform/Pulumi, and testing a change (propagation, cache-busting). Also use when a rule "never matches", a redirect does not fire, Australians get a bot challenge, or the WAF does not block.
---

# Rules and routing on Quant

Project rules decide, for each request, what Quant does before it serves the project's static content:
redirect, proxy to an origin, add headers, ask for a password, return a fixed response, run a
function, show a bot challenge, or block with the WAF. For the platform overview, load `quant-platform`.

## Applies to

Both platforms: QuantCDN (`https://dashboard.quantcdn.io`) and QuantGov (`https://dash.quantgov.cloud`).
Rules behave the same on both. Only the host you call changes. Checked 2026-10-24 against the dashboard
API (`/api/v2`, specification 4.26.0), the edge runtime, `@quantcdn/quant-cli` 7.0.2,
`quantcdn/deploy-action` v7.0.1 and Terraform `quantcdn/quant` v5.14. Rule schedules checked 2026-11-22
against specification 4.37.0, and `quant rules` against `@quantcdn/quant-cli` 7.4.0.
Terraform `schedule` and `robot_challenge_verified_bots` checked 2026-12-11 against v5.24.0. Form challenge
checked 2026-12-28 on both platforms.

| | Public | Gov |
|---|---|---|
| Rules page | `https://dashboard.quantcdn.io` (project, Rules) | `https://dash.quantgov.cloud` (project, Rules) |
| Rules API base | `https://dashboard.quantcdn.io/api/v2` | `https://dash.quantgov.cloud/api/v2` |

Ask for the dashboard URL if you do not know the platform. The content API (`api.quantcdn.io/v1`,
`api.quantgov.cloud/v1`) does not manage rules.

## How a request is matched

1. Quant reads the project's rules **in list order**: the order on the dashboard Rules page, which is
   the `weight` order (lowest first). Disabled rules are skipped.
2. A rule matches only when **all** its conditions hold (AND): domain, country, traffic source, user
   agent, cookie, method, URL, IP and ASN.
3. The **first matching rule whose action ends processing produces the response**. Nothing below it runs.
   The most specific rule does not win; the first one does.
4. If no rule ends processing, Quant serves the project's static content for the path, with any
   headers that earlier rules added.

| Action | Ends processing? |
|---|---|
| Redirect, Proxy, Custom response, Serve static content, Edge function | Yes, always |
| Basic auth | Only when the credentials are missing or wrong (401). Correct credentials continue |
| Bot challenge | Only while the visitor has not passed (403 challenge page). A passed visitor continues |
| Auth function | When the function answers with any status except 201, or cannot run (503). See `quant-edge-functions-and-kv` |
| Custom response headers | No. Adds headers and continues |
| Content filter | No. Attaches a filter to the final response and continues. If the function cannot run, the filter is skipped |
| Error page | Not checked in normal flow. Used only when Quant builds an error response |

Consequences:

- Put every specific rule **above** a catch-all (`*`) proxy or serve-static rule. A rule below a
  matching proxy rule never runs.
- A headers rule must sit **above** the rule that ends processing, or its headers are never added.
- To make one path always work (for example `/.well-known/*`), put an ending rule for it at the top.

### Basic auth outside the rules: project password protection

A password prompt can also come from the project itself, not a rule: **Projects > Edit > password
protection**. It asks for one username and password on every domain of the project, or only on the
preview domain (`*.sites.quantcdn.io`) when you choose that option. It is checked separately from the
rules, so a project can have both, and visitors then see two prompts.

- To change or remove a site's password, check both places: the project's Rules (Basic auth rules) and
  Projects > Edit.
- Prefer basic auth at Quant (a rule or the project setting) over a password module in your application,
  such as Drupal Shield. Quant answers 401 at the edge, so an unauthenticated request never reaches your
  application or PHP. Together with Origin Protection, an application-level vulnerability cannot be
  reached without the credentials.

## URL patterns

- The pattern is matched against the **path only**. The query string is ignored, so `/search` matches
  `/search?q=x`. Exception: a pattern that contains `?` is matched against path and query string.
- Matching is **case-insensitive** and covers the **whole path**: `/about` does not match `/about/team`.
- `*` matches **one or more** characters of any kind, including `/`. `/blog/*` matches `/blog/a/b` but
  **not** `/blog` or `/blog/`. Add `/blog` as a second URL on the rule (a rule takes a list of URLs).
- Every other character is literal. Do not use regular expressions (`(.*)`, `^`, `$`).
- `*` alone matches every path.
- Domains: `any`, or a list of exact host names (case-insensitive). List each host; `*.example.com`
  is not a wildcard.

## Destinations: `$*` and `$1`

Redirect and proxy destinations take placeholders. Quant uses the destination **exactly as written**;
it does not append the request path for you.

| Placeholder | Value for `/api/*` and request `/api/v1/users?page=2` |
|---|---|
| `$*` | The whole matched path: `/api/v1/users` |
| `$1` to `$5` | The text matched by the 1st to 5th `*`: `$1` = `v1/users` (no leading slash) |

- The query string is added to the destination automatically (`?page=2` above), unless the URL
  pattern itself contains `?`.
- A pattern with no `*` has no `$1`. `$1` then stays in the destination as the literal text `$1`.
  For exact paths, or several URL patterns on one rule, use `$*`.
- A proxy `to` with no placeholder (`https://origin.example.com`) sends every matched request to the
  origin's `/`. To keep the path: `https://origin.example.com$*`.
- Examples: `/blog/*` to `/news/$1`; `/blogs/*/category/*` to `/categories/$2/$1`; `*` to `https://origin.example.com$*`.

## Mode fields: the list counts only when the mode names it

`country`, `traffic_source`, `ua`, `ip`, `asn` and `method` are **mode fields**. Each is `any` or the name of
the list to test. With `any` (or unset), the list is **ignored**.

| You want | Set |
|---|---|
| Only visitors outside Australia | `country: "country_is_not"`, `country_is_not: ["AU"]` |
| Only GET and HEAD | `method: "method_is"`, `method_is: ["GET", "HEAD"]` |
| Everyone except an office network | `ip: "ip_is_not"`, `ip_is_not: ["<CIDR>"]` |

`country: "any"` with `country_is_not: ["AU"]` matches **every** country. A filled-in list with mode
`any` usually means someone meant to scope the rule and did not set the mode.

- Country, traffic source and user agent conditions make Quant cache per value (`Vary`). An IP
  or ASN condition makes the response `Cache-Control: private`, so it is not cached. Use IP rules on
  small areas such as admin paths.
- `only_with_cookie` matches a cookie **name**; `*` is allowed (`SSESS*`, `wordpress_logged_in_*`).
  Through the API, write it as `cookie_name` (an empty string clears it); GET returns `only_with_cookie`.
- The rules API sets `traffic_source`, `ua` and `asn` on **every** rule type, with the same mode
  rule (`any`, `<name>_is`, `<name>_is_not`). Traffic source values: `cloud`, `vpn`, `tor-exit`,
  `abuser`, `crawler`. AS numbers are positive integers up to 4294967295, sent as strings. User agent
  entries are at most 255 characters. An invalid value returns **422**.
- Terraform and Pulumi do not take traffic source or user agent. Manage a rule that needs them in the
  dashboard or with the rules API, not in Terraform.

## Bot challenge scoping

A challenge rule with no conditions challenges **everyone**. To challenge only suspicious traffic
from outside Australia, set both conditions on the one rule (they are combined with AND):

- Traffic source: mode "is one of" with cloud / hosting providers, VPN services, Tor exit nodes and
  known abusers (dashboard).
- Country: `country: "country_is_not"`, `country_is_not: ["AU"]`.

Through the rules API the same rule is `traffic_source: "traffic_source_is"`,
`traffic_source_is: ["cloud", "vpn", "tor-exit", "abuser"]`, `country: "country_is_not"`,
`country_is_not: ["AU"]`. Terraform and Pulumi cannot set traffic source, so keep this rule in the
dashboard or the API, not in Terraform. If Terraform must own it, scope it by country only.

With only the traffic-source condition, Australian visitors on a VPN or a corporate cloud network are
challenged too. A challenged request gets a **403** challenge page (`Cache-Control: no-store`). The page
needs JavaScript: the browser solves a short computation, with no interaction for the `invisible` type.
A passed visitor continues to the next rule and gets the `quant_bot_verification` cookie for the
verification TTL (default 10800 s).

- The pass counts only for the host and project where the visitor passed, and only from the same
  network: the same IPv4 address, or the same IPv6 /64. A visitor who changes network is challenged
  again. Do not copy the cookie between hosts or clients; it does not work there.
- Cookies issued before the 2026-10 bot challenge update are not accepted. Visitors who passed
  earlier see the challenge one more time.

### Challenge a form, not the page

A rule with **Protect** set to **Forms on the page** (API `"robot_challenge_mode": "form"`) leaves the
page open to everyone and checks only what visitors send. Use it for a checkout, login or contact
form, where a full-page challenge would lose what the visitor typed. No server code or keys are needed.

```bash
DASH=https://dashboard.quantcdn.io   # gov: https://dash.quantgov.cloud
curl -X POST "$DASH/api/v2/organizations/$ORG/projects/$PROJECT/rules/bot-challenge" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Checkout form","domain":["any"],"url":["/checkout","/checkout/submit"],
       "robot_challenge_type":"invisible","robot_challenge_mode":"form"}'
```

1. List the page that shows the form **and** the URL the form submits to. They are often the same.
   `/checkout*` does not match `/checkout`, so list both if you need both.
2. Do not include a URL that other servers post to, such as a payment webhook. A server cannot pass
   the check and gets a 403.
3. Purge the page. A copy cached before the rule existed does not have the script.

Quant adds a script to the page, and the script puts a small status row above the submit button of each
form that uses `method="post"` and submits to the same host. The check runs when the visitor starts to
use the form, with no click. To choose the position, or for a form built in JavaScript, add
inside the form `<div data-quant-challenge></div>` (optional `data-theme="light"` or `"dark"`); the row then shows
only there. `robot_challenge_form_selector` limits the automatic rows to forms that match a CSS selector.

- `GET`, `HEAD` and `OPTIONS` requests are never checked, and the page stays cacheable. Every other
  method needs a pass, which the visitor holds in the `quant_form_pass` cookie for 10 minutes.
- Without a pass the answer is a **403**: `{"error":"challenge_required"}` when the request accepts
  JSON, otherwise a short page that asks the visitor to go back and try again.
- Page code that sends the form itself can wait for `window.QuantChallenge.ready()` before the request,
  and call `window.QuantChallenge.renew()` after a 403.
- A Content-Security-Policy must allow scripts and connections to the site's own host (`'self'`). If
  the script cannot load, every submission gets the 403.
- The page needs HTTPS and JavaScript. The text of the row is English, and challenge page branding and
  the verified-bot policy do not apply.
- If the application accepts a method override on `GET` (for example `?_method=POST`), turn that off,
  because the check reads the real request method.
- The check stops simple scripts, not a bot that drives a real browser. Add a WAF rate limit on the
  submit URL to control volume.

### Verified bots on a challenge rule

By default a bot challenge rule lets verified crawlers through, so search engines still index the
pages behind it. Each rule can change that per category of bot: in the dashboard under
**Verified bots** in the rule editor, or through the API with `robot_challenge_verified_bots`, for
example `{"ai_search": "block", "preview": "challenge"}`. The categories are `search`, `ai_search`,
`preview`, `monitor` and `other`, and each one is `allow`, `challenge` or `block`. Setting `search`
to anything but `allow` stops search engines from reading the pages the rule covers, so only do
that for pages that should not appear in search results.

The policy only applies to bots that Quant has verified by IP range, reverse DNS or network. A
request that only claims to be a crawler is challenged like any other visitor. The full list of bots
in each category is in [references/rule-types.md](references/rule-types.md#verified-bots).
Terraform and Pulumi set it with `robot_challenge_verified_bots` on `quant_rule_bot_challenge`
(provider v5.24.0 or later); a category left out of the block is `allow`.

### Challenge page branding

The full-page challenge can carry the organisation's look. Set it once for the organisation, and
every project uses it. A project can override any field. Branding changes only how the page looks:
which requests get challenged still comes from the bot challenge rules.

- Dashboard: the organisation **Challenge page** page (needs the Manage team permission), and the
  **Challenge page** card in each project's settings. A project field shows the inherited value until
  you override it; **Reset to organisation** removes the override.
- API: `{dashboard}/api/v2/organizations/{org}/challenge-branding` for the organisation and
  `{dashboard}/api/v2/organizations/{org}/projects/{project}/challenge-branding` for a project, with
  GET, PUT and DELETE. A PUT replaces the whole document. A project GET returns `branding` (the
  project's own values) and `effective` (what visitors get after the organisation values fill in).
- Tokens: the organisation routes need an organisation-wide token (not one limited to projects), the
  Manage team permission, and `projects:write` for PUT and DELETE. The project routes need
  `projects:read` to read and `projects:write` to change.

```bash
DASH=https://dashboard.quantcdn.io   # gov: https://dash.quantgov.cloud
curl -X PUT "$DASH/api/v2/organizations/$ORG/challenge-branding" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"theme":{"heading":"Checking your connection","accent_colour":"#004c97"}}'
```

Theme fields (all optional): `logo`, `logo_alt`, `accent_colour`, `background_colour`, `title`,
`heading`, `message`.

- `logo` is a base64 `data:` URI of a PNG, JPEG or WebP image, at most 100 KB. SVG is refused with
  a **400**.
- Colours are exactly `#RRGGBB`. The button text is black or white, chosen for contrast with the
  accent colour.
- Text fields are plain text: at most 200 characters, `message` at most 500. HTML in them shows as
  text.

A `template` is your own complete HTML page, used in place of the theme fields. It must be at most
64 KB and contain `::QUANT_CHALLENGE::` exactly once; Quant puts the challenge there. A template
without exactly one token is refused, and the standard page shows. Know these limits before you
write one:

- Scripts in the template do not run, and forms can only post to the same host. The page is for
  style only.
- Put images, CSS and fonts inline or on another `https:` host. The challenge blocks requests to the
  protected site itself, so assets on that site do not load.
- Style the challenge with your own CSS against the `qc-` classes, for example `qc-challenge`,
  `qc-heading`, `qc-message`, `qc-button` and `qc-checkbox`. In a template the widget does not take
  the theme accent colour.
- A template can redirect visitors (for example with `<meta http-equiv="refresh">`) or hide the
  challenge, and then nobody passes. Test a template on one project before you set it for the
  organisation.

A change shows on the live challenge page within about 2 minutes.

## Proxy rules

The full field list is in [references/rule-types.md](references/rule-types.md#proxy).

| Field | Behaviour |
|---|---|
| `to` | Origin URL with protocol, plus a placeholder (`$*` or `$1`) to keep the path |
| `host` | Host header sent to the origin. Empty sends the visitor's host name |
| `cache_lifetime` | String, in seconds. Empty or `-1`: the origin's `Cache-Control` is kept. `"0"`: Quant sets `Cache-Control: no-store` (nothing cached). `"600"`: `Cache-Control: public, max-age=600` |
| `origin_timeout` | String, in **milliseconds**. Unset uses 30 seconds. `"90"` is 90 ms; 90 seconds is `"90000"` |
| `only_proxy_404` | Dashboard "Only on 404". Serves Quant's static content when the path exists and proxies only when it does not. Proxied responses carry `quant-404-proxied: true` |
| `inject_headers` | Headers added to the request **sent to the origin** (for example a shared secret) |
| `proxy_strip_headers` / `proxy_strip_request_headers` | Headers removed from the response / from the request to the origin |
| `waf_enabled`, `waf_config` | The WAF for this rule (below) |

**Origin failures.** If the origin does not answer within `origin_timeout`, or the connection fails,
Quant returns its own **502 page titled "Proxy Error"** ("An error occurred when communicating with a
backend origin service."). This page comes from Quant, not from your origin. A timed-out request is
not retried. After repeated failures in a short time, Quant returns the 502 for a short cool-down
without contacting the origin. To show your own page: enable "Use static error pages" on the proxy
rule, list `502`, and publish a page at `/_quant502`.

## Schedules

Any rule can have an optional `schedule` (rules API, specification 4.37.0; dashboard rule editor,
Conditions, "Schedule"). It is being rolled out: the dashboard section shows only where it is enabled.
The edge checks it on every request; no dashboard job runs. Field details and a JSON example are in
[references/rule-types.md](references/rule-types.md#schedule).

- `mode: "active_during"` (dashboard "Apply only during"): the rule applies only inside a window.
  `mode: "inactive_during"` ("Apply except during"): the rule applies except inside a window. A skipped
  rule is passed over and the next rule is checked. No schedule, or no windows, means always on.
- **Break-glass on a timer:** put "Apply except during" on the **proxy rule itself**. Inside the window
  the proxy does not apply, so the site serves its static copy (crawler pages) and the origin gets no
  edge traffic; afterwards it proxies again by itself. Pages missing from the copy return 404 in the
  window. A schedule on a rule placed **below** a `*` proxy rule does nothing, because that rule never runs.
- **Caching:** when a request matches a scheduled rule's domains and URLs (inside or outside a
  window), the edge caps the shared-cache lifetime at 60 s (`s-maxage` and the stale directives; browser `max-age` is unchanged). A switch usually shows within
  about 1-2 minutes of a window boundary or a save. Responses cached before the schedule was added keep
  their old lifetime, so add it at least one cache lifetime before the first window (or purge). With no
  origin `Cache-Control`, a cached page can be served for up to 15 minutes after a switch; cached pages
  never reach the origin.
- **API:** a PATCH without `schedule` keeps the stored one; `"schedule": null` removes it. Invalid zones,
  times, empty `days`, end not after start, or more than 50 entries return **422**.
- **Terraform and Pulumi** (provider v5.24.0 or later): a `schedule` block on every `quant_rule_*`
  resource, with `timezone`, `mode`, `weekly` and `once`. In Pulumi the lists are `weeklies` and
  `onces`. Unlike a PATCH, removing the block from the configuration clears the schedule on the next
  apply.

## WAF

The WAF runs **only on proxy rules**. Static content served without a proxy rule is not inspected.
The organisation must have WAF enabled (ask Quant support). For the rollout order (report, review,
block) and the rest of a hardening review, load `quant-security-best-practice`.

- An unset `mode` means **report only**: the WAF logs hits and blocks nothing. The dashboard and the
  API default new rules to `report`. `waf_enabled: true` on its own therefore blocks nothing.
- Edge case: a rule with `waf_enabled: true` and no `waf_config` at all is not inspected.
- `waf_config.mode: "block"` turns blocking on. Start with `report`, read the WAF logs, add
  false-positive rule IDs to `allow_rules`, then switch to `block`.
- `allow_ip` skips the WAF for those addresses. Paranoia level 1 is the recommended default.
- A block returns **403** (rate limit: **429**) with a `Quant-Waf-Rule` header naming the rule. Custom
  pages: publish content at `/_quant_waf_403` and `/_quant_waf_429`.
- Rate limits are `waf_config.thresholds` (below). A PATCH keeps them unless it sends `thresholds`.
- Turning the WAF off (dashboard, or `waf_enabled: false`) keeps its configuration. Turning it on
  again restores the same settings.
- Logs: dashboard, **Security > WAF logs**; or `quant waflogs` (see `quant-cli`). **Security > WAF
  report** summarises matches by day, rule, mode, domain, IP and URL. It is rebuilt on a schedule,
  so a new rule shows after the next build; "The WAF is not enabled for this project" means no
  proxy rule has the WAF on. **Edge function logs** with **Include WAF hits** also lists each hit.
- Request bodies of 20 MB or more are passed to the origin without body inspection.

**Blocks that come from how a client sends the request.** These are not attacks, but the WAF blocks
them in `block` mode:

- **A request body with no `Content-Type` header** gets a 403 from rule 920340 or 920640. Without the
  header the WAF cannot parse the body, so it does not accept it. Browser forms, `fetch` with a string,
  `FormData` or `URLSearchParams`, and CMS clients always send the header. Code that sends raw bytes
  does not: `fetch` or `navigator.sendBeacon` with an `ArrayBuffer`, a typed array or a `Blob` with no
  type, and Python `requests` with `data=b"..."`. Set a `Content-Type` in that code (for example
  `application/octet-stream` or `application/json`). If you cannot change the client, add `920340` and
  `920640` to `allow_rules`.
- **WordPress block editor saves** (`POST /wp-json/wp/v2/pages/<id>`, `/posts/<id>`) send the page HTML
  inside JSON. An HTML attribute such as `onerror=` or `onload=` in that content matches an XSS rule
  (for example 941120), and the editor shows "Updating failed". Read the rule ID from the WAF log and
  add it to `allow_rules`. To keep the rule for the public site, put a second proxy rule for
  `/wp-json/wp/v2/*` above the main one, with the same origin and the extra `allow_rules`.
- **A site file whose name looks like a configuration or secret file** gets a 403 from rule 930130,
  because scanners look for these names in the URL path. Examples: `config.toml`, `config.ini`,
  `config.txt`, `config.prod.json`, `.docker/`, `.gitignore`, `.env`, `wp-config.` backups and
  `.sql.*` archives. `config.json` and `config.xml` are not blocked. Rename or move the file if
  you can. If the site must serve it, add `930130` to `allow_rules`, on a separate proxy rule for
  that path when you want to keep the check for the rest of the site.

**Rate limits through the API.** Each `thresholds` entry has a `type`: `ip` (`rps`), `header`
(`rps`, `value` = header name) or `waf_hit_by_ip` (`hits` in `minutes`), plus `cooldown` (seconds) and
`mode` (`disabled`, `report`, `block` or `bot_challenge`). A PATCH merges entries by `type`: only the
types you send change, and an empty list changes nothing. To turn one off, send its type with
`mode: "disabled"`. `rps`, `hits` and `minutes` are integers of 1 or more; `cooldown` is 0 or more.
An invalid value returns **400**.

**The WAF hit limit covers the whole project.** A `waf_hit_by_ip` limit counts WAF hits from one IP
on the rule that has the limit. When the IP goes over `hits` in `minutes`, the cooldown applies to
that IP on every WAF-enabled rule of the project, not only on that rule. During the cooldown each of
those rules answers with the limit's `mode`: **429** for `block`, a challenge for `bot_challenge`,
a log entry only for `report`. Hits on a rule with no limit of its own do not count. If several rules
have a limit, the one with the lowest `hits` sets the mode of the cooldown on rules without a limit.

```bash
BASE=https://dashboard.quantcdn.io/api/v2/organizations/$ORG/projects/$PROJECT   # gov: dash.quantgov.cloud
curl -s -X PATCH -H "Authorization: Bearer $QUANT_API_TOKEN" -H 'Content-Type: application/json' \
  "$BASE/rules/proxy/$RULE" --data '{"waf_config": {"thresholds": [
    {"type": "ip", "rps": 20, "cooldown": 60, "mode": "block"}]}}'
```

The other threshold types and the rest of `waf_config` stay as they were.

## Three ways to manage rules

| Tool | Use for | Notes |
|---|---|---|
| Dashboard, project Rules page | Any rule | Drag rules to reorder |
| Rules API (`{dashboard}/api/v2/organizations/{org}/projects/{project}/rules/{type}`) | Scripts and CI, one rule at a time | `Authorization: Bearer <token>`, a dashboard API token with `projects:read`, `rules:read` and `rules:write` |
| `quant rules` or deploy-action `rules` input | Function, auth function and content filter rules kept in the repo | Changes only the rules in its own manifest namespace. See `quant-cli` |
| Terraform `quant_rule_*`, Pulumi `@quantcdn/pulumi-quant` | Rules declared as code | `base_url` = bare dashboard host. See `quant-iac` |

API types: `redirect`, `proxy`, `headers`, `auth` (basic auth), `auth-function`, `custom-response`,
`serve-static`, `function`, `content-filter`, `bot-challenge`, `error-page`. GET lists, POST creates,
`/rules/{type}/{rule}` takes GET, PATCH and DELETE. A write sends the action fields at the top level
(for example `redirect_to`); GET returns them inside `action_config`. Field names per type are in
[references/rule-types.md](references/rule-types.md).

**Writes replace lists.** A PATCH changes only the fields you send, but each list you send replaces
the stored list: `url`, `domain`, `country_is`, `country_is_not`, `ip_is`, `ip_is_not`, `method_is`,
`method_is_not`. Sending `"url": ["/new"]` removes every other URL. Read the rule first (GET), add your
entry, and send the complete list. Values inside the action settings (for example the `headers` map)
are merged with the stored ones instead, so a PATCH cannot remove an entry there; delete the rule
and create it again.

```bash
BASE=https://dash.quantgov.cloud/api/v2/organizations/$ORG/projects/$PROJECT
curl -s -H "Authorization: Bearer $QUANT_API_TOKEN" "$BASE/rules/redirect/$RULE" > rule.json
jq '{url: (.url + ["/promo-2026"] | unique)}' rule.json |
  curl -s -X PATCH -H "Authorization: Bearer $QUANT_API_TOKEN" -H 'Content-Type: application/json' \
    --data @- "$BASE/rules/redirect/$RULE"
```

- A **409** means another change to this project's rules is in progress (or the rule is managed by
  `quant rules`). Retry after a few seconds; for a managed rule, change the manifest instead.
- Through the API, `weight` must be 0 or more. A new rule without `weight` goes to the end of the list.
- Pick one tool per rule. A dashboard edit to a Terraform rule shows as drift on the next plan. Rules
  that need traffic source or user agent conditions belong to the dashboard or the API, not Terraform.
- **400** means an invalid WAF value (`thresholds`, `notify_slack_hits_rpm`). **422** means an invalid
  field: a condition mode or list (`asn`, `ua`, `traffic_source`), or an `fn_uuid` the rule type
  cannot run. The response names the field.
- In `quant rules` manifests, `type: auth` is an **auth function** (API type `auth-function`). In the
  API and Terraform, `auth` is **basic auth** (`auth_user`, `auth_pass`).

## Test a change

1. Wait. A rule change is not instant: allow a few minutes before you judge it.
2. Bypass the cache. A response already in the cache is served **without checking the rules again**,
   and a rule change does not purge it. Add a cache-busting query string; it does not change which
   rule matches, because matching uses the path:

   ```bash
   curl -sI "https://www.example.com/old-page?cb=$RANDOM"
   ```

3. Or purge the affected paths (`quant-domains-cache-purge`).
4. Read the headers: `Location` for redirects, `Quant-Waf-Rule` for WAF blocks, `quant-404-proxied` for
   only-on-404 proxies, a `Set-Cookie: quant_bot_verification` after a passed challenge. When a
   scheduled rule was evaluated, `quant-rule-schedule` is
   `active` (the rule applied) or `inactive` (it was skipped).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| A rule never matches | A rule above it matches the same request and ends processing (often a `*` proxy or serve-static rule) | Move the rule above the catch-all |
| Headers rule has no effect | It sits below the rule that answered | Move it above the proxy, redirect or serve-static rule |
| `/blog/*` rule misses `/blog` and `/blog/` | `*` needs at least one character | Add `/blog` (and `/blog/` if used) to the rule's URLs |
| Redirect goes to `/news/$1` literally | The pattern has no `*` | Use `$*`, or add `*` to the pattern |
| Proxy sends everything to the origin home page | `to` has no placeholder | `https://origin.example.com$*` |
| Rule scoped by country challenges everyone | Mode field is `any`, so the list is ignored | Set `country: "country_is_not"` (or `country_is`) |
| Australians on VPN or corporate networks get a bot challenge | Rule scoped by traffic source only | Add `country_is_not: ["AU"]` with mode `country_is_not`; keep the rule out of Terraform |
| Pages behind a bot challenge drop out of search results, or Google reports "URL is not available to Google" | `robot_challenge_verified_bots.search` is `challenge` or `block` on the rule | Set `search` to `allow`, or narrow the rule's URLs |
| A link preview or uptime check gets the challenge page | The bot's category is `challenge` on the rule, or the bot is not one Quant verifies (Slackbot, Discordbot, a user-agent string only) | Set the category to `allow`; for an unverified bot, exclude its path from the rule |
| Visitors are challenged again after they passed | They changed network (new IPv4 address or IPv6 /64), opened another host, or hold a cookie from before the 2026-10 update | Expected. One pass covers one host, project and network |
| The challenge page still shows the Quant default after a branding save | The change has not reached every region yet, or the project overrides the field | Wait about 2 minutes; check `effective` on the project GET |
| A branding template shows no logo, fonts or styles | The assets are on the protected site, which the challenge blocks | Inline them, or load them from another `https:` host |
| Branding PUT returns 400 for the logo | The logo is SVG, over 100 KB, or not a base64 `data:` URI | Use a PNG, JPEG or WebP `data:` URI under 100 KB |
| Change "not working" right after saving | Propagation, or a cached response | Wait a few minutes; test with `?cb=$RANDOM`; purge |
| Proxied responses never cached | `cache_lifetime` is `"0"` (no-store), or an IP condition (private) | Empty or `-1` to keep origin headers, or a positive number |
| "502 Proxy Error" page from Quant | Origin timeout or connection failure; `origin_timeout` set in seconds | `origin_timeout` is milliseconds; fix the origin; custom page at `/_quant502` |
| WAF enabled but attacks get 200 | Mode is `report` (the default when unset) | Set `waf_config.mode: "block"` after tuning in report mode |
| WAF blocks real users | False positives | Add the rule ID from `Quant-Waf-Rule` or the WAF log to `allow_rules` |
| POST from your own JavaScript or script gets 403 (rule 920340 or 920640) | The body has no `Content-Type` header (raw bytes from `fetch`, `sendBeacon` or a script) | Set a `Content-Type` in the client, or allow both rule IDs |
| A file such as `/config.toml` or `/assets/config.prod.json` gets 403 (rule 930130) | The name matches a configuration or secret file that scanners look for | Rename the file, or allow 930130 on a proxy rule for that path |
| WordPress editor shows "Updating failed" (403 on `/wp-json/wp/v2/...`) | An XSS rule matches HTML in the saved content | Allow the rule ID from the WAF log, on the whole proxy rule or on a separate `/wp-json/wp/v2/*` proxy rule |
| PATCH removed other URLs or countries | List fields are replaced, not appended | GET, merge, PATCH the full list |
| Removed header still sent after a PATCH | Action settings are merged | Delete and recreate the rule |
| 409 from the rules API | Concurrent rules change, or a rule managed in code | Retry; change managed rules through `quant rules` |
| A rate limit changed after an API PATCH | The PATCH sent that `thresholds` type (merged by `type`) | GET the rule; send only the types you mean to change |
| 400 from a proxy rule PATCH | Invalid `thresholds` value (zero `rps`, `hits` or `minutes`) or `notify_slack_hits_rpm` | Send integers of 1 or more; `notify_slack_hits_rpm` 0 turns it off |
| 422 with `asn`, `ua` or `traffic_source` | Mode not `any`, `<name>_is` or `<name>_is_not`; unknown traffic source; AS number out of range | Fix the field the response names |
| Auth-protected path returns 503 | The auth function is missing, unpublished or not an auth function | Deploy and publish the function; check the rule's function UUID |
| Scheduled break-glass never switches to static | The schedule is on a rule below the `*` proxy rule | Put the schedule on the proxy rule itself, mode `inactive_during` |
| A scheduled switch shows late for some pages | Those responses were cached before the schedule was added, or the origin sends no `Cache-Control` | Add schedules one cache lifetime ahead, or purge; check with `?cb=$RANDOM` and `quant-rule-schedule` |
| `*.example.com` domain rule never matches | Domains are exact host names | List each host name, or `any` |

## Further reading

- Page rules: https://docs.quantcdn.io/dashboard/page-rules/
- CDN proxy: https://docs.quantcdn.io/dashboard/page-rules-proxy/
- Rule schedules: https://docs.quantcdn.io/dashboard/page-rules-schedules/
- WAF on a proxy rule: https://docs.quantcdn.io/dashboard/page-rules-waf/
- Configure the WAF: https://docs.quantcdn.io/guides/security/configure-waf/
- Custom error pages: https://docs.quantcdn.io/custom-error-pages/
- `quant rules`: https://docs.quantcdn.io/content-cli/commands/rules/
- Rule fields per type: [references/rule-types.md](references/rule-types.md)
- Related skills: `quant-security-best-practice`, `quant-platform`, `quant-cli`, `quant-edge-functions-and-kv`, `quant-iac`,
  `quant-domains-cache-purge`, `quant-static-sites`

<!-- checked against npm:@quantcdn/quant-cli 7.4.0 -->
