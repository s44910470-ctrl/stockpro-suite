# OTC Desk — P2P Profit Calculator

## AI Trade Coach (on-device analysis)

- Analyses saved browser trades over 30 days, 90 days or all history using the same FIFO engine as the dashboard.
- Reports realized P&L, win rate, profit factor, expectancy, fees, daily drawdown, unmatched SELL quantity, holding time and pending-order age.
- Generates evidence-backed process-review suggestions for cost-basis gaps, repeated losses, fee share, loss concentration, losing streaks and ageing inventory.
- Timing and weekday patterns require at least two matched SELLs per group. Historical correlation does not prove causation or predict future results.
- Optional setup/review notes are checked for recurring themes such as FOMO/late entry, stop-loss issues, news/volatility, setup confirmation, execution mistakes and risk sizing. Keyword matches are review prompts, not proof of cause.
- Ask Your Data answers common questions about win rate, best/worst trades, fees, timing, holding time, inventory, pending orders, drawdown and suggestions. The report can be copied.
- Privacy: this first version runs in the browser. It does not send trades to an AI provider or make cloud API calls.
- Model limitation: it is an explainable rule-based analyst, not a connected generative AI/LLM. A real LLM requires a secure server-side endpoint and separately configured provider key. Never place that secret in this public static website.
- Educational journal review only; not a trading signal or financial advice.

## Trade setup / review notes

- Every BUY/SELL can include an optional 500-character note.
- Notes are saved with trades, included in JSON/CSV, searchable in the journal and shown in mobile history and the selected-day calendar.
- Existing trades without notes remain valid.

## 59-pass whole-site improvement register

This register records the 59 distinct workspace enhancements now included across the full OTC Desk site.

1. Unified trading command-center layout.
2. Responsive dashboard hero and workspace status.
3. Header date and local-workspace indicator.
4. Persistent dark/light theme preference.
5. Consistent dark-mode visual hierarchy.
6. Readable light-mode card and badge contrast.
7. Sticky quick-jump navigation.
8. Active-section navigation highlighting.
9. Keyboard-accessible skip-to-trade link.
10. Scroll progress indicator.
11. Back-to-top control.
12. Floating ambient glow orbs.
13. Animated background particles.
14. Cursor spotlight on pointer devices.
15. Scroll-reveal transitions for dashboard panels.
16. Reduced-motion accessibility support.
17. Focus Mode for trade entry.
18. Shortcut guide and keyboard navigation.
19. Mobile quick-action dock.
20. Today's order/turnover/P&L snapshot.
21. Editable ₹5,100 profit mission target.
22. Animated target completion ring.
23. Profit milestone progress markers.
24. Completed/remaining/estimated cycle counters.
25. Goal-completion celebration effect.
26. Quick INR amount presets.
27. Live USDT quantity preview.
28. BUY outflow / SELL net-cash preview.
29. Effective trade-rate preview.
30. Fee-to-amount ratio preview.
31. Available FIFO inventory preview.
32. Oversell/unmatched-quantity warning.
33. Projected post-trade inventory preview.
34. Automatic local trade-draft saving.
35. Recovery of an unfinished trade draft.
36. Reuse-last-trade entry helper.
37. One-click trade-form clear action.
38. Completed/Pending/Cancelled trade statuses.
39. Duplicate exchange-order reference validation.
40. FIFO matched-cost accounting with fee treatment.
41. Optional opening USDT inventory support.
42. Manual mark-rate and unrealized-P&L estimate.
43. Open FIFO inventory-lot ledger.
44. BUY source/order-ID provenance per open lot.
45. Remaining lot quantity and cost-basis display.
46. Lot-age display for dated BUY lots.
47. Weighted BUY-to-SELL holding-time analytics.
48. Capital-growth chart from entered starting capital.
49. Realized ROI calculation.
50. Estimated ROI with manual inventory mark.
51. Average winning and losing SELL metrics.
52. Average realized-P&L expectancy.
53. Win-rate and profit-factor analytics.
54. Maximum drawdown tracking.
55. 7D/30D/90D/1Y/all-history chart windows.
56. SVG download controls for all six performance charts.
57. Detailed all-trades CSV with FIFO match columns.
58. Filtered-journal CSV export.
59. Print-friendly report layout.

