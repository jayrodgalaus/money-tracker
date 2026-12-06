# Money Tracker

A lightweight, mobile-first personal money tracker for Philippine peso balances across BDO, BPI, GCash, GoTyme, MariBank, OwnBank, RCBC, Wise, and On-hand cash.

Built with semantic HTML, vanilla CSS, native JavaScript modules, IndexedDB and Bootstrap 5.3.8 CSS from the official CDN. No frameworks, bundlers, runtime packages, or external data services.

## Run locally

Serve the repository with a static HTTP server (for example, `python3 -m http.server 8000`) and open `http://localhost:8000` in a modern browser. Serving over HTTP/HTTPS is necessary for service workers and reliable module loading. It can be hosted on any static HTTPS site, including GitHub Pages.

## Features

- Dashboard with total holdings, current-month cash-in and cash-out totals, alphabetically sorted bank balances, and On-hand cash.
- Header-free screens with a bottom navigation that hides when scrolling down and reappears when scrolling up.
- Direction-aware page transitions: new detail screens slide in from the right, while returning to a shallower screen slides the current screen out to the right. Animations respect reduced-motion preferences.
- Click any dashboard balance or summary to see transaction details.
- **Settings → Initialize → Banks** to set each bank balance or add another bank using the centered **+** button, and **Settings → Initialize → On-hand** for physical cash.
- Add a new bank with an initial balance and autocomplete suggestions from all 451 institution names in the uploaded BankDirectory.xlsx. You can also enter any custom bank name; the directory does not restrict input.
- Cash-in/cash-out forms with source, amount, and date (today by default). After saving Cash In, Cash Out, or Transfer, the app stays on the entry form, clears only the amount, preserves source/destination and date, and refreshes the available balance for another entry.
- **Transfer** in the bottom navigation: record an atomic transfer between banks and On-hand in either direction, with source account, recipient account, amount, and date. Transfers appear in a dedicated history, the combined ledger, and both participating accounts' histories, without affecting total holdings or monthly cash-in/cash-out totals.
- Atomic IndexedDB account/transaction writes. Cash-out and transfers cannot exceed the selected source balance. Transfers debit the source account and credit the destination bank or On-hand within the same transaction.
- Ledger, Cash In, Cash Out, Transfer, and account activity are grouped under date headings (newest first), with flush full-width transaction rows and thin separators. Existing transaction details and edit/delete popup actions are unchanged.
- Ledger, Cash In, Cash Out, and Transfer histories include a bank/account dropdown (including On-hand) to filter visible entries without navigation. Transfers match either the sender or recipient; filters do not alter balances, monthly totals, or stored records.
- Ledger sorted by transaction date (newest first), including traceable initialization or correction adjustments.
- Tap any transaction card (cash in, cash out, transfer, or balance adjustment) to reveal in-place SVG Edit and Delete controls. Edit opens a dedicated form; Delete requires confirmation.
- Editing and deleting atomically reverse the old transaction and recalculate the affected account balances. Changes that would create a negative balance are blocked to protect the ledger.
- Local-first data persistence and a service worker that precaches all essential application files, including the offline bank directory, after an online visit. It also caches Bootstrap 5.3.8 CSS when available, with custom CSS fallbacks if the CDN cannot be reached.
- **Settings** shows whether the installed app is ready to use offline.

## Using the installed app offline

1. After the latest version is published, open your **already-installed app** while connected to the internet.
2. Go to **Settings** and confirm **Ready for offline use**. If it says *Preparing offline access*, keep the app open online until the message changes.
3. Close and reopen the app with airplane mode enabled to verify that the dashboard, balances, bank directory, and transaction forms remain usable. Reinstallation is not required.

The service worker saves HTML, JS, CSS, manifest and icon files on the device; it never caches or uploads account data. All balances and transaction writes continue to use IndexedDB while offline. App updates require connectivity, and the device/browser may remove offline files or IndexedDB records under storage pressure. Data in a home-screen installation may be separate from browser-tab storage on some platforms.

## Data model

IndexedDB database `money-tracker` uses `accounts` and `transactions` stores. Money is stored as integer **centavos**, not floating-point pesos. Initialization entries are recorded as balance adjustments, excluded from monthly cash-in and cash-out totals. The monthly totals use the recorded transaction **date** in the browser's local calendar.

Everything is stored on your device in your browser profile. Private or incognito browsing, clearing site data, or browser storage eviction may remove records. The application does not sync across devices.

## Project structure

- `index.html` — application shell.
- `css/styles.css` — mobile-first interface and Bootstrap fallbacks.
- `js/db.js` — IndexedDB access, custom bank creation, and transactional balance rules.
- `js/bank-directory.js` — offline bank directory suggestions sourced from the provided spreadsheet (native, dependency-free decompression).
- `js/app.js` — navigation, rendering, forms, and UI events.
- `sw.js` — offline app-shell caching.
- `manifest.webmanifest` and `icons/icon.svg` — installable app metadata and icon.

Inspired by the mobile-first palette and card style of the [Bulsa Wallet reference project](https://github.com/jayrodgalaus/bulsawallet); no source code or additional libraries from that project are included.
