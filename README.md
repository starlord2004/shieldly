# Shieldly · Live page reports and website file monitoring

[Check a live page](https://starlord2004.github.io/shieldly/live.html) · [Open Shieldly](https://starlord2004.github.io/shieldly/) · [Download the private monitor](https://starlord2004.github.io/shieldly/shieldly-2.2.zip) · [WordPress plugin](https://starlord2004.github.io/shieldly/shieldly-wordpress.zip) · [Interactive demo](https://starlord2004.github.io/shieldly/#demo)

Enter a website address for an immediate, downloadable page report. For ongoing monitoring, Shieldly compares a published website folder with a version you trust. It shows which files were added, removed or modified, points out broken asset paths and produces a report with suggested fixes. For continuous checks, run the monitor on the host that holds the files.

[![Shieldly homepage and website address field](./showcase.png)](https://starlord2004.github.io/shieldly/)

## Only have a website address?

1. Paste a public page you manage into [Shieldly](https://starlord2004.github.io/shieldly/) and choose **Check live site**. No folder, installation or sign-in is needed.
2. Read the eight results. The browser checks the address, response and HTTP status. When the site permits reading its initial HTML, Shieldly also checks the title, language, mobile viewport, main heading and image alt attributes.
3. Choose **Download report** for an HTML file you can open offline. **Save PDF** opens the print dialog. **JSON** saves structured results.

If a site limits browser access, some results will show **Unchecked**. A response alone does not establish that the page worked. You can still save the report, or add one HTML file saved from your browser. Findings from a saved copy are labelled separately.

The live check uses HTTPS and removes query parameters and fragments. Requests go from your browser to the site without credentials or a referrer. A failed read may trigger one additional response check that can follow redirects. The report includes the public path you submitted. Only check public pages, and keep private links out of the form. The tool does not execute the site's scripts, request its images, crawl other pages or test for vulnerabilities.

## Check a website folder

1. Enter the website address and choose **Find my setup** for local guidance. A recognizable hosting name can suggest an installation. A custom domain may leave the platform unknown.
2. Choose **Choose site folder** if you have the published files. You can also select **Download checker** and open the single HTML file on the computer holding the site. Keep the checker outside the published directory.
3. Select the folder containing `index.html` or `index.htm`. Open **Review** for specific paths and **Unchecked** to see where evidence is missing. **Download report** saves a readable HTML report. PDF and JSON exports are also available.
4. Verify the files independently before approving a baseline. After a change, reselect the folder or let the installed monitor check again.

**Find my setup** works locally without contacting the entered site. The folder checker uses the site origin to match absolute links in your files. It drops the path, query and fragment. The address cannot grant access to private files, confirm ownership or establish that monitoring is running. If you only have a URL, the finder includes a question you can send to your host.

## Run a private dashboard in a minute

Extract the [2.2 package](https://starlord2004.github.io/shieldly/shieldly-2.2.zip) to a private directory. With Node.js 24 installed, run this in the extracted directory. The package has no dependencies to install.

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

## Live reports and the 2.2 installer

Developer checks covered 37 automated tests, nine packaged command-line cases, Chrome navigation and export, offline report recovery, scheduled Docker monitoring with no browser, SQLite persistence across restarts and a disposable WordPress installation. The earlier independent review was partial. A real customer deployment, external notification delivery, a physical mobile device and a full accessibility audit remain unverified.

[Download the offline site](https://raw.githubusercontent.com/starlord2004/shieldly/main/Shieldly-site.zip) · [Download checksums](https://starlord2004.github.io/shieldly/SHA256SUMS.txt) · [Third-party notices](https://starlord2004.github.io/shieldly/NOTICES.txt)

This repository contains the compiled website, installation packages and release documentation. The development workspace and private databases stay separate.
