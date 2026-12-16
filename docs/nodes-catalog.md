# Nodes and Masternodes: how to read the catalogue

Mining Scan distinguishes **running a node** from **delegating stake**. The live [Nodes catalogue](https://mining-scan.com/nodes) includes published profiles, and the [Masternodes view](https://mining-scan.com/masternodes) filters to that role. The examples below point to upstream resources; listed roles are not by themselves a recommendation or a claim that registration is open.

## Find the right role

| Filter | What belongs here |
| --- | --- |
| Full node | Software that validates or serves a network. Running it alone does not imply a protocol reward. |
| Masternode | A network-defined role, often with a specific collateral requirement. |
| Service node | A protocol role such as relaying, serving data, or routing messages. |
| Rewarded infrastructure | Work such as providing storage, compute, bandwidth, wireless coverage, or edge capacity. |
| Validator | A role participating in consensus; operator requirements are distinct from delegation. |
| Delegation | Assigning eligible stake to another operator; do not assume the delegator needs a VPS. |
| Experimental node | Testnet, staged, invite-only, or explicitly experimental participation. Never treat test tokens as mainnet capital. |
| Legacy / other | Historical, retired, or unusual roles. A surviving guide is not evidence that enrolment remains open. |

Every entry is tied to a **project, network, role and tier**, not just a coin ticker. A project can have several roles and networks.

## What to check before you set up a node

1. **Official GitHub and setup guide:** use the project’s release, operator documentation, supported version, and checksum/signature instructions. An unversioned repository link is not a verified software release.
2. **Hardware and network:** compare minimum and recommended CPU, RAM, swap, storage, ports, IP address, traffic, uptime, operating system, and any dedicated CPU, GPU, virtualization, or regional requirement. An unverified figure is shown as missing, not zero.
3. **Minimum coins:** distinguish refundable collateral, delegated stake, operator self-bond, registration fee, and transaction gas. Some roles require none, and some deposits or fees are not refundable.
4. **Coin value:** the displayed spot reference should name the market-data provider, quote currency, and UTC observation time. Approximate capital is the matched asset’s price multiplied by the confirmed coin requirement. This is a dated reference, not an executable quote, and not a hosting expense.
5. **How to set it up:** follow the official operator or delegation guide for the exact network, role and tier. Mining Scan describes the configuration, not where to rent a server or buy the asset. A VPS is not necessarily suitable when the project requires dedicated hardware, and delegation normally does not require the delegator to run a VPS.

### Estimate the entry capital, not the return

**Reference collateral value = verified collateral quantity × timestamped spot price for the exact asset.** For example, a confirmed 1,000-coin collateral requirement at an illustrative €0.50 per coin represents approximately €500 in collateral. That is neither a server bill nor a guaranteed cost or return. The same 1,000-coin requirement would represent €100 at €0.10 per coin. Where available, the catalogue also links to documented lock-up, withdrawal and penalty rules.

- **No collateral** means the official rules establish that there is no protocol collateral requirement. **Not documented** is not zero. **Price unavailable** means the current equivalent is not shown even if the required coin amount is known.
- Operator self-bond, a delegator's stake, and a non-refundable registration fee are separate amounts. Delegated stake is not described as an operator's personal collateral. Mainnet and testnet are never priced as the same asset.
- A stale or mismatched price is not shown as current. A spot reference is not a hosting quote or an estimate of rewards or ROI.

## Known Issues & Fixes

Selected profiles show source-linked upstream fixes and upgrade notes. For example, the [Firo masternode profile](https://mining-scan.com/nodes#profile-cf1a5403e6430c5874f9) links to [Firo Core v0.14.18.2](https://github.com/firoorg/firo/releases/tag/v0.14.18.2) and [PR #1991](https://github.com/firoorg/firo/pull/1991). The fix restores resumption of an interrupted reindex after a clean shutdown, when pending Spark proofs verify and chainstate flush succeeds. It preserves recovery after an unclean shutdown or failed verification or flush, and does not change consensus rules. Match a note to the affected software, version and role before using it. A historical fix is not a current upgrade recommendation, evidence that every installation was tested, or a guarantee of automated monitoring. No entry means no note is shown for that profile, not that the software has no issues.

## First-party examples

| Network and role | Operator documentation | Code and releases |
| --- | --- | --- |
| Bitcoin mainnet · full node | [Bitcoin Core requirements](https://bitcoin.org/en/bitcoin-core/features/requirements) | [Bitcoin Core releases](https://github.com/bitcoin/bitcoin/releases) |
| Dash mainnet · masternode / EvoNode | [Requirements and role comparison](https://docs.dash.org/en/stable/docs/user/masternodes/understanding.html), [setup](https://docs.dash.org/en/stable/docs/user/masternodes/setup.html), [EvoNode setup](https://docs.dash.org/en/stable/docs/user/masternodes/setup-evonode.html) | [Dash Core releases](https://github.com/dashpay/dash/releases) |
| PIVX mainnet · masternode | [PIVX setup prerequisites](https://docs.pivx.org/masternodes/masternodes) | [PIVX releases](https://github.com/PIVX-Project/PIVX/releases) |
| Monero mainnet · full node | [Daemon reference and pruning](https://docs.getmonero.org/interacting/monerod-reference/) | [Monero releases](https://github.com/monero-project/monero/releases) |
| Tari L1 · full node | [Tari documentation](https://tari.com/) | [Tari L1 repository](https://github.com/tari-project/tari) |
| Tari Ootle L2 · validator | [Ootle validator guide](https://ootle.tari.com/validators/run-a-validator-node/) | [Tari Ootle releases](https://github.com/tari-project/tari-ootle/releases) |
| Streamr · operator / delegator | [Operator hardware and setup](https://docs.streamr.network/guides/become-an-operator/), [delegation](https://docs.streamr.network/streamr-network/network-roles/delegators/) | [Streamr node repository](https://github.com/streamr-dev/network) |

Tari L1 uses **XTM** and Ootle uses **TARI**. An XTM price is not a TARI price. Another example: Dash lists 1,000 DASH collateral for a regular masternode and 4,000 DASH for an EvoNode; those are not server charges.

## Coverage and corrections

A company or role found in an index is not automatically verified. Coverage refers to the published profiles and their named sources, not every operator or network worldwide. See the [verification methodology](verification-methodology.md).

To suggest a correction, include the project, mainnet/testnet, role/tier, exact fact, primary URL, and observation date in UTC. Never send private keys, wallet seeds, tokens, node credentials, or personal account details.
