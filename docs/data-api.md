# Public Data API quick start

The [official API documentation](https://mining-scan.com/data-api) is the source of truth for endpoint behavior and fields. These read-only examples require no API key.

```sh
curl -fsS https://mining-scan.com/api/export/pools
curl -fsS https://mining-scan.com/api/export/coins
curl -fsS 'https://mining-scan.com/api/export/pools?format=csv'
```

Check the freshness metadata before displaying results. In JSON, a null value is not a reported zero. Preserve that distinction when importing the data or creating charts. Treat an HTTP 503 as unavailable data, not an empty directory.
