# 6 · Advanced: regex templates

A **Find data** rule set to **Custom (regular expression)** finds text with a regular expression
(regex). With **How → Template**, you also decide what the match turns into: keep some parts, mask
others, reorder them, or swap them for consistent fake data. Use it when the simple actions (Keep
length, Keep last 4, Fake data, …) are too blunt.

> **Phone numbers, card numbers, account numbers, amounts, emails and SIN/SSN don't need a
> regex.** Choose them in **Find** instead; see [detectors](04-rule-reference.md#text-find-data-anywhere-on-the-page-ready-made-detectors-or-a-regex).
> This guide is for everything else, and for templates.

<!-- diagram: template-flow -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/template-flow-dark.svg">
    <img alt="How a template works. The text john.smith@acme.com matches the pattern with two groups: group 1 is john.smith and group 2 is acme.com. The template mask of group 1, at, group 2 shows XXXX.XXXXX@acme.com." src="images/diagrams/template-flow.svg" width="304">
  </picture>
</p>
<!-- /diagram -->

In the options page: **+ Find data** → **Find: Custom (regular expression)** → type the pattern →
**How: Template** → type the template.
The dashed **Try it** box under the rule shows the result for any sample text as you type.

## Template syntax

| Write                     | Inserts                                                            |
| ------------------------- | ------------------------------------------------------------------ |
| `$1` … `$99`              | Capture group 1 … 99 (the parts of the pattern in `( )`)           |
| `$<name>`                 | Named group `(?<name>…)`                                           |
| `$&`                      | The whole match                                                    |
| `$$`                      | A literal `$` (so `$$$1` is `$` followed by group 1)               |
| `${ref\|filter\|filter…}` | A group (`1`, `name` or `&`) passed through filters, left to right |
| anything else             | Itself                                                             |

A group that didn't take part in the match (an optional `(…)?`) inserts nothing. Use
`${1|default:n/a}` to insert something instead.

### Filters

| Filter            | Does                                                                                    | `john.smith` / `4111 1111 1111 1234` becomes |
| ----------------- | --------------------------------------------------------------------------------------- | -------------------------------------------- |
| `mask`            | Letters and digits → `X`, punctuation and spaces kept                                   | `XXXX.XXXXX`                                 |
| `mask:#`          | Same, with your own character (`#`, `*`, `0`, `•`, …)                                   | `####.#####`                                 |
| `x` / `asterisk`  | Fixed `XXXXXXX` / `*******`, whatever the length                                        | `XXXXXXX`                                    |
| `last4`           | Keep the last 4 letters/digits, mask the rest with `*` (`last4:•` for `•`)              | `**** **** **** 1234`                        |
| `keepLast:N[:c]`  | Keep the last N                                                                         | `keepLast:2` → `****.***th`                  |
| `keepFirst:N[:c]` | Keep the first N                                                                        | `keepFirst:1` → `j***.*****`                 |
| `fake[:kind]`     | Consistent fake value: `name`, `email`, `phone`, `number`, `company`, `address`, `text` | same input → same fake, every time           |
| `upper` / `lower` | Change case                                                                             | `JOHN.SMITH`                                 |
| `default:text`    | `text` when the group is empty or didn't match                                          |                                              |

Filters chain: `${1|keepFirst:1|upper}`. Filter arguments can't contain `|`, `:` or `}`.

The options page checks templates when saving: an unknown filter, or `$3` when the pattern only
has two groups, is reported and not saved.

## Examples

Each example lists the pattern, the template, and real input and output. These examples are
checked by the unit tests, so they stay correct. **Flags**: `i` (ignore case) is the default in the
options page; examples that say `flags: none` need the flags box cleared, because `[A-Z]` would
otherwise also match lowercase letters.

### 1. Email: mask the name, keep the company domain

```text
pattern:  \b([\w.+-]+)@([\w-]+(?:\.[\w-]+)+)\b
template: ${1|mask}@$2
before:   Contact john.smith@acme.com today
after:    Contact XXXX.XXXXX@acme.com today
```

### 2. Email: keep only the first letter

```text
pattern:  \b(\w)[\w.+-]*@([\w-]+(?:\.[\w-]+)+)\b
template: $1***@$2
before:   Owner: mary.major@globex.io
after:    Owner: m***@globex.io
```

### 3. Card numbers: keep the last 4, normalize the spacing

Matches `4111111111111234`, `4111-1111-1111-1234` and `4111 1111 1111 1234`, and always shows
four groups.

```text
pattern:  \b(?:\d{4}[ -]?){3}(\d{4})\b
template: •••• •••• •••• $1
before:   Card 4111-1111-1111-1234 expires 09/27
after:    Card •••• •••• •••• 1234 expires 09/27
```

### 4. Amounts: keep only the order of magnitude

The first digit stays and the rest become `0`, so the client sees "about ten thousand" without the
real figure.

```text
pattern:  \$(\d)([\d,]*)(\.\d{2})?
template: $$$1${2|mask:0}${3|mask:0}
before:   Balance: $12,450.75
after:    Balance: $10,000.00
```

### 5. Amounts in any currency: hide every digit, keep the shape

```text
pattern:  ([$€£])\s?(\d[\d,]*(?:\.\d+)?)
template: $1${2|mask:#}
before:   Due €1,234.56 or £980
after:    Due €#,###.## or £###
```

### 6. A balance next to a label, only inside one area

Text rules see one text node at a time. When the label and the amount are in different elements
(`<span>Balance:</span><em>$0.18</em>`), a lookbehind like `(?<=Balance:\s*)` can't see the label.
Limit the rule with **within** instead.

```text
pattern:  \$([\d,]+)\.(\d{2})
within:   .deposit-details
template: $$${1|mask}.XX
before:   $0.18
after:    $X.XX
```

### 7. Phone numbers: keep the country and area code

```text
pattern:  (\+1[ .-]?)?\(?(\d{3})\)?[ .-]?(\d{3})[ .-]?(\d{4})\b
template: $1($2) •••-••••
before:   Call +1 (416) 555-0199 or 905.555.0123
after:    Call +1 (416) •••-•••• or (905) •••-••••
```

### 8. Dates of birth: keep the year

```text
pattern:  \b(\d{4})-(\d{2})-(\d{2})\b
template: $1-XX-XX
before:   Born 1985-04-23
after:    Born 1985-XX-XX
```

### 9. Written dates: drop the day

```text
pattern:  \b(January|February|March|April|May|June|July|August|September|October|November|December) \d{1,2}, (\d{4})\b
template: $1 $2
before:   Signed on March 14, 2024
after:    Signed on March 2024
```

### 10. "Last, First" names: reorder and shorten (named groups)

```text
pattern:  \b(?<last>[A-Z][a-z]+), (?<first>[A-Z][a-z]+)\b
flags:    none
template: $<first> ${last|keepFirst:1:.}
before:   Assigned to Smith, John
after:    Assigned to John S....
```

### 11. Titles: keep "Dr." / "Ms.", replace the surname with a consistent fake

```text
pattern:  \b(Mr|Mrs|Ms|Dr)\.? ([A-Z][a-z]+)\b
flags:    none
template: $1. ${2|fake:name}
before:   Referred by Dr. Jones
after:    Referred by Dr. Taylor
```

### 12. Customer and account IDs: keep the prefix, fake the number

The same real ID always gets the same fake ID, so it still matches between screens.

```text
pattern:  \b(ACC|CUST)-(\d{4,})\b
flags:    none
template: $1-${2|fake:number}
before:   ACC-00123456 and CUST-9912
after:    ACC-59322853 and CUST-9337
```

### 13. Government IDs (SIN/SSN): keep the last 4 digits

```text
pattern:  \b\d{3}[- ]?\d{2,3}[- ]?\d{3,4}\b
template: ${&|keepLast:4:•}
before:   SIN 123-456-789
after:    SIN •••-••6-789
```

### 14. IBAN: keep the country, check digits and the last group

```text
pattern:  \b([A-Z]{2}\d{2})((?:\s?[A-Z0-9]{4}){2,7})(\s?[A-Z0-9]{1,4})\b
template: $1${2|mask:*}$3
before:   IBAN GB82 WEST 1234 5698 7654 32
after:    IBAN GB82 **** **** **** **** 32
```

### 15. IP addresses: keep the network, hide the host

```text
pattern:  \b(\d{1,3}\.\d{1,3})\.\d{1,3}\.\d{1,3}\b
template: $1.x.x
before:   Server 192.168.10.24 is up
after:    Server 192.168.x.x is up
```

### 16. API keys and tokens: keep the type, hide the secret

```text
pattern:  \b(sk|pk|rk)_(live|test)_([A-Za-z0-9]{8,})\b
template: $1_$2_${3|keepFirst:4:•}
before:   Key sk_live_51HxQ2abcdEFGH
after:    Key sk_live_51Hx••••••••••
```

### 17. A company name with any suffix, any case

```text
pattern:  \bacme(\s+(?:corp(?:oration)?|inc|ltd)\.?)?
template: Demo$1
before:   ACME Inc. bought Acme Corporation
after:    Demo Inc. bought Demo Corporation
```

## More examples: cards, bank accounts and crypto

These patterns check the **shape** of a number or address, not its checksum (Luhn, Base58,
Bech32). That's enough to hide them on screen, but a long run of digits that isn't a card, such as
an order number, can match too. Narrow such rules with **within** when a page has both.

### Cards

#### 18. Card numbers: keep the first 6 and last 4 (the most PCI DSS allows on screen)

```text
pattern:  \b(\d{4})[ -]?(\d{2})\d{2}[ -]?\d{4}[ -]?(\d{4})\b
template: $1 $2•• •••• $3
before:   Visa 4111-1111-1111-1234
after:    Visa 4111 11•• •••• 1234
```

#### 19. Any card length (Amex, Diners, 13–19 digits): keep the last 4 and the spacing

```text
pattern:  \b(?:\d[ -]?){12,18}\d\b
template: ${&|keepLast:4:•}
before:   Amex 3782 822463 10005
after:    Amex •••• •••••• •0005
```

#### 20. Expiry date and security code

```text
pattern:  \b(Exp(?:iry|ires)?|CVV|CVC)(:?\s*)(\d{2}/\d{2}|\d{3,4})\b
template: $1$2${3|mask:•}
before:   Exp: 09/27 CVV 123
after:    Exp: ••/•• CVV •••
```

### Bank accounts

#### 21. An account number after a label: keep the last 4

Works when the label and the number are in the same element. When they aren't, use a
**selector** rule with **Keep last 4**, or **within** (example 6).

```text
pattern:  \b(Account(?: number| no\.?| #)?:?\s*)(\d[\d -]{4,}\d)\b
template: $1${2|keepLast:4:•}
before:   Account no. 0012-345678-90
after:    Account no. ••••-••••78-90
```

#### 22. Canadian transit-institution-account: keep the bank, hide the branch and account

The institution number identifies the bank (`003` = RBC) and isn't private. The transit
(branch) and the account are.

```text
pattern:  \b(\d{5})-(\d{3})-(\d{7,12})\b
template: •••••-$2-${3|keepLast:4:•}
before:   Deposit to 12345-003-1234567
after:    Deposit to •••••-003-•••4567
```

#### 23. US routing and account numbers

The routing (ABA) number identifies the bank and is public; keep it, mask the account.

```text
pattern:  \b(Account|Acct)(\s*(?:#|no\.?|number)?:?\s*)(\d{4,17})\b
template: $1$2${3|keepLast:4:•}
before:   Routing 021000021 Account 123456789012
after:    Routing 021000021 Account ••••••••9012
```

#### 24. UK sort code and account number

```text
pattern:  \b(\d{2})-(\d{2})-(\d{2})(\s+)(\d{8})\b
template: $1-••-••$4${5|keepLast:4:•}
before:   Paid from 20-00-00 55779911
after:    Paid from 20-••-•• ••••9911
```

For IBANs, see example 14.

### Crypto

#### 25. Ethereum addresses: shorten to the first and last 4, like wallets do

The same pattern works for other EVM chains (Polygon, Arbitrum, BNB Chain), which use the same
address format.

```text
pattern:  \b(0x[0-9a-fA-F]{4})[0-9a-fA-F]{32}([0-9a-fA-F]{4})\b
flags:    none
template: $1…$2
before:   Send to 0x742d35Cc6634C0532925a3b844Bc454e4438f44e
after:    Send to 0x742d…f44e
```

#### 26. Ethereum transaction hashes (64 hex characters)

```text
pattern:  \b(0x[0-9a-fA-F]{6})[0-9a-fA-F]{54}([0-9a-fA-F]{4})\b
flags:    none
template: $1…$2
before:   Tx 0x5c504ed432cb51138bcf09aa5e8a410dd4a1e204ef84bfed1be16dfba1b22060 confirmed
after:    Tx 0x5c504e…2060 confirmed
```

#### 27. Bitcoin legacy and P2SH addresses (start with 1 or 3)

Base58 never uses `0`, `O`, `I` or `l`, which the character class leaves out.

```text
pattern:  \b([13][a-km-zA-HJ-NP-Z1-9]{3})[a-km-zA-HJ-NP-Z1-9]{18,27}([a-km-zA-HJ-NP-Z1-9]{4})\b
flags:    none
template: $1…$2
before:   Genesis address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
after:    Genesis address 1A1z…vfNa
```

#### 28. Bitcoin SegWit and Taproot addresses (start with bc1q / bc1p)

```text
pattern:  \b(bc1[qp][02-9ac-hj-np-z]{3})[02-9ac-hj-np-z]{30,80}([02-9ac-hj-np-z]{4})\b
flags:    none
template: $1…$2
before:   Pay bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4 or bc1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqzk5jj0
after:    Pay bc1qw50…f3t4 or bc1p0xl…5jj0
```

#### 29. Crypto balances: hide the amount, keep the coin

```text
pattern:  (\d+(?:[.,]\d+)?)(\s?)(BTC|ETH|USDC|USDT|SOL)\b
template: ${1|mask:#}$2$3
before:   Balance 12.5 ETH and 0.00421 BTC
after:    Balance ##.# ETH and #.##### BTC
```

## Things to know

- **One text node at a time.** A pattern only sees text inside one element's text, not text split
  across tags (`<b>John</b> Smith`). Use a **selector** rule for those, or **within** to target an
  area (example 6).
- **Order.** Selector rules win over text rules for the same element. Text rules run in list
  order, and each one sees the result of the ones before it. Put specific patterns (dates, IDs)
  above broad ones (any long run of digits), or the broad one masks them first.
- **Flags.** `g` is always on. `i` ignores case (default). `u` enables Unicode classes such as
  `\p{L}` (any letter); `s` lets `.` match line breaks.
- **In JSON files**, backslashes are doubled: `\b(\d{4})` is written `"\\b(\\d{4})"`.
- **Keep patterns specific.** A pattern like `(.*)+` can freeze the page on long text. Anchor with
  `\b` and use concrete classes (`\d`, `[A-Z]`) instead of `.*` where you can.
- **Plain words or numbers** don't need a regex: use a [Replace text](04-rule-reference.md#replace-replace-a-word-number-or-phrase-with-your-own-text) rule.

See the [rule reference](04-rule-reference.md#text-mask-text-matching-a-regular-expression-anywhere-on-the-page)
for all text-rule fields.
