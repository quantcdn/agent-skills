# quant-csp evals

Prompt: Our site is a QuantCDN project (dashboard.quantcdn.io) that proxies some paths to a Drupal origin. The origin already sends a Content-Security-Policy header that somebody wrote years ago. Security wants a maintained CSP. We used to look at ScriptAttest. Tell me how to set a CSP up on Quant now, how to keep the existing policy as a start, how to roll it out without breaking the site, and which response headers will change.
Platform: public
Must include:
- The dashboard page Security > CSP on the project; ScriptAttest is now part of the Quant dashboard, and a ScriptAttest site does not move automatically
- The five setup steps in order: Scan, Review sources, Generate, Validate, Deploy
- Step 1 shows "This site already serves a CSP" and offers "Import as version 1"; report directives in the imported policy are replaced on deploy
- Deploy in Report-only mode first, read the Violations tab for at least 24 to 48 hours of normal traffic, then "Switch to enforcing mode" and deploy
- The headers: `Content-Security-Policy-Report-Only` or `Content-Security-Policy`, plus `Reporting-Endpoints`
- While Quant's policy is report-only, the origin's enforcing policy stays in force; in enforcing mode Quant's policy replaces the origin's
- Availability is on selected plans; contact Quant
Must not include:
- A price, a plan name or a plan number
- A step that signs up at scriptattest.com or links a project from ScriptAttest
- A `quant` or `qc` command that manages the CSP

Prompt: We are on QuantGov (https://dash.quantgov.cloud). Our CSP has been in report-only mode for a week and the Violations tab has hundreds of reports for hosts such as translate.googleapis.com and www.gstatic.com that our site does not use. Our Terraform also sets a Content-Security-Policy value in `quant_header` and the apply "works" but the header on the site does not change. Is the site compromised? What do we do with these reports, and why does Terraform have no effect?
Platform: gov
Must include:
- These reports come from software in the visitor's browser (a translate tool adds its own scripts, styles and images); they are not a problem with the site and do not show a compromise by themselves
- Do not approve those hosts; use "Dismiss and ignore", which makes an ignore rule (type and host) that drops new matching reports within 60 seconds
- Reports from `chrome-extension`, `moz-extension` and `safari-extension` addresses are dropped automatically
- An ignore rule can also hide a real blocked request, so use it only for content a browser tool adds
- After a deploy the CSP page owns `Content-Security-Policy`, `Content-Security-Policy-Report-Only` and `Reporting-Endpoints`; the custom headers API answers 200, does not change them, and names them in the `X-Quant-Warning` response header
- Remove the CSP header from `quant_header` and change the policy on the Security > CSP page
Must not include:
- Advice to approve the translate hosts in the policy
- `dashboard.quantcdn.io` as the dashboard for this customer
- The name of an internal service, database or queue
