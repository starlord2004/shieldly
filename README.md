# Shieldly · Website file monitoring

**See what changed on a website, even when your laptop is off.** Shieldly compares published files with a trusted copy, names the files that changed and records when they return to normal. Monitoring runs on the host you control.

[Open Shieldly](https://starlord2004.github.io/shieldly/) · [Try the interactive demo](https://starlord2004.github.io/shieldly/#demo) · [Choose an installation](https://starlord2004.github.io/shieldly/#install) · [Business self-assessment](https://starlord2004.github.io/shieldly/assessment.html)

**Using a slow connection or presenting offline?** [Download the complete website from GitHub](https://raw.githubusercontent.com/starlord2004/shieldly/main/Shieldly-site.zip), extract it, and open `index.html`. Keep the extracted files together. The demo, setup finder, file checks, self-assessment and both installers are included.

[![Shieldly homepage with an illustrated lighthouse and the website address field](./showcase.png)](https://starlord2004.github.io/shieldly/)

## Try it in one minute

1. Open the **[Juniper Tea demo](https://starlord2004.github.io/shieldly/#demo)**. A product image has disappeared and a script has changed.
2. Select **Review**. Expand the file comparison to see which files need attention.
3. Choose **Restore demo files**. Watch the comparison clear and check the run history. Choose **Replay changes** to repeat the incident.
4. Choose **Save PDF** for the complete report, or **Export report JSON** for structured results. The demo uses sample files and never changes a live site.

## Choose how to run it

| What you have | How to start | When it runs |
| --- | --- | --- |
| A website address | Paste it into **Find my setup**. The browser checks for a familiar hosting name and explains when the platform is unclear. | Setup guidance only |
| A folder of published files | Click **Check a folder** under the website address box, or open `Shieldly.html` from the [2.1 package](https://starlord2004.github.io/shieldly/shieldly-2.1.zip). | Once per selection. Supported browsers can also watch while the tab stays active. |
| A WordPress site with plugin uploads | [Download the WordPress plugin](https://starlord2004.github.io/shieldly/shieldly-wordpress.zip). In **Plugins → Add Plugin → Upload Plugin**, choose the ZIP, install and activate. | WordPress schedules checks every 15 minutes. Quiet sites may run them later. |
| A Linux server with Docker | Extract the [2.1 package](https://starlord2004.github.io/shieldly/shieldly-2.1.zip) outside the public directory and follow `SERVER.txt`. | Every minute by default, while the host and service are running |

A custom domain can hide the platform. Shieldly keeps the address in your browser. A suggestion cannot confirm account permissions or install software on someone else's server.

## Run a real comparison on the included sample

Extract the [2.1 package](https://starlord2004.github.io/shieldly/shieldly-2.1.zip). With Node.js 22.12 or newer, run this in the extracted directory.

```sh
node shieldly.mjs ./sample-site --interval 10
```

Open the private link printed in the terminal. Review the three sample files and approve the baseline. Change a color in `sample-site/styles.css` and save. The next check should list the stylesheet as modified. Undo your edit and save to see recovery. Press Ctrl+C to stop this local example.

## What the results mean

- **File comparison** uses SHA-256 digests to identify added, removed and modified files. Review the first release independently before trusting it. A matching digest only shows that a file matches that baseline.
- **Published folder checks** also look for missing local assets and check supported integrity declarations. The server can track expiry dates from a supplied public certificate file.
- **WordPress** watches supported files in the active theme and its parent. Posts, database records, plugins, uploads and core files are outside its scope.
- **Alerts** can go to the WordPress administrator by email or to a configured HTTPS webhook on the Docker edition. Local event history works without a webhook.
- **Privacy** depends on where you run the check. The browser checks selected files locally. The server mounts the published folder read-only. Keep private dashboard links, report paths and webhook secrets out of public posts.

Only use Shieldly on files you are authorized to manage. Changes can happen between checks. A clear report cannot certify site security, detect every compromise or tell you when the host itself is down. The 16-question self-assessment uses your own answers.

## Release 2.1

Each page now includes its own scripts, styles, fonts and artwork. The homepage offers direct installer links even when scripts are disabled. Play the timeline in **While you were away** to see a simulated overnight incident. The lighthouse responds to the pointer and respects reduced motion.

The demo now supports browser Back, Forward and reload. Printing keeps your selected filter and expanded rows. The assessment uses singular and plural counts and resumes at the next unanswered question. A custom SVG serpent identifies the website and packaged dashboards.

Shieldly refuses to approve a folder when all supported files are empty. Restore the files and check again. An existing trusted baseline stays in place.

Developer checks passed for 25 automated tests and nine command-line scenarios. Local Docker tests covered scheduled detection without an open browser, restart persistence and recovery. A disposable WordPress installation exercised plugin activation, theme changes and an intercepted notification. The independent Chrome review covered part of the earlier build. Live email delivery, a full accessibility audit and continuous operation on a production client host remain unverified.

[Download checksums](https://starlord2004.github.io/shieldly/SHA256SUMS.txt) · [Third-party notices](https://starlord2004.github.io/shieldly/NOTICES.txt)

This repository publishes the compiled website, installation packages and release documentation. The development workspace is kept separate.
