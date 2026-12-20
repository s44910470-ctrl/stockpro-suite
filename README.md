# Personal Trade Journal

A responsive personal trading journal for reviewing execution, setups, emotions and performance.

## Features
- Dashboard: net realized P&L (USDT), trade count, win rate, profit factor and expectancy
- Performance curve and maximum drawdown estimate
- Add, edit, delete, search and date-filter trades
- Trade details: side, entry/exit, leverage, closed volume, ROI, duration, strategy, timeframe, SL, TP, planned risk and fees
- Six-point pre-trade checklist
- Emotion and mistake tracking
- Analytics by symbol and execution-quality insights
- Daily journal: what went well, improvements, market bias and next-session focus
- JSON backup import/export
- Responsive mobile and desktop design
- No database, server-side account or external market-data API

## Deploy
The repository includes `.github/workflows/pages.yml`. GitHub Pages deploys on pushes to `main`. Check the Actions tab for build status.

## Import personal trades
The published site intentionally starts with an empty trade list. Open the site, choose **Import trades**, and select your personal JSON backup file. The provided 20 Dec 2026 backup contains three positions transcribed from the supplied Binance position-history screenshot and handwritten notes. It must be kept privately and must not be committed to this public repository.

## Privacy (important)
This is a public repository and its website source can be read by anyone. Trade records are not embedded in the site source. After you import or add them, the app stores trades and reflections in browser localStorage on that device; it does not send them to a server or sync across devices. Browser localStorage is not encrypted or password-protected. Use a trusted device, export backups regularly, and do not put private trade records, passwords or API keys into this public repository.

The default trading rules and app code are part of the public website source.
