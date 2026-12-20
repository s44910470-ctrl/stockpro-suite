# OTC Desk — P2P Profit Intelligence

A personal P2P order-management and profitability dashboard for tracking fiat/USDT buy and sell activity.

## Features
- P2P order ledger: date, time, BUY/SELL, INR amount, rate, USDT quantity, trader, exchange order ID, status, fee, payment method, UTR/reference and notes
- Dashboard: buy turnover, sell turnover, total turnover, FIFO P&L on matched quantity, cashflow difference and open inventory
- FIFO cost-basis matching with buy fees capitalized into inventory and sell fees deducted from proceeds
- Opening-inventory quantity and cost settings for balances held before the first recorded order
- Matched and unmatched sell quantities, average buy/sell rates, spread, cost basis and realized return
- Manual USDT mark price to estimate inventory market value, unrealized P&L and total P&L estimate; it is not a live price feed
- Daily turnover, counterparty activity and order-quality summaries
- Search, date range and side filters; add, edit and delete orders
- JSON backup import/export and CSV export
- Local browser storage only; no server database, credentials or external API

## Import your screenshot orders
The public site intentionally starts with an empty order book. Download the private JSON backup supplied separately, open the site and use **Import** to load the six completed orders from the Binance P2P screenshots dated 20 Dec 2026.

The quantity on the ₹2,200 BUY at ₹102.87 is partly obscured by a floating phone control; the visible portion reads **21.32 USDT**. Verify it in the exchange order details before relying on P&L.

## How P2P profit is calculated
The dashboard uses chronological FIFO matching: completed BUY orders create inventory lots; each completed SELL consumes the oldest available lots. Buy fees are added to unit cost, while sell fees reduce sale proceeds. A sell quantity without a recorded earlier buy lot is shown as **unmatched** and is excluded from realized P&L until the missing opening inventory and its cost are entered in Settings.

Total turnover is BUY turnover plus SELL turnover. Cashflow is SELL proceeds minus BUY spend. Neither is the same as profit. The visible screenshots leave a potential 1.87 USDT opening-inventory gap before the 21:50 sell, and fee amounts were not visible. Treat realized P&L as provisional until you verify the obscured quantity, add any pre-existing inventory/cost and enter actual fees.

## Deploy
GitHub Pages is configured through .github/workflows/pages.yml and deploys on pushes to main. Check the Actions tab for deployment status.

## Privacy
This repository is public, but its source does not embed your order history. The imported orders are saved in browser localStorage on the device/browser and are not sent to GitHub or a server. Browser localStorage is not encrypted or password-protected. Avoid shared devices, keep JSON backups somewhere private, and do not put bank details, UTRs, passwords, API keys or private order screenshots into the repository.
