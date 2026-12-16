# Verification methodology

A verified observation supports a specific claim at a specific time. It does not certify every claim made by a project, guarantee current availability or imply a recommendation.

## Match the claim to its source

| Claim | What to check |
| --- | --- |
| Pool or mining metric | The exact pool, asset/network, reported unit and observation time. Use the pool's published API where available. |
| Proof-of-Work status | Evidence for mineability separately from evidence of recent observed activity. A ticker alone does not establish asset identity. |
| Node requirements or fixes | First-party operator docs, release notes or a scoped upstream change for the same project, network, role and version. An issue report is not evidence that a fix shipped. |
| Sell or payout route | Keep listed venues, trading pairs, verified exit routes and pool payout methods separate. Check the exact asset and network, funding availability and regional rules before acting. |
| News | Follow the source linked to the story. Treat a planned change, a reported incident and its confirmed resolution as different states. |

## Read the data state before reading the number

- **Missing or unreported:** the source did not provide the value or it could not be established. Do not fill it with zero.
- **Reported zero:** a source supplies a numeric zero for a defined metric and time window. Preserve it as a valid value.
- **Stale:** an earlier observation still exists but is too old for the stated freshness policy. Do not present it as live.
- **Verified:** named evidence supports the claim within its stated identity, version and time scope. A verified historical observation can still be stale for today's decision.
- **Conflicting:** where the [Status page](https://mining-scan.com/status) compares time-aligned pool and independent readings, differences can be flagged. Readings from different times are not automatically conflicts.

Site availability is not the same as source coverage. An operational service can still have unavailable sources or stale rows. Check the [API metadata](data-api.md) or public status, then inspect the observation time for the specific data you use. Pool hashrate shares are shares of the fresh, comparable measurements shown, not of the entire network.

## Corrections

Use the [public corrections log](https://mining-scan.com/corrections) to see dated published corrections. To report another problem, follow the [contribution guide](../CONTRIBUTING.md) and include enough source context to verify the exact claim.
