# TradeLedger — Private Offline Trading Journal

A static, Android-first PWA built with HTML, CSS, vanilla JavaScript, IndexedDB and a service worker. No broker integration, live orders, cloud database or analytics API.

## Files
- `index.html` — app shell
- `style.css` — responsive dark fintech UI
- `script.js` — journal, calculations, IndexedDB, reports and backup
- `manifest.json` — install metadata
- `sw.js` — app-shell caching for offline use
- `icons/` — generated 192px and 512px PNG icons

## Deploy to GitHub Pages
1. Create a new GitHub repository.
2. Upload the contents of this folder (not the enclosing folder) to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for the published HTTPS URL. Open it once in Chrome while online and wait for the page to finish loading so the service worker can cache the app shell.
5. In Android Chrome, use **⋮ → Add to Home screen** or **Install app**.

GitHub Pages project URLs are supported because all asset references are relative (`./...`). The app cannot be initially fetched or installed from GitHub Pages without internet. After a successful first visit and cache installation, the app shell opens offline.

## Data and privacy
Journal records and chart images are stored in IndexedDB in the browser profile on this device. Nothing in the app uploads journal data. Do not clear Chrome site data if you want to retain the local journal. Keep regular JSON backups in a separate safe location. Uninstalling the PWA, clearing site storage, browser resets or device failure can result in data loss.

## P&L conventions and limitations
- Long gross P&L = (weighted average exit − weighted average entry) × matched quantity × multiplier.
- Short gross P&L reverses the price difference.
- Net P&L subtracts brokerage, exchange charges, taxes and other charges entered by the user.
- Partial entries and exits are matched FIFO (first entry fill is matched to the earliest exit fill). Matched quantity is the smaller of total entry and exit quantities. Unclosed quantity is not marked to market.
- `lotSize` is applied to each fill quantity when saving. Fill quantities should be entered in lots when lot size is greater than 1. For a simple trade, quantity is multiplied by lot size.
- Fees and contract specifications are not estimated. Enter actual costs and the appropriate multiplier yourself; this avoids pretending all markets have identical charges.
- Planned risk uses the entered planned-risk amount when supplied; otherwise it estimates from stop distance × matched quantity × multiplier. Risk-based metrics are estimates if inputs are incomplete.
- Profit factor is gross winning P&L divided by absolute gross losing P&L. If no gross loss exists, it is shown as ∞ when there is gross profit, otherwise —.
- Maximum drawdown is computed from the sequence of closed trades in date/time order, starting at zero. It is a simple realized-P&L drawdown, not an account-equity or intraday drawdown model.
- Reports show recorded month-by-month summaries. Print / Save PDF uses Android Chrome's print dialog.
- This is a journal, not tax, brokerage or investment advice.

## Backup
Settings → Download full JSON backup creates a complete backup including trades, screenshot data, strategies, reviews, psychology and settings. Restore validates the file structure and safely merges imported records into existing local data, assigning new IDs to avoid overwriting existing records. Existing device settings are preserved. Export CSV creates a spreadsheet-friendly trade export.

## Updates
When changing the app shell, increment `CACHE_VERSION` in `sw.js` (for example `tradeledger-v2`) before publishing. The service worker then installs the new cached shell and removes the older cache. IndexedDB data is kept separately and is not deleted by app updates.
