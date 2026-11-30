# 3 · Configuration guide

## The model in one picture

<!-- diagram: config-model -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/config-model-dark.svg">
    <img alt="The config holds sites and uploaded images. A site has a name, URL patterns, site-wide rules and levels. A level has a path, parameters, turned-off inherited rules, extra rules and sub-levels at any depth. A rule has a type and a mask, and can use an uploaded image." src="images/diagrams/config-model.svg" width="542">
  </picture>
</p>
<!-- /diagram -->

- A **site** is one client application: its **URL patterns** (host or domain) and the rules for
  **every page** on it.
- A **level** narrows it down by **path** and/or **query parameters**, and adds rules for those
  pages. Levels nest: site → path → path + parameters → …
- A **rule** says _what_ to find and _how_ to mask it.
- Masking runs only when the master switch, the site switch, the level and the rule are all on.

## Levels: site → path → parameters

Configure what's common once, on the site. Then add only what's different for specific pages.

<!-- diagram: levels-tree -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/levels-tree-dark.svg">
    <img alt="Example site Acme CRM on crm.acme.com fakes names and emails and replaces avatars. Its level Accounts, path /accounts/*, adds account numbers as last 4. Its level Reports, path /reports/* with year set and no draft, covers charts. Under Accounts, the level Billing tab adds card numbers as last 4 and turns the avatar rule off." src="images/diagrams/levels-tree.svg" width="490">
  </picture>
</p>
<!-- /diagram -->

| Page                                        | Levels that apply             | Effective rules                                                   |
| ------------------------------------------- | ----------------------------- | ----------------------------------------------------------------- |
| `crm.acme.com/contacts`                     | Site                          | names, emails, avatars                                            |
| `crm.acme.com/accounts/42`                  | Site › Accounts               | account numbers, names, emails, avatars                           |
| `crm.acme.com/accounts/42?tab=billing`      | Site › Accounts › Billing tab | card numbers, account numbers, names, emails (avatars turned off) |
| `crm.acme.com/reports/q1?year=2026`         | Site › Reports                | charts, names, emails, avatars                                    |
| `crm.acme.com/reports/q1?year=2026&draft=1` | Site                          | names, emails, avatars (`!draft` fails)                           |

How it resolves:

1. **Inherit:** a page gets the rules of the site plus every level whose path and parameters match,
   all the way down. Sibling levels can match at the same time; all of them apply.
2. **Deeper wins:** when two rules target the same text, the rule from the deeper level is used.
3. **Turn off:** a level can switch off inherited rules (checkboxes under _Inherited rules_). The
   rule is off on that level and below, only on pages where that level matches.
4. **Live:** in single-page apps, levels are re-checked on every in-app navigation.

| Level field        | Example                       | Meaning                                                                                                                   |
| ------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Path               | `/accounts/*`                 | Wildcard on the URL path. `*` = any path. Note `/accounts/*` doesn't match `/accounts` itself; use `/accounts*` for both. |
| Parameters         | `tab=billing&year=20*&!draft` | All must hold, in any order. `key=value` (wildcards allowed), `key` or `key=*` (present), `!key` (absent).                |
| Match path after # | `#/settings/profile`          | For apps that route in the URL hash. Parameters after `#…?` count too.                                                    |

### The options page

The sidebar lists every site (green dot = on) with its rule count, and a filter box that matches
names and URL patterns. Click a site to open and jump to it. Each site card has a one-line header
(on/off switch, name, first URL pattern, rule and level counts, ⚠ warnings) and expands to show its
rules; **Expand all** / **Collapse all** are at the top. The page remembers which sites were open.

![Options page with the site sidebar and an expanded site](images/options.png)

Inside a site card, the site-wide rules come first, then the levels as an indented tree.
**+ Sub-level** adds a level under a site or level. The **URL tester** at the top of the site card
shows which levels apply to any URL you paste:

