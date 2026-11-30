# 5 · Demo-day checklist and limits

## The day before

- [ ] Running the latest version? The options page shows it next to the **updates** link
      ([how to update](01-installation.md#update)).
- [ ] Import the client's config file (options page → **Import (merge)**).
- [ ] Walk through **every screen** of the demo script with masking on. Look for:
  - text the rules miss (tooltips, dropdowns, toasts, modals, autocomplete lists, tab titles);
  - values that only load after scrolling or clicking;
  - images or charts that still show real data.
- [ ] Add rules for anything missed (picker → _All similar_ is fastest) and **export the config
      again**, so your saved file is up to date.

## Right before the call

- [ ] Use a separate Chrome profile for demos, with no saved autofill entries or history
      suggestions for the client's site.
- [ ] Popup shows the site **enabled** and the badge says **ON**.
- [ ] Close DevTools, other tabs with client data, and notification popups.
- [ ] Reload the demo tab once so it starts masked from the first paint.

## Known limits

Masking changes **only what is drawn on screen**:

- **DevTools, View Source, network requests**: the real data is still there. Keep them closed.
- **Copy/paste** from a masked form field copies the real value. Copying masked text copies the mask.
- **Browser autofill and address-bar suggestions** come from Chrome, not the page, so they aren't masked.
- **Tab title** (`document.title`) and **browser notifications** are not masked.
- **Closed shadow DOM** (rare, some third-party widgets) can't be read. Use a `cover` rule on its host element.
- **Chrome's built-in PDF viewer**, **cross-origin video**, **canvas**: content can't be changed,
  only covered with a `cover` rule.
- **Text split across elements** (`<b>John</b> Smith`) is matched by text patterns piece by piece.
  Use a selector rule on the parent instead.
- **Zero flash inside cross-origin iframes** needs the iframe's own URL in the site's `urlPatterns`.
  Otherwise the frame is masked a moment after it loads.
- If the extension fails to load its config within 1.5 s, a fail-safe shows the page anyway.
  This never happened in testing; the config usually loads in a few milliseconds.
- Pages Chrome doesn't allow extensions on (`chrome://`, the Chrome Web Store) can't be masked.
