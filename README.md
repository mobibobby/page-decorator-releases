# Page Decorator

**Show clients a real website without showing their data.** Page Decorator is a Chrome and Edge
extension that masks names, account numbers, emails, photos, charts and form values **on screen**
while you demo a live site. You set the rules per website; nothing real is painted, not even for a
split second.

| Without                                                                        | With Page Decorator                                                                                  |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| ![Sample page showing real names, accounts and photos](docs/images/before.png) | ![Same page with fake names, masked accounts, placeholders and covered chart](docs/images/after.png) |

This repository holds the ready-made downloads and the user guide. No developer tools are needed.

## Install in 5 minutes

1. Download the zip for your browser from the [latest release](../../releases/latest) (**Assets**):
   `page-decorator-chrome-<version>.zip` or `page-decorator-edge-<version>.zip`.
2. Unzip it and move the `page-decorator-…` folder somewhere permanent (for example Documents).
3. Open `chrome://extensions` (Edge: `edge://extensions`), turn on **Developer mode**, click
   **Load unpacked** and choose the folder.
4. Pin Page Decorator to the toolbar (puzzle icon → pin).

Step-by-step with screenshots, updating and troubleshooting: [installation guide](docs/01-installation.md).

## User guide

| #   | Guide                                                         | For                                       |
| --- | ------------------------------------------------------------- | ----------------------------------------- |
| 1   | [Installation, update and uninstall](docs/01-installation.md) | Everyone                                  |
| 2   | [Quick demos](docs/02-quick-demos.md)                         | Your first rules, with the picker         |
| 3   | [Configuration guide](docs/03-configuration.md)               | Sites, levels, selectors, images, backups |
| 4   | [Rule reference](docs/04-rule-reference.md)                   | Every rule type and option                |
| 5   | [Demo-day checklist and limits](docs/05-demo-checklist.md)    | Before every client call                  |
| 6   | [Advanced: regex templates](docs/06-advanced-regex.md)        | Regular expressions with tested examples  |

[`example-config.json`](example-config.json) (also inside each zip) shows every feature: import it
from the options page to explore.

## Good to know

- **Masking is visual only.** DevTools, View Source and browser autofill can still show real data.
  See the [limits](docs/05-demo-checklist.md#known-limits).
- **Your rules stay in your browser.** The extension sends nothing anywhere and has no account or
  server. Export your rules to a file to back them up or move them.
- **Updates keep your rules.** Download the new zip, replace the folder, click reload on the
  extension card. The options page shows your version and links here.
- At start-up the browser may warn about developer-mode extensions. Choose **Keep**.
