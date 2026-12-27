# Shieldly · Private deployment security and file monitoring

[Check security](https://starlord2004.github.io/shieldly/live.html) · [Open Shieldly](https://starlord2004.github.io/shieldly/) · [Download the private monitor](https://starlord2004.github.io/shieldly/shieldly-2.3.zip) · [WordPress plugin](https://starlord2004.github.io/shieldly/shieldly-wordpress.zip) · [Interactive demo](https://starlord2004.github.io/shieldly/#demo)

Verify a live HTTPS deployment and download a private security report. For ongoing monitoring, Shieldly compares a published website folder with a version you trust. It shows which files were added, removed or modified, points out broken asset paths and produces a report with suggested fixes. For continuous checks, run the monitor on the host that holds the files.

[![Shieldly homepage and website address field](./showcase.png)](https://starlord2004.github.io/shieldly/)

## Check an authorized website using its URL

**No website folder is needed.** Only use a public URL you manage or have permission to monitor. The security checker runs privately on your computer or server. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) distributes the software and shows a separate browser connection receipt.

1. Open [Check security](https://starlord2004.github.io/shieldly/live.html), enter the final public HTML page URL and choose **Prepare checker**. Download the private checker and extract it outside your site.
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

The backend makes one anonymous HTTPS GET per check, with a ten-second deadline. It requires a standard HTTPS port and a publicly routable IPv4 address. It omits query strings and fragments, discards the body, and saves only the latest 30 reports per URL in private SQLite. The API accepts no target parameter. To change sites, restart with the new authorized address. Protect the private link, site-specific ZIP, reports and database. Authorization comes from the operator and is not independently verified by Shieldly.

The public browser receipt is separate. It tries a credential-free request from the browser and may issue a follow-up request that can follow redirects. Some sites restrict cross-origin results. The backend does not depend on the browser being able to read the site.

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

**Privacy.** GitHub Pages distributes the app and downloads. The backend runs on your host. SQLite stores relative paths and hashes, 60 recent checks and alert state. The sample database is in `private/`. Protect it with account permissions and disk encryption where required. Keep dashboard links, reports and webhook secrets private. Restart the service to rotate its access link.

**Limits.** Monitoring is periodic. A host outage also stops its local monitor. This tool cannot certify a site as secure, scan for every vulnerability or analyze server-side code, logins, database activity or malware. WordPress monitoring excludes core, plugins, posts and uploads.

## Release 2.3

Developer checks covered 50 automated tests, nine packaged command-line cases, Chrome navigation and export, offline report recovery, scheduled Docker monitoring with no browser, SQLite persistence across restarts and a disposable WordPress installation. The earlier independent review was partial. A real customer deployment, external notification delivery, a physical mobile device and a full accessibility audit remain unverified.

[Download the offline site](https://raw.githubusercontent.com/starlord2004/shieldly/main/Shieldly-site.zip) · [Download checksums](https://starlord2004.github.io/shieldly/SHA256SUMS.txt) · [Third-party notices](https://starlord2004.github.io/shieldly/NOTICES.txt)

This repository contains the compiled website, installation packages and release documentation. The development workspace and private databases stay separate.
