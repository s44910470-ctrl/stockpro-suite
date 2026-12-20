# OTC Desk — P2P Profit Intelligence

A personal P2P order book and analytics dashboard.

## Features
- Buy/sell order ledger with date, time, amount, rate, USDT quantity, counterparty, order ID, status, fees, payment method, UTR/reference and notes
- Dashboard for buy turnover, sell turnover, total turnover, FIFO realized P&L, cashflow difference and open inventory
- FIFO buy-lot cost basis matching for sell orders
- Opening inventory settings for USDT held before the visible order history
- Average buy/sell rates, daily turnover, matched/unmatched sell quantities and FIFO matching ledger
- Search and date/side filters
- Add, edit and delete orders
- JSON backup import/export and CSV export
- Local browser storage; no server-side database or external API

## Initial data
Six completed Binance P2P orders from the screenshots dated 20 Dec 2026 are preloaded. One buy quantity (₹2,200 at ₹102.87) is partly covered by a floating screen control and is entered as the visible **21.32 USDT**. Verify it against the exchange order details before relying on the calculated FIFO P&L.

The app calculates FIFO cost basis from the entered order amount and quantity. The initial P&L is an estimate and excludes fees that were not shown in the screenshots. If USDT was held before the first recorded buy, enter its quantity and average cost in **Settings**; otherwise some sell quantity may be unmatched. Cashflow difference (sell proceeds minus buy spend) is not the same as profit because inventory may remain.

## Deploy
GitHub Pages deploys from the workflow in `.github/workflows/pages.yml` after pushes to `main`. Check the Actions tab for deployment status.

## Privacy
This repository is public. Do not add private bank details, UTRs, passwords, API keys or personal order screenshots to source files. Orders entered in the app are stored in localStorage on the device/browser and are not sent to GitHub or a server. Browser localStorage is not encrypted or password-protected. Export backups and keep them in a private location.