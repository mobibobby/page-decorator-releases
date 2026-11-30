# 1 · Installation, update and uninstall

No developer tools needed: you download a ready-made version and load it into your browser. It
takes about 5 minutes.

<!-- diagram: install-flow -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/install-flow-dark.svg">
    <img alt="Installing in three steps: download the zip from the releases page, load it into Chrome or Edge, pin the icon." src="images/diagrams/install-flow.svg" width="686">
  </picture>
</p>
<!-- /diagram -->

## What you need

|          |                                                               |
| -------- | ------------------------------------------------------------- |
| Computer | macOS 12+ or Windows 10/11                                    |
| Browser  | **Google Chrome** or **Microsoft Edge**, version 110 or newer |
| Download | the zip from the [releases page][releases]                    |

[releases]: https://github.com/mobibobby/page-decorator-releases/releases

**Getting a browser:** Windows already has Microsoft Edge. For Chrome, download it from
<https://www.google.com/chrome/> and run the installer.

> **Work laptop?** Some companies switch off the browser's _Developer mode_. If you can't turn it on
> in [Load into the browser](#load-into-the-browser), ask your IT team to allow it for you.

---

## Chrome or Edge

### Download

1. Open the [releases page][releases] (no GitHub account needed). Under the newest release, open
   **Assets** and download:
   - Chrome: `page-decorator-chrome-<version>.zip`
   - Edge: `page-decorator-edge-<version>.zip`

   A colleague can also send you the zip directly. It contains only the extension, no rules or
   client data.

2. **Unzip it.**
   - macOS: double-click the zip. A folder `page-decorator-chrome-<version>` appears next to it,
     with `INSTALL.txt` (these steps, short) and `example-config.json` (a config showing every
     feature, to [import](#back-up-and-move-rules) if you like).
   - Windows: right-click the zip → **Extract All…** → **Extract**.
3. **Move the folder to a permanent place**, for example `Documents/Page Decorator/`.
   ⚠️ The browser runs the extension straight from this folder. If you delete it later, the
   extension stops working.

### Load into the browser

![The browser's Extensions page with "Developer mode" switched on and the "Load unpacked" button highlighted](images/install-extensions-page.png)

1. Open the extensions page. Type this in the address bar and press <kbd>Enter</kbd>:
   - Chrome: `chrome://extensions`
   - Edge: `edge://extensions`
2. Switch on **Developer mode** (top-right in Chrome, in the left sidebar in Edge).
3. Click **Load unpacked**.
4. Select the unzipped `page-decorator-chrome-<version>` (or `-edge-`) folder: the folder itself
   (it contains `manifest.json`), not a file inside it.
5. The **Page Decorator** card appears. Click the puzzle-piece icon 🧩 in the toolbar and click the
   **pin** next to Page Decorator, so its icon is always visible.
6. Reload any tabs that were open before. The extension only starts on pages loaded after installing.

**Check it works:** click the Page Decorator icon. A small window with a green switch opens. To
see masking in action, follow the [quick demos](02-quick-demos.md).

> At startup, the browser may show a _"Disable developer mode extensions"_ notice. Click **✕** or
> **Keep**, not _Disable_. The notice appears for every extension that isn't installed from the store.
>
> The extension asks for access to all websites because client sites, and frames inside them, can
> be on any domain. It doesn't send data anywhere; see [where data is stored](03-configuration.md#where-your-data-is-stored).

### Update

Your rules are kept during updates: they live in the browser, not in the extension folder, and
every version has the same extension ID, so the browser treats a new version as the same extension.

1. The options page shows your version next to an **updates** link to the releases page. Download
   and unzip the newer version.
2. Either **replace the old folder** with the new one and click **↻** on the Page Decorator card,
   or **Load unpacked** the new folder (it replaces the old card), then delete the old folder.
   Don't click **Remove** first.
3. Reload your demo tabs.

### Uninstall

1. **Export your rules first** if you want to keep them ([back up](#back-up-and-move-rules)).
2. Open `chrome://extensions` (or `edge://extensions`) → Page Decorator → **Remove**.
3. Delete the extension folder.

Removing the extension deletes its stored rules and uploaded images from the browser
([where they live](03-configuration.md#where-your-data-is-stored)) and everything it injected into
pages. Nothing else on your computer is changed.

---

---

## Back up and move rules

Rules are stored in the browser profile. To keep them safe, or to move them to another computer
or browser: options page (**Edit rules…** in the popup) →
**Export all** → keep the file. On the other machine: **Import (replace)**.

---

## Troubleshooting

| What you see                                                 | What to do                                                                                                                         |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| _"Manifest file is missing or unreadable"_ when loading      | You picked the wrong folder. Choose the folder that directly contains `manifest.json`: `page-decorator-chrome-<version>`.         |
| Extension shows an error or vanished after moving its folder | **Load unpacked** again and choose the folder at its new location. Your rules are kept.                                           |
| _Developer mode_ is greyed out or missing                    | Your browser is managed by your organization. Ask IT to allow developer mode extensions.                                          |
| Popup says _"Can't run on this page"_                        | Reload the tab. Browsers block extensions on their own pages (`chrome://…`) and in extension stores.                                |
| Nothing is masked                                            | In the popup, are both switches on? Does the site's URL pattern match? See [configuration](03-configuration.md#url-patterns).     |
```
