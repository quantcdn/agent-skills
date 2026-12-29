---
name: quant-csp
description: Use when building, deploying or debugging a Content Security Policy on a QuantCDN or QuantGov project with the dashboard page Security > CSP - the five setup steps (Scan, Review sources, Generate, Validate, Deploy), importing the policy a site already serves, report-only before enforcing, policy versions, adding a source or hash, restore, switching mode, the Violations tab (Approve, Dismiss, "Dismiss and ignore", ignore rules for reports that browser extensions and translate tools cause), script integrity (baseline, added/removed/changed scripts, SRI), schedules, drift, alert channels, "Collect reports only" for an application that sets its own policy, and the headers the page owns (`Content-Security-Policy`, `Content-Security-Policy-Report-Only`, `Reporting-Endpoints`, `X-Quant-Warning` on the custom headers API). Also use when a CSP breaks the site, a page shows the old header after a deploy, the origin sends its own policy, validation finds `eval`, or someone asks about ScriptAttest.
---

# Content Security Policy on Quant

**Security** > **CSP** is a page on a Quant project in the dashboard. It scans the site, builds a
Content Security Policy (CSP) from the sources the customer approves, validates it, and writes it
to the project as a response header. After that it collects the violation reports that browsers
send, and checks the scripts of the site for changes. For the other hardening steps, see
`quant-security-best-practice`. For the platform overview, load `quant-platform`.

## Applies to

Both platforms: QuantCDN (`https://dashboard.quantcdn.io`) and QuantGov (`https://dash.quantgov.cloud`).
The page is the same on both. Checked 2026-12-03 against the dashboard and the dashboard API (`/api/v2`).

- **Availability:** selected plans only, and not in trial mode. If the page shows a feature list
  and no setup steps, the organisation does not have access. Tell the customer to contact Quant.
  Do not quote a plan or a price.
- **Project type:** a project that Quant serves (a CDN project).
- **Roles:** organisation owners, administrators and developers can change a policy. Members and
  read-only users can view the page.
- **Interface:** the dashboard. There is no `quant` or `qc` command for this page. Do not invent one.
- **ScriptAttest:** Security > CSP replaces ScriptAttest (`scriptattest.com`), which is now part of
  the Quant dashboard. A ScriptAttest site does not move automatically. Set the policy up again in
  the dashboard, and import the policy the site already serves in step 1.

## When to use it

- The customer wants a CSP and the site has many pages, tags or vendors.
- A security review asks for a CSP, for script change detection, or for Subresource Integrity.
- A hand-written CSP in **Headers** is hard to keep correct.

A small site with few third-party scripts can keep a hand-written policy in **Headers**. Use one
method per project, not both.

## Setup: five steps

Nothing changes on the site until step 5.

