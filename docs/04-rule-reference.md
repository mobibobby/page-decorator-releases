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

### `text`: mask text matching a regular expression, anywhere on the page

For a fixed word, number or phrase, [`replace`](#replace-replace-a-word-number-or-phrase-with-your-own-text) is simpler.

```json
{
  "id": "r2",
  "type": "text",
  "pattern": "[\\w.+-]+@[\\w-]+\\.[\\w.]+",
  "flags": "i",
  "action": "fake",
  "fakeKind": "email"
}
```

| Field      | Meaning                                                                                                                                                                                               |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pattern`  | JavaScript regular expression. In JSON, backslashes are doubled: `\\d`.                                                                                                                               |
| `flags`    | Any of `i` (ignore case), `m`, `s`, `u`. `g` is always on. Default `i`.                                                                                                                               |
| `within`   | Optional CSS selector ("only inside" in the options page): only search inside matching elements. Use it to [replace part of an element's text](03-configuration.md#replace-part-of-an-elements-text). |
| `template` | For `action: "template"`: the replacement, built from groups and filters, e.g. `$1-XX-XX` or `${1\|mask}@$2`.                                                                                         |

Text rules take every text action below, plus **`template`**: the replacement is built from the
match's capture groups, with filters such as `mask`, `keepLast:4` and `fake:name`. See the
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

Only the matched part is replaced, e.g. `Call +1 416 555 0199` → `Call +# ### ### ####`.
Patterns also apply to form field values and to `title`/`alt`/`aria-label`/`placeholder`.
A pattern only matches inside a single text node. Text split across elements
(`<b>John</b> Smith`) is matched piece by piece.

#### Useful patterns

| Data                          | Pattern                                              |
| ----------------------------- | ---------------------------------------------------- |
| Email                         | `[\\w.+-]+@[\\w-]+\\.[\\w.]+`                        |
| Phone (North America)         | `\\+?1?[ .-]?\\(?\\d{3}\\)?[ .-]?\\d{3}[ .-]?\\d{4}` |
| Card number                   | `\\b(?:\\d[ -]?){12,15}\\d\\b`                       |
| Social Insurance Number (SIN) | `\\b\\d{3}[ -]?\\d{3}[ -]?\\d{3}\\b`                 |
| Money                         | `\\$\\s?[\\d,]+(?:\\.\\d{2})?`                       |
| A specific name               | `\\b(John                                            | Jane) Smith\\b` |

### Text actions (`selector` and `text` rules)

| `action`     | Result for `John Smith` / `1234 5678 9012`                             | Options                                                                      |
| ------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `x`          | `XXXXXXX` (always 7 characters)                                        |                                                                              |
| `asterisk`   | `*******`                                                              |                                                                              |
| `fixed`      | the `text` value, e.g. `Customer`                                      | `text` (default `[hidden]`)                                                  |
| `keepLength` | `XXXX XXXXX`: letters and digits replaced, spaces and punctuation kept | `maskChar` (default `X`)                                                     |
| `last4`      | `**** **** 9012` (values with 4 or fewer digits stay fully visible)    | `maskChar` (default `*`)                                                     |
| `fake`       | `Alex Turner` (consistent per value)                                   | `fakeKind`: `name`, `email`, `phone`, `number`, `company`, `address`, `text` |
| `blur`       | original text, blurred                                                 | blurs the closest element; tooltips get `XXXX`                               |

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
