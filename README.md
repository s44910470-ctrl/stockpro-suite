# Personal Trade Journal

A responsive personal trading journal built as a static website.

## Features
- Dashboard: realized P&L, trade count, win rate and average P&L
- Add, edit, delete, search and filter trades
- Trade notes, setup, entry/exit prices, leverage and volume
- Personal trading rules and daily reflection
- Recent-trade performance chart
- JSON backup export and import
- Responsive mobile and desktop layout
- No server, account system or third-party market API required

## Deploy
The repository includes `.github/workflows/pages.yml`. In GitHub, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. Then open the **Actions** tab to check the deployment workflow.

## Privacy (important)
This is a public repository and its website source can be read by anyone. For that reason, the published app starts with an empty trade list. Add your trades after opening the site, or import a backup from your device. The app stores trades and reflections in browser localStorage on that device; it does not send them to a server or sync between devices. Local browser storage is not encrypted or password-protected. Do not put private trade records, passwords, API keys or backups into this public repository. Export backups and keep them somewhere private.

The app's default trading rules are part of the public website source.