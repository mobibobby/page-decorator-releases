# Page Decorator: downloads

**Show clients a real website without showing their data.** Page Decorator is a browser extension
that masks names, account numbers, emails, photos, charts and form values **on screen** while you
demo a live site.

This repository only holds the ready-made downloads. No Node.js or developer tools are needed.

## Install (Chrome or Edge, about 5 minutes)

1. Open the [latest release](../../releases/latest) and download from **Assets**:
   - Chrome: `page-decorator-chrome-<version>.zip`
   - Microsoft Edge: `page-decorator-edge-<version>.zip`
2. Unzip it and move the `page-decorator-…` folder somewhere permanent (for example Documents).
   The browser loads the extension from that folder.
3. Open `chrome://extensions` (Edge: `edge://extensions`), turn on **Developer mode**, click
   **Load unpacked** and choose the folder.
4. Pin Page Decorator to the toolbar (puzzle icon → pin).

The zip also contains `INSTALL.txt` with these steps and `example-config.json`, a config showing
every feature (popup → **Edit rules…** → **Import**).

## Update

Download the new zip and unzip it. Replace the old folder with the new one and click the reload
arrow on the Page Decorator card. Your rules are kept, because every version has the same extension ID.

## Safari (Mac, iPad, iPhone)

Safari versions are delivered through TestFlight. Ask the owner for an invitation.

## Good to know

- Masking is visual only: DevTools, View Source and autofill can still show real data.
- At start-up the browser may warn about developer-mode extensions. Choose **Keep**.
- The extension stores your rules in the browser and sends nothing anywhere.