![URL tester showing "Local demo fixtures › Billing view · 12 rules apply · 1 turned off"](images/options-tester.png)

![A level with path, parameters, inherited rules (one turned off) and its own rule](images/options-levels.png)

The picker's **Save to** list shows every level that matches the current page (default: the
deepest), plus **+ new level for /path/\*** to create a level for this page's path in one click.
Numbers and IDs in the path become `*`, so `/accounts/42` gives `/accounts/*`.

## Where the config lives

<!-- diagram: storage-and-files -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/storage-and-files-dark.svg">
    <img alt="Inside the browser, the popup and the options page read and write the extension storage, and the picker saves rules to it. The options page exports sites to client JSON files and imports them back, merged or replaced." src="images/diagrams/storage-and-files.svg" width="835">
  </picture>
</p>
<!-- /diagram -->

The browser's extension storage is what's live. The JSON files you export are your copies. Keep
one file per client, e.g. `acme.json`.

The download includes `example-config.json`, a config that uses every feature. Import it to
explore, then delete or adapt the sites.

| Import mode          | Effect                                                                         |
| -------------------- | ------------------------------------------------------------------------------ |
| **Import (merge)**   | Adds the file's sites. A site with the same `id` is replaced. Others are kept. |
| **Import (replace)** | Replaces all sites and images with the file.                                   |

Files from version 1 (before levels) are upgraded automatically. Files are validated on import. Errors (bad selector, bad pattern, missing image) are listed and
nothing is changed.

## Where your data is stored

<!-- diagram: where-data-lives -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/where-data-lives-dark.svg">
    <img alt="Everything is stored in the browser profile on this computer, in extension storage as one JSON value named config: sites, levels and rules, and uploaded images as data URLs. Export writes a client JSON file with the rules and the images they use. Placeholders and blurs are generated on the fly and never stored." src="images/diagrams/where-data-lives.svg" width="734">
  </picture>
</p>
<!-- /diagram -->

| What                            | Where                                                            | Notes                                                                                                           |
| ------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Rules, sites, levels            | Browser extension storage, key `config`                          | Live copy, saved automatically                                                                                  |
| **Uploaded replacement images** | **Same storage, inside `config.images`**, as base64 `data:` URLs | Not separate files. No size limit (`unlimitedStorage`). The options page shows each image's size and the total. |
| Placeholder images              | Nowhere                                                          | Drawn as an SVG sized to the original, each time                                                                |
| The page's real images          | Untouched                                                        | Only `src` on screen is swapped, and restored when masking is off                                               |
| Exports                         | Files you save, e.g. `acme.json`                                 | Include the images that the exported rules use, inline                                                          |

On disk, extension storage is a LevelDB database in the browser profile:

