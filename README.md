# Shieldly · Website security reports and file monitoring

[Check security](https://starlord2004.github.io/shieldly/live.html) · [Open Shieldly](https://starlord2004.github.io/shieldly/) · [Download the private monitor](https://starlord2004.github.io/shieldly/shieldly-2.3.zip) · [WordPress plugin](https://starlord2004.github.io/shieldly/shieldly-wordpress.zip) · [Interactive demo](https://starlord2004.github.io/shieldly/#demo)

Paste your website address to check your HTTPS certificate, expiry, TLS connection and browser protections in one report. The optional private monitor checks for changes to your published files around the clock.

[![Shieldly homepage and website address field](./showcase.png)](https://starlord2004.github.io/shieldly/)

## Get a report in your browser

1. Open [Shieldly](https://starlord2004.github.io/shieldly/) or the [hosted checker](https://shieldly-check.netlify.app/). Paste the public URL of a page you manage or have permission to check.
2. Choose **Check security**. The report shows eight checks, with evidence and suggested next steps. You don’t need an account, a website folder or any software on your computer.
3. Use **Download report** for an offline HTML copy or **Save PDF** to open the print dialog. Saving is optional. Closing the page can discard the result.

The public app sends the HTTPS address and path to a Shieldly function on Netlify. Your browser removes query strings and fragments first. Use public URLs only, since a path can also contain private data. The function makes a single request and does not save reports or log request bodies. Hosting providers and the destination may keep routine request metadata. The service has request limits and uses [Netlify Free](https://docs.netlify.com/manage/billing/billing-for-credit-based-plans/how-credits-work/). Online checks may pause when credits run out.

**If the report is incomplete**, try the final public HTML page after redirects. A failed connection leaves checks unconfirmed. The service can only check public IPv4 sites on the standard HTTPS port.

## Monitor a public page by email

1. Choose [Get email alerts](https://starlord2004.github.io/shieldly/live.html#monitor) or **Monitor this site** on a report. Enter a public page you manage, your email and consent.
2. When email delivery is available, Shieldly sends a verification link. Check the page address and confirm within 30 minutes. Opening the email link alone does not start monitoring.
3. Keep the welcome message. Its private link opens your latest results, **Check now**, **Send test alert** and **Stop monitoring**. Anyone with that link can manage the subscription.

The scheduler runs every 15 minutes, including when your laptop is off. A first summary establishes the current findings. Changes and recoveries trigger email, while two consecutive connection failures trigger an outage alert. An unavailable check cannot clear an existing header finding. Redirects are left unopened.

The signup screen shows the last scheduled check of Shieldly’s own homepage. If email setup is pending, no verification message will go out. You can still use the instant report. This free pilot targets up to eight active subscriptions. Provider quotas and interruptions can delay checks or delivery.

**Subscription privacy.** Netlify stores the contact address, normalized public URL, private access information, timing and current monitoring state. Brevo processes email delivery. Confirmation links expire after 30 minutes. Stopping a monitor deletes the active subscription, invalidates its link and ends future scheduled checks. Short-lived abuse prevention records and copies of already sent emails may remain. Instant checks do not subscribe anyone.

## Optional private checker and history

Choose this option to keep checks and report history on a machine you control. It runs separately from the hosted service.

1. Open the [private checker](https://starlord2004.github.io/shieldly/live.html#private), enter the final public page URL and choose **Prepare checker**. Download and extract the ZIP outside your site.
2. With Node.js 24 installed, run `npm start` in the configured folder. No dependency installation is required.
3. Open the private link printed in the terminal. Confirm the URL, then select **Run security check**. Download an offline HTML report, save a PDF or export JSON. Press Ctrl+C to stop the private service.

If you already have the [standard 2.3 package](https://starlord2004.github.io/shieldly/shieldly-2.3.zip), use the command below with a site you manage. This mode works independently of the folder monitor.

~~~sh
npm run security -- https://shop.example/
~~~

### What the backend measures

| Evidence | Interpretation |
| --- | --- |
| Certificate chain and hostname | The Node.js client must accept the certificate for the named host. A trust error stops the connection. |
| Renewal window | The deployed leaf certificate is flagged for review when fewer than 30 full days remain. |
| Negotiated TLS | Records the version used by this connection. Other protocol versions are untested. |
| HTTPS response | Records the returned status. Redirect destinations are left unopened. |
| Four explicit header expectations | Checks for a positive HSTS lifetime, an enforcing CSP response header, the nosniff directive and an explicit privacy-preserving referrer policy. |

A **Review** result calls for a human decision. A missing explicit header can have other mitigations, including browser defaults or a policy in HTML. Header presence alone cannot establish effectiveness. **Unchecked** means the requested evidence was unavailable. These observations do not certify a site or test logins, application vulnerabilities or malware.

Both editions use a single anonymous HTTPS GET with a ten-second deadline, discard the page body and leave redirects unopened. The private edition keeps the latest 30 reports per URL in SQLite. Its dashboard checks the deployment chosen at startup. Restart the private service to change sites. Protect the private link, configured ZIP, reports and database. Shieldly relies on the operator for permission to check the site.

The optional private setup screen also shows a separate, credential-free browser connection receipt. It may follow a redirect on a second request. The online report does not use this receipt.

## Check a website folder

1. Enter the website address and choose **Find my setup** for local guidance. A recognizable hosting name can suggest an installation. A custom domain may leave the platform unknown.
2. Choose **Choose site folder** if you have the published files. You can also select **Download checker** and open the single HTML file on the computer holding the site. Keep the checker outside the published directory.
3. Select the folder containing `index.html` or `index.htm`. Open **Review** for specific paths and **Unchecked** to see where evidence is missing. **Download report** saves a readable HTML report. PDF and JSON exports are also available.
4. Verify the files independently before approving a baseline. After a change, reselect the folder or let the installed monitor check again.

**Find my setup** works locally without contacting the entered site. The folder checker uses the site origin to match absolute links in your files. It drops the path, query and fragment. The address cannot grant access to private files, confirm ownership or establish that monitoring is running. If you only have a URL, the finder includes a question you can send to your host.

## Run a private dashboard in a minute

Extract the [2.3 package](https://starlord2004.github.io/shieldly/shieldly-2.3.zip) to a private directory. With Node.js 24 installed, run this in the extracted directory. The package has no dependencies to install.

```sh
npm start
```

Open the private link in the terminal. Review and approve the sample. Edit `sample-site/styles.css` and save. The next check should flag the change within about ten seconds. Restore the file to see recovery. Click a bar to reopen the evidence from an earlier check. Stop the sample with Ctrl+C.

For your own authorized deployment, replace the example folder and origin below. The origin is optional.

```sh
node shieldly.mjs "../shop/dist" --site https://shop.example --interval 60
```

| Where it runs | What to expect |
| --- | --- |
| Browser or saved checker | Checks a local copy on demand. Supported browsers can watch while the tab is active. |
| Node.js on a private machine | Scheduled comparisons while the process runs. A loopback dashboard receives live events with polling as a fallback. |
| Linux host with Docker | Follow `SERVER.txt` in the ZIP. Mount the published folder read-only. The server checks every minute by default while your laptop is off. Optional alerts go to your HTTPS webhook. |
| WordPress | In **Plugins → Add Plugin → Upload Plugin**, upload the [plugin ZIP](https://starlord2004.github.io/shieldly/shieldly-wordpress.zip) and activate. It watches supported files in the active and parent themes. WordPress schedules checks every 15 minutes. Quiet sites may run late. Administrator email is optional. |

## What the results mean

The file checker covers readable supported files, the homepage, baseline differences, local asset references, empty files, declared integrity hashes and expiry dates from a supplied public certificate. A passing result only covers completed checks. The [business self-assessment](https://starlord2004.github.io/shieldly/assessment.html) uses your answers separately.

**Monitor privacy.** The optional file monitor runs on your host. SQLite stores relative paths and hashes, 60 recent checks and alert state. The sample database is in `private/`. Protect it with account permissions and disk encryption where required. Keep dashboard links, reports and webhook secrets private. Restart the service to rotate its access link. The hosted URL checker has no access to that database.

**Limits.** Monitoring is periodic. A host outage also stops its local monitor. This tool cannot certify a site as secure, scan for every vulnerability or analyze server-side code, logins, database activity or malware. WordPress monitoring excludes core, plugins, posts and uploads.

## Verification and limits

The monitoring release passed 73 automated tests. A production scheduled run recorded a check of the project homepage. Developer checks included real HTTPS requests to Shieldly’s own pages, mobile browser layouts, report export and reopening the report offline. The subscription tests use a local outbox and simulated events, so they cannot establish inbox delivery. The optional 2.3 monitor has separate tests for scheduled Docker checks and SQLite history. External client deployments, physical mobile devices and a full accessibility audit remain unverified.

[Download the offline site](https://raw.githubusercontent.com/starlord2004/shieldly/main/Shieldly-site.zip) · [Download checksums](https://starlord2004.github.io/shieldly/SHA256SUMS.txt) · [Third-party notices](https://starlord2004.github.io/shieldly/NOTICES.txt)

This repository contains the compiled website, installation packages and release documentation. The development workspace and private databases stay separate.
