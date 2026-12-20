# OTC Desk — P2P Profit Intelligence

A P2P order-management and profitability dashboard for tracking INR/USDT buy and sell activity.

## Current screenshot records
The app preloads eight unique completed orders from the screenshots dated 20 Dec 2026 on first open. The duplicate ₹400 buy shown in two images is included once. The table includes exact timestamp, side, INR amount, rate, USDT quantity, counterparty display name, order ID and fee status.

## Features
- Buy/sell order ledger with date, time, amount, rate, quantity, trader, order ID, status, fees, payment method, UTR/reference and notes
- Buy turnover, sell turnover, total turnover, cashflow difference, FIFO realized P&L and open inventory
- FIFO cost-basis matching and unmatched sell quantity warnings
- Opening inventory, average acquisition cost, manual USDT mark price, unrealized P&L estimate and starting-capital tracking
- Average rates, spread, return on matched cost, daily turnover, counterparty activity and order-quality checks
- Search and date/side filters, add/edit/delete orders, JSON backup and CSV export
- Local browser storage; no server database or external market API

## Important accounting notes
Fees were not visible in the screenshots and are left blank in the preloaded records. The chronological ledger begins with two sell orders before the earliest visible buy. To calculate full-day FIFO P&L, enter the actual opening USDT quantity and its average cost in Settings. Do not treat sell-minus-buy cashflow or turnover as profit. Verify all values against the exchange's fulfilled order details.

## Privacy
This GitHub repository and GitHub Pages site are public. As requested, the initial records include counterparty display names and P2P order IDs, which anyone can view in the website/source. Trades added later are saved in browser localStorage and are not uploaded to GitHub or a server. Browser localStorage is not encrypted or password-protected. If you do not want the screenshot order IDs/names public, switch to private hosting and remove the seeded records from the public source.

## Deploy
GitHub Pages deploys from .github/workflows/pages.yml on pushes to main. Check the Actions tab for deployment status.