1. **Scan.** Select the **Base URL** (one of the project's own domains, `https`) and save. Optional
   flags: **Strict scripts: use hashes for inline scripts** and **Strict styles: use hashes for
   inline styles**. Add the paths to scan in **Pages to scan**: one for each type of page (home,
   content, search, form, embedded media). Select **Start scan**. A headless browser loads each
   page and records every script, style, font, image, frame and connection.
2. **Review sources.** For each domain or inline hash: **Approve domain** / **Approve hash**, or
   **Deny**. The policy allows only approved sources. Read the **Supply chain risk** warning for
   public CDNs that serve any package. A page that shows `data:` images, fonts or media gives a
   `data:` source for that type. Approve it to allow `data:` there. A site that loads only its own
   files and no `data:` content has no source to review; select **Continue**.
3. **Generate.** **Generate policy** builds Version 1 from the approved sources. Read the warnings
   (for example `'unsafe-inline'` is on, or a third-party script origin).
4. **Validate.** **Validate** loads each enabled page with the draft policy and lists what the
   policy blocks. Each finding has a fix button (**Approve domain**, **Approve hash**,
   **Allow data:** for a blocked `data:` image, font or media, or **Allow '<keyword>'** with a
   confirm dialog). A `data:` script or style has no fix button: move it to a file. An approval can
   show new violations, so validate again until none remain. **Continue** stays off until a
   validation finds no violation, and the wizard stays at this step after a page reload while the
   last validation has violations. **Deploy anyway** continues with open findings; use it only for
   a report-only deploy.
5. **Deploy.** Select **Report-only** ("Browsers report violations and block nothing") or
   **Enforcing** ("Browsers block what the policy does not allow"). **Headers to write** and the
   confirm dialog show the exact headers. Quant writes them to the project and clears the project
   cache. Allow up to about a minute.

### Import an existing policy

If the site already sends a CSP (from the project headers or from the origin), step 1 shows
**This site already serves a CSP** with the mode, the source and the text.

- **Import as version 1** starts from that policy. **Skip** builds a new one from the scan.
- Report directives in the imported policy are replaced with Quant's own on deploy.
- If the site sends several headers of the same name, only the first is imported.
- After setup, **Policy** > **Import** takes one pasted `Content-Security-Policy` value and a mode.

### Report-only first, then enforcing

1. Deploy in **Report-only** mode.
2. Leave it for at least 24 to 48 hours of normal traffic.
3. Read **Violations**. Approve what the site needs. Dismiss or ignore what the site does not cause.
4. Generate, validate and deploy the new version, still in report-only mode.
5. When no new report shows a source the site needs: **Policy**, **Switch to enforcing mode**,
   then **Deploy**.

Caution: enforcing mode blocks every source that is not in the policy. A missing source stops a
part of the site for visitors. Caution: if the project has an enforcing header, a report-only
deploy removes it, and browsers stop blocking until the next enforcing deploy.

## The headers the page owns

| Header | When it is written |
|---|---|
| `Content-Security-Policy-Report-Only` | Report-only mode |
| `Content-Security-Policy` | Enforcing mode |
| `Reporting-Endpoints` | Always. The report address is on `csp-report.quantgov.cloud` on both platforms |

After a policy is deployed, the CSP page owns these three names:

- **Headers** in the dashboard shows them read-only in the card **Managed by Security > CSP**.
- The custom headers API (`POST {dashboard}/api/v2/organizations/{org}/projects/{project}/custom-headers`,
  `Authorization: Bearer <API token>`) still answers 200 and saves the other headers. It ignores
  the owned names and keeps their stored values. The response header `X-Quant-Warning` names the
  headers that were not changed.
- Remove the owned names from Terraform `quant_header`, Pulumi and CI scripts. A request that
  sends them does not change the policy. Check for `X-Quant-Warning` when a header change "did
  nothing".
- Do not also set a CSP in a `<meta>` tag. A browser applies every policy it receives.

Check the live headers:

```
curl -sI https://<domain>/ | grep -i -E 'content-security-policy|reporting-endpoints'
```

## Manage the policy

The **Policy** tab holds the current policy (**By directive** or **Text**), its version, its mode
and **Deployed** / **Not deployed**.

- **Versions.** Each generate, edit, import, restore or mode switch makes a version. A new version
  is not live until **Deploy**. The page shows "Version N is ready to deploy" while one waits.
- **Add a source.** Kind **Domain** (a host name, no `*`, no path), **Hash** (`sha256-`, `sha384-`
  or `sha512-` plus the base64 value; script or style only) or **Keyword** (`'unsafe-inline'`,
  `'unsafe-eval'`, `'wasm-unsafe-eval'`, `'unsafe-hashes'`, `'strict-dynamic'`, `data:`, `blob:`).
  Types: script, style, img, font, connect, media, frame, worker, object, manifest, form-action,
  base-uri, frame-ancestors. Then **Generate from approved sources**, **Validate**, **Deploy**.
- **Scan for sources** (Pages card) finds new sources after the site changes. They show as pending.
- **Edit** changes the policy text. Do not write report directives; Quant adds them on deploy.
- **Restore** (Versions, a version's actions) makes a new version from an old one. Deploy it.
- **Switch to report-only mode / enforcing mode** makes a new version in the other mode. Deploy
  to apply it.
- **Site settings.** Base URL and the strict flags. **Change report address** gives the site a new
  report address; the old one works for 24 hours, then the headers are written again. Limit: 5
  changes in one day.

## Violations

A violation report comes from the browser of a real visitor when a page asks for something the
policy does not allow. Reports arrive only after a deploy. Anyone can send a report to the
address, so treat the values as untrusted.

Filters: **Active**, **Resolved**, **Dismissed**. Sort: **Most recent** or **Most frequent**.

| Action | Effect |
|---|---|
| **View** | Directive, blocked address, page, source file and line, count, first and last seen, and what Approve adds |
| **Approve** | Adds the source and makes a new policy version. Deploy it. A value that weakens the policy is approved on its own, with a confirm dialog |
| **Dismiss** | Stops alerts for that one violation. **Reactivate** reverses it |
| **Dismiss and ignore** | Makes an ignore rule (type + host). Quant drops every new matching report: no violation, no alert. Matching active violations are dismissed |
| **Remove resolved** / **Remove dismissed** | Deletes those rows |

### Reports the site does not cause

Many reports are not a problem with the site. Software in the visitor's browser changes the page
after it loads: a translate tool adds its own scripts, styles and images from its own hosts, and
ad blockers, password managers and security software do similar things. The policy does not list
those hosts, so the browser reports each one. The policy works as designed. Do **not** approve
these sources: an approval permits those hosts for every visitor, and the site does not need them.

- Quant drops reports whose address starts with `chrome-extension`, `moz-extension` or
  `safari-extension` automatically. They never show in the list.
- A translate tool is not an extension by address. It loads from normal web hosts. Use
  **Dismiss and ignore** for these.
- The **Ignored reports** card lists the ignore rules. A new or removed rule takes effect within
  60 seconds. A site can have 100 rules.
- Caution: a dropped report can also be a real blocked request. Make an ignore rule only for
  content a browser tool adds, never for content the site loads itself.

Decide with one question: does the site load this on purpose? Yes: approve. No, and a browser tool
adds it: dismiss and ignore. Not known: leave it active and find the script first.

## Script integrity and schedules

A CSP controls where scripts come from, not whether an approved script changed.

- **Script integrity** tab, **Run the first check**. The first completed check is the
  **baseline**: every script the Base URL loads (hash, execution order) and the requests scripts
  send to other domains.
- Later checks report scripts **Added**, **Removed** or **Changed** against the baseline, with a
  severity (high, medium, low, none). **Set as baseline** on a check accepts an expected change.
- **Dynamic domains**: hosts whose scripts change on purpose (a tag manager). A change there does
  not raise the severity.
- **Suspicious activity detected**: scripts that send data to other domains. Approve an expected
  activity; it moves to **Approved activity**.
- **Subresource integrity**: an integrity value for each external script, for the `integrity`
  attribute. **Security sinks**: calls that run text as code (`eval()`, `new Function()`).
- **Schedules** tab, **Create schedule**. Scan type **CSP validation** (checks the pages against
  the deployed policy) or **Script integrity** (compares the scripts with the baseline).
  Frequency **Daily**, **Weekly**, **Monthly** (runs start at 02:00 in the schedule's timezone)
  or **Custom (cron)** (five fields; runs at least one hour apart). Results show in **History**.
  A schedule stops after 5 failures in a row; correct the cause and enable it again.
- **Drift**: Quant compares the headers the site serves with the deployed policy. A difference
  shows as **The served headers differ from the deployed policy**. **Restore the deployed
  policy** writes it again. **Accept the served policy** records the served headers as a new
  version and writes nothing. **Check for drift now** is on the Overview tab.

## Alerts

Violation, drift and scan alerts go to the organisation's **Alert channels** (**Organisation** >
**Alert channels**): a Slack webhook or an email list. CSP uses the default channel or channels of
the **Security** category. Channels belong to the organisation, not to a project. With no Security
channel, the CSP page shows **No alert channel for security alerts** and sends no alerts; it still
records violations and scan results.

Each alert shows the **Project** and the **Organisation**, and most alerts show the **Site**. The
title ends with the site host name (or the project name). The alert links to Security > CSP of that
project: the **Open** button in Slack, the last line in an email. A violation alert opens the
**Violations** tab. The reader must sign in and have access to the organisation.

## Collect reports only (the application sets its own policy)

Use this mode when the application behind the project sends its own CSP, for example a policy
with a new nonce on each response. A scan cannot build that policy, and Quant must not replace it.

- **What Quant does:** gives the site a report address, stores the violation reports and sends the
  alerts. It does not scan, generate, validate or deploy, and it does not write or change a header.
  Script integrity, schedules and the drift check are off. The page has two tabs: **Overview** and
  **Violations**.
- **Turn it on:** **Security** > **CSP**, select the **Base URL**, then in the card **My application
  sets its own policy** select **My application sets its own policy. Collect reports only.** The
  card shows only with the setup steps. A project that already has a Quant-managed policy cannot
  change from the page; tell the customer to contact Quant.
- **Connect the application:** copy the `report-uri <address>` text from **Overview** into the
  policy the application sends (`Content-Security-Policy` or `Content-Security-Policy-Report-Only`),
  deploy the application, then `curl -sI` a page and check that the header holds the address. A
  policy has one `report-uri` directive; it can hold more than one address, with a space between.
- **Violations:** **View**, **Dismiss** and **Dismiss and ignore** work. There is no **Approve**:
  to allow a source, change the policy in the application.
- **Actions on Overview:** **Change report address** (the old address works for 24 hours; update
  the application), **Use a Quant-managed policy** (starts the five setup steps; violations and
  ignore rules stay; plan how the application stops sending its own header, because two policies on
  one response both apply), **Remove** (deletes the violations, the ignore rules and the address).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| The page shows a feature list, not the setup steps | The organisation does not have the feature | Contact Quant. Do not quote a plan or price |
| A page shows the old header after a deploy | The edge cache and the deploy need up to about a minute | Wait a minute, then `curl -sI` the page. If it is still wrong, **Check for drift now** |
| The site loses styles or scripts in enforcing mode | A source is missing from the policy | **Switch to report-only mode**, deploy, approve the source from **Violations**, generate, validate, then enforce again |
| The origin also sends a CSP | The app behind the project sets the header | Report-only: the origin's enforcing policy stays in force. Enforcing: Quant's policy replaces it. Import the origin's policy as version 1 so no source is lost |
| The application must keep its own CSP (nonces, a framework policy) | Quant cannot build that policy from a scan | Use **Collect reports only** and add the report address to the application's policy |
| Collect reports only is on, but no report arrives | The application's policy does not hold the report address, or it holds an address that was changed more than 24 hours ago | `curl -sI` a page; put the `report-uri` text from **Overview** in the policy; deploy the application |
| A check says "the scan address redirects to another host" | The Base URL redirects to another host (for example apex to `www`). Redirects on the same host are followed | Set **Base URL** to the final host in **Site settings** |
| Validation finds `eval` | A script calls `eval()` or `new Function()` | Remove the call or update the library. If the site must have it, **Allow 'unsafe-eval'** and confirm; it weakens the policy. For WebAssembly use `'wasm-unsafe-eval'` |
| "This inline script has no hash to approve" | Strict scripts is on and the script was not in a scan, or it changes on each load | Scan for sources again, move the script to a file, or turn off strict scripts |
| Many violations for hosts nobody knows | Browser tools such as a translate tool | **Dismiss and ignore**. Do not approve them |
| The Violations tab is empty | No policy is deployed, or no page breaks the policy | Deploy, then check that the response has `Reporting-Endpoints` |
| A header change through the API, Terraform or **Headers** does nothing to the CSP | The CSP page owns the three names | Read `X-Quant-Warning`; change the policy on the CSP page; remove the names from IaC |
| A banner says the served headers differ | The project headers were changed outside the CSP page | **Restore the deployed policy** or **Accept the served policy** |
| A schedule shows "Stopped after 5 failures" | Five runs failed in a row | Read **History**, correct the cause, enable the schedule |
| "A site can run 120 scans an hour" | The scan limit | Wait, then scan again |
| "CSP is paused for this project" | The organisation lost access to the feature | The deployed headers stay. Scans, schedules, drift checks and alerts stop. Contact Quant |

## Further reading

- CSP overview: https://docs.quantcdn.io/security/csp/overview/
- Set up a policy: https://docs.quantcdn.io/security/csp/set-up/
- Manage the policy: https://docs.quantcdn.io/security/csp/manage-policy/
- Violations and ignore rules: https://docs.quantcdn.io/security/csp/violations/
- Collect reports only: https://docs.quantcdn.io/security/csp/reports-only/
- Script integrity and schedules: https://docs.quantcdn.io/security/csp/script-integrity/
- Alerts: https://docs.quantcdn.io/security/csp/alerts/
- Troubleshooting: https://docs.quantcdn.io/security/csp/troubleshooting/
- Related skills: `quant-security-best-practice`, `quant-rules-and-routing`, `quant-iac`, `quant-platform`