| Browser          | Folder                                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| Chrome (macOS)   | `~/Library/Application Support/Google/Chrome/<Profile>/Local Extension Settings/<extension id>/`  |
| Chrome (Windows) | `%LOCALAPPDATA%\Google\Chrome\User Data\<Profile>\Local Extension Settings\<extension id>\`       |
| Edge (macOS)     | `~/Library/Application Support/Microsoft Edge/<Profile>/Local Extension Settings/<extension id>/` |

The extension id is shown on its card in `chrome://extensions`. Don't edit these files: use
**Export** / **Import**. Removing the extension deletes them (see [uninstall](01-installation.md#uninstall)).

## Image library: getting the size right

When you pick an image, the picker shows its sizes. A badge appears while hovering, and the
dialog lists the details:

![Hover badge "img · 32 × 32 · file 64 × 64"](images/picker-image-hover.png)

![Picker dialog with Shown, File and Best replacement sizes, an uploaded image and a ratio warning](images/picker-image.png)

| Line                 | Meaning                                                                              |
| -------------------- | ------------------------------------------------------------------------------------ |
| **Shown**            | Size on the page in CSS pixels, and its aspect ratio                                 |
| **File**             | The original image's real pixel size (for `<img>`, background images and SVG images) |
| **Best replacement** | Shown size × 2, so it stays sharp on high-density (Retina) screens. Larger is fine.  |

With **How → Image from library**, choose an uploaded image (listed with its size) or **Upload…** one
right there. It's saved together with the rule. Warnings appear when:

- the aspect ratio differs by more than 10 % (the image will be cropped to fill, not stretched);
- the image is smaller than the shown size (it will look blurry);
- the file is over 2 MB (exports get large).

The options page lists every uploaded image with its pixel size, ratio, file size and how many
rules use it (hover the badge to see which). Removing an image that rules use asks first, lists
those rules, and switches them to the generated placeholder, so nothing breaks:

![Image library section with size, ratio, file size and usage](images/options-images.png)

![Dialog: “photo” is used by 1 rule, with the rule listed and a Remove and use placeholder button](images/options-image-remove.png)

## URL patterns

Site URL patterns pick the **host or domain**; use [levels](#levels-site--path--parameters) for paths and parameters inside it. One pattern per line in the site card. `*` matches anything, including `/`. Matching ignores case.

| Pattern                            | Matches                                                         |
| ---------------------------------- | --------------------------------------------------------------- |
| `https://crm.acme.com/*`           | every page on that host                                         |
| `crm.acme.com/*`                   | same, over `http` or `https`                                    |
| `https://crm.acme.com/accounts/*`  | only the accounts section (also after in-app navigation)        |
| `https://*.acme.com/*`             | all subdomains                                                  |
| `http://localhost:*/*`             | any local port                                                  |
| `https://crm.acme.com/report?id=*` | exact path, any `id` (the query string counts, so end with `*`) |

- When several sites match a page, all their rules apply.
- **Iframes** are masked when their own URL or the tab's URL matches. For zero flash inside an
  iframe from another domain, add that domain to the site's patterns too.

## Which rule type?

<!-- diagram: which-rule-type -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/which-rule-type-dark.svg">
    <img alt="Choosing a rule type. Text in a known place: element rule. Part of an element's text: replace or find data rule limited to that element. Data anywhere: find data rule. One known word anywhere: replace rule. Photos and logos: image rule. Charts, canvas, PDF or video: cover rule." src="images/diagrams/which-rule-type.svg" width="758">
  </picture>
</p>
<!-- /diagram -->

| Mask style                      | `John Smith`    | `1234 5678 9012` |
| ------------------------------- | --------------- | ---------------- |
| `asterisk` (Dots)               | `*******`       | `*******`        |
| `fixed` (text `XXXXXXX`)        | `XXXXXXX`       | `XXXXXXX`        |
| `fixed` (text `Customer`)       | `Customer`      | `Customer`       |
| `keepLength`                    | `XXXX XXXXX`    | `XXXX XXXX XXXX` |
| `last4`                         | `**** *mith`*   | `**** **** 9012` |
| `fake` (kind `name` / `number`) | `Hayden Porter` | `1655 3567 1075` |
| `blur`                          | blurred text    | blurred text     |

\* `last4` keeps the last 4 letters or digits, so use it for numbers.

All options per rule type are in the [rule reference](04-rule-reference.md).

## Replace part of an element's text

A **selector** rule always changes the element's _whole_ text. To change only part of it, use a
**Replace text** or **Find data** rule and put the selector in **only inside** (`within` in
JSON). The rule then only searches inside matching elements, and replaces only what it finds.

For `<em class="balance">Balance: $0.18 as of today</em>`:

| Rule                     | Find             | Only inside    | How                          | Shows                        |
| ------------------------ | ---------------- | -------------- | ---------------------------- | ---------------------------- |
| Element (CSS)            | n/a              | `em.balance` ¹ | Keep length                  | `XXXXXXX: $X.XX XX XX XXXXX` |
| Replace text             | `$0.18`          | `em.balance`   | replace with `$X.XX`         | `Balance: $X.XX as of today` |
| Find data: Amount        | detector         | `em.balance`   | Keep length                  | `Balance: $X.XX as of today` |
| Find data: Amount        | detector         | `em.balance`   | Fake data → number           | `Balance: $4.71 as of today` |
| Custom regex + template  | `\$(\d+)\.(\d+)` | `em.balance`   | Template `$$${1\|mask:#}.••` | `Balance: $#.•• as of today` |

¹ For an Element (CSS) rule, this is its selector.

- **Replace text** finds one exact value. **Find data** also catches other amounts on other
  days, with no regex: choose the **Amount of money** detector. A custom regex with a
  [template](06-advanced-regex.md) rewrites the matched parts piece by piece.
- **With the picker:** pick the element, then **Rule type → Part of the text: …**. The selector
  becomes _Only inside_, the detector is guessed from the element's text (the text is
  prefilled for an exact match or a custom regex), and a live preview
  shows the result before you save.
- **In the options page:** **+ Replace text** or **+ Find data**, then fill **only inside
  (CSS selector)**. The dashed **Try it** box previews any sample text.
- If a whole-text **Element (CSS)** rule also matches the same element, it wins and the partial
  rule doesn't apply. Turn one of them off.
- A rule only sees one text node at a time. If the label and the amount are in different elements
  (`<span>Balance:</span><em>$0.18</em>`), point **only inside** at the element that holds the
  amount.

## Choosing selectors

The picker writes selectors for you. When you write them by hand:

| Prefer                                                     | Avoid                                          |
| ---------------------------------------------------------- | ---------------------------------------------- |
| `[data-testid=customer-name]`, `#account-panel .iban`      | `div > div:nth-of-type(3) > span`              |
| readable classes: `.customer-name`                         | generated classes: `.css-1x2y3z`, `.sc-bdVaJa` |
| a whole container: `.contact-card` (masks all text inside) | many tiny rules for each piece                 |

- **Test a selector:** in DevTools Console, `document.querySelectorAll('.customer-name').length`.
  The picker dialog shows the same count.
- Picking a table cell with **All similar** gives a whole-column selector,
  e.g. `#customers > tbody > tr > td:nth-of-type(2)`.
- Rule order matters for text: rules from deeper levels come first, then rules in list order. The
  first matching selector rule wins. Text patterns apply only where no selector rule does.
- Watch for the orange ⚠ notes in the rules table: a rule that repeats a selector above it never
  applies, and **Keep last 4** leaves short values such as `$0.18` fully visible. Use **Keep
  length** for amounts.

## A minimal client config

```json
{
  "version": 2,
  "enabled": true,
  "sites": [
    {
      "id": "acme",
      "name": "Acme CRM",
      "enabled": true,
      "urlPatterns": ["https://crm.acme.com/*"],
      "rules": [
        {
          "id": "n",
          "type": "selector",
          "selector": ".contact-name",
          "action": "fake",
          "fakeKind": "name"
        },
        {
          "id": "e",
          "type": "text",
          "pattern": "[\\w.+-]+@[\\w-]+\\.[\\w.]+",
          "action": "fake",
          "fakeKind": "email"
        },
        { "id": "a", "type": "image", "selector": ".avatar", "action": "placeholder" },
        { "id": "c", "type": "cover", "selector": "canvas", "action": "blur" }
      ],
      "scopes": [
        {
          "id": "accounts",
          "name": "Accounts",
          "path": "/accounts/*",
          "rules": [{ "id": "iban", "type": "selector", "selector": ".iban", "action": "last4" }],
          "scopes": [
            {
              "id": "billing",
              "name": "Billing tab",
              "params": ["tab=billing"],
              "rules": [
                {
                  "id": "card",
                  "type": "text",
                  "pattern": "\\b(?:\\d[ -]?){12,15}\\d\\b",
                  "action": "last4"
                }
              ],
              "disabledRules": ["a"]
            }
          ]
        }
      ]
    }
  ],
  "images": {}
}
```