The full site also includes the interactive P&L calendar, selected-day transaction drilldown, journal date/status/outcome filters, pagination, order-ID copy, and links from daily tables into the calendar.



A simple, local-first INR/USDT P2P calculator hosted as a static GitHub Pages app.

## Performance analytics

- Enter a starting capital value in the Profit & Inventory panel. It is saved locally and used for realized ROI.
- Capital growth chart starts at the entered starting capital and adds cumulative realized FIFO P&L over time. It is an estimate, not a bank/exchange balance; deposits and withdrawals are not recorded.
- Realized ROI = cumulative realized P&L / starting capital × 100.
- Estimated ROI is also shown when a manual USDT mark rate is set; it includes estimated unrealized inventory P&L.
- Daily completed BUY/SELL trade-count graph, cumulative realized P&L line, daily turnover graph, and monthly realized P&L bars.
- Performance metrics include win rate on matched SELL trades, profit factor, average realized P&L per matched SELL, best/worst realized P&L day, maximum drawdown on cumulative realized P&L, and total turnover.
- The charts use completed trades only. Pending/cancelled trades are excluded from trading performance calculations.
- Analytics also include average winning/losing SELL result, trade expectancy and weighted BUY-to-SELL holding time where timestamps are known.

## Full-site command center

- A unified dark trading-terminal design across the top bar, hero, daily snapshot, profit mission, headline KPIs, trading form, inventory controls, summary, daily P&L, analytics, insights, interactive calendar and journal.
- A top-level daily snapshot shows all saved orders, BUY/SELL split, completed turnover, realized FIFO P&L and pending/cancelled counts for the current local date.
- A persistent light/dark theme toggle is stored separately in this browser. It does not affect trade calculations or other devices.
- Quick INR amount presets (₹1,000, ₹2,500, ₹5,000, ₹10,000 and ₹25,000) fill the amount field.
- Trade entry supports Completed, Pending and Cancelled statuses. Only Completed orders affect inventory and realized FIFO P&L; every status remains visible in the journal.
- Performance charts can display 7-day, 30-day, 90-day or all available history. Lifetime KPI cards remain lifetime totals; the chart selector changes chart windows only.
- JSON backup import merges unseen trade IDs with the existing history. Existing trades are not replaced and current app preferences remain unchanged. Exported JSON includes both trades and preferences.
- Detailed CSV export includes every trade status plus FIFO matched quantity, unmatched quantity, FIFO cost, net proceeds and realized P&L. A separate filtered CSV export uses the current journal filters.

## Command-center experience

