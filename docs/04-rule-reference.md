# 4 · Rule reference

Every field and option. For concepts and how-to, see the [configuration guide](03-configuration.md).

The config is one JSON document. It's stored in the browser (`chrome.storage.local`) and
imported/exported from the options page. [`example-config.json`](../example-config.json) shows
every feature.

```jsonc
{
  "version": 2, // config format version (1 = before levels; upgraded automatically)
  "enabled": true, // global on/off (the switch in the popup)
  "sites": [/* Site */],
  "images": { "my-logo": "data:image/png;base64,..." }, // uploaded replacement images
}
```

## Site

```jsonc
{
  "id": "site_acme", // any unique string
  "name": "Acme CRM",
  "enabled": true,
  "urlPatterns": ["https://crm.acme.com/*", "https://*.acme-cdn.com/widgets/*"],
  "rules": [/* Rule */], // apply on every page of the site
  "scopes": [/* Level */], // optional, see below
}
```

URL pattern syntax: see [configuration guide → URL patterns](03-configuration.md#url-patterns).

## Level (`scopes`)

```jsonc
{
  "id": "billing", // unique within the site
  "name": "Billing tab",
  "enabled": true,
  "path": "/accounts/*", // default "*" (any path)
  "params": ["tab=billing", "!draft"], // default [] (no condition)
  "matchHash": false, // match path after # instead of the real path
  "rules": [/* Rule */], // added on matching pages
  "disabledRules": ["avatar"], // ids of inherited rules turned off here
  "scopes": [/* Level */], // sub-levels, any depth
}
```

| Parameter condition | Matches when                                                   |
| ------------------- | -------------------------------------------------------------- |
| `tab=billing`       | `tab` has the value `billing` (any of its values, if repeated) |
| `year=20*`          | `year` matches the wildcard                                    |
| `tab` or `tab=*`    | `tab` is present, any value (also empty)                       |
| `!draft`            | `draft` is absent                                              |

Effective rules on a page: site rules plus the rules of every matching level, ordered deepest
level first, minus rules listed in `disabledRules` of any matching level. Rule `id`s must be unique
within a site (including all its levels), and `disabledRules` may only name rules from levels
above. See [Levels](03-configuration.md#levels-site--path--parameters) for examples.

## Rules

Every rule has `id` (unique string), `type`, `enabled` (default `true`) and an optional `note`.
Rules apply in order. For text, the first matching selector rule wins. Text-pattern rules apply
to text that no selector rule covers.

Two rules with the same selector on one level: only the first one ever applies. The options page
flags the second one, and picking an element again replaces its rule instead of adding a copy.

### `selector`: mask the text of matching elements

```json
{
  "id": "r1",
  "type": "selector",
  "selector": ".customer-name",
  "action": "fake",
  "fakeKind": "name"
}
```

Masks all text inside the matching elements, plus their `title`, `alt`, `aria-label` and
`placeholder` attributes. When the element is an `<input>` or `<textarea>`, its value is masked
on screen.

### `text`: find data anywhere on the page (ready-made detectors or a regex)

In the options page this is **+ Find data**; in the picker, **Part of the text: phone, card,
amount… or regex**. For a fixed word, number or phrase,
[`replace`](#replace-replace-a-word-number-or-phrase-with-your-own-text) is simpler.

For common data, choose a **detector**. No regular expression needed:

```json
{ "id": "r_card", "type": "text", "detect": "card", "action": "last4" }
```

| `detect`     | Finds                                                                                                             | Pre-selected mask  |
| ------------ | ----------------------------------------------------------------------------------------------------------------- | ------------------ |
| `phone`      | International numbers starting with `+` (`+1 416 555 0199`, `+44 20 7946 0958`, `+7 (495) 123-45-67`) and North American formats (`(416) 555-0199`, `416-555-0199`, `416.555.0199`, `416 555 0199`, `1-800-555-0199`) | Fake data → phone  |
| `card`       | 13–19 digits, with or without spaces or dashes (`4111 1111 1111 1111`, `378282246310005`). Only numbers that pass the card checksum (Luhn), so random numbers are left alone | Keep last 4        |
| `account`    | 6–17 digits, with or without spaces or dashes (`000 00 1234234`, `000001234234`, `12-3456-789012`). Dates are skipped | Keep last 4        |
| `amount`     | Money with a symbol or code before or after (`$12,450.00`, `-$3.50`, `US$5`, `€3,50`, `12 345,67 €`, `CAD 1,200`, `1.200 EUR`), and plain numbers with exactly 2 decimals (`1,234.56`) | Keep length        |
| `email`      | Email addresses (`jane.doe@acme.com`)                                                                             | Fake data → email  |
| `nationalId` | Canadian Social Insurance Numbers (SIN: `046 454 286`, checksum-validated) and US Social Security Numbers (SSN: `123-45-6789`) | Keep last 4        |

The pre-selected mask is only a starting point: any detector works with any mask, so a card
number can show as `**** **** **** 1111` on one site and as a believable fake number on another.

**Account numbers** look like any long number (order numbers, references). If a page has those
too, turn on **Only after "Account"** (`"afterLabel": true`): then only numbers right after
*Account*, *Acct*, *A/C* or *IBAN* (optionally followed by *No.*, *#* or *:*) are masked.

```json
{ "id": "r_acct", "type": "text", "detect": "account", "afterLabel": true, "action": "last4" }
```

For anything else, choose **Custom (regular expression)** and write a pattern:

```json
{
  "id": "r2",
  "type": "text",
  "pattern": "\\bINV-\\d{6}\\b",
  "flags": "i",
  "action": "keepLength"
}
```

| Field        | Meaning                                                                                                                                                                                               |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `detect`     | A detector from the table above. When set, `pattern` and `flags` are not used.                                                                                                                         |
| `afterLabel` | With `detect`: only match right after an account label (meant for `account`).                                                                                                                         |
| `pattern`    | JavaScript regular expression, used when there is no `detect`. In JSON, backslashes are doubled: `\\d`.                                                                                                |
| `flags`      | Any of `i` (ignore case), `m`, `s`, `u`. `g` is always on. Default `i`.                                                                                                                               |
| `within`     | Optional CSS selector ("only inside" in the options page): only search inside matching elements. Use it to [replace part of an element's text](03-configuration.md#replace-part-of-an-elements-text). |
| `template`   | For `action: "template"` (custom patterns only): the replacement, built from groups and filters, e.g. `$1-XX-XX` or `${1\|mask}@$2`.                                                                   |

Custom patterns take every text action below, plus **`template`**: the replacement is built from
the match's capture groups, with filters such as `mask`, `keepLast:4` and `fake:name`. See the
[advanced regex guide](06-advanced-regex.md) for the syntax and 29 tested examples.

```json
{
  "id": "r_dob",
  "type": "text",
  "pattern": "\\b(\\d{4})-\\d{2}-\\d{2}\\b",
  "action": "template",
  "template": "$1-XX-XX"
}
```

Only the matched part is replaced, e.g. `Call +1 416 555 0199` → `Call +X XXX XXX XXXX`.
Detectors and patterns also apply to form field values and to `title`/`alt`/`aria-label`/`placeholder`.
A match only happens inside a single text node. Text split across elements
(`<b>John</b> Smith`) is matched piece by piece.

### Text actions (`selector` and `text` rules)

| `action`     | Result for `John Smith` / `1234 5678 9012`                             | Options                                                                      |
| ------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `asterisk`   | **Dots:** `*******` (always 7, hides the length); password dots in form fields |                                                                              |
| `fixed`      | the `text` value, e.g. `Customer` or `XXXXXXX`                         | `text` (default `[hidden]`)                                                  |
| `keepLength` | `XXXX XXXXX`: letters and digits replaced, spaces and punctuation kept | `maskChar` (default `X`)                                                     |
| `last4`      | `**** **** 9012` (values with 4 or fewer digits stay fully visible)    | `maskChar` (default `*`)                                                     |
| `fake`       | `Alex Turner` (consistent per value)                                   | `fakeKind`: `name`, `email`, `phone`, `number`, `company`, `address`, `text` |
| `blur`       | original text, blurred                                                 | blurs the closest element; tooltips get `XXXX`                               |

`x` (`XXXXXXX`, always 7 characters) still works in existing configs but is no longer offered in
menus: use `fixed` with `"text": "XXXXXXX"`.

`fake` details: `phone` and `number` keep the original format and randomize the digits.
`email` gives `first.last@example.com`. `name` keeps the number of words (1 or 2) and the
upper/lower case. The fake value is derived from a hash of the real value. Nothing is stored,
and the same input always gives the same output.

Form fields: `asterisk` uses the browser's native password dots, `blur` blurs the field, and other
actions draw the masked text over the field. The field's real value is never changed.

### `replace`: replace a word, number or phrase with your own text

No selector and no regular expression: type the text as it appears on the page and what to show
instead. It's replaced in every element and tooltip, like a text pattern.

```json
{ "id": "r_client", "type": "replace", "find": "Globex Corporation", "replace": "Demo Corp" }
```

| Field       | Meaning                                                                                                                                                        |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `find`      | The text to find, exactly as typed. Special characters (`$ . ( ) +`) are plain text. Runs of spaces also match line breaks and multiple spaces.                |
| `replace`   | The text shown instead. Can be empty, to remove the text.                                                                                                      |
| `matchCase` | Default `false`: `globex` also matches `GLOBEX`.                                                                                                               |
| `wholeWord` | Default `true`: the match can't start or end inside a word or number, so `0.18` doesn't change `10.18` or `0.185`. Turn it off to replace inside longer words. |
| `within`    | Optional CSS selector ("only inside"): replace only inside matching elements, e.g. part of one element's text.                                                 |

Examples: `Globex Corporation` → `Demo Corp`, `$1,250,000.00` → `$100,000.00`, `Jane Doe` →
`Alex Kim`, `0.18` → `0.00`. Like text patterns, it doesn't apply inside elements already masked
by a `selector` rule. Two `replace` rules for the same text on one level: only the first applies
(the options page warns).

### `image`: replace or blur images

```json
{ "id": "r3", "type": "image", "selector": "img", "srcPattern": "*/avatars/*", "action": "placeholder" }
{ "id": "r4", "type": "image", "selector": "header .logo", "action": "custom", "imageId": "demo-logo" }
```

| Field        | Meaning                                                                                                                                        |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `selector`   | Elements to process. Matching `<img>` and SVG `<image>`, images inside matching elements, and matching elements with a CSS `background-image`. |
| `srcPattern` | Optional wildcard on the image URL. Images that don't match are left alone and the next image rule is tried.                                   |
| `action`     | `placeholder` (gray image icon sized to the original), `blur`, `custom`                                                                        |
| `imageId`    | For `custom`: key in `images` (upload images on the options page)                                                                              |

Replaced images keep their rendered size (`object-fit: cover`), so the layout doesn't move.

### `cover`: put a box over an element

```json
{
  "id": "r5",
  "type": "cover",
  "selector": "canvas.chart",
  "action": "placeholder",
  "label": "Chart hidden for demo"
}
```

For content that isn't text: `<canvas>` charts, `<embed>`/`<object>` PDFs, `<video>`,
iframes you can't mask inside. `action`: `blur` (frosted glass), `solid` (gray box),
`placeholder` (striped box with `label`). The box follows the element as the page scrolls and
resizes.

## Writing good selectors

See [configuration guide → Choosing selectors](03-configuration.md#choosing-selectors).
