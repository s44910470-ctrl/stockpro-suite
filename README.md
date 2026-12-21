# OTC Desk — P2P Profit Intelligence

A personal INR/USDT P2P ledger with separate Digital Rupee (e₹) and UPI payment trackers.

## Main sections
- **P2P Order Book:** buy/sell entries, rates, quantity, counterparties, order IDs, timestamps, fees, opening inventory, FIFO cost basis and turnover.
- **Analytics:** realized P&L on matched inventory, unmatched sell quantities, average rates, spread, daily turnover and counterparty activity.
- **Digital Rupee (e₹):** wallet credits/debits, loads, transfers, merchant payments, refunds, provider, transaction reference, status, fees and estimated wallet balance.
- **UPI:** received/paid transfers, QR payments, collect requests, refunds/reversals, UPI ID/VPA, bank/PSP, UTR/RRN, status, fees and net payment flow.
- **Settings:** opening USDT inventory cost, manual USDT mark price, Digital Rupee opening balance, optional UPI-linked bank opening balance and notes.
- **Data tools:** add/edit/delete, search and date/status filters, per-ledger CSV export and full JSON backup/restore.

## Password-free local storage
There is no password screen or lock button. P2P, Digital Rupee and UPI records are stored in this browser's localStorage as ordinary readable data. They are not encrypted, not uploaded to a server and do not automatically sync across devices. Anyone with access to this browser profile/device can view them. Use a device/browser profile you control and export backups regularly.

If an older encrypted OTC Desk vault exists in this browser, the app shows an optional **Restore old records once** action in Settings. Enter the previous vault password only if you choose to migrate those records; after a successful migration the old vault is removed and future use has no password gate. If you skip migration, the old encrypted vault is left in place and the new password-free ledgers can still be used.

Full JSON backups and CSV exports are plaintext. Keep them private. Do not store UPI PINs, OTPs, passwords, card PINs or other authentication secrets in transaction notes.

## Ledger calculations
- e₹ estimated wallet balance = opening wallet balance + completed credits − completed debits − recorded fees.
- UPI net flow = completed receipts − completed payments − recorded fees. Optional linked-account balance adds this net flow to the opening balance.
- Pending, failed and cancelled transactions are listed but excluded from totals.
- P2P FIFO realized P&L depends on a complete order history, opening USDT inventory and its average cost, and actual fees. Turnover and sell-minus-buy cashflow are not profit.
- Digital Rupee and UPI are **record-keeping sections only**. The site does not connect to an RBI e₹ wallet, bank, UPI network or payment provider and cannot initiate, receive, verify or reverse payments. Verify every transaction against official wallet/bank statements.

## Deployment
GitHub Pages deploys the static dashboard from .github/workflows/pages.yml after pushes to main. No server-side database or payment API is used.
