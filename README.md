# OTC Desk — P2P Profit Intelligence

A client-side P2P order ledger and analytics dashboard for INR/USDT activity.

## Features
- Buy/sell order ledger with timestamps, amounts, rates, quantities, order IDs, counterparties, statuses, fees, payment methods, references and notes
- Buy turnover, sell turnover, total turnover and cashflow calculations
- FIFO realized profit, unmatched sell quantities and opening-inventory cost basis
- Manual USDT mark price, inventory valuation and estimated unrealized P&L
- Average buy/sell rates, spread, daily turnover, counterparty activity and order-quality checks
- Search, filters, add/edit/delete, CSV export and encrypted vault backup

## Local password vault
The app requires a password before showing P2P details. Trade records, settings and notes are encrypted in the browser using AES-GCM with a password-derived key (PBKDF2-SHA-256, 310,000 iterations). The password is not sent to a server or stored by the app. The vault is stored as ciphertext in this browser's localStorage and automatically locks after three minutes of inactivity.

Existing browser records from the previous app version are migrated into the encrypted vault on first-time setup, then the old unencrypted localStorage keys are removed. If the browser has no saved orders, import the private JSON backup after creating your password.

**Important:** A forgotten password cannot be reset and the encrypted vault cannot be recovered without it. Save the encrypted backup somewhere private. CSV exports and imported order JSON files are plaintext and must be kept private. Browser storage is local to that device/browser; it does not sync to other devices.

## Public repository and history
The current website source does not embed your P2P order records. The repository itself is public, however, and earlier commits from previous versions may still contain older source snapshots. Password encryption protects the current browser-stored vault; it does not retroactively erase information from Git history. Treat any details that appeared in earlier public commits as previously exposed. Use a new clean repository and rotate any sensitive identifiers if past exposure is unacceptable.

## P2P accounting notes
FIFO profit depends on complete order history, opening inventory quantity and average cost, and actual fees. Turnover or sell-minus-buy cashflow is not profit. Verify order data and fee values against your exchange and bank records before using results for tax or financial reporting.

## Deployment
GitHub Pages deploys the static dashboard using the workflow at .github/workflows/pages.yml on pushes to main. No server-side database, account system or market-data API is used.
