# 2 · Quick demos

Four short walkthroughs. The screenshots use a sample customer page; follow along on any site you
demo.

---

## Demo A · Mask a table in two minutes with the picker

**Goal:** hide account numbers on a page, without writing any CSS.

<!-- diagram: quick-demo-sequence -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/quick-demo-sequence-dark.svg">
    <img alt="Quick demo sequence. You add a site in the popup, which saves it. You start the picker, click an account number on the page, choose All similar and Keep last 4 in the dialog, and save. The rule is saved and applied to the page at once, without a reload." src="images/diagrams/quick-demo-sequence.svg" width="854">
  </picture>
</p>
<!-- /diagram -->

1. Click the toolbar icon. The popup says _No site configured for this page_. Click **Add site**.
2. Click **Pick element to mask**. Hover over the page. The element under the mouse is outlined.

   ![Picker highlighting an account number cell](images/picker-hover.png)

3. Click the account number. In the dialog choose **All similar** (the whole column), set
   _How_ to **Keep last 4**, and **Save rule**. The dialog shows how many elements match.

   ![Picker dialog with "All similar" and "Keep last 4"](images/picker-dialog.png)

4. The column now reads `**** **** 9012`. Rows added later are masked too.

**Tip:** _This element_ targets just that one element. _All similar_ drops position filters, so
picking one table cell masks the whole column. Press **Esc** to cancel picking.

**Only part of the text?** For `Balance: $0.18 as of today`, where only the amount is private:
pick the element and set **Rule type** to **Part of the text: phone, card, amount… or regex**.
**Find** is already set to **Amount of money** (guessed from the text) and **How** to **Keep
length**, so the preview shows `Balance: $X.XX as of today`. **Save rule**. Prefer a believable
value? Choose **Fake data** → **number**. For one exact value, use **Part of the text: find exact
text, replace** instead. See
[replace part of an element's text](03-configuration.md#replace-part-of-an-elements-text).

![Picker dialog replacing only the amount inside the picked element, with a live preview](images/picker-partial.png)

---

## Demo B · Prepare a client config and save it

**Goal:** a reusable config for client "Acme" that fakes names, hides emails anywhere, replaces
avatars and covers a chart. Then save it as a file.

<!-- diagram: client-config-loop -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/client-config-loop-dark.svg">
    <img alt="Preparing a client config: use the picker for names and accounts, add patterns, images and covers on the options page, walk every demo screen and go back to the picker if something was missed, then export the site to a file and keep it." src="images/diagrams/client-config-loop.svg" width="358">
  </picture>
</p>
<!-- /diagram -->

1. Use the picker as in Demo A on a customer name. Choose **Fake realistic data** → kind **name**.
   Each real name becomes a believable fake one, and the same person gets the same fake name on
   every page.
2. Open **Edit rules…** in the popup. On the options page, in the site's card:
   - **+ Find data**: find **Email address**, how **Fake data** → **email** (both are preselected).
     Every email on every page becomes `first.last@example.com`. Phone numbers, card numbers,
     account numbers, amounts and SIN/SSN work the same way, with no regex.
   - **+ Image**: selector `img`, image URL pattern `*avatar*`, how **Placeholder**.
     Or pick the client's logo with the picker, choose **Image from library** and **Upload…** a demo
     logo. The dialog tells you the size to use (e.g. _Best replacement: 240 × 80 px_), so you
     don't need another tool. See [image library](03-configuration.md#image-library-getting-the-size-right).
   - **+ Cover box**: selector `canvas.chart`, how **Placeholder**, label `Chart hidden for demo`.
   - **+ Replace text**: find `Acme Corporation`, replace with `Demo Corp`. The client's name is
     replaced wherever it appears (headers, tables, tooltips). Works for numbers too, e.g.
     `$1,250,000.00` → `$100,000.00`.
   - Rename the site to `Acme CRM` and set its URL patterns to the client's real URLs, e.g.
     `https://crm.acme.com/*`.

   ![Options page with a site and its rules](images/options.png)

   Changes save automatically ("Saved 10:42"). An invalid selector or pattern is shown in red and not saved.

3. Click through every screen of the demo and check nothing real shows. See the
   [demo-day checklist](05-demo-checklist.md).
4. Click **Export site** and save the file as `acme.json`.

On another machine, or after reinstalling: options page → **Import (merge)** → `acme.json`.

---

## Demo C · One site, different rules per page (levels)

**Goal:** names and emails masked everywhere on the client's domain; account numbers only in the
accounts section; card numbers only on the billing tab, where avatars should stay visible.

<!-- diagram: levels-example -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/diagrams/levels-example-dark.svg">
    <img alt="A site with two nested levels. The site masks names, emails and avatars on every page such as /contacts. The level /accounts/* adds account numbers on /accounts/42. The level ?tab=billing below it adds card numbers and turns avatars off on /accounts/42?tab=billing." src="images/diagrams/levels-example.svg" width="537">
  </picture>
</p>
<!-- /diagram -->

1. On any page of the site, use the picker for names and emails and choose **Save to: Acme CRM**
   (the site level). These now apply to every page on the domain.
2. Go to an account page (`/accounts/42`). Pick an account number and choose
   **Save to: … › + new level for /accounts/\***. A level _accounts_ is created and the rule goes into it.
3. Open the billing tab (`/accounts/42?tab=billing`). On the options page, under the _accounts_
   level, click **+ Sub-level**: name `Billing tab`, parameters `tab=billing`. Add a card-number
   rule, and under **Inherited rules** uncheck the avatar rule.
4. Check with the **URL tester** at the top of the site card: paste the billing URL and you should see
   `Acme CRM › accounts › Billing tab`.

---

## Demo D · During the call

![Popup with master switch, site switch and masked count](images/popup.png)

| You want to…                                       | Do this                                                                                             |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Check masking is on                                | Toolbar badge shows **ON**; popup shows _Masking active · N items masked_                           |
| Show the real page (e.g. to an internal colleague) | Flip the **site switch** or the **master switch**. Originals come back instantly, without a reload. |
| Mask again                                         | Flip it back. The page is masked again immediately.                                                 |
| Mask something you just noticed                    | **Pick element to mask** works mid-demo. The rule applies at once.                                  |

The result on the test page:

| Before                       | After                      |
| ---------------------------- | -------------------------- |
| ![before](images/before.png) | ![after](images/after.png) |
