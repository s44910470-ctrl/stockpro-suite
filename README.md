# OTC Desk Pro — P2P Profit Intelligence

A local-first INR/USDT trading and cash-management terminal deployed as a static GitHub Pages app.

## Workspace

The current interface uses a refined institutional visual system with **Midnight**, **Graphite**, and **Classic Light** presets, saved workspace preferences, responsive order cards, keyboard-visible focus states and reduced-motion support.

- **Overview:** KPI strip, real execution-rate timeline, rate-range filters, daily FIFO P&L, buy/sell turnover, cashflow pulse, recent executions and ledger health.
- **P2P Order Book:** add, edit and delete orders; record date/time (including seconds), side, INR amount, USDT quantity, execution rate, counterparty, order ID, status, fees, payment method (Digital Rupees, PhonePe, Paytm or GPay), UTR and notes; search and date/side filters; responsive order cards; CSV export and JSON backup/restore. New entries validate positive amounts, rates and quantities, non-negative fees, selected payment method and duplicate Order IDs.
- **Payment-method cashflow:** separate completed BUY cash paid and SELL cash received, fee-adjusted net movement, and order counts for Digital Rupees, PhonePe, Paytm and GPay. Older or unclassified methods are shown in an Other / unassigned bucket. The breakdown is calculated from the P2P order book.
- **Analytics:** FIFO matching ledger, daily turnover, counterparty activity, order-quality checks, execution-rate distribution, daily buy/sell rate averages, hourly activity and inventory/P&L bridge.
- **Digital Rupee (e₹):** manually maintained credits, debits, wallet/provider details, transaction references, fees, status, daily flow and provider breakdown.
- **UPI:** manually maintained receipts/payments, UPI ID/VPA, bank/PSP, UTR/RRN, fees, status, daily flow and provider breakdown.
- **Financial overview:** consolidated external inflows/outflows, daily cashflow and account estimates. Classify a payment as **Internal transfer** when moving funds between your own accounts, or **P2P settlement** when its cash leg is already represented in the P2P order book. Those two classifications are excluded from consolidated external flow to reduce double-counting.
- **Settings:** opening USDT inventory and cost, manual USDT mark rate, starting capital, opening e₹/UPI balances, notes, animation intensity, reduced motion and compact density.
- **Data tools:** full JSON backup/restore, P2P/e₹/UPI CSV exports and confirmation before destructive clearing. JSON imports merge into existing ledgers, skip duplicate orders using order IDs or stable trade fingerprints, skip duplicate payment references/fingerprints, preserve current settings and append imported notes, and never replace existing records. Failed saves/deletes restore the in-memory ledger rather than leaving an unsaved change on screen.

## USDT execution-rate chart

The timeline plots only completed P2P orders with recorded execution rates. Buy and sell executions have separate markers and tooltips with timestamp, side, quantity, INR amount and counterparty. Date windows include 1H, 6H, 24H, 7D, 30D and All; the point-density selector controls how many recent records are drawn. A manual market-rate mark is shown separately and is never presented as an executed trade or live market feed.

## Accounting notes

- Completed buy and sell orders are matched FIFO by order date/time.
- Buy fees increase lot cost; sell fees reduce matched sale proceeds.
- Realized P&L covers only the quantity matched to a recorded buy lot or verified opening inventory.
- Unrealized inventory P&L is shown only after a manual mark rate is entered.
- Turnover and cashflow are not profit. Missing fee data and unmatched sell quantities are flagged.
- e₹ and UPI are personal record-keeping ledgers only. No RBI wallet, bank, UPI network or payment-provider integration is implemented; the app cannot initiate, receive, verify or reverse payments.
- A UPI PIN, OTP or payment authentication secret must never be entered or stored here.

## Storage and privacy

The app has no login, password gate or cloud database. Records are stored on the current browser/device. A combined local state snapshot is written alongside compatible legacy storage keys, and older records stored by earlier versions are loaded as a fallback. The application does not sync records across devices or upload private transactions to GitHub.

Browser data can be lost when site data is cleared, the browser profile is reset, or the device is changed. Export the JSON backup regularly and keep it private; JSON/CSV exports are plaintext. Anyone with access to the same browser profile can view local records.

## Deployment

The repository is a static HTML/CSS/JavaScript project. GitHub Actions deploys the site to GitHub Pages after pushes to `main` and on manual workflow dispatch. There is no paid API or server-side payment dependency.
