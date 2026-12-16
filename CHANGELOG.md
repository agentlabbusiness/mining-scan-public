# Public changelog

Significant changes to the public Mining Scan product will be recorded here. Entries should give the release date, explain what changed for users, and link to a public page where the change can be checked.

## 2026-12-16 · Documentation only

- Aligns the public README with the live directory, Proof-of-Work Registry, Nodes and Masternodes, calculator, Where to Sell, Data API, data status and news.
- Documents selected source-linked Known Issues & Fixes and distinguishes missing data, reported zero, stale observations and verified evidence.
- Adds the public vision, roadmap, reporting and contribution guides; preserves the approved original vision illustration. Community remains in development; this is not a Community release or an engine change.

## 2026-12-11

- [Dashboard](https://mining-scan.com/#dashboard): Pool Hashrate shows each displayed pool’s share of fresh, comparable measurements, with the observed coverage made explicit. These are not shares of the whole network. Select a segment to see the pool name, percentage, and measured speed.
- Improved the [Dashboard](https://mining-scan.com/#dashboard), [Coins](https://mining-scan.com/#coins), [PoW Registry filters](https://mining-scan.com/#pow-registry), and [Pools](https://mining-scan.com/#pools) controls and table layout for desktop and smaller screens.
- Grouped Telegram and X under Crypto & Mining News on the homepage; the link to the public GitHub project remains separate.
- Improved the [Profit calculator](https://mining-scan.com/#profit), [Nodes and Masternodes](https://mining-scan.com/nodes), and [Where to Sell](https://mining-scan.com/sell) filters and layout. The [List Pool](https://mining-scan.com/submit), [Advertise](https://mining-scan.com/advertise), and [Contact](https://mining-scan.com/contact) controls are easier to use on smaller screens.
- [PoW Registry](https://mining-scan.com/#pow-registry) loads tracked records progressively, shows when searches are incomplete, and keeps previously loaded rows if a batch needs a retry.
- Section switching no longer fetches Dashboard-only data on other views. Coins and Profit share the coin list, and a quick return to the same Leaderboard view reuses its recent result. Coverage now labels the Verified count as source checks.
- Unified public control colors across the dashboard, pool views, [Where to Sell](https://mining-scan.com/sell) and public forms. Verified, warning and error states keep distinct colors; the mobile menu layout is unchanged.
- Pool Hashrate now offers a searchable selector covering the tracked mined-asset catalogue. Zcash shows Sol/s shares only for fresh readings with confirmed units; incompatible or missing readings are excluded. Percentages describe the measured subset, not the entire network.
- On phones, Pool Hashrate coin search opens inside its card at full width and filters by ticker or coin name without overlapping adjacent content.
- Mobile Pool Hashrate search stays inside the visible screen when the keyboard opens; search results scroll within the panel.
- The Profit calculator starts loading Bitcoin data and the coin list in parallel. PoW Registry shows a smaller first batch while the full registry continues loading, and Dashboard shares one recent-pool request between its panels.