- Animated ambient orbs, star particles, cursor spotlight, gradient headline, and top-of-page scroll progress.
- Sticky quick-jump navigation for Mission, Trade, Summary, Analytics, Insights, Calendar and Journal.
- Focus Mode temporarily hides reporting panels to keep the trade-entry area clear; keyboard shortcut **N** jumps to trade entry.
- Keyboard shortcut **/** focuses trade search; **Escape** exits Focus Mode.
- Back-to-top control, animated chart area fills, reveal transitions, hover feedback and a goal-completion confetti effect.
- Motion is reduced automatically when the operating system requests reduced motion.

## Interactive P&L calendar

- A contribution-style seven-row Monday-first grid. Green intensities represent profitable realized days; rose/red intensities represent loss days.
- Switch between 3, 6 and 12 calendar months, move backward/forward through ranges, or jump directly to today.
- Every date is a keyboard-accessible button. Click a day to select it and reveal a transaction-level breakdown below the calendar.
- Selected-day metrics include realized FIFO P&L, SELL order count, matched USDT, completed turnover, BUY spend including fees, net SELL receipts, FIFO cost and matched SELL count.
- The selected-day ledger includes every saved BUY/SELL row and shows time, order ID, status, amount, rate, USDT quantity, fees, matched quantity, FIFO source BUY lots, FIFO cost, net proceeds and realized P&L.
- Pending/cancelled/other statuses remain visible in the ledger and are excluded from completed financial totals.
- Calendar summary chips show active matched-SELL days, profitable days, loss days, flat/no-profit transaction days, selected-range P&L and lifetime realized P&L.
- Keyboard navigation on focused day cells: left/right moves one day, up/down moves one week, Home/End moves to the start/end of the displayed week.
- The grid and detailed ledger are horizontally scrollable on narrow screens. Reduced-motion preferences are respected.

## Trading intelligence and P&L calendar

- The Trading Intelligence section summarizes matched SELL results, win rate, largest realized win/loss, best weekday, best recorded SELL hour, average P&L per SELL and the latest non-zero result streak.
- The P&L Activity Calendar shows daily realized FIFO SELL results for the last 182 days. Green cells indicate profitable days; pink/red cells indicate loss days.
- These are calculations from the user's saved trade history. They are not AI predictions, live market data or financial advice.

## Trade journal tools

- Search by date, time, BUY/SELL side, INR amount, rate, USDT quantity, fee, order ID or status.
- Filter to BUY only, SELL only or all sides.
- Sort by newest, oldest, largest INR amount or smallest INR amount.
- Clear filters to return to the full trade list.

## Profit target and cycle mission

- The mission tracker starts with a default realized-profit target of ₹5,100; this can be changed in the dashboard.
- Progress and remaining profit use realized FIFO P&L, not turnover or open inventory value.
- Fully matched completed SELL orders count as completed cycles.
- Remaining and total cycle counts are estimates using the recorded average realized P&L per fully matched SELL, or an optional custom expected profit per cycle.
- A cycle estimate is a planning aid, not a promise of future profit. Partial/unmatched SELL quantities do not count as completed cycles.
- Goal settings are stored with the browser-local app data and included in JSON backups.

## Journal filters and pagination

- Filter by BUY/SELL side and by Completed/Pending/Cancelled status.
- Search by date, time, side, INR amount, rate, USDT quantity, fee, order ID or status.
- Narrow the journal to an inclusive From/To date window. An inverted date interval is explained and returns no rows.
- Sort by newest, oldest, largest INR amount or smallest INR amount.
- Paginate long histories with 10, 25, 50 or 100 rows per page. New trades and newly merged backups return the journal to page one.
- Clear filters returns the complete history.

## Chart history windows

- The chart selector supports 7, 30, 90 and 365 calendar days, or all available history.
- Only days with completed trade activity are drawn as data points. The chart caption reports how many active trade days are present in the chosen calendar window.
- Headline KPI cards remain lifetime totals; the selector changes the chart window, not the lifetime KPIs.

## Advanced journal outcome filters

- Isolate profitable matched SELLs, losing matched SELLs, partial/unmatched SELLs or fully matched SELLs.
- Filter unusual or legacy statuses with **Other statuses**.
- Sort the journal by highest or lowest realized FIFO P&L, in addition to date and INR amount.
- Backup import deduplicates both IDs already saved in the browser and repeated IDs within the same imported file.

## Theme and backup safety

- Light/dark theme preference is stored separately in the current browser and does not alter trade records.
- JSON backup import merges trades whose IDs are not already present. Existing records and current settings are not overwritten.
- JSON files larger than 15 MB are rejected before import. A valid import is merged into the existing browser data and recalculates FIFO.
- CSV export includes all trade statuses.

## FIFO inventory lots and holding time

- The Profit & Inventory panel lists each currently open FIFO lot with its originating BUY date and order ID/source.
- It shows remaining USDT, the BUY lot's all-in unit cost, remaining cost basis and age in days.
- SELL results retain their matched-lot breakdown. Selected-day calendar details list the FIFO source lots consumed by each SELL.
- Average holding time is weighted by matched USDT and computed only where both BUY and SELL timestamps are known. Opening inventory is shown with unknown age rather than an invented holding period.

## Trade-entry preview and draft

- The live preview shows quantity, cash impact, effective rate, fee ratio, current available inventory and estimated inventory after the trade.
- A SELL larger than recorded inventory displays a warning; unmatched quantity does not receive a fabricated cost basis.
- An unfinished new-trade form is saved to a separate local draft key and restored on the same browser. This draft is separate from the committed order history.
- Reuse-last-trade copies the previous trade's input values while clearing its exchange order reference.

## Journal and reporting refinements

- Filtered journal results show total matches, completed count, BUY/SELL counts, turnover, realized FIFO P&L and pending count.
- Quick date filters include Today, 7 days, 30 days and All. Daily summary and P&L tables link to the selected date in the activity calendar.
- Order IDs can be copied, and the journal can be searched by its internal record ID.
- Print report opens the browser's print dialog. Chart export downloads each SVG separately.

## Trading totals and transaction details

The Trading Summary shows:
- Total saved transactions and completed transaction count.
- Completed BUY and SELL counts, gross BUY/SELL turnover, and total USDT bought/sold.
- Weighted average BUY and SELL execution rates (INR turnover divided by USDT quantity).
- Total BUY + SELL fees, BUY cash paid including fees, SELL cash received after fees, and net cashflow.
- Pending, cancelled and other-status counts.
- A date-wise ledger with all saved transaction counts plus completed-only BUY/SELL quantities, INR amounts, fees, net cashflow and FIFO realized P&L.
- CSV export of the full trade history.

Financial totals exclude pending and cancelled trades. The total saved transaction count includes every status. Daily realized P&L is grouped by SELL date and reconciles to headline realized FIFO P&L.

## Daily profit and loss

- Completed SELL trades are grouped by their trade date.
- Daily realized P&L uses the same FIFO cost basis and fee handling as the headline realized P&L.
- The daily view shows sell count, matched USDT, unmatched USDT, FIFO cost, net proceeds and realized P&L.
- A compact bar chart, profitable-day/loss-day counts and best day are included.
- The sum of daily realized P&L matches total realized FIFO P&L. Unmatched SELL quantity is disclosed separately and is not assigned a fabricated cost.

## What it does

- Choose **BUY USDT** or **SELL USDT**.
- Enter INR amount and INR/USDT rate.
- Calculates USDT quantity automatically as `INR amount ÷ rate` with full numeric precision.
- Records an optional fee in INR.
- Calculates realized profit/loss using FIFO cost basis. BUY fees increase cost; SELL fees reduce proceeds.
- Tracks remaining USDT inventory, average inventory cost, and sell quantity that has no recorded BUY cost.
- Optionally enter starting USDT inventory and its average cost for holdings acquired before using the app.
- Optionally enter a manual current USDT rate to estimate unrealized and total P&L.
- Edit or delete trades; all calculations recalculate from the trade history.
- Export a JSON backup.

## Calculation method

For each new trade:

`USDT quantity = INR amount / rate`

FIFO assigns the oldest available USDT purchase lots to each completed sell. Realized P&L is calculated only for the sell quantity that can be matched to a known purchase cost:

- BUY unit cost = (INR amount + BUY fee) / USDT quantity.
- SELL net proceeds = INR amount − SELL fee.
- Realized P&L = matched SELL proceeds − FIFO matched cost.

When a sell is larger than recorded inventory, the unmatched quantity is shown separately and is not assigned an invented cost basis. Add starting inventory and its average cost when appropriate.

Unrealized P&L is an estimate based on the optional manual mark rate; it is not a live market quote.

## Existing data migration

On the same browser origin, the app reads existing P2P orders from the prior OTC Desk local-storage snapshot and legacy P2P keys. Existing orders are carried into the simplified trade history. The app retains the legacy snapshot's other fields and mirrors the P2P trades back to the legacy order keys for compatibility. It does not automatically clear old local storage.

## Data and privacy

This is a static client-side app. Trade history is stored in the current browser's local storage; it is not synced across devices or uploaded to a server. Browser data can be lost if site data is cleared or the browser profile/device changes. Use **Export backup** regularly. The repository is public, but personal trade records are not written into the repository by the app.

## Deployment

GitHub Pages deploys the static `index.html` file from the `main` branch.
