# Public Data API quick start

The [production Data API reference](https://mining-scan.com/data-api) describes public endpoint behavior, fields, limits and attribution. There are two read-only directory export endpoints, for pools and coins. They support JSON and CSV without an API key. The status report and coin-exit snapshot are separate JSON references, not additional directory exports.

| Method and path | Response |
| --- | --- |
| `GET /api/export/pools` | Pool export. JSON by default; add `format=csv` for CSV. |
| `GET /api/export/coins` | Coin export. JSON by default; add `format=csv` for CSV. |

## Related JSON routes

| Method and path | Response |
| --- | --- |
| `GET /api/status` | Machine-readable service status and source coverage. Not an export envelope. |
| `GET /api/coin-exits` | Separate coin-exit snapshot; do not treat venue, pair, verified-route or payout counts as interchangeable. |

## Try a small export

```sh
curl -fsS 'https://mining-scan.com/api/export/pools?limit=1'
curl -fsS 'https://mining-scan.com/api/export/coins?limit=1'
curl -fsS -D pool-export.headers 'https://mining-scan.com/api/export/pools?limit=1&format=csv' -o pools.csv
curl -fsS 'https://mining-scan.com/api/export/coins?limit=1&format=csv' -o coins.csv
```

The JSON exports return `meta` and `data`. Check `meta.generated_at`, `meta.state`, `meta.stale`, `meta.scanner_age_sec` and the coverage fields before presenting the result. The generation time describes the export, not the age of every observation. Check field-specific timestamps where supplied, such as a pool's `last_metric_at`. An overall operational state or high honesty score does not mean every source is current or available.

CSV is header-first. Save the response headers or dated download filename with the file if freshness matters. The export can include separate generation and scanner-age headers; keep the observation timestamps where the export supplies them.

### Safe import rules

- Keep JSON `null`, an empty CSV cell and numeric zero distinct. Do the same for an absent field. Do not silently fill missing values.
- Preserve hashrate units. Pool JSON includes `best_hashrate` and `best_hashrate_unit`; coin CSV uses flattened network hashrate columns, while a coin JSON row may contain a nested `network` object.
- Match coin rows by canonical `asset_key`, not by ticker alone. Use the pool ID and normalized domain rather than the display name to identify pool rows.
- Treat old observations as stale for your use case, not as current data. An HTTP error or timeout is not an empty directory.
- Respect the live limits and attribution described in the [production reference](https://mining-scan.com/data-api). Do not use frequent polling to work around errors.

See [Data Status](https://mining-scan.com/status) and the [verification methodology](verification-methodology.md).
