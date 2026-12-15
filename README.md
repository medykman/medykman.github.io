# Budget site

This repository is the public website for Budget, a personal budgeting app that runs only on its owner's computer. The site has two static pages:

- [`index.html`](index.html) — landing page describing the app and its optional read-only Gmail access
- [`privacy.html`](privacy.html) — privacy policy for that Gmail access

[GitHub Pages](https://docs.github.com/pages) serves the site from the files on `main` at [https://medykman.github.io](https://medykman.github.io).

## Keeping the privacy policy accurate

`privacy.html` states what Gmail access Budget has today: read-only access (`gmail.readonly`) used to read the owner's credit-card bank alert emails (payment scheduled, payment canceled, and statement available) and to record the card's last four digits, the amount, and the dates on the owner's computer.

If the app's Gmail access changes — the scopes it requests, which messages it reads, what it stores, or whether any of that information leaves the owner's computer — update `privacy.html` in the same change so the published policy stays accurate.
